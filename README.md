# Psik Backend

> **당신을 위한 피부 공식** — 화장품 성분 분석 · AI 피부 분석 · 스킨 다이어리 · 커뮤니티 서비스의 Spring Boot 백엔드

- 서비스: https://psik.kr
- API: https://api.psik.kr (Swagger는 로컬에서만: `http://localhost:8080/swagger-ui/index.html`)
- 프론트엔드 저장소: [Project_Psik_Frontend](https://github.com/ZeroZoa/Project_Psik_Frontend)

<br>

## 목차
1. [주요 기능](#주요-기능)
2. [아키텍처](#아키텍처)
3. [기술 스택](#기술-스택)
4. [프로젝트 구조](#프로젝트-구조)
5. [핵심 설계 결정](#핵심-설계-결정)
6. [트러블슈팅](#트러블슈팅)
7. [테스트 · CI/CD](#테스트--cicd)
8. [로컬 실행](#로컬-실행)
9. [개발 방식: 나와 Claude의 역할](#개발-방식-나와-claude의-역할)
10. [알려진 기술 부채](#알려진-기술-부채)

<br>

## 주요 기능

| 도메인 | 기능 |
|---|---|
| 인증 | 구글·카카오 OAuth2 로그인, JWT Access/Refresh 분리, Refresh Token Rotation |
| 성분 · 제품 | 성분/제품 검색, 피부 고민별 추천 성분, 보유 제품 관리 |
| AI 성분 상담 (RAG) | 성분 DB를 임베딩해 pgvector로 검색 → Gemini가 근거 기반으로 답변 |
| AI 피부 분석 | 얼굴 사진 업로드 → Pub/Sub 비동기 처리 → Gemini Vision으로 점수 4종 + 요약 |
| 스킨 다이어리 | 날짜별 피부 상태 기록, 분석 결과 연동 |
| 커뮤니티 | 게시글/댓글, 좋아요, 조회수, 이미지 첨부 |
| 문의 · 관리자 | 1:1 문의, 성분 등록/수정 및 일괄 임베딩 |

<br>

## 아키텍처

```mermaid
flowchart LR
    U[사용자 브라우저] -->|psik.kr| FH[Firebase Hosting<br/>Flutter Web]
    U -->|api.psik.kr| CF[Cloudflare Worker<br/>프록시]
    CF --> CR[Cloud Run<br/>Spring Boot]
    CR --> SQL[(Cloud SQL<br/>PostgreSQL + pgvector)]
    CR --> GCS[(Cloud Storage<br/>이미지)]
    CR --> GM[Gemini API<br/>임베딩 · RAG · Vision]
    CR -->|발행| PS[Pub/Sub]
    PS -->|push + OIDC| CR
    SCH[Cloud Scheduler] -->|OIDC| CR
    SM[Secret Manager] -.->|환경변수| CR
```

- **요청 기반 과금**: Cloud Run은 요청을 처리하는 동안에만 CPU를 할당(`--cpu-throttling`)한다. 그래서 백그라운드 스레드, `@Scheduled`, pull 구독을 쓰지 않는다. 비동기 처리는 Pub/Sub **push**로, 주기 작업은 **Cloud Scheduler**로 HTTP 요청을 받아 처리한다.
- `/internal/**` 엔드포인트는 Google OIDC 토큰(audience, 서비스 계정)을 검증한 요청만 받는다.

<br>

## 기술 스택

| 분류 | 사용 기술 |
|---|---|
| Language / Framework | Java 21, Spring Boot 3.5, Spring Security 6 |
| 인증 | OAuth2 Client(구글·카카오), jjwt 0.12 |
| 데이터 | Spring Data JPA, QueryDSL 5.1, PostgreSQL 15, pgvector, Flyway |
| AI | Gemini API — 임베딩(768차원), RAG 답변, Vision(structured output) |
| 인프라 | Cloud Run, Cloud SQL, Cloud Storage, Pub/Sub, Cloud Scheduler, Secret Manager, Cloudflare |
| 이미지 | Scrimage(WebP 재인코딩, 분석 전 압축) |
| 문서화 / 테스트 | springdoc-openapi, JUnit 5, Mockito, AssertJ |
| CI/CD | GitHub Actions |

<br>

## 프로젝트 구조

```
src/main/java/com/zerozoa/psik
├── controller/        # 도메인별 REST 컨트롤러
│   ├── admin, auth, chat, community, contents, diary, inquiry, member
├── service/           # 도메인별 비즈니스 로직
│   ├── ai/            # GeminiService, EmbeddingService (여러 도메인 공유)
│   └── storage/       # FileStorageService — GCS(prod) / Local(local)
├── repository/        # JPA + QueryDSL
├── domain/            # 엔티티
├── dto/               # Java record + Bean Validation
└── global/
    ├── config/        # SecurityConfig 등
    ├── exception/     # BusinessException, ErrorCode, GlobalExceptionHandler
    ├── security/      # JWT 필터, OAuth2 핸들러, GcpOidcVerifier
    └── scheduler/     # Cloud Scheduler가 호출하는 내부 작업

docs/
├── architecture.md    # 설계 결정과 그 이유 (Why)
└── claude-tooling.md  # Claude가 쓰는 IntelliJ MCP 도구 상태

.claude/               # Claude Code 하네스 (아래 "개발 방식" 참고)
```

<br>

## 핵심 설계 결정

자세한 내용과 이유는 [docs/architecture.md](docs/architecture.md)에 있다.

### 1. 토큰 저장 전략
- **AccessToken**은 서버에 저장하지 않는다. 프론트는 메모리에만 들고 `Authorization` 헤더로 보낸다.
- **RefreshToken**은 httpOnly 쿠키와 DB에 함께 저장한다. 로그아웃 즉시 무효화, RTR, 탈퇴 시 일괄 삭제가 가능하다.
- 두 토큰은 `typ` 클레임(ACCESS/REFRESH)으로 구분한다. 필터는 ACCESS만 인증하고, 재발급은 REFRESH만 받는다.
- 쿠키는 `SameSite=Lax`를 쓴다. `psik.kr`과 `api.psik.kr`은 같은 사이트라 `None`이 필요 없고, `None`이면 CSRF 보호만 약해진다.

### 2. OAuth2 + STATELESS
세션을 쓰지 않으므로 `OAuth2AuthorizationRequest`를 직접 구현한 쿠키 저장소(`HttpCookieOAuth2AuthorizationRequestRepository`)에 3분간 보관한다.

### 3. AI 피부 분석 — Pub/Sub 비동기
1. 접수: 검증 → GCS 저장 → `PENDING` 저장 → **커밋 후** 메시지 발행. 커밋 전에 발행하면 워커가 행을 못 찾는다.
2. 처리: Pub/Sub가 `POST /internal/pubsub/skin-analysis`로 push한다. Gemini Vision을 `responseSchema`로 호출해 구조화된 결과를 받는다.
3. 멱등성: at-least-once 전달이라 이미 끝난 건은 건너뛰고, 상태는 `PENDING`일 때만 바꾼다.
4. 응답 코드로 재시도를 제어한다: 영구 실패는 204(폐기), 일시 실패만 503(재전달).
5. 안전망: Cloud Scheduler가 5분마다 오래된 `PENDING`을 `FAILED`로 정리한다.

### 4. RAG 성분 상담
성분을 저장할 때 임베딩해 두고, 질문이 오면 pgvector 코사인 유사도로 TOP 5를 찾는다(threshold 0.6). 유사 성분이 없으면 **LLM을 호출하지 않고** 바로 응답해 비용을 줄인다.

### 5. 동시성
- 좋아요 토글: 비관적 락(`SELECT ... FOR UPDATE`)으로 같은 글의 요청을 순서대로 처리한다.
- 조회수·댓글 수: `UPDATE ... SET x = x + 1`로 DB가 계산하게 하고, `@DynamicUpdate`로 다른 컬럼을 덮어쓰지 않는다.
- 되돌릴 수 없는 외부 작업(GCS 삭제, Pub/Sub 발행)은 `AfterCommit`으로 커밋 뒤에 실행한다.

### 6. 그 외
- N+1: 컬렉션에 `@BatchSize(100)`. 페이징과 함께 쓰기 위해 fetch join 대신 선택했다.
- 트랜잭션: 클래스 레벨 `readOnly=true`, 쓰기 메서드만 `@Transactional`.
- 이미지: 업로드 시 WebP로 재인코딩한다(악성 파일 방어 겸).
- 탈퇴: 커뮤니티 글은 Ghost User로 익명화한 뒤 회원을 삭제한다.

<br>

## 트러블슈팅

### Cloud Run 비용 약 3배 증가 (2026-09 ~ 11)
- **증상**: Pub/Sub를 도입한 뒤 월 서버 비용이 약 3배로 늘었다.
- **원인**: pull 구독 스트리밍과 `@Scheduled`는 요청이 없을 때도 CPU가 필요하다. 그래서 Cloud Run을 "CPU 항상 할당"으로 바꿨는데, 이러면 상시 1대(min-instances=1)가 24시간 정가로 과금된다. 인스턴스 수는 그대로였고, 과금 방식이 바뀐 것이 원인이었다(리비전 설정과 Monitoring으로 확인).
- **해결**: pull → **push 구독**, `@Scheduled` → **Cloud Scheduler HTTP 호출**로 바꿨다. 요청이 없을 때는 CPU를 쓰지 않는 구조로 되돌리고, `/internal/**`에는 OIDC 검증을 붙였다.
- **재발 방지**: `CLAUDE.md`의 "절대 바꾸지 말 것"에 규칙으로 남겼다.

### 재발급 쿠키 수명 하드코딩
- 로그인 쿠키는 설정값(14일)을 따르는데, 재발급 쿠키만 7일로 하드코딩돼 있었다.
- 웹은 새로고침할 때마다 재발급하므로, 실제로는 7일만 접속하지 않아도 로그아웃됐다.
- 두 쿠키 모두 같은 설정값(`jwt.refresh-token-expiration-ms`)을 쓰도록 바꾸고 테스트를 추가했다.

### 매일 전원 로그아웃되던 토큰 정리 작업
만료 토큰을 정리하는 기준을 `now`로 둬서 유효한 토큰까지 지워지고 있었다. 기준을 `issuedAt < now − refresh 유효기간`으로 고쳤다.

<br>

## 테스트 · CI/CD

- **테스트**: JUnit 5 + Mockito, 17개 테스트 클래스. 우선순위는 인증/토큰 → 트랜잭션이 얽힌 로직(탈퇴, RAG, 피부 분석) → 단순 CRUD 순이다.
- **브랜치 전략**: `develop` → PR → `main`

| 워크플로 | 트리거 | 내용 |
|---|---|---|
| `backend-ci.yml` | `develop` push, PR | JDK 21로 `./gradlew build` (테스트 포함) |
| `backend-deploy.yml` | `main` push | Docker 이미지 빌드 → Artifact Registry push → Cloud Run 배포 (Secret Manager 값을 환경변수로 주입) |

<br>

## 로컬 실행

```bash
# 1. .env 작성 (DB_URL, DB_USERNAME, DB_PASSWORD, JWT_*, KAKAO_*, GOOGLE_*, GEMINI_API_KEY)
# 2. PostgreSQL + pgvector 실행 (비밀번호는 .env의 DB_PASSWORD를 읽음)
docker compose up -d

# 3. 서버 실행 (기본 profile = local, 이미지는 로컬 파일로 저장)
./gradlew bootRun

# CI와 같은 검증
CI=true ./gradlew clean build
```

<br>

## 개발 방식: 나와 Claude의 역할

이 프로젝트는 1인 개발 프로젝트다. **Claude Code**를 페어 프로그래머·리뷰어로 쓰되, 결정과 반영은 사람이 한다는 원칙을 하네스(설정·훅·에이전트·명령)로 강제한다.

### 역할 분담

| | 나 (노승준) | Claude |
|---|---|---|
| 기획 · 설계 | 기능 정의, 설계 방향 결정, 최종 선택 | 구현안 2개 비교, 트레이드오프 정리 |
| 구현 | 코드 작성, Claude 제안 리뷰 후 반영 | 수정 전/후 스니펫 제안. **"이번엔 네가 수정해"라고 할 때만** 직접 수정 |
| 리뷰 | 최종 승인 | 전용 리뷰 에이전트로 체크리스트 점검 |
| 운영 · 디버깅 | 배포, 콘솔 설정, 원인 판단 | 로그·리비전 설정 조회, 원인 후보 분석 |
| git | add / commit / push / merge 전부 직접 | 커밋 메시지 초안만 제공 |

### 하네스 구성

```
.claude/
├── settings.json              # 권한 + 훅
├── agents/psik-reviewer.md    # 코드 리뷰 전담 서브에이전트
└── commands/                  # 반복 작업용 슬래시 명령
    ├── psik-feature.md
    ├── psik-auth-check.md
    └── psik-deploy.md
CLAUDE.md                      # 작업 규칙, 컨벤션, "절대 바꾸지 말 것"
docs/architecture.md           # 설계 결정의 이유 — 수정 전에 읽게 함
docs/claude-tooling.md         # IntelliJ MCP 도구 상태
```

#### 1. `CLAUDE.md` — 프로젝트 규칙
- **작업 규칙**: 직접 수정 금지(스니펫만 제공), git은 사용자만, 범위 밖 리팩터링 금지.
- **코드 컨벤션**: 예외는 `BusinessException(ErrorCode)`만, 응답 래퍼 금지, 서비스 트랜잭션 패턴, 로그 형식.
- **절대 바꾸지 말 것**: 실제 장애나 비용 문제를 겪고 정한 규칙들이다. 예: `/internal/**`은 반드시 OIDC 검증, `@Scheduled`·pull 구독 재도입 금지, `markFailed`의 `REQUIRES_NEW`, 좋아요 비관적 락.
- 설계를 바꿀 때나 기술 부채가 생길 때는 `CLAUDE.md` / `architecture.md`를 함께 갱신한다.

#### 2. `settings.json` — 권한
| 구분 | 대상 | 이유 |
|---|---|---|
| allow | `git status/diff/log`, `./gradlew build/test`, `gcloud logging read` | 읽기와 검증은 묻지 않고 실행 |
| ask | `Edit`, `Write`, `git add`, `git commit` | 파일 수정은 매번 사람이 승인 |
| deny | `.env`·DB 데이터 읽기, `git push`, `rm -rf`, `gcloud run deploy`, `gcloud sql`, `gcloud secrets` | 비밀값 노출, 배포, 운영 DB 변경을 원천 차단 |

`disableBypassPermissionsMode`로 권한 확인을 건너뛰는 모드도 막았다.

#### 3. Hook — 수정 직후 자동 컴파일
```json
"PostToolUse": [{ "matcher": "Edit|Write",
  "hooks": [{ "type": "command",
    "command": "cd \"$CLAUDE_PROJECT_DIR\" && ./gradlew compileJava -q || exit 2" }] }]
```
Claude가 파일을 수정할 때마다 컴파일한다. 실패하면 `exit 2`로 에러를 Claude에게 돌려줘서, 깨진 코드를 남긴 채 다음 단계로 넘어가지 못하게 한다.

#### 4. 서브에이전트 — `psik-backend-reviewer`
읽기 도구(Read, Grep, Glob, Bash)만 가진 리뷰 전용 에이전트다. 트랜잭션 경계, N+1, unique 제약 동시성, 외부 API 실패 시 자원 정리, 입력 검증을 점검한다. 지적은 근거 수준에 따라 `CONFIRMED` / `PLAUSIBLE`로 나누고 코드는 수정하지 않는다.

#### 5. 슬래시 명령
| 명령 | 내용 |
|---|---|
| `/psik-feature` | 기획 → 설계(2안 비교) → 테스트 먼저 → 구현 → 셀프 리뷰. 단계마다 멈추고 승인을 기다린다 |
| `/psik-auth-check` | 인증 구현이 `architecture.md`의 설계와 일치하는지, 토큰이 URL·로그에 새지 않는지 점검 |
| `/psik-deploy` | develop → main 미반영 커밋 확인, 병합은 사용자가, 이후 CI 상태와 헬스체크 확인 |

#### 6. MCP
IntelliJ MCP로 IDE 인스펙션(`get_file_problems`)과 코드 검색을 쓴다. 도구마다 동작 여부를 `docs/claude-tooling.md`에 기록하고, 실패하면 grep 등 기본 도구로 대체한다. 최종 검증은 항상 `./gradlew build`로 한다.

<br>

## 알려진 기술 부채

1. 피부 분석 워커의 멱등성 체크와 상태 변경이 별도 트랜잭션 → CAS(`UPDATE ... WHERE status='PENDING'`) 필요
2. `EmbeddingService` WebClient 타임아웃 없음
3. `/api/chat` 요청 빈도 제한 없음
4. `AdminService.embedAll()` 동기 순차 처리
5. 공개 페이징 API의 size 상한 없음

전체 목록과 배경은 [docs/architecture.md](docs/architecture.md#알려진-기술-부채-취업시즌-이후) 참고.
