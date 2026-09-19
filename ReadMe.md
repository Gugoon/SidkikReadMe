<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%20|%20iOS%20|%20watchOS-blue" alt="Platform">
  <img src="https://img.shields.io/badge/Swift-6.0+-orange?logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Xcode-16.0+-1575F9?logo=xcode&logoColor=white" alt="Xcode">
  <img src="https://img.shields.io/badge/SwiftUI-Powered-blue?logo=swift&logoColor=white" alt="SwiftUI">
</p>

# SidKik

> **AI 기반 올인원 생산성 도구** — Google Gemini · OpenAI GPT · Anthropic Claude · Local Ollama · Apple Intelligence를 하나의 네이티브 앱에서

SidKik은 멀티 AI 채팅, BLE 통신, WebRTC 음성, 내장 터미널, 메모 등 개발자에게 필요한 도구들을 하나로 통합한 Apple 네이티브 앱입니다.

---

## 목차

- [주요 기능](#-주요-기능)
- [기술 스택](#-기술-스택)
- [프로젝트 구조](#-프로젝트-구조)
- [요구 사항](#-요구-사항)
- [빌드 및 실행](#-빌드-및-실행)
- [Deep Link](#-deep-link)
- [라이선스](#-라이선스)

---

## 주요 기능

### AI Chat

| 기능 | 설명 |
|------|------|
| **트리플 패널 채팅** | Gemini · GPT · Claude를 나란히 비교하며 동시 대화 (macOS) |
| **Google Gemini** | gemini-3-flash, gemini-2.5-flash, gemini-3.1-pro 등 최신 모델 |
| **OpenAI GPT** | GPT-5.4, GPT-4.1, GPT-4o 등 |
| **Anthropic Claude** | Claude 메시지 API 및 스트리밍 지원 |
| **Local Ollama** | 로컬 Ollama 서버 연동으로 온프레미스 모델 대화 및 문서 분석 (macOS) |
| **생각 과정 표시** | Gemini · Claude · Local Ollama의 추론(thinking) 과정을 토글로 펼쳐보기 (macOS) |
| **프롬프트 모드** | 코드 · 일반 · 창작 · 분석 · 언어 · 요약 등 목적별 시스템 프롬프트를 원클릭으로 전환 (macOS) |
| **터미널 UI 스타일** | 채팅 화면을 Classic(말풍선) / Terminal(콘솔) 디자인 중에서 선택 (macOS) |
| **이미지 생성 & 편집** | Gemini 이미지 모델을 활용한 대화형 이미지 작업 |
| **파일 업로드 분석** | 오디오·문서 파일을 Gemini에 업로드하여 AI 분석 |
| **이미지 · PDF OCR** | Vision OCR로 이미지 및 이미지형 PDF에서 텍스트를 추출해 대화에 주입 (macOS · Local) |
| **음성 파일 전사** | Apple Speech 온디바이스 전사로 오디오를 텍스트화 후 요약·분석 (macOS 26+ · Local) |
| **URL · 웹페이지 분석** | 주소만 넣으면 페이지 본문을 가져와 정리·요약 (macOS · Local) |
| **Google 검색 연동** | 실시간 웹 검색 결과를 대화에 반영 |
| **토큰 & 비용 추적** | 모델별 API 사용량과 비용(USD/KRW)을 실시간 표시 |
| **마크다운 렌더링** | 코드 블록, 표, LaTeX 수식 등 풍부한 렌더링 |
| **채팅 내 검색** | `Cmd + F`로 대화 내용 빠르게 검색 |
| **키보드 단축키** | `Cmd + Enter`로 요청 전송, `Cmd + .`로 응답 생성 중지 (macOS) |

### Apple Intelligence

- **FoundationModels** 프레임워크 기반 **온디바이스 AI** 처리 (macOS · iOS)
- **Tool Calling** — 캘린더 일정 조회, 미리알림 조회, 앱 실행, 화면 이동, 근처 버스 정류장 검색, 날씨 조회, **iPhone 푸시 전송** (macOS)
- **연락처 검색** — 이름, 전화번호, 이메일로 연락처 검색 (macOS)
- **날씨 조회** — Intelligence를 통한 날씨 정보 조회 (macOS)
- **AI 유머 생성** — 온디바이스 모델 기반 유머 콘텐츠 생성 (iOS)

> 예) "내 아이폰으로 회의 15분 전이라고 알림 보내줘" → 온디바이스 모델이 푸시 도구를 호출해 iPhone에 알림을 띄웁니다.

### 상태 표시줄 (Menu Bar)

- 메뉴 바 아이콘 클릭으로 빠르게 AI 채팅 팝오버 실행

### 개발자 도구

- **JSON -> Object 변환** — JSON을 Swift / Kotlin 데이터 클래스로 자동 생성
- **API URL 관리** — 자주 사용하는 API 엔드포인트 저장 및 테스트
- **내장 터미널** — 비샌드박스 환경의 풀 터미널 지원
- **QR 코드** — 텍스트·URL로 QR 코드 스캔 및 생성

### 통신

- **BLE (Bluetooth Low Energy)** — 스캔 / 광고 모드, 서비스·특성 읽기·쓰기
- **WebRTC** — 실시간 음성 통신 (영어 회화 코칭 등)
- **NFC** — NFC 태그 읽기 (iOS)
- **푸시 메시지 (Mac → iPhone)** — macOS에서 작성한 메시지를 내 iPhone에 알림으로 전송. 공유 iCloud 컨테이너의 CloudKit 구독을 알림 채널로 사용하므로 **별도 푸시 서버나 APNs 인증키(.p8)가 필요 없습니다.** 계정·구독·전송 상태를 확인하는 진단 패널 내장

### 생활 정보

- **버스 정류장** — GPS 기반 근처 정류장 검색, 도착예정정보 조회, 노선 경유 정류장 + 도로 경로 표시 (macOS · iOS)
- **버스 위젯** — 즐겨찾기 정류장(최대 3개)의 실시간 도착정보를 홈 화면 위젯으로 확인 (iOS)
- **약국 검색** — 근처 약국 검색, 영업시간 확인, 전화 연결 (macOS · iOS)
- **주소 검색** — juso.go.kr 도로명주소 검색으로 위치 이동 (macOS)
- **지하철 환승 안내** — 수도권 지하철 노선도 기반 오프라인 경로·환승 안내 (macOS · iOS)

### 유틸리티

- **메모** — SwiftData 기반 메모 관리
- **대화 히스토리** — SwiftData + iCloud 자동 동기화
- **음악 플레이어** — 집중용 배경음악 (비트, 칠드, 파도, 빗소리, 귀뚜라미)
- **내장 웹 브라우저** — 앱 내에서 바로 웹 서핑, 현재 페이지를 Local AI로 즉시 분석 (macOS)
- **캘린더** — 캘린더 및 리마인더 연동 (macOS)
- **날씨** — 날씨 정보 조회 (macOS)
- **문서 스캐너** — 카메라 기반 문서 스캔 (iOS)
- **스크린샷 관리** — 스크린샷 조회 (iOS)
- **로또 번호 예측** — CoreML 기반 로또 번호 생성 (iOS)

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| **UI** | SwiftUI |
| **데이터** | SwiftData · CloudKit (iCloud 동기화) |
| **AI** | Google Gemini API · OpenAI GPT API · Anthropic Claude API · Ollama (Local) · Apple FoundationModels |
| **네트워크** | URLSession 기반 커스텀 네트워크 모듈 |
| **마크다운** | MarkdownUI |
| **통신** | CoreBluetooth · WebRTC · CoreNFC |
| **푸시** | CloudKit CKQuerySubscription · APNs · UserNotifications |
| **ML** | CoreML |
| **OCR · 음성** | Vision (텍스트 인식) · Speech (온디바이스 전사) |
| **애니메이션** | Lottie |
| **위젯** | WidgetKit |
| **지도** | MapKit · CoreLocation |
| **기타** | EventKit · Contacts · AVFoundation |

---

## 프로젝트 구조

```
SidKik/
├── Share/                              # 크로스 플랫폼 공유 모듈
│   ├── GoogleGenerativeAI/             #   Gemini API 클라이언트
│   ├── SwiftOpenAI/                    #   OpenAI API 클라이언트
│   ├── SwiftClaude/                    #   Anthropic Claude API 클라이언트
│   ├── SwiftOllama/                    #   로컬 Ollama API 클라이언트
│   ├── DerekNetworkModule/             #   네트워크 레이어
│   ├── Bluetooth/                      #   CoreBluetooth 매니저
│   ├── Common/                         #   상수 · API 키 · UserDefault
│   ├── ViewModel/                      #   공유 ViewModel
│   ├── DataModel/                      #   데이터 모델 (History, Memo, BT 등)
│   ├── Model/                          #   채팅 메시지 페이로드 모델
│   ├── SubView/                        #   재사용 UI 컴포넌트 · OCR 유틸
│   └── Util/                           #   확장 · 웹뷰 · 음성 전사 · 푸시 메시지 서비스 · 유틸리티
│
├── SidKik_Mac/                         # macOS 앱
│   ├── View/
│   │   ├── AIChatView/                 #   멀티 패널 AI 채팅 (Gemini·GPT·Claude·Ollama) · Classic/Terminal 스타일
│   │   ├── BluetoothView/              #   BLE 스캔 & 광고
│   │   ├── OtherView/                  #   메모 · JSON 변환 · 캘린더 · 날씨 · 푸시 보내기 · 설정
│   │   ├── WebView/                    #   내장 웹 브라우저
│   │   ├── WebRTCView/                 #   WebRTC 음성 통신
│   │   ├── TerminalView/              #   내장 터미널
│   │   └── QRCodeView/                #   QR 코드 생성
│   └── ViewModel/                      #   macOS 전용 ViewModel
│
├── SidKik_iOS/                         # iOS 앱
│   ├── View/                           #   채팅 · BLE · NFC · QR · 문서스캔 · 로또
│   ├── ViewModel/                      #   iOS 전용 ViewModel
│   ├── Calendar/                       #   캘린더 뷰
│   └── Util/                           #   위치 · 모션 · NFC · 카메라 · 푸시 수신
│
├── SidkikWidget/                       # iOS 위젯 (버스 도착정보)
│   ├── SidkikWidget.swift              #   TimelineProvider · Widget UI
│   └── SidkikWidgetBundle.swift        #   Widget 번들 진입점
│
└── SidKik Watch App/                   # watchOS 앱
    ├── GoogleAI/                       #   Gemini API (watchOS)
    └── ViewModel/                      #   watchOS ViewModel
```

---

## 요구 사항

| 항목 | 버전 |
|------|------|
| macOS | 15.0+ |
| iOS | 17.0+ |
| watchOS | 10.0+ |
| Xcode | 16.0+ |
| Swift | 6.0+ |

---

## 빌드 및 실행

1. 저장소를 클론합니다.
   ```bash
   git clone https://github.com/anthropics/SidKik.git
   ```
2. Xcode에서 프로젝트를 엽니다.
3. 원하는 플랫폼 타겟(`SidKik_Mac`, `SidKik_iOS`, `SidKik Watch App`)을 선택합니다.
4. `Cmd + R`로 빌드 및 실행합니다.
5. AI 기능을 사용하려면 앱 내 설정에서 API 키를 입력합니다.

---

## Deep Link

`sidkik://` URL 스킴을 통해 외부에서 앱 내 특정 화면으로 바로 이동할 수 있습니다.

| URL | 설명 |
|-----|------|
| `sidkik://chat?prompt=Hello` | 채팅 화면 (프롬프트 전달) |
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
