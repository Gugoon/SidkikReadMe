<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%20|%20iOS%20|%20watchOS-blue" alt="Platform">
  <img src="https://img.shields.io/badge/Swift-6_toolchain-orange?logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Xcode-26.0+-1575F9?logo=xcode&logoColor=white" alt="Xcode">
  <img src="https://img.shields.io/badge/SwiftUI-Powered-blue?logo=swift&logoColor=white" alt="SwiftUI">
</p>

# SidKik

> **Apple 네이티브 멀티 AI 생산성 앱** — Gemini · OpenAI · Claude · Ollama · Apple FoundationModels를 하나의 SwiftUI 코드베이스에서

SidKik은 macOS · iOS · watchOS · Widget 4개 타깃이 공유 모듈(`Share/`)을 중심으로 구성된 개인 프로젝트입니다. 외부 AI SDK에 의존하지 않고 각 공급자의 REST/스트리밍 API를 직접 구현했으며, 온디바이스 AI · 로컬 LLM · 시스템 프레임워크를 폭넓게 연동합니다.

---

## 목차

- [아키텍처 개요](#아키텍처-개요)
- [핵심 기술](#핵심-기술)
  - [1. AI 클라이언트 계층](#1-ai-클라이언트-계층)
  - [2. 도구 호출 (Tool Calling)](#2-도구-호출-tool-calling)
  - [3. 로컬 컨텍스트 파이프라인](#3-로컬-컨텍스트-파이프라인)
  - [4. 데이터 영속성과 동기화](#4-데이터-영속성과-동기화)
  - [5. 실시간 통신](#5-실시간-통신)
  - [6. 시스템 통합](#6-시스템-통합)
  - [7. 온디바이스 ML](#7-온디바이스-ml)
- [기술 스택](#기술-스택)
- [프로젝트 구조](#프로젝트-구조)
- [요구 사항](#요구-사항)
- [빌드 및 실행](#빌드-및-실행)
- [Deep Link](#deep-link)
- [라이선스](#라이선스)

---

## 아키텍처 개요

```mermaid
graph TB
    subgraph Apps["앱 타깃"]
        MAC["SidKik_Mac<br/>macOS 26"]
        IOS["SidKik_iOS<br/>iOS 26"]
        WATCH["SidKik Watch App<br/>watchOS 11"]
        WIDGET["SidkikWidget<br/>WidgetKit"]
    end

    subgraph Share["Share/ (공유 모듈)"]
        AI["AI 클라이언트<br/>Gemini · OpenAI · Claude · Ollama"]
        NET["DerekNetworkModule<br/>URLSession 네트워크 레이어"]
        DATA["DataModel<br/>SwiftData @Model"]
        VM["ViewModel · Util · SubView"]
    end

    subgraph Apple["Apple 프레임워크"]
        FM["FoundationModels"]
        SD["SwiftData + CloudKit"]
        SYS["Vision · Speech · CoreBluetooth<br/>EventKit · MapKit · CoreML"]
    end

    MAC --> Share
    IOS --> Share
    WATCH --> Share
    WIDGET --> VM
    AI --> NET
    DATA --> SD
    MAC --> FM
    IOS --> FM
    VM --> SYS
```

- **UI**: SwiftUI 단일 코드베이스, 플랫폼별 차이는 타깃 디렉터리와 `#if os(...)` 로 분리
- **상태 관리**: 신규 코드는 `@Observable` + `@MainActor`, 기존 대형 뷰모델은 `ObservableObject` 유지
- **기능 분할**: 대형 뷰모델(`ConversationViewModel`)은 공급자·기능 단위 `extension` 파일로 분리 (`+ GeminiChat`, `+ ClaudeChat`, `+ LocalChat`, `+ CostTracking` 등)

---

## 핵심 기술

### 1. AI 클라이언트 계층

서드파티 SDK 없이 공급자별 클라이언트를 `Share/` 아래 직접 구현했습니다.

| 모듈 | 공급자 | 스트리밍 방식 | 주요 기능 |
|------|--------|---------------|-----------|
| `GoogleGenerativeAI/` | Google Gemini | SSE → `AsyncThrowingStream` | 멀티모달 입력, Function Calling, Google Search grounding, 이미지 생성, 파일 업로드, 토큰 카운트 |
| `SwiftOpenAI/` | OpenAI | SSE (Chat Completions) | Chat · Responses API(웹 검색 · 파일 분석), 이미지 생성/편집, TTS · 전사 |
| `SwiftClaude/` | Anthropic Claude | SSE (`URLSessionDataDelegate`) | Messages API, 이미지 · 파일 입력, 웹 검색, extended thinking |
| `SwiftOllama/` | Ollama (로컬) | NDJSON (`application/x-ndjson`) | `think` 추론 스트림, `tool_calls`, 대용량 컨텍스트(`numCtx`) |
| `FoundationModels` | Apple (온디바이스) | `LanguageModelSession` | `Tool` 프로토콜 기반 도구 호출 |

- 각 클라이언트는 `Endpoint → Request → StreamMapper → DataModel` 구조로 계층화
- 스트림 델타를 **본문 / 추론(thinking) / 도구 호출**로 분리해 UI에서 추론 과정을 별도 토글로 표시
- 모델별 입력·출력 토큰 단가를 기반으로 사용량과 비용(USD/KRW)을 `CostTrackingData`에 누적

### 2. 도구 호출 (Tool Calling)

두 가지 런타임에서 같은 기능군을 도구로 노출합니다.

| 런타임 | 구현 | 도구 |
|--------|------|------|
| Apple FoundationModels | `struct ...: Tool` + `@Generable` 인자 (`FoundationModel.swift`) | 캘린더 일정, 딥링크 화면 이동, 앱 실행, iPhone 푸시 전송, 날씨, 근처 버스 정류장 |
| Ollama | JSON Schema 함수 정의 + `LocalToolRunner` 디스패처 (`LocalTools.swift`) | 캘린더, 날씨, 버스 정류장, 화면 이동, 앱 실행, 메모 검색 |

모델이 반환한 `tool_calls` 를 실행한 뒤 결과를 `tool` 역할 메시지로 되돌려 다음 턴을 이어가는 루프 구조입니다.

### 3. 로컬 컨텍스트 파이프라인

Local(Ollama) 채팅에서 외부 입력을 텍스트로 정규화해 프롬프트에 주입합니다. 모든 처리는 온디바이스에서 수행됩니다.

| 입력 | 처리 기술 |
|------|-----------|
| 이미지 · 이미지형 PDF | Vision `VNRecognizeTextRequest` OCR (`OCRUtil`) |
| 오디오 | Speech `SpeechAnalyzer` + `SpeechTranscriber` 온디바이스 전사 (`LocalAudioTranscriber`) |
| URL · 웹페이지 | 본문 추출 후 정제 (`LocalWebCleanView`) |
| 개인 메모 | `#` 태그 메모만 대상으로 질문 시점에 SwiftData 키워드 검색 (`MemoContextStore`), 사진 메모는 OCR 색인 (`MemoPhotoTextIndexer`) |

- **순차 처리 모드**: 첨부 항목마다 독립 세션(탭)을 만들어 하나씩 요청 → 요청당 입력 토큰을 분산 (`+ LocalSequential`)
- **첨부 라우팅**: 파일 확장자 · UTType 기반으로 OCR / 전사 / 텍스트 경로를 자동 분기 (`+ LocalAttachRouting`)

### 4. 데이터 영속성과 동기화

`ModelConfiguration(cloudKitDatabase: .automatic)` 으로 SwiftData와 CloudKit Private DB를 연결해 기기 간 자동 동기화합니다.

| `@Model` | macOS | iOS | watchOS | 용도 |
|----------|:-----:|:---:|:-------:|------|
| `HistoryChatData` · `HistroyItemData` | ✅ | ✅ | ✅ | 대화 히스토리 |
| `MemoItemData` | ✅ | ✅ | | 메모 (이미지 포함) |
| `CostTrackingData` | ✅ | ✅ | | API 사용량 · 비용 |
| `ApiItemData` | ✅ | | | API 엔드포인트 저장 |
| `BTItemData` | ✅ | | | BLE 기기 기록 |

- macOS는 `SharedModelContainerProvider` 싱글톤으로 `App` 과 `AppDelegate`(메뉴 바 팝오버)가 동일 컨테이너를 공유
- 일시 데이터는 `EphemeralData`, 설정값은 `UserDefaults` 래퍼(`CommonUserDefault`)로 분리

### 5. 실시간 통신

| 기술 | 구현 | 설명 |
|------|------|------|
| **Gemini Live** | `URLSessionWebSocketTask` (`GeminiLiveManager`) | 양방향 음성 스트리밍 대화 |
| **WebRTC** | `stasel/WebRTC` (`WebRTCManger`) | 실시간 음성 세션 (영어 회화 코칭) |
| **BLE** | CoreBluetooth Central/Peripheral (`CoreBtViewModel + ...`) | 스캔 · 광고, 서비스/특성 읽기·쓰기 |
| **NFC** | CoreNFC (`NFCReaderDelegate`) | 태그 읽기 (iOS) |
| **QR 분할 전송** | CoreImage QR 생성 → `AVCaptureMetadataOutput` 수신 | 이미지를 `SKQR\|session\|index\|total\|base64` 조각으로 나눠 연속 재생, 수신 측에서 SHA256으로 무결성 검증 |
| **Mac → iPhone 푸시** | CloudKit `CKQuerySubscription` (`PushMessageService`) | 레코드 생성을 구독 트리거로 사용해 별도 푸시 서버 · APNs 키 없이 알림 전달 |

> 푸시는 CloudKit Development/Production 환경이 완전히 분리되므로 송수신 기기의 빌드 구성(Debug/Release)이 같아야 합니다. Production 스키마는 CloudKit Console에서 배포해야 합니다.

### 6. 시스템 통합

| 영역 | 기술 |
|------|------|
| 내장 터미널 | SwiftTerm `LocalProcessTerminalView` (macOS) |
| 메뉴 바 | `NSStatusItem` + 팝오버 채팅 (macOS) |
| 위젯 | WidgetKit `TimelineProvider` — 즐겨찾기 버스 정류장 도착정보 (iOS) |
| 캘린더 · 미리알림 · 연락처 | EventKit · Contacts |
| 위치 · 지도 | CoreLocation · MapKit — 버스 · 약국 · 주소 검색, 오프라인 지하철 경로 탐색 |
| 웹 | `WKWebView` 래퍼 (`DerekWebView`) — 히스토리 이동, 현재 페이지 AI 분석 |
| 음성 출력 | `AVSpeechSynthesizer` (`TextToSpeachSpeaker`) |
| 리소스 모니터 | mach `task_info` 기반 앱 CPU · 메모리 샘플링 (`AppResourceMonitor`) |
| 마크다운 | swift-markdown-ui — 코드 블록 · 표 렌더링, Classic / Terminal 테마 |
| 딥링크 | `sidkik://` URL 스킴 — `onOpenURL` → `handleDeepLink` 라우팅 |

### 7. 온디바이스 ML

- `scripts/` 의 Python 스크립트로 학습 데이터 생성 및 CoreML 모델(`LottoPredictor.mlpackage`) 변환
- 앱에서는 `MLModel` 로 로드해 번호 예측 (iOS)
- 문서 스캔 · 실시간 텍스트 인식(Vision), 스크린샷 분석(VisionKit · FoundationModels) 등 온디바이스 추론 활용

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| **UI** | SwiftUI · AppKit / UIKit 브리징 |
| **동시성** | Swift Concurrency (`async/await`, `AsyncThrowingStream`, `@MainActor`) |
| **데이터** | SwiftData · CloudKit · UserDefaults |
| **AI** | Gemini · OpenAI · Claude · Ollama REST API (자체 구현) · FoundationModels |
| **네트워크** | URLSession (SSE · NDJSON · WebSocket · multipart) |
| **미디어 · 인식** | Vision · Speech · AVFoundation · CoreImage · VisionKit |
| **통신** | CoreBluetooth · CoreNFC · WebRTC · CloudKit 구독 · UserNotifications |
| **ML** | CoreML |
| **시스템** | WidgetKit · EventKit · Contacts · MapKit · CoreLocation · CoreMotion |
| **패키지 (SPM)** | swift-markdown-ui · SwiftTerm · WebRTC · Lottie · URLImage · NetworkImage · swift-syntax |

---

## 프로젝트 구조

```
SidKik/
├── Share/                      # 크로스 플랫폼 공유 모듈
│   ├── GoogleGenerativeAI/     #   Gemini 클라이언트
│   ├── SwiftOpenAI/            #   OpenAI 클라이언트
│   ├── SwiftClaude/            #   Claude 클라이언트
│   ├── SwiftOllama/            #   Ollama 클라이언트
│   ├── DerekNetworkModule/     #   공용 네트워크 레이어
│   ├── Bluetooth/              #   CoreBluetooth 매니저
│   ├── DataModel/              #   SwiftData 모델
│   ├── Model/                  #   채팅 메시지 페이로드
│   ├── ViewModel/              #   공유 ViewModel (버스 · 약국 · 지하철 · 메모 · 히스토리)
│   ├── SubView/                #   재사용 UI · OCR 유틸
│   ├── Util/                   #   WebRTC · Gemini Live · 전사 · 푸시 · 확장
│   └── Common/                 #   상수 · 설정 · 리소스 모니터
│
├── SidKik_Mac/                 # macOS 앱
│   ├── View/                   #   AIChat · Bluetooth · Terminal · WebView · WebRTC · QRCode · Other
│   └── ViewModel/              #   ConversationViewModel(+확장) · FoundationModel · LocalTools
│
├── SidKik_iOS/                 # iOS 앱
│   ├── View/                   #   채팅 · BLE · NFC · QR · 문서 스캔 · 스크린샷
│   ├── ViewModel/
│   └── Util/                   #   위치 · 모션 · NFC · 카메라 스캐너 · 푸시 수신
│
├── SidkikWidget/               # iOS 위젯
├── SidKik Watch App/           # watchOS 앱 (Gemini 채팅 · 히스토리)
└── scripts/                    # CoreML 모델 생성 스크립트
```

---

## 요구 사항

| 항목 | 버전 |
|------|------|
| macOS | 26.0+ |
| iOS | 26.0+ (위젯 26.4+) |
| watchOS | 11.0+ |
| Xcode | 26.0+ |
| Swift | 6 toolchain (Swift 5 language mode) |

---

## 빌드 및 실행

1. 저장소를 클론합니다.
   ```bash
   git clone https://github.com/Gugoon/SidKik.git
   ```
2. `SidKik.xcodeproj` 를 Xcode에서 엽니다.
3. 스킴(`SidKik_Mac`, `SidKik_iOS`, `SidKik Watch App`)을 선택하고 `Cmd + R` 로 실행합니다.
4. AI 기능은 앱 설정에서 API 키를 입력해야 하며, Local 모드는 Ollama 서버가 필요합니다.

---

## Deep Link

| URL | 이동 화면 |
|-----|-----------|
| `sidkik://chat?prompt=Hello` | 채팅 (프롬프트 전달) |
| `sidkik://api` | API URL 관리 |
| `sidkik://ble?mode=advertise` | BLE (광고 모드) |
| `sidkik://memo` | 메모 |
| `sidkik://webview` | 내장 웹 브라우저 |
| `sidkik://rtc` | WebRTC 음성 |
| `sidkik://music` | 음악 플레이어 |
| `sidkik://info` | 생활 정보 (버스 · 약국 · 날씨 · 지하철) |
| `sidkik://push` | iPhone 푸시 보내기 |

---

## 라이선스

이 프로젝트는 개인 프로젝트입니다. 무단 복제 및 상업적 사용을 금지합니다.

---

<p align="center">
  <sub>Made by <b>Derek (구보성)</b></sub>
</p>
