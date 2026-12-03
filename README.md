# Do Instead · 두인스테드

### Do something instead.

**AI mobile app · Digital wellbeing · MVP prototype**

SNS와 숏폼에 소비하는 시간을 자신이 하고 싶었던 활동으로 전환하도록 돕는 디지털 웰빙 앱입니다.

## Problem & approach

스마트폰 사용을 줄이겠다는 목표만으로는 당장 무엇을 해야 할지 결정하기 어려울 수 있습니다. Do Instead는 사용 시간을 강제로 제한하기보다 사용자가 지금 할 수 있는 작은 활동을 제안하는 방식을 탐색합니다.

**My role:** 서비스 기획, 대화형 사용자 흐름 설계, Flutter 앱 구현, Gemini 연동 및 Firebase 데이터 연동.

## Product experience

| Step | Experience |
| :--- | :--- |
| 01. Onboarding | 대화형 질문으로 닉네임, 취미, 줄이고 싶은 습관과 필요한 것을 입력합니다. |
| 02. Suggest | AI 코치 Doobie가 사용자 정보와 입력을 바탕으로 활동을 제안합니다. |
| 03. Adapt | 더 쉬운 활동, 실내 활동, 짧은 활동을 선택해 대안을 요청할 수 있습니다. |
| 04. Complete | 활동 상태를 기록하고 AI의 격려 메시지를 받는 흐름을 설계했습니다. |

### Interaction design

AI 응답을 텍스트로만 표현하지 않고, 활동 이름·유형·소요 시간을 담은 구조화된 JSON 응답을 인터랙티브 카드로 렌더링합니다. 사용자는 카드에서 대안을 요청하거나 활동 상태를 변경할 수 있습니다.

```mermaid
flowchart TD
    A[Conversational onboarding] --> B[User profile]
    B --> C[AI activity suggestion]
    D[User message] --> C
    C --> E[Interactive activity card]
    E --> F[Alternative request]
    F --> C
    E --> G[Activity completion]
    G --> H[AI encouragement]
    E --> I[(Firestore)]
    H --> I
```

*위 다이어그램은 의도한 핵심 사용자 흐름입니다. 활동 시작 버튼의 상태 연결은 추가 수정이 필요합니다.*

## Implementation

| Layer | Stack |
| :--- | :--- |
| Mobile | Flutter · Dart · Material 3 |
| State management | Riverpod |
| AI | Gemini 2.5 Flash · Structured JSON response |
| Authentication | Firebase Anonymous Auth |
| Persistence | Cloud Firestore |

```text
do_instead/lib/
├── data/
│   ├── models/        # User, chat, activity, AI response
│   ├── repositories/  # Profiles, conversations, feedback, stats
│   └── services/      # Gemini integration
├── presentation/      # Onboarding, chat, dashboard, settings
├── providers/         # Authentication and navigation state
└── main.dart
```

### Code highlights

- [Conversational onboarding](do_instead/lib/presentation/onboarding/viewmodels/onboarding_viewmodel.dart)
- [Structured AI response & alternative suggestions](do_instead/lib/data/services/gemini_service.dart)
- [Interactive activity card](do_instead/lib/presentation/chat/widgets/interactive_activity_card.dart)
- [Chat state & activity interaction](do_instead/lib/presentation/chat/viewmodels/chat_viewmodel.dart)
- [Conversation persistence & pagination](do_instead/lib/data/repositories/chat_repository.dart)

## Project status

핵심 인터랙션의 구현 가능성을 탐색한 MVP 프로토타입이며, 공개 출시 제품은 아닙니다. 아래는 저장소 코드 기준의 개발 범위입니다.

| Feature | Status |
| :--- | :--- |
| 대화형 온보딩, 익명 인증, 사용자 프로필 저장 | Implemented in code |
| Gemini 응답, 활동 카드, 조건별 대안 요청 | Implemented in code |
| 대화 기록 조회 및 페이지네이션 | Implemented in code |
| 활동 시작·완료 흐름 | Partial · 시작 버튼 연결 보완 필요 |
| 선호 활동 기반 추천 | Partial · 피드백 입력 연결 보완 필요 |
| 활동 통계 및 절약 시간 | Placeholder · 실제 데이터 연동 전 |
| 기기 스크린타임 측정 및 효과 검증 | Not implemented / verified |

### Next steps

- 활동 상태 전이 및 피드백 수집 흐름 완성
- 실제 활동 기록 기반 통계 계산
- LLM API 호출의 서버 측 이전, 사용자 데이터 접근 제어 검증
- 빌드 및 통합 테스트, 사용자 평가를 통한 활동 전환 경험 검증

---

[Portfolio](https://github.com/2unbini) · [LinkedIn](https://www.linkedin.com/in/2unbini)
