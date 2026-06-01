## 1. 개요 및 기술 도메인
* **도메인**: 사용자 경험(UX), 내비게이션 라우팅, 앱 렌더링 성능 최적화
* **핵심 기술**: `Coordinator Pattern`, `Swift Concurrency`, `Data Preloading`, `UI Flicker Mitigation`

---

## 2. 문제 상황 (Problem)
기존 앱의 메인 화면 진입 시나리오는 다음과 같았습니다.
1. 메인 화면 뷰가 먼저 로드(OnAppear)됨.
2. 뷰 로드 완료 후 화면에 인디케이터나 빈 화면이 노출됨.
3. 백엔드 서버로부터 사용자의 기록 정보와 캘린더 세부 내역을 비동기 조회함.
4. 조회가 완료되면 캘린더와 데이터 목록이 다시 렌더링됨.

이 과정에서 사용자는 매번 **화면이 깜빡이는 현상(UI Flicker)** 및 레이아웃이 급격히 늘어나거나 줄어드는 부자연스러운 전환을 겪게 되었습니다. 이는 앱 전체의 품질 인식을 낮추고 체감 속도가 다소 지연되게 느끼게 만드는 원인이었습니다.

---

## 3. 해결 방안 및 구현 상세 (Solution & Implementation)

### 3.1. 라우터 수준의 비동기 데이터 선행 로딩(Preloading) 적용
화면이 실제로 전환되기 전에 필요한 비동기 데이터를 선제적으로 조회하여, 뷰가 그려질 때는 이미 완벽하게 준비된 데이터를 바탕으로 노출되도록 **Coordinator 라우팅 함수(`routeToMainWithPreload`)** 내부에 프리로드 기법을 구축했습니다.

```swift
extension Coordinator {
    
    /// 메인 뷰 진입 전에 사용자 및 기록 데이터를 비동기로 미리 로드하여
    /// UI Flicker 및 레이아웃 흐흔들림을 예방하는 라우팅 최적화 함수
    func routeToMainWithPreload() async {
        let mainVM = appContainer.makeMainViewModel()
        
        // 1. [Preloading] 메인 진입 직전, 필수 레코드 정보와 데이터를 백그라운드에서 선행 로드
        _ = await mainVM.getCurrentRecordType()
        try? await mainVM.fetchRecords(for: .now)
        
        // 2. [Conditional Routing] 목표 달성 리포트 알림 팝업 조건 사전 분석
        if !routerVM.isGoalChecked, let user = mainVM.user.data {
            routerVM.isGoalChecked = true
            
            let goal = await routerVM.achieveGoal(userId: user.id)
            if let data = goal?.data, data.currentPeriod == nil {
                if let firstHistory = data.recentHistory.first, let history = firstHistory {
                    // 메인 위에 즉각 띄울 팝업 조건이 맞다면 화면 전환 시점에 풀스크린 커버 사전 준비
                    present(.achievementGoal(goal: history, achiveCount: data.cumulativeAchievementCount))
                }
            }
        }
        
        // 3. 프리로드가 완료된 상태에서 최종적으로 메인 상태 뷰로 전환
        updateRootState(.main)
    }
}
```

---

## 4. 결과 및 성과 (Result)
* **UI 깜빡임(Flicker) 100% 제거**: 뷰가 켜진 뒤 비동기 조회가 일어나 레이아웃이 변화하던 단계를 제거하여, 렌더링 첫 시점부터 모든 정보가 표시되는 유려한 전환 효과를 제공했습니다.
* **사용자 체감 성능 극대화**: 동일한 데이터 페칭 시간이 소요되더라도 뷰가 완전히 정돈된 상태로 한 번에 표출됨에 따라 유저가 느끼는 반응 속도가 획기적으로 개선되었습니다.
* **고급 제어 흐름 구현**: 메인 화면 진입과 목표 달성 리포트 팝업 제공 여부를 단일 비동기 트랜잭션 흐름 속에서 유연하게 통제할 수 있게 되었습니다.

---

## 5. 이력서 요약 문항 (Resume Highlight)
> **[UX/성능 최적화]** 메인 뷰 진입 시 UI Flicker 문제를 해결하고자 내비게이션 흐름 내에 비동기 데이터 Preloading 기법을 통합하여, 대기 없는 즉각적인 화면 렌더링으로 사용자 체감 성능을 극대화함.
