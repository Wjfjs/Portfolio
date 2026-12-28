# 윤희혁 | Backend Developer

안녕하세요. **실무 경험과 AI 기술을 바탕으로 성장하는 백엔드 개발자 윤희혁입니다.**

Java와 Spring Boot를 기반으로 REST API 및 웹 서비스를 개발한 경험이 있으며,
PostgreSQL과 Oracle을 활용한 데이터베이스 설계 및 데이터 처리 경험을 가지고 있습니다.

또한 LLM, RAG, Ollama 등의 기술을 활용하여 AI 서비스를 개발하며
기존 웹 서비스에 AI 기술을 적용하는 것에도 관심을 가지고 있습니다.

최근에는 **ChatGPT와 Claude Code 같은 AI 코딩 도구를 개발 과정에 활용**하고 있습니다.
이 포트폴리오에서는 어떤 프로젝트를 AI 도구로 개발했는지 **프로젝트마다 구분해서 표시**했습니다.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* C# / .NET
* Node.js
* REST API

### Database

* PostgreSQL (pgvector)
* MySQL
* Oracle

### AI / Machine Learning

* LLM
* RAG
* Ollama
* TensorFlow
* YOLOv8

### Frontend

* HTML
* CSS
* JavaScript
* React
* Windows Forms / WPF

### Test / DevOps

* JUnit 5 / xUnit
* Playwright (E2E)
* TDD
* GitHub Actions (CI / Release)
* Inno Setup / Velopack (설치 파일 · 업데이트)
* Docker

### Tools & Environment

* Git / GitHub
* SVN
* Maven / Gradle
* AWS
* Jupyter Notebook
* **AI 코딩 도구: Claude Code, ChatGPT (무료 버전)**

---

# 🤖 개발 방식 표기

프로젝트마다 아래 표시로 AI 코딩 도구를 사용했는지 구분했습니다.

| 표시 | 의미 |
|---|---|
| 🤖 **Claude Code 활용** | Claude Code를 사용해 개발한 프로젝트 |
| 💬 **ChatGPT(무료 버전)로 시작** | ChatGPT 무료 버전으로 개발을 시작한 프로젝트 |
| 🧑‍💻 **Claude Code 미사용** | Claude Code 없이 개발한 프로젝트 |

## 한눈에 보기

| # | 프로젝트 | 기간 | 유형 | 개발 방식 |
|---|---|---|---|---|
| 1 | [CineChat (Discord Movie Bot)](#1-cinechat--ai-영화-정보-봇-discord-movie-bot) | 2026.08 ~ 진행 중 | 개인 | 💬 ChatGPT(무료)로 시작 → 🤖 Claude Code |
| 2 | [PCInfo](#2-pcinfo--windows-시스템-모니터) | 2026.11 ~ 2026.12 | 개인 | 🤖 Claude Code |
| 3 | [WebCal](#3-webcal--tdd--e2e-학습-프로젝트) | 2026.12 | 개인 | 🤖 Claude Code |
| 4 | [DevClock](#4-devclock--서브-모니터-시계-오버레이) | 2026.12 | 개인 | 🤖 Claude Code |
| 5 | 해외 배송 관리 웹 서비스 | 2025.04 ~ 2025.10 | 팀 | 🧑‍💻 Claude Code 미사용 |
| 6 | 광주대학교 캠퍼스 가이드 AI - GuBot | 2024.11 ~ 2025.06 | 팀 | 🧑‍💻 Claude Code 미사용 |
| 7 | AI 건물 균열 검사 | 2023.09 ~ 2023.11 | 팀 | 🧑‍💻 Claude Code 미사용 |
| 8 | 영화 정보 사이트 | 대학교 2~3학년 | 개인 → 팀 | 🧑‍💻 Claude Code 미사용 |
| 9 | 빅데이터를 활용한 범죄 발생 통계 분석 | - | 개인 | 🧑‍💻 Claude Code 미사용 |
| 10 | YOLOv8 기반 교통 관리 시스템 | - | 팀 | 🧑‍💻 Claude Code 미사용 |

---

# 📂 Projects

# Part 1. 🤖 Claude Code를 활용한 프로젝트

> 📑 이 프로젝트들만 따로 정리한 발표 자료: [Claude_Code_포트폴리오/윤희혁_ClaudeCode_포트폴리오.pptx](Claude_Code_포트폴리오/윤희혁_ClaudeCode_포트폴리오.pptx)

AI 코딩 도구와 함께 개발한 프로젝트입니다. 코드를 작성하는 속도를 높이는 데 그치지 않고,
**설계 문서 · 테스트 · CI**로 결과물을 검증하는 개발 방식을 연습하는 데 중점을 두었습니다.

## 1. CineChat | AI 영화 정보 봇 (Discord Movie Bot)

**개인 프로젝트 | 2026.08 ~ 진행 중**

> 💬 **ChatGPT(무료 버전)로 시작** → 🤖 **Claude Code로 확장·개선**
>
> 2026.08 프로젝트를 시작할 때는 **ChatGPT 무료 버전**의 도움을 받아 Discord 연동, 임베딩 생성, 메모리 기반 Vector Store, TMDB Fallback 같은 기본 RAG 구조를 만들었습니다.
> 이후 **Claude Code**를 사용해 응답 속도 개선, 모델 교체, 웹 채팅 화면, 대화 맥락 추론, 추천·작품 목록 기능, 지어낸 답변 방지, 단위 테스트 추가 등을 진행했습니다. (커밋 기록: 2026.12.15)

### 프로젝트 소개

디스코드와 웹에서 영화 이야기를 나누듯 묻고 답하는 **RAG 기반 AI 챗봇**입니다.
"인셉션 몇 시간이야?", "감독은 누구야?", "그럼 기생충은?"처럼 이어서 물어도 대화의 맥락을 이해하고 답합니다.

TMDB의 영화 정보를 PostgreSQL(pgvector)에 저장해 검색하고, 내 PC에서 실행되는 LLM(Ollama)이 답변을 만듭니다.
작은 LLM이 사실을 지어내는 문제를 줄이기 위해 **사실은 코드가, 문장은 LLM이** 맡도록 설계했습니다.

### 핵심 요약

- **RAG**: 제목 검색 → 벡터 검색 → TMDB 검색을 단계적으로 연결
- **대화 맥락 추론**: 코드 규칙과 LLM을 함께 사용해 제목 없는 질문도 이해
- **지어낸 답변 방지**: 답이 정해진 질문은 저장된 값으로 답하고, 근거 없는 작품 이름은 제거
- **TMDB 호출 감소**: 질문 하나당 최대 81번 → 5번
- **영구 저장**: 메모리 기반 Vector Store → PostgreSQL + pgvector 전환 완료
- **웹 + 디스코드**: 같은 대화 로직을 공유하는 웹 채팅 화면과 Discord 봇
- **테스트**: 자동 테스트 75개

### 주요 기능

- **이어지는 대화**: 한 번 이야기한 영화를 기억해 제목을 다시 말하지 않아도 답변
- **영화 정보**: 감독, 출연진과 배역, 개봉일, 상영 시간, 평점, 장르, 줄거리
- **영화 추천**: 장르, 소재, 비슷한 영화로 추천 (TMDB 정보 기반)
- **내용으로 찾기**: 제목을 몰라도 내용을 설명하면 저장된 영화에서 검색
- **감독·배우 작품**: TMDB의 실제 작품 목록으로 답변
- **자동 저장**: 처음 묻는 영화는 TMDB에서 찾아 DB에 저장하고 재사용
- **웹 채팅 화면**: 포스터·평점 카드, 최근 대화 저장과 삭제, 모바일 화면 지원

### 시스템 구조

```text
   Discord                  웹 브라우저
      │                         │  POST /api/chat
      ▼                         ▼
  DiscordBot              ChatController
      │                         │
      │                    ChatService (영화 카드)
      └───────────┬─────────────┘
                  ▼
         ConversationService ──── 이전 대화로 어떤 영화인지 파악
                  │
      ┌───────────┼──────────────────┐
      ▼           ▼                  ▼
 Filmography   RagService ───▶ Recommendation
   Service        │               Service
      │           ├──▶ VectorStoreService ──▶ PostgreSQL + pgvector
      │           ├──▶ MovieFactAnswer (저장된 값으로 답변)
      │           └──▶ OllamaService ───────▶ Ollama
      └───────────┴──▶ TMDB API
```

### 문제 해결 과정

**1. LLM이 사실을 지어내는 문제**

작은 모델이 감독이 만들지 않은 영화를 만들었다고 답하거나 상영 시간을 잘못 비교했습니다. 프롬프트만으로는 막기 어려워 역할을 나눴습니다.

- 답이 정해진 질문은 코드가 저장된 값이나 TMDB 목록으로 답변
- LLM은 줄거리·소개처럼 글을 만드는 일에만 사용
- LLM 답변에 근거 없는 작품 이름이 있으면 `AnswerGuard`가 해당 문장을 제거

**2. 관련 없는 영화가 검색되는 문제**

처음에는 유사도 기준값을 `0.60`으로 설정했는데, "인셉션"을 물어도 "오디세이"(유사도 약 0.659)가 검색됐습니다.
`0.80`으로 올려도 한국어 질문을 제대로 구분하지 못해, 임베딩 모델을 `nomic-embed-text`에서 `embeddinggemma`로 바꾸고 기준값을 `0.38`로 다시 정했습니다.

※ 기준값은 모델마다 다르며, `0.38`은 이 프로젝트에서 테스트해 정한 값입니다.

**3. TMDB를 너무 많이 호출하는 문제**

검색된 모든 영화를 상세 조회하던 것을 선택한 한 편만 조회하도록 바꿔, 질문 하나당 호출을 최대 81번에서 5번으로 줄였습니다.

**4. 저장한 영화가 사라지는 문제**

메모리에 저장하던 영화와 벡터를 PostgreSQL + pgvector로 옮겨 재시작 후에도 유지되도록 했습니다.

**5. 로그인 없는 서비스를 외부에 여는 문제**

웹 화면에 로그인이 없어 인터넷에 그대로 공개하면 누구나 AI와 DB를 쓸 수 있었습니다.
Tailscale로 초대한 사람의 기기에서만 접속하게 하고, 웹 화면 포트만 열었으며, 개발용 테스트 API는 기본으로 껐습니다.

### 개발 방식과 도구

| 시기 | 도구 | 주요 작업 |
|---|---|---|
| 2026.08 ~ 2026.10 | 💬 ChatGPT (무료 버전) | 프로젝트 골격, Discord(JDA) 연동, 임베딩·Vector Store, 제목/유사도 검색, TMDB Fallback, PostgreSQL + pgvector 연결 |
| 2026.12 ~ | 🤖 Claude Code | 문제점 수정, 응답 시간 개선, 답변 모델 교체, 웹 채팅 화면, 대화 맥락 추론, 추천·작품 목록, 지어낸 답변 방지, 테스트 추가, 외부 접속 설정 |

### Tech Stack

| 구분 | 기술 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 |
| Discord | JDA 6.1.2 |
| Movie API | TMDB API |
| LLM | Ollama - `gemma3:4b` (초기 `llama3.2`) |
| Embedding | Ollama - `embeddinggemma` 768차원 (초기 `nomic-embed-text`) |
| Database | PostgreSQL + pgvector |
| Database Access | Spring JDBC (`JdbcTemplate`) |
| HTTP Client | Spring WebClient |
| Web | HTML, CSS, JavaScript |
| 외부 접속 | Tailscale Serve |
| Build / Test | Maven, JUnit |

### Repository

https://github.com/Wjfjs/movie-bot

---

## 2. PCInfo | Windows 시스템 모니터

**개인 프로젝트 | 2026.11 ~ 2026.12**

> 🤖 **Claude Code 활용**

### 프로젝트 소개

CPU, RAM, GPU, 디스크 상태와 **무선 기기(키보드·마우스·게임 패드 등)의 배터리**를 보여주는 Windows 프로그램입니다.
트레이에 상주하며, 다른 창 위에 오버레이로 값을 띄울 수 있습니다. 설치 파일(`Setup.exe`)과 앱 안의 업데이트 기능까지 갖춰 **GitHub Releases로 배포**했습니다.

### 화면

| 주 창 | 오버레이 |
|:---:|:---:|
| <img src="Claude_Code_포트폴리오/images/pcinfo-main.png" width="420" alt="CPU, RAM, GPU, 디스크 활동률과 무선 기기 배터리를 카드로 보여주는 PCInfo 주 창"> | <img src="Claude_Code_포트폴리오/images/pcinfo-overlay.png" width="260" alt="CPU, RAM, GPU 사용률과 GPU 온도, 무선 키보드 배터리를 보여주는 오버레이"> |

※ CPU·GPU 모델명과 운영체제 정보는 가렸습니다.

### 주요 기능

- CPU, RAM, GPU 사용률 / GPU 온도 / 디스크 용량과 활동률 표시
- 블루투스 기기, Lofree Hypace, TITAN GP7, 유선 Xbox 컨트롤러의 연결 방식과 배터리 표시
- 항상 위에 떠 있는 오버레이 (모니터, 위치, 크기, 불투명도, 표시 항목 조절)
- 트레이 상주와 Windows 시작 시 자동 실행
- 무선 기기 표시 이름 변경
- 설치 파일과 앱 안 업데이트 (새 버전 자동 확인은 설정에서 켤 때만 동작)
- 사용 정보를 수집하거나 보내지 않음

### 구조

```text
PCInfo.Windows  ── 센서·기기 수집 (WMI, PDH, HID, 블루투스)
      │  주기마다 호출
      ▼
PCInfo.Core     ── Scheduler (주기, 일시 정지, 실패 격리) → MetricStore (최신 값)
      │  Changed
      ▼
PCInfo.App      ── 트레이, 오버레이, 설정 창 (WinForms)
PCInfo.Tests    ── xUnit 단위 테스트
```

- 하드웨어에 의존하는 코드(`Windows`)와 순수 로직(`Core`)을 분리해 Core를 테스트로 검증
- 센서 하나가 실패해도 나머지는 계속 갱신되도록 실패를 격리

### 개발 방식 (Claude Code)

- **설계 문서 우선**: `docs/DESIGN.md`, `docs/DESIGN-v2.md`에 구조와 설계 이유를 먼저 정리하고, 마일스톤(M0 ~ M7) 단위로 구현
- **브랜치 기반 개발**: feature 브랜치 → 릴리스 브랜치 → Pull Request로 병합
- **CI / 릴리스 자동화**: GitHub Actions로 테스트와 릴리스 파일 빌드·업로드
- **변경 이력 관리**: Keep a Changelog 형식과 유의적 버전(v1.0.0, v1.1.0)
- **하지 않기로 한 것도 기록**: CPU 온도는 조사 결과를 남기고 보류, 다른 제조사 동글 지원은 기기가 생길 때로 연기

### Tech Stack

| 구분 | 기술 |
|---|---|
| Language | C#, .NET 10 |
| UI | Windows Forms |
| 시스템 정보 | WMI (`System.Management`), PDH(성능 카운터), HID |
| 설치·업데이트 | Velopack |
| 버전 관리 | MinVer |
| Test | xUnit |
| CI / CD | GitHub Actions |

### Repository

https://github.com/Wjfjs/PCInfo

---

## 3. WebCal | TDD · E2E 학습 프로젝트

**개인 프로젝트 | 2026.12**

> 🤖 **Claude Code 활용** (저장소에 `CLAUDE.md`로 작업 원칙을 정의)

### 프로젝트 소개

로컬에서 실행하는 웹 계산기입니다. 기능 자체보다 **설계 문서 → 테스트 → 구현** 순서의 개발 과정을 연습하고 기록하는 데 목적을 둔 학습 프로젝트로, **TDD와 브라우저 E2E 테스트**를 전 과정에 적용했습니다.

- 사칙연산, 나머지, 괄호, 단항 음수, 소수, 계산 기록, 키보드 입력 지원
- `BigDecimal` 기반이라 `0.1 + 0.2 = 0.3`처럼 부동소수 오차가 없음
- 계산 로직은 서버(Spring Boot)가 담당하고, 화면은 빌드 도구 없는 정적 HTML/CSS/JS

### 개발 방식 (Claude Code + TDD)

Claude Code가 지켜야 할 작업 원칙을 `CLAUDE.md`에 정해 두고 진행했습니다.

- **TDD 필수**: 실패하는 테스트 작성(Red) → 최소 구현(Green) → 통과 상태에서만 정리(Refactor)
- **문서 동기화**: 기능이 바뀌면 `DESIGN.md`와 `TDD.md`를 같은 변경에서 갱신
- **테스트 계층**: 단위 → `@WebMvcTest` 슬라이스 → `@SpringBootTest` 통합 → Playwright E2E
- **테스트 목록 관리**: 번호와 상태로 `TDD.md`에 기록하고 그 순서대로 구현

### 테스트에서 배운 점

- 앱을 일부러 깨뜨려 E2E가 실제로 실패하는지 확인한 뒤 원복해, 테스트가 통과만 하는 것이 아님을 검증
- E2E가 UI 결함을 발견: "=" 응답을 기다리는 사이 식을 고치면 **늦게 도착한 결과가 입력을 덮어쓰는 문제**가 있었고, 오래된 응답을 버리도록 수정
- 처음부터 통과한 테스트는 새 동작 검증이 아니라 통합 확인용이라는 점을 문서에 구분해 기록

### 설계 요약

```text
Browser (index.html + app.js)
   │  POST /api/calculate
   ▼
CalculatorController ─► CalculatorService ─► ExpressionParser (engine)
                              └────────────► HistoryStore (인메모리, 최대 50건)
```

| 메서드 | 경로 | 설명 |
|---|---|---|
| POST | `/api/calculate` | 식을 계산하고 성공 시 기록에 추가 |
| GET | `/api/history` | 계산 기록 조회 (최신순) |
| DELETE | `/api/history` | 계산 기록 삭제 |

- `engine` 패키지는 Spring에 의존하지 않는 순수 Java로, 가장 빠른 단위 테스트의 대상
- 오류는 `CalculationException(ErrorCode)`로 표현하고 API에서 `400 {code, message}`로 변환
- 계산 기록의 영구 저장(H2 또는 파일)은 보류 (착수하면 테스트부터 추가)

### Tech Stack

| 구분 | 기술 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.2 |
| Build | Gradle (Kotlin DSL) |
| Frontend | HTML, CSS, JavaScript |
| Test | JUnit 5, Spring MockMvc, Playwright (E2E, 7개 시나리오) |

### Repository

https://github.com/Wjfjs/WebCal

---

## 4. DevClock | 서브 모니터 시계 오버레이

**개인 프로젝트 | 2026.12**

> 🤖 **Claude Code 활용** (Claude Code 플러그인 `dotnet-test`, `dotnet-advanced`를 이 프로젝트에서만 사용)

### 프로젝트 소개

서브 모니터 위에 항상 떠 있는 **Windows용 시계 프로그램**입니다. 투명한 창에 시계를 띄우고, 서브 모니터가 꺼지거나 다시 연결되면 시계가 알아서 옮겨 갔다가 돌아옵니다.
설치 파일(`Setup.exe`)과 사용 설명서를 만들어 **GitHub Releases로 배포**했습니다.

### 주요 기능

- 12/24시간, 날짜, 요일, 켜진 시간, 세계 시간 최대 5개
- 2, 3, 8, 10, 12, 16진법 표시, 숫자가 바뀔 때의 움직임
- 테마 4개와 직접 만드는 테마
- 서브 모니터가 꺼지면 주 모니터로 이동, 다시 연결하면 원래 위치로 복귀
- 클릭 통과, 전체 화면 앱이 있을 때 숨기기, 작업 표시줄 위에 놓기
- 트레이 상주, 자동 실행, 설정 내보내기 · 가져오기
- 앱은 인터넷에 접속하지 않고 관리자 권한도 필요하지 않음

### 설계

```text
DevClock.Core  ── 화면과 무관한 로직 (WPF · Windows 기능 비의존)
   ├─ 시간 표시 / 갱신 시점 계산
   ├─ 위치 결정 (모니터 목록 + 저장된 위치)
   ├─ 설정 읽기 · 저장 · 검증 · 이전 버전 변환
   └─ 테마 파일 읽기 · 검증
DevClock.App   ── 시계 창, 설정 창, 트레이, Windows 연동 (P/Invoke)
DevClock.Core.Tests ── xUnit 테스트
```

- **Core / App 분리**: 현재 시각은 값으로, 파일 저장은 인터페이스로 받아 Core를 하드웨어와 화면 없이 테스트
- **모니터 복귀 규칙**: 사용자가 고른 "원래 모니터"와 지금 시계가 있는 "현재 모니터"를 구분하는 상태 전이로 설계. 임시 표시 중에 옮긴 위치는 복귀할 위치를 덮어쓰지 않음
- **안정성**: 손상된 설정 파일은 사본을 보관하고 기본값으로 시작, 연속으로 오는 모니터 연결 변화 신호는 마지막 신호 1초 뒤 한 번만 처리
- **한계도 기록**: 전원만 끈 모니터를 Windows가 계속 연결된 것으로 보는 경우는 이동하지 않는다는 점을 문서에 명시

### 개발 방식 (Claude Code)

- **설계 문서 우선**: 설계, 시계 디자인, TDD 설계, 사용 설명서를 문서로 먼저 정리
- **로직은 TDD, 화면은 직접 확인**: Core는 테스트를 먼저 작성하고, 화면과 Windows 연동은 직접 확인 점검표로 검증
- **개발 도구 범위 관리**: Claude Code 플러그인을 프로젝트 범위로만 설치(`.claude/settings.json`을 Git으로 관리)하고, 스킬 사용 기록을 문서에 남김. 플러그인 조언이 설계와 다르면 설계를 따르기로 명시
- **릴리스 관리**: v0.1.0부터 v1.0.1까지 버전별 변경 기록, 버전 번호는 한 파일에서만 관리, GitHub에서 자동 빌드
- **보안 점검**: 가져오는 설정 파일의 크기 검사, 실행 파일에 개발 PC의 폴더 경로가 남지 않게 수정

### Tech Stack

| 구분 | 기술 |
|---|---|
| Language | C# |
| UI | WPF, .NET Framework 4.8 |
| Windows 연동 | P/Invoke (클릭 통과, 포커스 유지, 모니터 구분) |
| Test | xUnit (테스트 메서드 127개) |
| 설치 파일 | Inno Setup (관리자 권한 없이 설치) |
| CI / CD | GitHub 자동 빌드 |
| License | MIT |

### Repository

https://github.com/Wjfjs/DevClock

---

# Part 2. 🧑‍💻 Claude Code 없이 개발한 프로젝트

Claude Code를 사용하기 이전에 개발한 프로젝트입니다.

## 5. 해외 배송 관리 웹 서비스

**팀 프로젝트 | 2025.04 ~ 2025.10**

> 🧑‍💻 **Claude Code 미사용**

### 프로젝트 소개

삼성전자 로지텍의 해외 배송 업무를 관리하기 위한
웹 서비스를 개발했습니다.

### 담당 업무

* 배송 상태 조회 및 관리 기능 구현
* 배송 취소 및 승인 기능 구현
* 배송 자재 관리 기능 구현
* 게시판 기능 구현
* REST API 개발

### Tech Stack

* Java
* Spring Boot
* PostgreSQL
* SVN

### 주요 경험

Spring Boot를 기반으로 REST API를 개발하고
PostgreSQL을 활용하여 배송 및 자재 데이터를 관리했습니다.

실제 업무에서 사용되는 서비스 개발에 참여하면서
백엔드 API 설계 및 데이터베이스 연동 경험을 쌓았습니다.

## 6. 광주대학교 캠퍼스 가이드 AI - GuBot

**팀 프로젝트 | 2024.11 ~ 2025.06**

> 🧑‍💻 **Claude Code 미사용**

### 프로젝트 소개

광주대학교 학생들에게 학교 생활에 필요한 정보를 제공하는
AI 기반 캠퍼스 도우미 서비스입니다.

학생이 질문을 입력하면 광주대학교의 다양한 정보를 기반으로
답변을 제공하며, 학점 계산 등의 기능을 통해 학생들의 학교생활을 지원하도록 개발했습니다.

### 담당 업무

* 외부 API 연동 및 데이터 통신
* AI 관련 기능 구현 지원
* 서비스 기능 구현
* 서버 관리 지원
* Spring Boot 기반 백엔드 개발

### Tech Stack

* Spring Boot
* React
* Python
* LLM
* Hugging Face

### 주요 기능

* 학교 관련 정보 질의응답
* AI 기반 정보 제공
* 학점 계산 기능
* 학교 생활 관련 편의 기능

### 프로젝트 경험

AI 모델과 웹 서비스 사이의 데이터 흐름을 이해하고
Spring Boot를 활용하여 API 및 서비스 기능을 구현했습니다.

### Repository

https://github.com/rmflsdl4/PortfolioProject.git

## 7. AI 건물 균열 검사

**팀 프로젝트 | 2023.09 ~ 2023.11**

> 🧑‍💻 **Claude Code 미사용**

🏆 **한전KDN 2023 빛가람 에너지밸리 소프트웨어 작품 경진대회 대상**

### 프로젝트 소개

건물 사진을 분석하여 균열의 종류를 확인하고
전문가의 의견을 확인할 수 있도록 제작한 AI 기반 웹 서비스입니다.

Node.js를 기반으로 웹 서버를 구축했으며,
TensorFlow를 활용하여 건물 균열을 분석하는 기능을 구현했습니다.

### 담당 업무

* Git을 이용한 프로젝트 버전 관리
* JavaScript 기반 웹 기능 구현
* 전문가 관련 기능 구현
* 관리자 기능 구현
* 회원가입 및 로그인 기능 구현
* 백엔드 개발

### Tech Stack

* HTML
* JavaScript
* Node.js
* TensorFlow
* AWS
* Git

### 프로젝트 성과

한전KDN 2023 빛가람 에너지밸리
소프트웨어 작품 경진대회에서 **대상**을 수상했습니다.

### Repository

https://github.com/rmflsdl4/ProjectSinerva

## 8. 영화 정보 사이트

**개인 프로젝트 → 팀 프로젝트 | 대학교 2~3학년**

> 🧑‍💻 **Claude Code 미사용**

### 프로젝트 소개

영화 정보를 제공하고 사용자가 원하는 영화를 검색할 수 있는
영화 정보 웹 사이트를 개발했습니다.

### 담당 업무

* 웹 페이지 디자인
* Oracle 데이터베이스 설계
* 영화 검색 기능 구현
* 영화 추천 기능 구현
* 좋아요 기능 구현
* 댓글 CRUD 구현
* 영화 데이터 처리

### Tech Stack

* HTML
* JavaScript
* PHP
* Oracle
* Apache

### 주요 경험

Oracle 데이터베이스를 직접 설계하고
PHP와 Oracle을 연동하여 영화 검색 및 사용자 기능을 구현했습니다.

웹 서비스의 프론트엔드부터 데이터베이스까지
전체적인 서비스 개발 과정을 경험했습니다.

### Repository

https://github.com/Wjfjs/MovieWebSite

## 9. 빅데이터를 활용한 범죄 발생 통계 분석

**개인 프로젝트**

> 🧑‍💻 **Claude Code 미사용**

### 프로젝트 소개

연간 범죄 데이터를 수집하고 분석하여
지역별 범죄 발생 분포를 시각화하는 데이터 분석 프로젝트입니다.

범죄 데이터를 분석하고 지도에 범죄 발생 밀집 지역을 표시하여
지역별 범죄 위험도를 확인할 수 있도록 구현했습니다.

### 담당 업무

* 범죄 데이터 수집
* 데이터 전처리 및 분석
* 통계 분석
* 그래프 제작
* WMS를 활용한 지도 데이터 표시
* 범죄 분포 시각화

### Tech Stack

* Python
* Jupyter Notebook
* WMS

### Repository

https://github.com/Wjfjs/bigData

## 10. YOLOv8 기반 교통 관리 시스템

**팀 프로젝트**

> 🧑‍💻 **Claude Code 미사용**

### 프로젝트 소개

도로의 차량을 실시간으로 감지하여
교통량에 따라 신호를 자동으로 변경하고
불필요한 교통 체증을 줄이는 것을 목표로 한 교통 관리 시스템입니다.

### 담당 업무

* 차량 객체 인식 기능 구현
* 객체 학습
* 학습 데이터 및 파일 관리
* 객체 인식 결과 처리

### Tech Stack

* Python
* HTML
* JavaScript
* Node.js
* YOLOv8

### 주요 경험

YOLOv8을 활용하여 차량 객체를 학습하고
영상에서 차량을 인식하는 기능을 구현했습니다.

AI 모델의 학습부터 웹 서비스와의 연동까지
AI 기반 서비스 개발 과정을 경험했습니다.

### Repository

https://github.com/Wjfjs/Capstone

---

# 📈 Development Experience

제가 경험한 프로젝트를 통해 다음과 같은 개발 경험을 쌓았습니다.

### Backend

* Spring Boot 기반 REST API 개발
* Node.js 기반 서버 개발
* C# / .NET 기반 Windows 프로그램 개발 (WinForms, WPF)
* 외부 API 연동
* 서버와 클라이언트 간 데이터 통신
* 데이터베이스 설계 및 연동

### Database

* PostgreSQL / pgvector
* Oracle
* MySQL
* SQL 작성 및 데이터 처리

### AI / LLM

* TensorFlow
* YOLOv8
* Hugging Face
* LLM / Ollama
* RAG
* Embedding / 벡터 검색 (pgvector)
* LLM의 잘못된 답변을 줄이는 구조 설계 (코드와 LLM의 역할 분리)

### Test / Quality

* TDD (Red → Green → Refactor)
* 단위 · 슬라이스 · 통합 테스트
* Playwright 기반 브라우저 E2E 테스트
* GitHub Actions를 이용한 CI / 릴리스 자동화
* 설계 문서와 변경 이력 관리

### AI 코딩 도구 활용

* ChatGPT(무료 버전)로 프로젝트를 시작하고 기본 구조 구성
* Claude Code로 기능 확장, 개선, 테스트 작성
* `CLAUDE.md`로 작업 원칙(TDD, 문서 동기화)을 정해 Claude Code를 운영
* 설계 문서 · 테스트 · CI로 AI가 만든 결과물을 검증

### Collaboration

* Git / GitHub (브랜치, Pull Request)
* SVN
* 팀 프로젝트 협업 경험
* 실제 서비스 개발 경험

---

# 🎯 Currently Learning

현재는 **Spring Boot 기반 백엔드 개발과 AI 기술의 결합**, 그리고 **AI 코딩 도구를 활용한 검증 가능한 개발 방식**에 관심을 가지고 학습하고 있습니다.

* Spring Boot
* REST API
* LLM / RAG / Ollama
* pgvector 기반 벡터 검색
* TDD와 E2E 테스트
* Claude Code를 활용한 개발 워크플로

앞으로는 백엔드 개발 역량을 기반으로
AI 기술을 실제 서비스에 적용할 수 있는 개발자를 목표로 하고 있습니다.
