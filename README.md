# 윤희혁 | Backend Developer

안녕하세요. **실무 경험과 AI 기술을 바탕으로 성장하는 백엔드 개발자 윤희혁입니다.**

Java와 Spring Boot를 기반으로 REST API 및 웹 서비스를 개발한 경험이 있으며,
PostgreSQL과 Oracle을 활용한 데이터베이스 설계 및 데이터 처리 경험을 가지고 있습니다.

또한 LLM, RAG, Ollama 등의 기술을 활용하여 AI 서비스를 개발하며
기존 웹 서비스에 AI 기술을 적용하는 것에도 관심을 가지고 있습니다.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Node.js
* REST API

### Database

* PostgreSQL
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

### Tools & Environment

* Git / GitHub
* SVN
* Maven
* AWS
* Jupyter Notebook

---

# 📂 Projects

## 1. 해외 배송 관리 웹 서비스

**팀 프로젝트 | 2025.06 ~ 2025.10**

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

---

## 2. 광주대학교 캠퍼스 가이드 AI - GuBot

**팀 프로젝트 | 2024.11 ~ 2025.06**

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

---

## 3. Discord Movie Bot

**개인 프로젝트 | 2026.08 ~ 진행 중**

### 프로젝트 소개

Discord에서 사용자의 영화 관련 질문을 받아 TMDB 영화 정보와 RAG, Ollama를 활용해 답변을 제공하는 AI 영화 정보 봇입니다.

Java 21과 Spring Boot를 기반으로 백엔드 서버를 구축하고, JDA를 통해 Discord 메시지를 처리합니다. 사용자의 질문에 대해 메모리 기반 Vector Store를 먼저 검색하고, 관련 영화 정보가 없으면 TMDB API에서 영화를 검색하여 정보를 가져옵니다. 검색한 영화 정보는 Embedding으로 변환해 저장하고, 관련 Context를 Ollama의 `llama3.2` 모델에 전달하여 자연어 답변을 생성하도록 구현했습니다.

현재는 메모리 기반 Vector Store를 PostgreSQL과 pgvector를 활용한 영구 저장 및 벡터 검색 구조로 전환하는 작업을 진행하고 있습니다.

### 프로젝트 목표

- Discord 명령어를 통한 영화 정보 질의응답 구현
- TMDB API를 이용한 영화 검색 및 정보 조회
- Embedding 기반 영화 문서 저장 및 유사도 검색
- RAG를 활용한 검색 결과 기반 답변 생성
- Ollama의 `llama3.2` 모델을 이용한 로컬 LLM 연동
- 검색 결과가 없을 때 TMDB API로 전환하는 Fallback 구조 구현
- PostgreSQL과 pgvector를 활용한 벡터 데이터 영구 저장 기반 구축

### 사용 예시

명령어:

```text
!영화 오디세이
```

응답 예시:

```text
🎬 오디세이

개봉일: 2026-08-05
평점: 8.0

줄거리:
영화의 주요 줄거리 및 정보를 제공합니다.
```

※ 응답 내용은 형식을 설명하기 위한 예시입니다.

### 시스템 구조

#### 현재 구현된 RAG 처리 흐름

```text
Discord
   │
   │ !영화 오디세이
   ▼
DiscordBot (JDA)
   │
   ▼
RagService
   │
   ├── 영화 제목 검색
   │       │
   │       ├── 제목 일치
   │       │      └── 영화 Context 생성
   │       │
   │       └── 제목 불일치
   │              ▼
   │         Embedding 검색
   │              │
   │              ├── 유사도 기준 충족
   │              │      └── 영화 Context 생성
   │              │
   │              └── 관련 정보 없음
   │                     ▼
   │                 MovieService
   │                     ▼
   │                  TMDB API
   │                     ▼
   │                 영화 선택
   │                     ▼
   │               Embedding 생성
   │                     ▼
   │               Vector Store 저장
   │                     ▼
   │                Context 생성
   │
   ▼
OllamaService
   │
   ▼
Ollama - llama3.2
   │
   ▼
자연어 답변
   │
   ▼
Discord
```

#### 향후 목표 구조

```text
Discord
   ↓
DiscordBot
   ↓
RagService
   ↓
VectorStoreService
   ├── 영화 제목 검색
   ├── pgvector 기반 유사도 검색
   ├── 영화 문서 저장
   └── 영화 정보 조회
           ↓
   PostgreSQL + pgvector
           ↓
      검색 결과 Context
           ↓
        OllamaService
           ↓
        llama3.2
           ↓
      Discord 답변
```

향후 메모리 기반으로 관리하던 영화 문서와 Embedding을 PostgreSQL에 저장하고, pgvector를 통해 데이터베이스에서 직접 유사도 검색을 수행하도록 개선할 계획입니다. 이를 통해 애플리케이션을 재시작한 뒤에도 영화 데이터와 Embedding을 유지할 수 있도록 하는 것이 목표입니다.

### RAG 처리 과정

#### 1. 영화 제목 검색

사용자의 질문에서 영화 제목을 확인하고, Vector Store에 저장된 영화 제목과 비교합니다.

```text
사용자 질문
    ↓
영화 제목 정규화
    ↓
저장된 영화 제목과 비교
    ↓
제목 일치 결과 확인
```

영화 제목 검색에서는 공백 및 대소문자 차이를 정규화하여 비교합니다. 제목이 일치하는 영화가 있으면 해당 영화 정보를 우선적으로 사용하고, 일치하는 결과가 없으면 Embedding 기반 검색을 수행합니다.

#### 2. 사용자 질문 Embedding

제목 검색으로 적절한 결과를 찾지 못하면 Embedding 모델을 이용해 사용자 질문을 벡터로 변환합니다.

```text
"우주를 배경으로 한 SF 영화"
              ↓
          Embedding
              ↓
    [0.12, -0.34, 0.56, ...]
```

Embedding은 질문의 의미를 벡터로 표현하여 저장된 영화 정보와 의미적 유사도를 비교하는 데 활용합니다.

#### 3. Vector Store 검색

질문 Embedding과 저장된 영화 Embedding 사이의 Cosine Similarity를 계산합니다.

```text
사용자 질문
    ↓
Embedding 생성
    ↓
Cosine Similarity 계산
    ↓
저장된 영화 벡터와 비교
    ↓
유사도 기준 적용
    ↓
관련 영화 정보 반환
```

현재는 애플리케이션 메모리에서 유사도를 계산합니다. 향후 pgvector를 적용하면 데이터베이스에서 벡터 검색을 수행하도록 전환할 계획입니다.

### 유사도 임계값 개선

초기에는 유사도 임계값을 `0.60`으로 설정했지만, 테스트 과정에서 질문과 직접적인 관련이 없는 영화가 검색 결과로 선택되는 문제가 발생했습니다.

예를 들어 Vector Store에 `오디세이` 정보가 저장되어 있을 때 `인셉션`을 검색해도 유사도가 약 `0.65`로 계산되어 기존 영화 정보가 잘못 사용되는 현상이 있었습니다.

초기 검색 결과:

```text
질문: 인셉션
    ↓
Vector Store 검색
    ↓
오디세이 similarity ≈ 0.659
    ↓
기준값 0.60 이상
    ↓
관련 영화로 잘못 판단
```

이 문제를 줄이기 위해 임계값을 `0.80`으로 변경했습니다.

```java
private static final double SIMILARITY_THRESHOLD = 0.80;
```

변경 후에는 유사도가 기준보다 낮은 검색 결과를 관련 정보로 사용하지 않고, TMDB API 검색으로 전환하도록 구성했습니다.

```text
사용자 질문
    ↓
영화 제목 검색
    ├── 제목 일치 → 해당 영화 정보 사용
    │
    └── 제목 불일치
            ↓
       Embedding 검색
            ↓
      Similarity >= 0.80?
            ├── YES → 관련 영화 정보 사용
            └── NO  → TMDB 검색
```

이를 통해 가장 유사한 결과를 무조건 사용하는 대신, 설정한 관련성 기준을 충족하는 경우에만 기존 RAG 데이터를 활용하도록 개선했습니다.

※ `0.80`은 프로젝트 테스트를 바탕으로 설정한 임계값이며, 모든 질문에 대한 정확성을 보장하는 절대적인 기준은 아닙니다. 실제 적정값은 데이터와 질문 유형에 따라 달라질 수 있습니다.

### TMDB Fallback 처리

Vector Store에서 적절한 영화 정보를 찾지 못하면 TMDB API를 통해 영화를 검색합니다.

```text
Vector Store 검색
       ↓
관련 영화 없음
       ↓
    TMDB API
       ↓
  영화 검색 결과
       ↓
  적합한 영화 선택
       ↓
   Embedding 생성
       ↓
  Vector Store 저장
       ↓
  영화 Context 생성
       ↓
      Ollama
```

처음 검색하는 영화는 TMDB에서 정보를 가져온 뒤 Embedding을 생성하여 Vector Store에 저장합니다. 이후 동일한 영화 정보가 필요한 요청에서는 저장된 데이터를 재사용할 수 있습니다.

다만 현재 Vector Store는 메모리 기반이므로 애플리케이션을 재시작하면 저장된 데이터가 초기화됩니다. PostgreSQL 기반 영구 저장을 적용해 이러한 한계를 개선할 계획입니다.

### Ollama 기반 답변 생성

검색된 영화 정보를 Context로 구성하고, 사용자 질문과 함께 Ollama의 `llama3.2` 모델에 전달합니다.

```text
검색된 영화 정보
       ↓
  영화 Context 생성
       ↓
    OllamaService
       ↓
      Ollama
       ↓
     llama3.2
       ↓
    자연어 답변
       ↓
      Discord
```

이를 통해 LLM이 질문에만 의존해 답변하는 것이 아니라, 검색된 영화 정보를 참고하여 답변을 생성하도록 구성했습니다.

### 주요 기능

- Discord `!영화` 명령어 처리
- JDA 기반 Discord Bot 연동
- TMDB API 영화 검색 및 정보 조회
- 영화 제목 정규화 및 제목 기반 검색
- 질문 및 영화 정보의 Embedding 생성
- Vector Store 기반 문서 저장 및 검색
- Cosine Similarity 기반 유사도 계산 및 정렬
- 유사도 임계값을 이용한 관련성 판단
- 검색 결과가 없을 때 TMDB로 전환하는 Fallback 처리
- RAG 기반 영화 Context 생성
- Ollama와 `llama3.2`를 이용한 답변 생성
- Spring Boot REST API 개발
- Docker 기반 PostgreSQL 및 pgvector 환경 구성
- Spring JDBC와 `JdbcTemplate`을 이용한 DB 연동 기반 구축

### 주요 클래스

| 클래스 | 역할 |
|---|---|
| `DiscordBot` | Discord 메시지 수신, 명령어 처리 및 답변 전송 |
| `RagService` | 제목 검색, 유사도 판단, Fallback 및 RAG 흐름 관리 |
| `MovieService` | TMDB 검색 결과에서 영화 선택, Context 구성 및 영화 정보 저장 처리 |
| `TmdbService` | TMDB API 통신 및 영화 검색 |
| `EmbeddingService` | 사용자 질문과 영화 정보를 벡터로 변환 |
| `VectorStoreService` | 메모리 기반 영화 문서 저장, 제목 검색 및 유사도 검색 |
| `OllamaService` | Ollama를 통한 LLM 답변 생성 |

### PostgreSQL 및 pgvector

Vector Store의 영구 저장을 위해 PostgreSQL 17과 pgvector를 활용한 데이터베이스 환경을 구성하고 있습니다.

#### Docker 기반 데이터베이스 환경

```text
Docker
  └── PostgreSQL 17 + pgvector
          └── moviebot 스키마
                  └── movie_documents 테이블
```

Docker 컨테이너에서 PostgreSQL을 실행하여 로컬 개발 환경을 구성했으며, Spring Boot 애플리케이션에서 JDBC를 통한 데이터베이스 연결을 확인했습니다.

#### 영화 문서 테이블

현재 생성한 `moviebot.movie_documents` 테이블은 다음과 같은 구조입니다.

| 컬럼 | 데이터 타입 | 설명 |
|---|---|---|
| `id` | `BIGSERIAL` | 기본 키 |
| `title` | `VARCHAR(255)` | 영화 제목 |
| `content` | `TEXT` | 영화 정보 및 줄거리 |
| `embedding` | `VECTOR(768)` | 768차원 Embedding 벡터 |
| `created_at` | `TIMESTAMP` | 데이터 생성 시각 |

현재는 메모리 기반 Vector Store를 사용하고 있으며, PostgreSQL 테이블과 애플리케이션의 저장·검색 로직을 연동하여 영화 문서와 Embedding을 영구 저장하는 작업을 진행하고 있습니다.

향후 `JdbcTemplate`을 활용한 데이터 CRUD와 pgvector 기반 유사도 검색을 연결하여 데이터 저장부터 검색까지 데이터베이스 중심으로 처리하는 것이 목표입니다.

### Tech Stack

| 구분 | 기술 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 |
| Discord API | JDA |
| Movie API | TMDB API |
| LLM | Ollama, llama3.2 |
| Embedding | Ollama 기반 Embedding 모델 |
| RAG | Embedding, Vector Store |
| Vector Search | Cosine Similarity, pgvector 전환 진행 중 |
| Database | PostgreSQL 17 |
| Database Access | Spring JDBC, JdbcTemplate |
| HTTP Client | Spring WebClient |
| Container | Docker |
| Build | Maven |
| IDE | VS Code |

### 주요 개발 경험

**1. RAG 검색 흐름 직접 구현**

사용자 질문을 Embedding으로 변환하고, Vector Store에서 관련 영화 정보를 검색한 뒤 검색 결과를 LLM Context로 전달하는 RAG 구조를 구현했습니다.

**2. 검색 품질 개선을 위한 임계값 적용**

테스트 과정에서 관련성이 낮은 영화가 검색되는 문제를 확인하고, Cosine Similarity 임계값을 조정하여 관련 정보가 부족할 때 TMDB 검색으로 전환하도록 개선했습니다.

**3. 외부 API와 Vector Store 연계**

Vector Store에 적절한 정보가 없으면 TMDB API에서 영화를 검색하고, 선택한 영화 정보를 Embedding하여 저장하도록 구성했습니다. 이를 통해 외부 데이터 검색과 내부 검색 데이터를 연결하는 구조를 구현했습니다.

**4. 로컬 LLM 연동**

Ollama의 `llama3.2` 모델을 Spring Boot 서비스와 연동하고, 검색 결과를 Context로 전달하여 영화 관련 자연어 답변을 생성하도록 구현했습니다.

**5. 데이터 영구 저장을 위한 환경 구축**

Docker 기반 PostgreSQL 17과 pgvector 환경을 구성하고, `moviebot` 스키마 및 영화 문서 테이블을 생성했습니다. Spring JDBC를 통한 DB 연결을 확인했으며, 현재 메모리 기반 Vector Store를 데이터베이스 기반 저장·검색 구조로 전환하고 있습니다.

### 향후 개선 계획

- PostgreSQL을 활용한 영화 문서 및 Embedding 영구 저장
- `JdbcTemplate` 기반 영화 데이터 CRUD 구현
- pgvector 기반 데이터베이스 벡터 유사도 검색 적용
- 애플리케이션 재시작 후에도 저장 데이터 유지
- 제목 검색과 벡터 검색의 통합 및 검색 정확도 개선
- 다양한 질문을 활용한 유사도 임계값 검증

### Repository

https://github.com/Wjfjs/movie-bot

---

## 4. AI 건물 균열 검사

**팀 프로젝트 | 2023.09 ~ 2023.11**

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

---

## 5. 영화 정보 사이트

**개인 프로젝트 → 팀 프로젝트 | 대학교 2~3학년**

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

---

## 6. 빅데이터를 활용한 범죄 발생 통계 분석

**개인 프로젝트**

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

---

## 7. YOLOv8 기반 교통 관리 시스템

**팀 프로젝트**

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
* 외부 API 연동
* 서버와 클라이언트 간 데이터 통신
* 데이터베이스 설계 및 연동

### Database

* PostgreSQL
* Oracle
* MySQL
* SQL 작성 및 데이터 처리

### AI / LLM

* TensorFlow
* YOLOv8
* Hugging Face
* LLM
* Ollama
* RAG
* Vector Store

### Collaboration

* Git / GitHub
* SVN
* 팀 프로젝트 협업 경험
* 실제 서비스 개발 경험

---

# 🎯 Currently Learning

현재는 **Spring Boot 기반 백엔드 개발과 AI 기술의 결합**에 관심을 가지고 학습하고 있습니다.

특히 다음 기술을 중심으로 개인 프로젝트를 진행하고 있습니다.

* Spring Boot
* REST API
* LLM
* RAG
* Ollama
* Vector Store
* AI 서비스 개발

앞으로는 백엔드 개발 역량을 기반으로
AI 기술을 실제 서비스에 적용할 수 있는 개발자를 목표로 하고 있습니다.
