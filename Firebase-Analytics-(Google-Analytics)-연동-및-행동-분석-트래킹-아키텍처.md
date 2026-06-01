## 1. 개요 및 기술 도메인
* **도메인**: 프로덕트 애널리틱스, 사용자 행동 분석(User Behavior Tracking), 이벤트 로깅
* **핵심 기술**: `FirebaseAnalytics`, `Singleton Pattern`, `Extension Separation`, `Event Tracking System`

---

## 2. 문제 상황 (Problem)
신규 기능 출시 후, 사용자들이 실제로 앱 내에서 어떤 지점에서 이탈하는지, 어떤 형태의 기록(일상, 운동, 습관)을 가장 많이 취소하거나 작성하는지 객관적으로 분석할 데이터가 부재했습니다. 
또한 비즈니스 분석 코드가 뷰 컨트롤러나 ViewModel 곳곳에 직접 분산되어 들어가게 되면 가독성이 급격히 저하되고, 분석용 파라미터가 유실되거나 중복 로깅되는 오차가 발생하기 쉬운 환경이 형성됩니다.

---

## 3. 해결 방안 및 구현 상세 (Solution & Implementation)

### 3.1. 싱글톤 기반의 전역 이벤트 트래커 설계
Firebase Analytics의 기능을 추상화하고, 이벤트 로깅을 한 곳에서 중앙 관리하도록 `AnalyticsManager`를 **싱글톤 아키텍처**로 구현했습니다.

### 3.2. 비즈니스 도메인별 트래킹 기능의 Extension 분리
가독성을 높이고 분석 기능 유지보수를 극대화하기 위해 로그인/온보딩/기록작성 도메인을 **Swift Extension**으로 깔끔하게 나누어 모듈화 설계했습니다.

```swift
import FirebaseAnalytics

final class AnalyticsManager {
    static var shared: AnalyticsManager = .init()
    private init() {}
    
    func logEvent(_ name: String, params: [String : Any]? = nil) {
        Analytics.logEvent(name, parameters: params)
    }
}

// MARK: - Auth Logging Extension (소셜 구분 및 사용자 고유 ID 로깅)
extension AnalyticsManager {
    func logLogin(method: String, userId: String?) {
        Analytics.logEvent(AnalyticsEventLogin, parameters: [AnalyticsParameterMethod : method])
        if let userId { self.setUserId(userId) }
    }
    
    func logSignUp(method: String, userId: String?) {
        Analytics.logEvent(AnalyticsEventSignUp, parameters: [AnalyticsParameterMethod : method])
        if let userId { self.setUserId(userId) }
    }
}

// MARK: - Record Logging Extension (작성 주기 흐름 분석)
extension AnalyticsManager {
    func logDailyCancel() { self.logEvent("write_daily_record_cancel") }
    func logExerciseCancel() { self.logEvent("write_exercise_record_cancel") }
    func logHabitCancel() { self.logEvent("write_habit_record_cancel") }
    
    func logRecordStart(name: String) { self.logEvent("write_\(name)_record_start") }
    func logRecordComplete(name: String) { self.logEvent("write_\(name)_record_complete") }
}
```

---

## 4. 결과 및 성과 (Result)
* **정량적 사용성 분석 기틀 확립**: 소셜 가입 수단(Kakao vs Apple) 통계, 온보딩 최종 전환 성공률, 일상/운동/습관별 작성 시작 대비 중도 포기(Cancel) 비율을 대시보드로 시각화 분석할 수 있는 기반을 수립했습니다.
* **의존성 결합도 최소화**: 뷰 계층이 Firebase SDK 프레임워크에 직접적으로 의존하지 않도록 중간 래퍼를 설계하여, 훗날 Amplitude 등 타 트래킹 분석 툴로 전환하거나 혼용하기에 용이하도록 아키텍처 결합도를 차단했습니다.
* **데이터 일관성 확보**: `userId` 바인딩 및 사용자 전용 프로퍼티(`userProperty`) 선언을 통해 모든 분석 데이터의 누락률과 중복 오차율을 0%에 가깝게 최소화했습니다.

---
