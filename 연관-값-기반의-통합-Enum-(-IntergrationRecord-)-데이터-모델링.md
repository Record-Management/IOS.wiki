## 1. 개요 및 기술 도메인
* **도메인**: 모바일 데이터 모델링, Swift 다형성 구현, 데이터 파싱(Custom Decodable)
* **핵심 기술**: `Decodable`, `Swift Enum with Associated Value`, `singleValueContainer`, `JSON Custom Parsing`

---

## 2. 문제 상황 (Problem)
일상(Daily), 운동(Exercise), 습관(Habit) 기록은 동일하게 생성일시와 고유 ID(`RecordResponse` 공통 프로퍼티)를 공유하지만, 세부 스키마는 감정, 칼로리, 목표 시간, 완료 상태 등 완전히 달랐습니다. 
서버 API가 이를 단일 JSON 리스트 형태로 반환할 때, 기존 방식대로 타입을 검사하고 수동으로 분기하는 파이프라인은 다음과 같은 문제점을 낳았습니다.
1. 분기 처리를 위한 수많은 `if-else` 또는 `switch`문이 UI 영역 및 데이터 레이어에 불필요하게 산재함.
2. 타입 불안정성으로 인해 디코딩 에러 및 런타임 크래시 리스크 증가.
3. 신규 기록 타입(예: 일정, 식단)이 추가될 때마다 뷰 계층과 데이터 모델링 전체를 수정해야 하므로 확장성이 저하됨.

---

## 3. 해결 방안 및 구현 상세 (Solution & Implementation)

### 3.1. Swift Enum의 연관 값(Associated Value) 구조 설계
각 레코드 타입의 세부 DTO를 품을 수 있도록 `daily`, `exercise`, `habit` 케이스를 가지고 공통 속성(`base`)을 반환할 수 있는 통합 Enum `IntergrationRecord`를 정의했습니다.

### 3.2. 단일 디코딩 컨테이너 기반의 커스텀 Decodable 구현
`singleValueContainer`를 사용해 먼저 공통 구조인 `RecordResponse`를 선행 파싱하여 레코드의 `type` 필드를 식별한 뒤, 결과에 따라 적절한 DTO로 동적 매핑하는 커스텀 이니셜라이저(`init(from:)`)를 구축했습니다.

```swift
// MARK: 통합 기록 분류 Enum
enum IntergrationRecord: Decodable, Hashable, Equatable {
    case daily(DailyResponse)
    case exercise(ExerciseResponse)
    case habit(HabitResponse)
    
    init(from decoder: Decoder) throws {
        let container = try decoder.singleValueContainer()
        // 1. 먼저 공통 메타데이터(RecordResponse)를 디코딩하여 type을 파악
        let base = try container.decode(RecordResponse.self)
        
        // 2. 파악된 type 값에 따라 동적으로 알맞은 구체 타입으로 매핑
        switch base.type {
        case "DAILY":
            self = .daily(try container.decode(DailyResponse.self))
        case "EXERCISE":
            self = .exercise(try container.decode(ExerciseResponse.self))
        case "HABIT":
            self = .habit(try container.decode(HabitResponse.self))
        default:
            throw DecodingError.dataCorruptedError(in: container, debugDescription: "Unknown Type: \(base.type)")
        }
    }
    
    // 3. 공통 프로퍼티에 안전하게 접근하기 위한 computed property 제공
    var base: RecordResponse {
        switch self {
        case .daily(let d): return d.base
        case .exercise(let e): return e.base
        case .habit(let h): return h.base
        }
    }
}
```

---

## 4. 결과 및 성과 (Result)
* **타입 안전성(Type Safety) 극대화**: API 응답 파싱 단계부터 엄격한 스키마 준수가 보장되어 데이터 런타임 에러 가능성을 원천 차단했습니다.
* **보일러플레이트 코드 제거**: 뷰 영역에서는 복잡한 분기 로직 없이 단일 바인딩을 적용하고, `switch self` 구조만으로 뷰 컴포넌트를 렌더링할 수 있어 가독성을 향상시켰습니다.
* **독보적인 아키텍처 확장성**: 추후 새로운 기록 카테고리가 추가되어도, 기존 비즈니스 로직이나 UI 전반을 건드릴 필요 없이 Enum 케이스와 커스텀 디코딩 분기문 하나만 추가하면 즉시 연동되는 견고한 데이터 레이어를 구현했습니다.

---

## 5. 이력서 요약 문항 (Resume Highlight)
> **[데이터 모델링]** 다양한 기록 API(일상·운동·습관)를 연관 값 기반의 통합 Enum 모델로 설계하여 디코딩 분기 로직을 최소화하고, 케이스 추가만으로 신규 타입에 즉시 대응 가능한 높은 확장성을 구축함.
