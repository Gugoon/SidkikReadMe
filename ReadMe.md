# SidKik

macOS · iOS · watchOS · iOS Widget 4개 타깃으로 구성된 개인용 SwiftUI 생산성 앱입니다.
macOS 앱이 중심이며 멀티 AI 채팅(Local/Gemini/OpenAI/Claude), 메모, 생활 정보, 개발·하드웨어 도구를 한 창에서 다룹니다.
AI 공급자 SDK는 쓰지 않고 각 REST/스트리밍 API 클라이언트를 `Share/` 안에 직접 구현했습니다.

---

## 목차

- [타깃과 요구 사항](#타깃과-요구-사항)
- [빌드와 초기 설정](#빌드와-초기-설정)
- [디렉터리 구조](#디렉터리-구조)
- [아키텍처](#아키텍처)
- [AI 채팅 계층](#ai-채팅-계층)
- [데이터 영속성과 동기화](#데이터-영속성과-동기화)
- [플랫폼별 기능](#플랫폼별-기능)
- [딥링크](#딥링크)
- [외부 의존성](#외부-의존성)
- [개발 메모와 주의 사항](#개발-메모와-주의-사항)

---

## 타깃과 요구 사항

| 타깃 | 스킴 | 소스 루트 | 최소 OS | Bundle ID |
|---|---|---|---|---|
| `SidKik` (macOS) | `SidKik` | `SidKik_Mac/` + `Share/` | macOS 26.0 | `com.derek.app.GeminiAI` |
| `SidKik_iOS` | `SidKik_iOS` | `SidKik_iOS/` + `Share/` | iOS 26.0 | `com.derek.app.GeminiAI-iOS` |
| `SidkikWidgetExtension` | (iOS 앱에 임베드) | `SidkikWidget/` | iOS 26.4 | `com.derek.app.GeminiAI-iOS.SidkikWidget` |
| `SidKik Watch App` | `SidKik Watch App` | `SidKik Watch App/` | watchOS 11.0 | `com.derek.app.GeminiAI-iOS.watchkitapp` |

- **Xcode**: iOS 26.4 SDK를 포함한 버전 이상 (위젯 타깃 기준)
- **Swift**: 언어 모드 `SWIFT_VERSION = 5.0`
- 프로젝트는 `PBXFileSystemSynchronizedRootGroup`(폴더 동기화) 방식입니다. 폴더에 파일을 추가하면 자동으로 타깃에 포함되므로, 특정 타깃에서 빼야 하는 파일은 타깃 Membership 예외로 관리합니다.
- 온디바이스 기능 런타임 조건
  - Apple Intelligence 채팅(`FoundationModels`): Apple Intelligence가 켜진 기기
  - Local 채팅: 로컬 [Ollama](https://ollama.com) 서버 (기본 `http://localhost:11434`)
  - 오디오 전사: macOS 26 `SpeechAnalyzer` / `SpeechTranscriber`

---

## 빌드와 초기 설정

1. `SidKik.xcodeproj`를 열고 SPM 패키지 해석이 끝날 때까지 기다립니다.
2. 각 타깃의 Signing Team을 지정합니다. 아래 Capability가 필요합니다.

   | Capability | 값 | 사용 타깃 |
   |---|---|---|
   | iCloud (CloudKit) | `iCloud.com.derek.app.SidKik` | macOS · iOS · watchOS |
   | App Groups | `group.geminaai.app` | iOS · Widget |
   | Push Notifications | — | macOS · iOS · watchOS |
   | WeatherKit | — | macOS |
   | NFC Tag Reading | `TAG` | iOS |
   | App Sandbox | 네트워크 클라이언트/서버, Bluetooth, 오디오 입력, 캘린더, 연락처, 사용자 선택 파일 읽기 등 | macOS |

3. 스킴을 선택해 실행합니다. Debug와 Release는 entitlements가 분리되어 있습니다.
   - macOS: `SidKik_Mac/SidKik.entitlements` / `SidKikRelease.entitlements`
   - iOS: `SidKik_iOS/SidKik_iOS.entitlements` / `SidKik_iOSRelease.entitlements`
   - watchOS: `SidKik Watch App/SidKik Watch App.entitlements` / `SidKik Watch AppRelease.entitlements`

### API 키

| 공급자 | 주입 경로 |
|---|---|
| Gemini | `Constants.geminiApiKeyArray`(무료 키 배열, 실행 시 무작위 인덱스로 순환) + 유료 키 `CostTrackingData.paidGeminiApiKey` |
| OpenAI | 앱 UI에서 입력 → `CostTrackingData.openAiApiKey` (SwiftData + CloudKit 동기화) |
| Claude | 앱 UI에서 입력 → `CostTrackingData.claudeApiKey` |
| Ollama | 키 없음. `ConversationViewModel.ollamaHost`로 호스트 지정 |

OpenAI/Claude 키가 없으면 해당 채널의 입력창이 비활성화됩니다.

### Info.plist

| 파일 | 용도 |
|---|---|
| `SidKik-Info.plist` | macOS. `sidkik://` URL Scheme, ATS 예외(`apis.data.go.kr`, `ws.bus.go.kr` — 공공데이터 HTTP API) |
| `SidKik-iOS-Info.plist` | iOS. 위치·캘린더·연락처·음성 인식·NFC 권한 문구, FeliCa 시스템 코드 / ISO7816 AID, 백그라운드 모드 |
| `SidKik-Watch-App-Info.plist` | watchOS |
| `GenerativeAI-Info.plist` | `API_KEY` 항목 하나만 있는 키 파일. 현재 Swift 코드에서는 읽지 않습니다 |

---

## 디렉터리 구조

```
SidKik/
├── Share/                       # 플랫폼 공용 코드 (macOS · iOS 공통, 분기는 #if os(...))
│   ├── SwiftOpenAI/             #   OpenAI 클라이언트 + 공용 HTTP 계층(APIClient)
│   │   ├── APIClient/           #     Endpoint · Router · RequestBuilder · Requester · Parser
│   │   └── OpenAI/              #     Chat Completions, Responses(web search·file), Images, Audio, Files
│   ├── SwiftClaude/             #   Anthropic Messages API (스트리밍·이미지·파일·웹 검색)
│   ├── SwiftOllama/             #   Ollama /api/chat · /api/tags · /api/show (스트리밍·tool call)
│   ├── GoogleGenerativeAI/      #   Gemini SDK 소스 내장본 + 파일 업로드·검색·이미지 생성 확장
│   ├── DerekNetworkModule/      #   범용 네트워크 모듈 (Gemini REST 일부, 공공 API, 업로드)
│   ├── Bluetooth/               #   CoreBluetooth Central/Peripheral 뷰모델
│   ├── DataModel/               #   SwiftData @Model 및 API 응답 모델
│   ├── Model/                   #   채팅 메시지 등 화면용 값 타입
│   ├── ViewModel/               #   공용 뷰모델 (히스토리·메모·버스·약국·지하철 등)
│   ├── SubView/                 #   공용 뷰 (Mermaid · 수식 · 지하철 · 로또 · 메모 분석 등)
│   ├── SpeedTest/               #   Cloudflare 기반 인터넷 속도 측정
│   ├── Util/                    #   확장, WebRTC/Gemini Live, TTS, 전사, 푸시, 메모 검색 등
│   ├── Common/                  #   Constants, UserDefaults(App Group), 리소스 모니터
│   ├── Resource/                #   SubwayGraph.json, SubwayMap_KR.jpg, mermaid.min.js
│   └── LottoPredictor*.mlpackage
├── SidKik_Mac/                  # macOS 전용
│   ├── SidKikApp.swift          #   @main, ModelContainer, 딥링크 처리
│   ├── View/                    #   ContentView · SidebarButtonsView · OverlayContentView · ViewState
│   │   ├── AIChatView/          #     채널별 채팅 화면, 터미널 테마, 히스토리
│   │   ├── OtherView/           #     메모 · Info · API 테스트 · 캘린더 · 음악 · 푸시 발송 등
│   │   ├── BluetoothView/ QRCodeView/ WebView/ WebRTCView/ TerminalView/
│   └── ViewModel/               #   ConversationViewModel(+ 채널별 extension), FoundationModel, LocalTools 등
├── SidKik_iOS/                  # iOS 전용 (탭 기반 UI, NFC, 카메라, 모션, 푸시 수신)
├── SidkikWidget/                # 즐겨찾기 버스 정류장 도착 정보 위젯
├── SidKik Watch App/            # Gemini 채팅 + 히스토리 (GoogleAI SDK 사본 포함)
└── scripts/                     # 로또 CoreML 모델 생성 스크립트 (Python)
```

---

## 아키텍처

```
┌────────────────────────────── View (SwiftUI) ──────────────────────────────┐
│ ContentView ─ SidebarButtonsView ─ OverlayContentView                       │
│ Chat{Local|Gemini|OpenAI|Claude}View · MemoView · InfoView · BleView ...    │
└───────────────┬─────────────────────────────────────────────┬──────────────┘
                │ @EnvironmentObject / @Observable            │ @Query / ModelContext
┌───────────────▼──────────────── ViewModel ──────────┐ ┌──────▼──────────────┐
│ ConversationViewModel (@MainActor, ObservableObject)│ │ SwiftData + CloudKit │
│   + LocalChat / GeminiChat / OpenAIChat / ClaudeChat│ │ HistoryChatData      │
│   + ChatArea / Search / CostTracking / MemoContext  │ │ HistroyItemData      │
│ HistoryDataViewModel · MemoDataViewModel · ...      │ │ MemoItemData · ...   │
└───────────────┬─────────────────────────────────────┘ └─────────────────────┘
                │ async/await, AsyncThrowingStream
┌───────────────▼──────────────── Client ─────────────────────────────────────┐
│ SwiftOpenAI · SwiftClaude · SwiftOllama · GenerativeModel(Gemini)          │
│ FoundationModels(Tool) · GeminiLiveManager(WebSocket) · WebRTCManager       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 화면 상태 (macOS)

- `AppViewState`(`@Observable`)가 오버레이/콘텐츠 화면 표시 플래그를 한곳에서 관리합니다.
  - 오버레이: 메모, Info, API 테스트, QR, 캘린더, 로또, 터미널, WebRTC, Apple Intelligence, 푸시 발송
  - 콘텐츠: BLE, WebView, 히스토리, 음악
- `navigate(to: DeepLinkContext)`로 화면 전환을 통일하며, 딥링크·도구 호출·알림 클릭이 모두 이 경로를 탑니다.
- 화면 간 이벤트는 `Notification.Name` 확장(`Constants.swift` 하단)으로 전달합니다. 예: `onDeepLinkPushClicked`, `onChatSearchToggle`, `onBusStopSearchFromIntelligence`.

### ConversationViewModel 분할

macOS의 `ConversationViewModel`은 채널마다 파일을 나눈 extension 구조입니다.

| 파일 | 역할 |
|---|---|
| `ConversationViewModel.swift` | 공용 상태, 채널 선택(`QAreaSelection`), 키·모델·프롬프트 모드 |
| `+ ChatArea` | 4개 채널의 메시지/busy 상태를 채널 값으로 골라 쓰는 매핑 |
| `+ GeminiChat` / `+ Extension` | Gemini 채팅, 이미지·PDF·오디오 입력, Google 검색, 이미지 생성/편집 |
| `+ OpenAIChat` | 스트리밍 채팅, 이미지 입력, 웹 검색·파일 분석(Responses API), 이미지 생성/편집 |
| `+ ClaudeChat` | 스트리밍, 이미지·파일 입력, 웹 검색, extended thinking |
| `+ LocalChat` | Ollama 연결 상태, 모델 목록, 스트리밍, tool call 루프, URL/웹 정리 |
| `+ LocalAttachRouting` | 첨부 파일을 문서/오디오/비전/OCR 파이프라인으로 자동 분기 |
| `+ LocalFileContext` | 첨부 파일 텍스트를 `TaskGroup`으로 병렬 추출 (PDF는 OCR 폴백) |
| `+ LocalSequential` | URL·파일을 1개씩 독립 세션으로 처리 (`LocalChatSession`, 세션 탭) |
| `+ MemoContext` / `+ MemoAssist` | 메모 참고 응답, 메모 다듬기·요약 |
| `+ Intelligense + Extension` | Apple Intelligence(FoundationModels) 세션 관리 |
| `+ CostTracking` | 토큰 사용량/비용 집계, USD→KRW 환율(Frankfurter API, 24시간 캐시) |
| `+ Search` | 대화 내 검색 (⌘F) |

---

## AI 채팅 계층

### 공용 HTTP 계층

`Share/SwiftOpenAI/APIClient`의 `Endpoint` → `Router` → `RequestBuilder` → `Requester` → `Parser` 구조를 OpenAI · Claude · Ollama 클라이언트가 함께 씁니다.
새 엔드포인트는 각 공급자의 `Endpoints/List`에 엔드포인트를, `Requests/`에 요청 타입을 추가하는 방식으로 확장합니다.
스트리밍 응답은 공급자별 `*StreamMapper`가 SSE/NDJSON 청크를 데이터 모델로 변환합니다.

### 채널별 지원 기능

| 기능 | Local (Ollama) | Gemini | OpenAI | Claude |
|---|---|---|---|---|
| 스트리밍 | ✅ | ✅ | ✅ | ✅ |
| 이미지 입력 | ✅ (비전 모델) | ✅ | ✅ | ✅ |
| 파일 입력 | ✅ (텍스트 추출·OCR·전사) | ✅ (File API 업로드) | ✅ | ✅ |
| 웹 검색 | URL 본문 수집 | Google Search | Responses `web_search` | `web_search` tool |
| 이미지 생성/편집 | — | ✅ | ✅ | — |
| 생각 과정 표시 | ✅ | ✅ (`includeThoughts`) | — | ✅ |
| Tool 호출 | ✅ (`LocalTools`) | — | — | — |
| 메모 참고 | ✅ | — | — | — |

- 모델 목록과 단가는 `Constants.swift`(`geminiModelArray`, `geminiModelPricing`, `openAIModelPricing` 등)에서 관리합니다.
- 프롬프트 모드(`Constants.PromptMode`: 코드/일반/창작/분석/언어/요약)마다 지시문과 temperature/top-p가 정해져 있습니다.
- Gemini 3.x는 temperature 대신 `thinking_level`을 쓰는 등 모델별 파라미터 분기가 각 채널 파일 안에 있습니다.

### Tool 호출 (Local / Apple Intelligence)

`FoundationModel.swift`의 `FoundationModels.Tool` 구현과 `LocalTools.swift`의 Ollama `tools` 정의는 이름·설명·인자가 1:1로 맞춰져 있습니다. 도구를 추가할 때는 두 파일을 함께 수정해야 합니다.

| 도구 | 동작 |
|---|---|
| `fetchCalendarEvents` | EventKit 일정 + 미리 알림 조회 (기간 표현 파싱) |
| `searchWeather` | WeatherKit 날씨 조회 |
| `searchNearbyBusStops` | 주소 기준 500m 내 버스 정류장 |
| `navigateScreen` | 앱 화면 이동 |
| `openApp` | 외부 앱 / URL 열기 |
| `searchPersonalMemos` | `#` 태그가 붙은 메모만 검색 (Local 전용) |

한 번의 요청에서 도구 호출 라운드는 `Constants.LocalModel.maxToolRounds`로 제한합니다.

### Local 채팅 컨텍스트 예산

`Constants.LocalModel`(`numCtx`, `numPredict`, `totalContentBudget`, `maxPerPageChars`, `maxOCRPageCount`)과 `Constants.MemoContext`(`maxResults`, `totalBudget`, `minScore`, `minBigramOverlap`)가 컨텍스트에 넣는 텍스트 양을 정합니다.
순차 처리 모드에서 작업이 `sequentialPushThresholdSeconds`(60초)보다 오래 걸리면 완료 시 iPhone으로 푸시를 보냅니다.

### 실시간 음성

| 구현 | 방식 |
|---|---|
| `WebRTCManger` | OpenAI Realtime API, WebRTC SDP 교환 |
| `GeminiLiveManager` | Gemini Live API, WebSocket 양방향 오디오 |

플랫폼별 오디오 처리는 각 타깃의 `+ Extension` 파일에 있습니다.

---

## 데이터 영속성과 동기화

### SwiftData + CloudKit

`SharedModelContainerProvider`(macOS `SidKikApp.swift`)가 앱과 AppDelegate가 함께 쓰는 단일 `ModelContainer`를 만듭니다.

| 모델 | 내용 |
|---|---|
| `HistoryChatData` / `HistroyItemData` | 채널별 대화 히스토리 |
| `MemoItemData` | 메모 (태그, 이미지, 사진 OCR 텍스트) |
| `ApiItemData` | API 테스트 도구의 저장된 요청 |
| `BTItemData` | BLE 저장 항목 |
| `CostTrackingData` | API 키, 누적 비용, 환율 캐시 |

- `cloudKitDatabase: .automatic`, 컨테이너는 `iCloud.com.derek.app.SidKik`입니다.
- 로컬 스토어 이름은 Debug `SidKik-Dev`, Release `SidKik`로 나뉘고, 창 제목도 Debug에서는 `SidKik (Dev)`로 표시됩니다.

### 기타 저장소

- `UserDefaults.shared`: App Group `group.geminaai.app`. iOS 앱과 위젯이 즐겨찾기 버스 정류장을 공유합니다.
- `@AppStorage`: TTS 옵션 등 기기별 UI 설정.

### Mac → iPhone 푸시 (`PushMessageService`)

별도 서버 없이 iCloud 프라이빗 DB를 알림 채널로 씁니다.

1. iPhone(`PushNotificationDelegate`)이 `PushMessage` 레코드 생성을 감시하는 `CKQuerySubscription`을 등록합니다.
2. Mac(`PushSenderView` 또는 순차 처리 완료)이 `PushMessage` 레코드를 저장합니다.
3. CloudKit이 iPhone으로 APNs 알림을 보냅니다.

구독은 CloudKit 환경(Development/Production)마다 따로 저장됩니다. 발신 앱과 수신 앱의 빌드 구성 환경이 같아야 합니다.

---

## 플랫폼별 기능

### macOS

| 영역 | 내용 | 주요 파일 |
|---|---|---|
| AI 채팅 | Local/Gemini/OpenAI/Claude 4채널, 기존(말풍선) ↔ 터미널 UI 스타일 전환, Mermaid·수식 렌더링, 대화 검색, 히스토리 | `View/AIChatView/*`, `ChatUIStyle`, `TerminalTheme` |
| Apple Intelligence | FoundationModels 세션 + Tool 호출 | `ChatIntelligenceView`, `FoundationModel.swift` |
| 메모 | 카드/터미널 2가지 레이아웃, 태그 필터, 이미지 첨부·붙여넣기, 사진 OCR 인덱싱, Local 모델 보조 | `OtherView/Memo*`, `MemoPhotoTextIndexer` |
| WebView | 다중 탭, 방문 기록, 페이지 본문 추출 후 Local 분석 | `View/WebView/*`, `WebPageTextFetcher` |
| Info | 버스 도착 정보, 주변 약국, 날씨·공기질, 수도권 지하철 환승 경로(오프라인 그래프) | `OtherView/InfoView`, `SubwayRouteViewModel`, `Resource/SubwayGraph.json` |
| API 테스트 | Postman 형태 요청 작성, 인증(API Key 등) 설정, Base URL 저장 | `APIUrlView`, `AuthSettingsView`, `SavedBaseUrlView` |
| BLE | Central 스캔·Read/Write, Peripheral 광고 | `View/BluetoothView/*`, `Share/Bluetooth/*` |
| QR | QR 생성, 이미지를 연속 QR로 분할 전송 (iOS에서 수신) | `QRCodeView/*` |
| 기타 | 캘린더, 음악, 실시간 음성, 로또 예측(CoreML), 인터넷 속도 측정, CPU/RAM 표시, 터미널(SwiftTerm), iPhone 푸시 발송 | `SidebarButtonsView` 참고 |

- 터미널 버튼은 App Sandbox가 꺼진 빌드에서만 표시됩니다(`SandboxChecker.isSandboxed`).
- `ConvertJsonView`(JSON → Swift/Kotlin 모델)와 `PythonView`는 코드가 남아 있지만, 메뉴·딥링크 진입점이 주석 처리되어 현재 열 수 없습니다.

### iOS

`TabView` 기반이며 `NavigationViewModel`(`TabPath`, `NavigationPaths`)로 탭과 경로를 관리합니다.

| 탭 | 내용 |
|---|---|
| History / Chat | Gemini 채팅과 히스토리 |
| Memo | 메모 (CloudKit으로 macOS와 동기화) |
| Info | 버스 · 약국 · 지하철 |
| ScreenShot | 스크린샷 모아 보기 |
| SpeedTest | 인터넷 속도 측정 |
| NFC | 교통카드 APDU, MIFARE, FeliCa, ISO 15693, NDEF 읽기 (Raw / 해석 구분 표시) |
| Bluetooth | BLE 스캔 · 광고 · 메시지 전송 |
| QR | 코드 스캔, macOS가 보낸 연속 QR 이미지 수신 |
| WebRTC | 실시간 음성 대화 |
| Lotto | CoreML 번호 예측 |
| Document Scanner | 문서 스캔 / Live Text |

### Widget

`BusStopWidget`: App Group에 저장된 즐겨찾기 정류장의 버스 도착 예정 정보를 보여줍니다.

### watchOS

Gemini 채팅과 히스토리만 제공합니다. watchOS용 Gemini SDK 사본이 `SidKik Watch App/GoogleAI/`에 따로 있으므로, `Share/GoogleGenerativeAI`를 고칠 때 Watch 쪽도 같이 반영해야 하는지 확인합니다.

---

## 딥링크

macOS 앱은 `sidkik://` 스킴을 처리합니다 (`DeepLinkDestination`, `ViewState.swift`).

| URL | 동작 |
|---|---|
| `sidkik://chat?prompt=...` | 채팅 화면 이동, `prompt`가 있으면 입력 |
| `sidkik://memo` | 메모 |
| `sidkik://info` | Info |
| `sidkik://api` | API 테스트 |
| `sidkik://ble?mode=advertise` | BLE (`mode`로 하위 모드 지정) |
| `sidkik://qr` | QR |
| `sidkik://webview` | WebView |
| `sidkik://rtc` | 실시간 음성 |
| `sidkik://music` | 음악 |
| `sidkik://push` | 푸시 발송 |

```bash
open "sidkik://chat?prompt=안녕하세요"
```

---

## 외부 의존성

모두 Swift Package Manager로 관리합니다.

| 패키지 | 용도 |
|---|---|
| [swift-markdown-ui](https://github.com/gonzalezreal/swift-markdown-ui) | 채팅/메모 마크다운 렌더링 (cmark-gfm, NetworkImage 포함) |
| [SwiftMath](https://github.com/mgriebling/SwiftMath) | LaTeX 수식 렌더링 (`MathView`) |
| [lottie-spm](https://github.com/airbnb/lottie-spm) | 애니메이션 |
| [url-image](https://github.com/dmytro-anokhin/url-image) | 원격 이미지 로딩 |
| [WebRTC](https://github.com/stasel/WebRTC) | OpenAI Realtime 음성 |
| [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) | macOS 내장 터미널 |
| [swift-syntax](https://github.com/apple/swift-syntax) | Swift 코드 처리 |

Mermaid 다이어그램은 번들된 `Share/Resource/mermaid.min.js`를 WebView로 렌더링합니다.

사용하는 시스템 프레임워크: SwiftData, CloudKit, FoundationModels, Speech, Vision, VisionKit, CoreML, CoreBluetooth, CoreNFC, CoreMotion, EventKit, Contacts, MapKit, WeatherKit, AVFoundation, WidgetKit.

### CoreML 모델 재생성

```bash
cd scripts
pip install coremltools numpy torch
python create_lotto_model.py     # → LottoPredictor.mlpackage
python create_lotto_model_p.py   # → LottoPredictorP.mlpackage
```

학습 데이터는 `scripts/lotto_real_data.py`에 있습니다. 생성한 `.mlpackage`를 `Share/`에 교체해 넣습니다.

---

## 개발 메모와 주의 사항

- **동시성**: `ConversationViewModel`은 `@MainActor`입니다. 네트워크·파일 추출은 `async`/`TaskGroup`으로 처리하고, 응답 중지는 `chatTask` 취소로 구현합니다. 새 코드에서는 Combine 대신 async/await를 씁니다.
- **로그**: `Log(...)`(`Share/Util/Log.swift`)를 씁니다. API 키 같은 민감한 값은 로그에 남기지 않습니다.
- **날짜 포맷**: `Date.dateToIsoStrFormat(date:formatStr:)`은 `date:`를 생략하면 호출한 `Date`가 아니라 **오늘 날짜**로 포맷합니다. 특정 날짜를 포맷할 때는 반드시 `date:`를 넘깁니다.
- **CloudKit 환경**: Debug 빌드는 Development 환경과 `SidKik-Dev` 스토어를 씁니다. Release 데이터와 섞이지 않으니, 동기화를 테스트할 때는 두 기기의 빌드 구성을 맞춥니다.
- **모델 추가**: 모델 배열과 단가표(`Constants.swift`)를 함께 수정해야 비용 집계가 맞습니다. 단가가 없는 모델은 `geminiDefaultPricing` / `openAIDefaultPricing`으로 계산됩니다.
- **비밀값**: API 키와 개인 설정은 커밋하지 않습니다. 저장소에 키가 들어갔다면 해당 공급자 콘솔에서 키를 폐기하고 다시 발급합니다.
