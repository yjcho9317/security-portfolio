# 조영진 / Mobile Security Engineer

> **9년차 Mobile Security Engineer** · **200여 고객사 / 1,000만+ 사용자** 보안 SDK 메인 개발 · **50만+ 다운로드 Android 백신 앱 개발·운영** · 악성앱 탐지·AI 기반 보안 탐지


| | |
|---|---|
| **포지션** | Mobile Security Engineer |
| **직책** | 책임연구원 (AI 연구 2팀) |
| **소속** | 라온시큐어 (RaonSecure), 2018.04 ~ 현재 |
| **이메일** | yjcho9317@gmail.com |
| **포트폴리오** | https://yjcho9317.github.io/security-portfolio |
| **GitHub** | https://github.com/yjcho9317 |
| **블로그** | https://velog.io/@yjcho9317 / https://yjcho9317.tistory.com |
| **병역** | 군필 (육군 병장 만기전역, 2013.02 ~ 2014.11) |

---

## 요약

- **모바일 보안 SDK·앱 개발** — 금융·공공 200여 고객사·1,000만+ 사용자 환경의 Android/iOS SDK 메인 개발. 50만+ 다운로드 Android 백신 앱 기술 리드(기능 개발·구조 개선·운영), E2E 키 입력 보안 Web SDK·macOS 제품 개발.
- **보안 기술 구현·검증** — 루팅·탈옥·후킹 탐지와 Frida·Ghidra 기반 분석, 악성앱 정적 분석 엔진 개발.
- **AI 기반 보안 탐지·자동화** — AI 탐지 프로젝트 3건 리드(악성앱·딥페이크·보이스피싱), 악성앱 ML 탐지·오탐 개선, 딥페이크 탐지 기능 출시. 보안 관제(SOC) AI 에이전트 프로젝트 리드(전체 아키텍처 설계), 보안 동향 보고 자동화.
- **AI 모델·에이전트 보안** — 모델 패키지 암호화·서명·무결성 검증 기반 온디바이스 SDK 개발. 개인 오픈소스 MCP 보안 프록시(mcp-fence)로 프롬프트 인젝션·시크릿 유출·도구 변조 탐지.

---

## 기술 스택

- **모바일 SDK·앱 개발** — Kotlin · Java · C/C++ · NDK/JNI · Swift · Objective-C · Public API 하위 호환 · MVVM · Coroutines/Flow · Hilt · Jetpack Compose · WorkManager · AAR/JAR·XCFramework 배포 · Play 정책 대응
- **모바일 보안 탐지·리버스 엔지니어링** — 루팅·탈옥·후킹·디버깅 탐지 · 앱 위변조·무결성 검증 · 코드 난독화(Allatori·ProGuard/R8)·안티디버깅 · Frida · Ghidra · jadx · apktool
- **입력 보안·암호화** — E2E(End-to-End) 키 입력 구간 암호화 · AES-256-GCM · RSA-PSS · SHA-256 · Android Keystore
- **악성앱·AI 탐지** — APK 정적 분석 · YARA · 휴리스틱 · Drebin · PyTorch · TFLite · ONNX Runtime · KoBERT · MLflow · Docker
- **AI 에이전트 보안** — MCP 요청·응답 검사 · 프롬프트 인젝션·시크릿 유출 탐지 · 도구 설명 무결성 검증
- **보안 업무 자동화·AI 에이전트** — MCP · Claude Agent SDK · LangGraph · n8n · Python · TypeScript · FastAPI · PostgreSQL
- **테스트·CI/CD·SAST** — Jenkins · GitHub Actions · JUnit · GoogleTest · XCTest · Sparrow · SonarQube

---

## 경력

**라온시큐어** · AI 연구 2팀 · 책임연구원 · 2018.04 ~ 현재

- KISA 온디바이스 딥페이크 탐지 SDK 과제 · SDK 설계·개발 메인 (2026.04 ~ 2026.10)
- Raon-AI-SOC · 프로젝트 리드 (2026.02 ~ 2026.12)
- 온디바이스 악성앱 탐지 AI · 개발 리드(모델 포함) (2026.02 ~ 2026.12)
- 보이스피싱 탐지 AI · 연구 리드(모델 포함) (2025.09 ~ 2025.12)
- 클라우드 서비스 전환 · 앱 개발 리드 (2025.02 ~ 2025.10)
- 딥페이크 탐지 AI · 앱 개발 리드 (2024.04 ~ 2024.12)
- 라온 모바일 시큐리티 · 기술 리드 / Android 앱 개발·운영 (2021.07 ~ 현재)
- TouchEn mVaccine · Android/iOS SDK 개발·운영 (2019.04 ~ 현재)
- TouchEn nxKey · macOS 보안 키보드 개발 (2019.04 ~ 2021.09)
- TouchEn Transkey / mTranskey · Web SDK 개발·운영 (2018.10 ~ 2021.07)

---

## 메인 프로젝트

#### 1. TouchEn mVaccine SDK — 모바일 백신·악성앱 탐지
- **역할·기간:** Android/iOS SDK 개발·운영 · 2019.04 ~ 현재
- **규모:** 금융·공공 **200여 고객사 / 1,000만+ 사용자** · Android 5~17 · OEM 4사 · 행정안전부 재난망 백신 앱 공급 참여(NIA 기술검증 통과)
- **기술:** Kotlin · Java · C++ · NDK/JNI · Swift · Objective-C · Frida · Ghidra · jadx · YARA · Jenkins
- **핵심 성과:**
  - **악성앱 정적 분석 엔진** — 약 **40만 개 앱** 수집·분석, 휴리스틱·YARA 정적 분석 엔진 개발. 적용 백신의 KISA 성능평가 악성앱 탐지율 **87%**.
  - **루팅·후킹 탐지·우회 검증** — Magisk·KernelSU 루팅, Frida 후킹 탐지(안티프리다) 구현. Frida 기반 자사 탐지 우회 검증, NDK 방어 로직 보강. Android 샌드박스 제약 내 원격 제어 탐지.
  - **Android 런타임 탐지** — 디버깅·Xposed·에뮬레이터 탐지 구현.
  - **iOS 탈옥 탐지** — Dopamine RootHide 환경에서 기존 탐지가 놓친 탈옥 흔적 탐지 로직 개발·배포. iOS 원격 제어·디버깅 탐지 모듈 개발.
  - **리버스 엔지니어링** — Ghidra·jadx·Frida로 보안 앱 정·동적 분석. FakeCall·뱅킹 악성앱 공격 기법 PoC 재현, 일부를 방어 로직에 반영.
  - **업데이트 무결성·안정성** — 패턴·엔진 분리 갱신, 설치 전후 무결성 검증. 파일 교체 중 발생한 검증 실패를 fsync·원자적 rename으로 해결.
  - **SDK 보호·빌드 보안** — SDK 코드·NDK 모듈 난독화·안티디버깅, Jenkins 빌드 서명·무결성 처리 자동화. 고객사 모의해킹·취약점 진단 결과 대응.
  - **SDK 구조 개선·리팩토링** — Java→Kotlin 점진 전환, core·detection·ui 멀티모듈 분리.
  - **SDK 배포** — Android AAR·JAR, iOS XCFramework 배포.
  - **클라우드 전환** — 5인 앱 개발팀 리드. 로컬 검사의 클라우드 전환, 패턴 DB **5배 이상 확장 가능한 구조 설계**.
- **링크:** https://play.google.com/store/apps/details?id=com.TouchEn.mVaccine.webs

#### 2. 라온 모바일 시큐리티 — Android 백신 앱 개발·운영
- **역할·기간:** 기술 리드 / Android 앱 개발·운영 · 2021.07 ~ 현재
- **규모:** **Google Play 50만+ 다운로드 / 평점 4.5** · 악성앱·스미싱·딥페이크 등 10가지 이상 보안 기능
- **기술:** Kotlin · MVVM · Coroutines/Flow · Hilt · Jetpack Compose · Android Keystore · Firebase Crashlytics/Analytics
- **핵심 성과:**
  - **스미싱 탐지** — 문자 정규화·패턴 매칭 기반 실시간 스미싱 탐지 개발.
  - **AI 기능 출시(2024)** — 딥페이크 영상 업로드·URL 입력·탐지 결과/랭킹 화면 구현·출시.
  - **앱 보호** — 앱 서명 해시 기반 위변조 검증, Android Keystore 키 보호.
  - **Play 정책·OS 제약 대응(mVaccine·라온 앱)** — QUERY_ALL_PACKAGES 없이 `<queries>` 기반 조회 범위 확대. SMS 권한 정책·targetSdk 상향·포그라운드 서비스 타입·백그라운드 제한·OEM 배터리 최적화 대응.
  - **SDK 선택 연동** — mVaccine 멀티모듈 기반 탐지 기능 선택 연동.
  - **앱 구조 개선·리팩토링** — Thread/RxJava → 화면 단위 MVVM·Coroutines/Flow·Hilt 점진 전환. 기존 XML 유지, 신규 화면 Jetpack Compose 적용.
  - **서비스 운영** — Google Play 정기 배포, Firebase Crashlytics/Analytics 모니터링 및 오류·사용 지표·사용자 리뷰 기반 개선.
- **링크:** https://play.google.com/store/apps/details?id=com.raonsecure.mobile.security

#### 3. 온디바이스 악성앱 탐지 AI — ML 기반 정적 탐지
- **역할·기간:** 개발 리드(모델 포함) · 2026.02 ~ 2026.12
- **기술:** Python · PyTorch · YARA · Drebin · MLflow · Docker
- **핵심 성과:**
  - **모델 선정** — Drebin·APIGraph·DexRay·DetectBERT·MaMaDroid·MalScan 6종 비교 실험 후 Drebin 선정.
  - **2단계 탐지 구조** — YARA 선탐지 후 미탐지 샘플을 ML로 분류하는 2단계 탐지 구현.
  - **오탐 개선** — 2012~2017년 악성앱 1.8만 건 추가 수집·재학습. 최신 악성앱 탐지율 **98.37%** 유지(자체 평가), 구형 정상 앱 오탐률 **32.18% → 10.75%**, 신형 정상 앱 **1.16% → 1.00%**.
  - **평가 방식** — 랜덤 분할의 성능 과대평가 확인 후 수집 시점 기준 데이터 분할로 전환.
  - **온디바이스 적용** — 탐지 모델 온디바이스 전환, KOSA 주관 인공지능 제품·서비스 확인제도 인증 획득.

#### 4. 딥페이크 탐지 AI — 서비스 출시
- **역할·기간:** 앱 개발 리드(모델 개발 참여) · 6인 팀 · 2024.04 ~ 2024.12
- **기술:** Android · Kotlin · PyTorch · TFLite · I3D
- **핵심 성과:**
  - **구조 전환·서비스 출시** — 실기기 성능 검증 후 온디바이스 → 클라우드 비동기 구조 전환, **50만+ 다운로드** 라온 모바일 시큐리티의 탐지 기능으로 출시.
  - **모델 개발·성능 개선** — 자체 데이터셋 구축·모델 튜닝 참여. 동양인 얼굴 영상 탐지 정확도 **65% → 95%**(내부 검증셋).
  - **후속 SDK 설계 반영** — 실기기에서 확인한 온디바이스 제약을 2026년 KISA SDK 설계에 반영.

#### 5. KISA 온디바이스 딥페이크 탐지 SDK 과제 — 온디바이스 탐지 SDK·모델 보호
- **역할·기간:** SDK 설계·개발 메인(모델 경량화 연구 참여) · 3사 협업 · 2026.04 ~ 2026.10
- **기술:** Kotlin · Swift · C++ · NDK/JNI · ONNX Runtime · AES-256-GCM · RSA-PSS
- **핵심 성과:**
  - **공통 추론 코어** — Kotlin/Swift 플랫폼 인터페이스 분리, 전·후처리·추론 C++ 공통 코어 구현.
  - **모델 보호·배포** — AES-256-GCM 암호화·RSA-PSS 서명 모델 패키지 구성, 무결성 검증 후 SDK 재배포 없이 교체(라온 모바일 시큐리티 연동 검증).
  - **모델 최초 설치 최적화** — **14.8초 → 0.3초**. 중복 복호화 제거, 무결성 검증 유지.
  - **출력 검증·회귀 테스트** — 협력사 참조 구현 대비 출력 오차 **0.00001 이하**(동일 얼굴 영역 입력 기준). C++ 회귀 테스트 257건, 실기기 테스트 70건 이상, iOS XCTest 130건 이상.
  - **단말·런타임 호환성** — NNAPI 드라이버 크래시·ARM32 SIGBUS 해결, 16KB 페이지 크기 대응.
  - **모델 경량화 연구** — 양자화·지식 증류 연구 참여.

#### 6. Raon-AI-SOC — 보안 관제 AI 에이전트
- **역할·기간:** 프로젝트 리드 · 4인 팀 · 2026.02 ~ 2026.12
- **기술:** Claude Agent SDK · MCP · LangGraph · n8n · Python · FastAPI · PostgreSQL · MLflow · Docker
- **핵심 성과:**
  - **개요** — AI 에이전트 기반 내부 보안 관제 업무 자동화. 1인 개발·운영하던 보안 동향 보고서 에이전트에서 시작해 관제 업무 전반으로 확장.
  - **아키텍처 설계** — 멀티 에이전트 오케스트레이터 구조, 에이전트 통신 구조·프로토콜 설계.
  - **토큰·컨텍스트 최적화** — 컨텍스트 축약·도구 결과 중복 제거로 오케스트레이터 자율 판단 토큰 **49% 절감**.
  - **에이전트 권한 통제** — 행동별 위험 등급에 따라 자동·승인·금지 적용. 운영 반영은 승인 후 별도 실행 모듈이 수행.
  - **에이전트 플랫폼** — 에이전트 5개 MCP 연동·오케스트레이터·태스크 관리·실행 이력 기록 구현.
  - **관제 업무 자동화** — 악성앱 수집·분석, 정적 분석 엔진 룰 생성, ML 모델 학습·평가. 200여 고객사 대상 월간 보고서 작업 시간 **2~3일 → 2시간**.

---

## 기타 프로젝트

#### 보이스피싱 탐지 AI
- **역할·기간·기술:** 연구 리드(모델 포함) · 3인 팀 · 2025.09 ~ 2025.12 · KoBERT · 경량 LLM · STT · INT8 · Android
- **탐지 연구** — STT → KoBERT·경량 LLM 실시간 탐지 구현·평가, 연구 단계에서 종료.
- **모델 경량화·실기기 추론** — KoBERT INT8 양자화로 **351MB → 89MB**, 재현율 유지. Android 실기기 추론 0.39초.
- **출시 판단** — 재현율 99.34%·정상 통화 오탐률 22%로 제품 기준 미충족, 출시 보류 제안.

#### TouchEn Transkey / mTranskey — Web SDK
- **역할·기간·기술:** 개발·운영 · 2018.10 ~ 2021.07 · JavaScript · Java · Servlet/JSP · REST API
- 금융·공공기관용 E2E(End-to-End) 키 입력 구간 암호화 웹 보안 키보드 SDK 개발·운영. 세션 미사용 통신·REST API 설계, 웹 접근성·패턴 잠금·반응형 UI 구현.

#### TouchEn nxKey — macOS App
- **역할·기간·기술:** 개발 · 2019.04 ~ 2021.09 · Objective-C · C++ · macOS DriverKit
- E2E 키 입력 보호를 지원하는 macOS 보안 키보드 개발. Hooking Daemon·DriverKit 기반 가상 키 입력 기능 구현.

---

## 개인 프로젝트

#### mcp-fence — MCP 보안 프록시
- 1인 설계·개발 · 오픈소스·npm 배포 · TypeScript · MCP
- MCP 도구 호출의 요청·응답을 검사하는 양방향 보안 프록시. 프롬프트 인젝션·시크릿 유출·도구 변조 탐지, 도구 설명 무결성 검증, 정책 기반 차단.
- 탐지 패턴 **56개**. OWASP MCP Top 10 중 9개 위험 항목에 자체 탐지·방어 기능 매핑. 자동화 테스트 1,426건.
- **링크:** https://github.com/yjcho9317/mcp-fence

#### nworks — NAVER WORKS MCP 서버
- 1인 설계·개발 · 오픈소스·npm 배포 · TypeScript · MCP · OAuth
- NAVER WORKS Mail·Calendar·Message API를 MCP 도구로 제공. Service Account·사용자 OAuth 인증 분리. awesome-mcp-servers 등재.
- **링크:** https://github.com/yjcho9317/nworks

---

## 학력

**신한대학교** · 컴퓨터공학 전공 · 2015.03 ~ 2018.08 졸업 (편입, 4.22 / 4.5)

**신흥대학교** · 웹프로그래밍 전공 · 2012.03 ~ 2015.02 수료 (3.95 / 4.5)

---

## 자격증 · 수상

- 정보처리기사 · 한국산업인력공단 · 2017.08
- 융복합지식학회 추계학술대회 우수논문상 · 2017.10
