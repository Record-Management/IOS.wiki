## 1. 개요 및 기술 도메인
* **도메인**: 사용자 인증(Authentication), 소셜 로그인 연동, 모바일 보안 저장소, 데이터 경쟁 방지
* **핵심 기술**: `Apple Sign In`, `Kakao SDK`, `Keychain Services`, `Swift Actors`, `Thread-Safe Access`

---

## 2. 문제 상황 (Problem)
오늘날 대부분의 모바일 앱에서는 이탈률을 방지하기 위해 신속하고 매끄러운 소셜 로그인(카카오, 애플) 연동이 필수적입니다. 소셜 로그인을 연동하고 토큰 기반의 세션(Access Token, Refresh Token)을 관리할 때 아래와 같은 보안 및 아키텍처적 문제가 발생합니다.
1. **토큰 보안성 확보**: 단순 `UserDefaults`에 토큰을 저장하는 방식은 평문 노출 위험이 매우 큼.
2. **동시성 환경에서의 데이터 안정성**: 앱 진입, 자동 로그인, 토큰 재시도 등 다중 스레드(Multi-thread) 환경에서 토큰을 동시에 읽고 쓰다 보면 데이터 경쟁(Data Race)이나 데드락이 유발될 수 있음.
3. **런타임 환경 분기**: 개발(DEV), 검증(QA), 상용(PROD) 환경에 따른 서버 도메인 분기를 매끄럽게 핸들링하고, TestFlight 여부를 실시간 탐색해야 함.

---

## 3. 해결 방안 및 구현 상세 (Solution & Implementation)

### 3.1. Swift Actor를 통한 스레드 세이프 네트워크 관리자 설계
데이터 경쟁(Data Race) 문제를 완벽히 차단하고 단 하나의 스레드만 특정 자원(토큰 저장 및 읽기)에 순차적으로 액세스할 수 있도록 `LoginNetworkManager`를 **`actor` 클래스**로 설계했습니다.

```swift
actor LoginNetworkManager {
    let keyChain: KeyChainManager
    var domain: String?
    
    init(keyChain: KeyChainManager = .shared) {
        self.keyChain = keyChain
        #if DEBUG
            domain = serverURL(for: "SERVER_QA_URL")
        #else
            domain = serverURL(for: "SERVER_DEV_URL")
        #endif
    }
    
    // ... TestFlight 환경 검증 및 도메인 확인 로직
}
```

### 3.2. 카카오 & 애플 연동 및 백엔드 토큰 교환 & Keychain 저장
소셜 로그인 성공 후 획득한 `accessToken`을 서버 API `/api/auth/social-login`에 전송하고, 서버 고유의 토큰을 기기 보안 영역 내 `KeyChainManager`에 안전하게 영속화합니다.

```swift
func login(socialType type: SocialType, accessToken token: String) async throws -> Result<SocialLoginResponseDTO, LoginError> {
    guard let domain = await resolveDomain() else { return .failure(.networkError(.invalidURL(url: "domain 에러입니다")))}
    let urlString = "\(domain)/api/auth/social-login"
    guard let url = URL(string: urlString) else {
        return .failure(.networkError(.invalidURL(url: urlString)))
    }
    
    let headers: HTTPHeaders = ["Content-Type" : "application/json"]
    let parameters: Parameters = [
        "socialType" : type.rawValue,
        "accessToken" : token
    ]
    
    let task = AF.request(
        url,
        method: .post,
        parameters: parameters,
        encoding: JSONEncoding.default,
        headers: headers
    ).validate(statusCode: 200..<300)
    
    do {
        let response = try await task.serializingDecodable(SocialLoginResponseDTO.self).value
        if let data = response.data {
            // Keychain 하드웨어 보안 스페이스에 안전하게 세션 저장
            keyChain.create(account: "accessToken", data: data.accessToken)
            keyChain.create(account: "refreshToken", data: data.refreshToken)
            
            // 신규 가입 유저와 기존 유저의 로깅 분기
            if let isNewUser = data.newUser {
                if isNewUser {
                    AnalyticsManager.shared.logSignUp(method: type.rawValue, userId: data.user?.id)
                } else {
                    AnalyticsManager.shared.logLogin(method: type.rawValue, userId: data.user?.id)
                }
            }
        }
        return .success(response)
    } catch {
        return .failure(.unknown(error))
    }
}
```

---

## 4. 결과 및 성과 (Result)
* **보안 취약점 극대화 차단**: 기기 고유의 하드웨어 암호화 저장 공간(Keychain)을 사용해 세션 탈취 리스크를 원천 배제했습니다.
* **안정적인 멀티스레딩 데이터 보호**: `actor` 패턴을 사용하여 다중 스레드 충돌 없이 토큰 변경을 순차적으로 안전하게 처리하는 멀티스레딩 아키텍처를 수립했습니다.
* **유연한 테스트 인프라 연동**: App Store 심사(TestFlight 환경) 및 시뮬레이터/QA/Dev 환경 등을 런타임에 자동 식별해 최적의 서버 URL로 분기 작동하도록 고도화된 스위칭 시스템을 구현했습니다.

---

## 5. 이력서 요약 문항 (Resume Highlight)
> **[보안 & 인증]** 카카오 및 애플 소셜 로그인 기능을 연동하고, Swift Actor 기반의 스레드 세이프(Thread-Safe)한 Keychain 토큰 관리 파이프라인을 구축하여 모바일 인증 세션 보안과 데이터 일관성을 대폭 강화함.
