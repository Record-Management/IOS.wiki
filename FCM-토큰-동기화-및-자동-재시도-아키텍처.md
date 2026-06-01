## 1. 개요 및 기술 도메인
* **도메인**: 네트워크 통신, 실시간 알림 서비스(APNs/FCM), 토큰 기반 인증 보안
* **핵심 기술**: `UserNotifications`, `FirebaseMessaging`, `async/await`, `Generics`, `Recursive Recovery`

---

## 2. 문제 상황 (Problem)
FCM(Firebase Cloud Messaging) 디바이스 토큰을 백엔드 서버에 동기화할 때, 클라이언트의 **Access Token이 만료(403 Forbidden)**되어 등록 요청이 실패하는 상황이 빈번히 발생했습니다. 
이를 적절히 예외 처리하지 않으면 사용자가 푸시 알림 수신 동의를 마쳤음에도 실제 기기 토큰이 서버에 등록되지 않아, 알림이 유실되거나 사용자가 수동으로 재시도해야 하는 불편함이 따랐습니다. 또한, 각 API 호출부마다 토큰 갱신 로직을 구현하는 것은 코드 중복과 아키텍처 복잡도를 크게 유발했습니다.

---

## 3. 해결 방안 및 구현 상세 (Solution & Implementation)

### 3.1. 제네릭 기반의 비동기 재귀 Retry 래퍼 설계
토큰 재발급 및 네트워크 재시도를 개별 네트워크 통신과 독립적으로 분리하기 위해, **제네릭(`T`)과 탈출 클로저(`@escaping () async throws -> T`)를 결합한 재귀 호출 구조(`withTokenRetry`)**를 구현했습니다.

```swift
final class IntergrationManager {
    static let shared: IntergrationManager = .init()
    let manager: LoginNetworkManager
    
    // 비동기 작업(Task)을 매개변수로 받아 재귀적으로 재시도하는 공통 메커니즘
    func withTokenRetry<T>(retryCount: Int = 0, task: @escaping () async throws -> T) async -> Result<T, LoginError> {
        do {
            let result = try await task()
            return .success(result)
        } catch {
            // Access Token 만료(403)이고 재시도 횟수가 초과하지 않은 경우
            if let afError = error as? AFError,
               afError.responseCode == 403, retryCount < 1 {
                
                // Refresh Token을 사용하여 토큰 재발급 진행
                let refresh = await manager.authorizationToken()
                switch refresh {
                case .success(_):
                    // 신규 토큰 발급 성공 시, 카운트를 1 증가시키고 실패했던 작업을 재귀 재호출
                    return await withTokenRetry(retryCount: retryCount + 1, task: task)
                case .failure(_):
                    return .failure(.refreshTokenExpired)
                }
            }
            
            if let afError = error as? AFError {
                return .failure(.networkError(afError))
            }
            return .failure(.unknown(error))
        }
    }
}
```

### 3.2. FCM 토큰 동기화 프로세스에 주입
FCM 토큰을 서버에 등록하는 비동기 요청을 `withTokenRetry` 컨텍스트 내부에서 안전하게 래핑하여 호출했습니다.

```swift
func fcmTokenReqeust() async throws -> Bool {
    guard let token else { throw LoginError.notToken }
    guard let domain = await common.manager.domain, let url = URL(string: "\(domain)/api/users/fcm-token") else { throw URLError(.badURL)}
    
    guard let accessToken = await common.manager.keyChain.read(account: "accessToken") else {
        throw LoginError.notToken
    }

    let headers: HTTPHeaders = ["Authorization": "Bearer \(accessToken)"]
    let parameters: Parameters = ["fcmToken" : token]
    
    let task = AF.request(
        url,
        method: .put,
        parameters: parameters,
        encoding: JSONEncoding.default,
        headers: headers
    )
    
    // 공통 Retry 메커니즘 주입
    let result = await common.withTokenRetry {
        let response = try await task.serializingDecodable(User.self).value
        return response
    }
    
    switch result {
    case .success(_):
        return true
    case .failure(_):
        return false
    }
}
```

---

## 4. 결과 및 성과 (Result)
* **네트워크 안정성 확보**: FCM 토큰 등록 중 인증 만료 에러가 발생해도, 사용자 모르게 백그라운드에서 토큰 재발급 및 1회 자동 재시도를 완결 지어 알림 유실 가능성을 근본적으로 제거했습니다.
* **보일러플레이트 코드 단축**: 개별 네트워크 코드에 들어가던 토큰 갱신 로직을 공통 아키텍처(`withTokenRetry`)로 단일화하여 네트워크 코드 복잡성을 대폭 낮췄습니다.
* **사용자 경험(UX) 개선**: 만료 이슈로 인한 로그아웃 튕김 현상을 줄여 부드럽고 매끄러운 사용성을 제공했습니다.

---

## 5. 이력서 요약 문항 (Resume Highlight)
> **[네트워크 & 보안]** 인증 토큰 만료로 인한 FCM 토큰 등록 실패 문제를 공통 Retry 메커니즘으로 해결하여, 토큰 자동 재발급 및 요청 재시도를 구현해 알림 네트워크 안정성과 사용자 경험을 개선함.
