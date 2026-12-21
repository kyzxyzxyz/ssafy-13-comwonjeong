# [서비스 이름] — AI 기반 인터랙티브 CS 실험 캠퍼스

> 시뮬레이터로 직접 실험하고, AI 조교·지도교수와 맞춤형 실험 추천이 이해를 이끄는 CS 학습 플랫폼.
> Django 5.2 + DRF, Vue 3 SPA + Bootstrap 5.3 + Axios, Django Channels·Celery, 내부 전용 FastAPI AI 프록시로 구현한다.

SSAFY 13회차 최종 관통 프로젝트 (2인: 최재호 조장 · 최기영) · 기능 동결: **2026-12-20** · 발표 준비 완료: **2026-12-24 오전**

---

## 문서 지도 (v2 — 새 세션은 이 순서로 읽는다)

| 순서 | 문서 | 내용 |
|---|---|---|
| 1 | [`AGENTS.md`](AGENTS.md) | **에이전트 공용 규칙 원천** (절대 규칙, 로컬 격리, Git, v2 기술 규칙, 완료 보고) |
| 2 | [`CLAUDE.md`](CLAUDE.md) | 프로젝트 개요, 팀·작업 방식, DoD, 용어 |
| 3 | [`docs/ownership.md`](docs/ownership.md) | 경로별 담당 (🔒 공용 영역, Django 13앱, Vue 뷰, `ai-proxy/`) |
| 4 | [`docs/handoff-checklist.md`](docs/handoff-checklist.md) | v2 시작 전 체크리스트, 주의사항, 미정 항목 |
| 5 | [`docs/spec/00-overview.md`](docs/spec/00-overview.md) | 프로젝트 요약, 관통 요구사항 대응, 결정 기록(D01~D57), 미결 목록 |
| 6 | [`docs/spec/01-scope.md`](docs/spec/01-scope.md) | 연구동·시설, 요구사항 표(F1301~F1319·NF1301~NF1311), 추천·실데이터·범위 축소 순서 |
| 7 | [`docs/spec/02-architecture.md`](docs/spec/02-architecture.md) | v2 시스템 아키텍처, 저장소 구조, 로컬 worktree 격리, ADR |
| 8 | [`docs/spec/03-database.md`](docs/spec/03-database.md) | Django 13앱·모델 대응표, DB 스키마, Redis 키 |
| 9 | [`docs/spec/03-database-erd.md`](docs/spec/03-database-erd.md) | ERD (Mermaid 테이블 관계도) |
| 10 | [`docs/spec/04-api.md`](docs/spec/04-api.md) | REST(`/api/v1/`), WebSocket(`/ws/`), AI 프록시(내부 전용), Celery 비동기 작업 |
| 11 | [`docs/spec/05-screens.md`](docs/spec/05-screens.md) | 43개 화면 목록 (Vue Router 경로 ↔ API ↔ 담당) |
| 12 | [`docs/spec/06-ai.md`](docs/spec/06-ai.md) | 조교(RAG)·지도교수(에이전트)·D47 AI 프록시 경계·목업 모드·GMS 점검 |
| 13 | [`docs/spec/07-design-guide.md`](docs/spec/07-design-guide.md) | Bootstrap 5.3 + 디자인 토큰(CSS 변수), 시각 언어, 물리적 비유, 3D 규칙 |
| 14 | [`docs/spec/08-performance.md`](docs/spec/08-performance.md) | 성능 목표, k6 부하 테스트, 시연 시나리오 |
| 15 | [`docs/spec/09-conventions.md`](docs/spec/09-conventions.md) | Python(Django)·Vue 3·API·Git·리뷰·DoD 규칙 |
| 16 | [`docs/spec/10-roles-schedule.md`](docs/spec/10-roles-schedule.md) | 역할 분담(A·B), 일정(12/11~12/24), 제출 산출물 |
| 17 | [`docs/spec/11-experiment-types.md`](docs/spec/11-experiment-types.md) | 실험 타입별 설정 형식 (`docs/openapi/schemas/experiment-types/` 공용 계약) |

- v1 문서 아카이브 (FastAPI 4서비스 + React 19): [`docs/v1/README.md`](docs/v1/README.md) · [`docs/v1/spec/`](docs/v1/spec/) · [`docs/v1/first-session-prompts.md`](docs/v1/first-session-prompts.md)
- v2 명세 초안(최기영): [`docs/planning/v2-spec-draft-giyoung.md`](docs/planning/v2-spec-draft-giyoung.md)
- 디자인 시안: [`docs/design/mockups/`](docs/design/mockups/) · 이미지 프롬프트: [`docs/design/prompts.md`](docs/design/prompts.md)
- 실험 콘텐츠 규칙·템플릿: [`content/CLAUDE.md`](content/CLAUDE.md) · [`content/_template.md`](content/_template.md)
- 작업 일지(사람별): `docs/worklog/jaeho/`, `docs/worklog/giyoung/`

---

## 로컬 실행 안내 (v2)

- 로컬 인프라(Postgres 16 `pgvector`, Redis, Mailpit)는 메인 체크아웃에서 `docker compose up -d`로 머신당 1벌만 공유하고, worktree마다 별도 DB(`campus_<worktree 이름>`)·Redis DB 번호·포트 슬롯을 사용한다([`docs/spec/02-architecture.md`](docs/spec/02-architecture.md)).
- **백엔드 실행 방법**: [`backend/README.md`](backend/README.md) 참고 (`cd backend && uv sync --locked && uv run python -m config.daphne_server -b 0.0.0.0 -p ${BACKEND_PORT:-8000} config.asgi:application`).
- **AI 프록시 실행 방법**: [`ai-proxy/README.md`](ai-proxy/README.md) 참고 (`cd ai-proxy && uv sync --locked && uv run uvicorn app.main:app --host 127.0.0.1 --port ${AI_PROXY_PORT:-8001} --reload`, GMS 연결 점검은 `uv run python -m app.check`).
- **프론트엔드 실행 방법**: F-SHELL Vue 3 뼈대 PR 병합 후 `frontend/README.md`를 참고한다.

---

## 관통 프로젝트 제출 README (발표 전 작성 예정)

> 아래 목차는 최종 제출(GitLab `13-pjt`) 전에 실제 구현 결과·스크린샷·수치로 채운다.

### 1. 팀원 정보 및 업무 분담

#### 1-1. 팀원
| 역할 | 이름 | GitHub | 맡은 일의 성격 |
|---|---|---|---|
| **A (조장)** | 최재호 | [`ho0829-ui`](https://github.com/ho0829-ui) | Django 뼈대·공용 설정·CI, 인증, AI(조교·지도교수·`ai-proxy/`), 실시간(Channels), 골든벨, 관제실, 도서관, 라운지, 배포. 공용 영역 소유 · 모든 PR 최종 승인 · GitLab `13-pjt` 동기화 |
| **B** | 최기영 | [`kyzxyzxyz`](https://github.com/kyzxyzxyz) | Vue 앱 셸·디자인 시스템, 캠퍼스 지도·연구실, 실험·퀴즈, 시뮬레이터 4종, 연구원 단말기, 내 연구실, 학회장·팔로우, **실험 추천(F1301)**, **학습 데이터 500개+(NF1303)** |

#### 1-2. 분담 원칙
1. **기능 단위 풀스택**: 한 기능의 Django 앱(API)과 Vue 화면을 같은 사람이 만든다. 경계에서 생기는 계약 불일치를 줄이기 위해서다.
2. **크리티컬 패스는 A**: 공용 뼈대·인증·AI·실시간·골든벨처럼 다른 기능이 기대는 부분은 조장이 맡는다.
3. **UI 일관성·추천·데이터는 B**: 디자인 토큰·라우터·공용 컴포넌트와 관통 필수 기능인 추천·실데이터 수집은 B가 맡는다.
4. **분담 비율**: 기능 수 기준 A 60 : B 40, 화면 기준 A 23개 : B 20개(총 43개 화면).
5. **에이전트 협업**: 구현은 구현 에이전트, PR 검수는 Claude, 테스트 재검증 후 최재호가 병합한다(자세한 내용은 6절 생성형 AI 활용).

#### 1-3. 기능 ID별 분담
| 기능 ID | 기능 (요구사항) | 앱·화면 | 담당 |
|---|---|---|---|
| F-BASE | 공용 뼈대 | `backend/config/`, `apps/common/`, 13개 앱 구조·마이그레이션, CI, pre-commit, `docker-compose.yml` | A |
| F-AUTH | 회원·인증 (F1306) | `accounts`, S01~S06 | A |
| F-TA | AI 조교 (F1311) | `ai-proxy/`(FastAPI 내부 GMS 프록시), `assistant`, T2, A3, A4 | A |
| F-ADV | 지도교수 (F1312) | `advisor`(SM-2 복습·오개념 과제), T3 | A |
| F-RT | 실시간 공통 (F1307) | `apps.common.ws`, `/ws/campus/`, 커스텀 Daphne 실행기 | A |
| F-GB | CS 골든벨 (F1313) | `goldenbell`, G1~G7, A1 | A |
| F-CTRL | 관제실 (F1317) | `control_room`, S24 | A |
| F-LIB | 도서관 (F1316) | `library`, S21 | A |
| F-LOUNGE | 라운지 커뮤니티 (F1303) | `lounge`, S22, S26, S27 | A |
| F-INFRA | 배포 (F1305) | `infra/`(Terraform), CD | A |
| F-SHELL | Vue 셸·디자인 시스템 (NF1304) | `frontend/` 라우터(43화면)·디자인 토큰·공용 컴포넌트·단말기 프레임, E01~E03 | B |
| F-MAP | 캠퍼스 지도 (F1307·F1308) | `campus`, S10, S11, S25 | B |
| F-LAB | 실험·퀴즈 (F1308~F1310) | `labs`, `quizzes`, S12, S13, S14 | B |
| F-SIM | 시뮬레이터 (F1309) | `cpu_scheduler`, `url_journey`, `db_index`, `hash_table`, `panel` | B |
| F-TERM | 연구원 단말기 (F1314) | T1, T4, T5, T6 | B |
| F-MYLAB | 내 연구실 (F1315) | S20 | B |
| F-CONF | 학회장·팔로우 (F1303) | `conference`(제출·좋아요·검수·`Follow`), S23, S28~S30, A2 | B |
| **F-REC** | **실험 추천 (F1301)** | `recommendations`(4신호 추천·관심사 문답·유사도 재계산·클릭 로그), T7 + S14 추천 위젯 | B |
| **F-DATA** | **학습 데이터 (NF1303)** | `collect_concepts`(위키백과), `collect_videos`(YouTube), `backend/fixtures/` | B |
| F-ADMIN | 관리자 (F1318) | A1·A3·A4 = A / A2 = B | A·B |
| F-CONTENT | 실험 콘텐츠 | 검수: OS·네트워크 = A / DB·자료구조 = B | A·B |
| F-PERF | 성능 (NF1305·NF1306·NF1311) | 백엔드·k6 부하 테스트 = A / 3D·모바일 품질 단계 = B | A·B |

- 경로 단위 소유권은 [`docs/ownership.md`](docs/ownership.md), 일정은 [`docs/spec/10-roles-schedule.md`](docs/spec/10-roles-schedule.md)에 있다.
- 두 사람이 만나는 지점은 API 계약(`drf-spectacular` `/api/schema/`), 실험 설정 형식(`docs/openapi/schemas/experiment-types/`), 공용 UI 컴포넌트·라우터로 고정해 두고 계약부터 합의한 뒤 각자 구현했다.

### 2. 목표 서비스 및 실제 구현 정도

#### 2-1. 목표 서비스
사용자는 **"신입 연구원"** 이 되어 캠퍼스 지도에서 연구동(운영체제·네트워크·DB·자료구조)에 들어가고, 시뮬레이터로 직접 실험하며 CS 개념을 익힌다.
관통 기본 주제(도서)를 **자율 주제(CS 학습)** 로 바꾸어 적용했다: 추천 대상은 "다음에 할 실험", 데이터는 "CS 개념 600개", 커뮤니티는 "연구원 라운지·학회장".

| 목표 | 내용 |
|---|---|
| 직접 실험하며 배우기 | 실험 1개 = 설명 → 예측 퀴즈 → 시뮬레이터 조작 → 결과 확인. CPU 스케줄링·URL 여정·DB 인덱스·해시 테이블 시뮬레이터 |
| AI가 이해를 이끌기 | AI 조교(RAG, 힌트 3단계: 되묻기 → 개념 힌트 → 정답), 지도교수(오답의 오개념을 재현하는 과제 + SM-2 간격 반복 복습) |
| 다음 실험 추천 | 선수 개념·오개념 보강·아이템 기반 협업 필터링·팔로우 활동 4신호 가중합 + 관심사 문답 |
| 함께 배우기 | 라운지(질문·토론·채택), 학회장(실험 설정 공유·좋아요·검수), 연구원 프로필·팔로우, 실시간 CS 골든벨 |

#### 2-2. 구현 현황 요약
> 기준: GitHub `main` `c7025b5`(PR #58), 2026-12-21. 기능 동결(12/20) 이후 시점이며, 발표 전 변경분은 이 표에 반영한다.

| 구분 | 수치 |
|---|---|
| Django 앱 | 13개 (모델이 있는 앱 10개, 테이블 34개 — 3절 ERD) |
| REST API | `/api/v1/` 아래 인증·실험·퀴즈·추천·조교·지도교수·골든벨·라운지·학회장·팔로우·관제실 등 (OpenAPI 문서 `/api/docs/`) |
| 실시간 | WebSocket `/ws/campus/`(접속자), `/ws/golden-bell/{id}/`(골든벨 즉시 채점) |
| AI 프록시 | FastAPI 내부 전용 `ai-proxy/` (GMS 연동·예산 상한·목업 모드·연결 점검 CLI) |
| 프런트 화면 | 라우트 43개 사전 등록, 실제 화면 구현 10개(S02~S06, S13, S14, E01~E03), 나머지는 화면 자리(placeholder) |
| 학습 데이터 | 위키백과 CS 개념 **600개** + 출처 600건 + 선수 개념 관계 970건 (`backend/fixtures/`, `loaddata` 가능) |
| 실험 콘텐츠 | 12개 (운영체제 6 · 네트워크 6, `content/`) |
| 테스트 | 백엔드 pytest 518개 · `ai-proxy` 56개 · 프런트 Vitest 236개, CI 통과 후 병합 |

#### 2-3. 요구사항 번호별 구현 체크표
✅ 완료 · 🟡 부분 구현(백엔드 API 완료·화면 미연결 등) · ⬜ 미구현

**기능적 요구사항**

| 번호 | 요구사항 | 우선순위 | 상태 | 실제 구현 내용 |
|---|---|---|---|---|
| F1301 | 실험 추천 | 필수 | ✅ | `GET /recommendations` 4신호 점수·이유 문구·클릭 기록, 유사도 재계산(#55), 팔로우 신호(#57), S14 결과 화면의 "다음 실험 추천" 위젯(#58). `PUT /me/interests` 관심사 API 완료 · T7 문답 화면과 T1·S26 위젯은 미연결 |
| F1302 | API 활용 | 필수 | ✅ | GMS 생성형 AI(`ai-proxy/`), Google OAuth(PKCE), MediaWiki API(개념 600개 수집). YouTube Data API 수집 명령(`collect_videos`)은 구현했으나 fixture 미적재 |
| F1303 | 연구원 커뮤니티 | 필수 | 🟡 | 라운지 글·댓글·대댓글·좋아요·채택·조회수 API(#44), 학회장 제출·좋아요·검수, 연구원 프로필·팔로우 API(#56). 라운지·학회장 Vue 화면은 미연결 |
| F1304 | RESTful 원칙 | 필수 | ✅ | `/api/v1/` 리소스 복수 명사·끝 슬래시 없음, `http_method_names`로 허용 Method 제한, 표준 상태 코드, `{data, meta}` / `{error: {code, message, details, trace_id}}` 통일, 커서 페이지네이션 |
| F1305 | 서비스 배포 | 선택 | ⬜ | Terraform 준비 브랜치(`feat/F-INFRA-terraform-prep`)만 있고 배포는 아직 하지 않음 |
| F1306 | 회원·인증 | 필수 | ✅ | 이메일 가입·인증, 비밀번호 재설정, Google 로그인, 게스트, JWT + refresh 회전, 요청 제한(#35) + 화면 S02~S06(#53) |
| F1307 | 캠퍼스 지도 | 필수 | 🟡 | 건물 조회 API, 캠퍼스 접속자 WebSocket(#37). 지도 화면(S10)은 v2 셸에 자리만 있음 |
| F1308 | 3D 연구실 | 필수 | ⬜ | `feat/S12-lab-3d` 브랜치 작업 중, `main` 미병합 |
| F1309 | 실험·시뮬레이터 | 필수 | 🟡 | 실험·개념 API(#47), 시뮬레이터 엔진 4종 Vue 이식(#52), S13 실험 화면(단계 흐름·예측 퀴즈·진행 저장·CPU 스케줄링, #54). 나머지 시뮬레이터의 실험 콘텐츠는 미작성 |
| F1310 | 퀴즈·학습 기록 | 필수 | 🟡 | 채점·힌트 단계·진행도·풀이 기록 API(#47), S14 결과 화면(#58). 학습 노선도(T4)는 미구현 |
| F1311 | AI 조교 | 필수 | 🟡 | 콘텐츠 동기화·임베딩, RRF 하이브리드 검색, SSE 채팅, 의미 캐시, 예산 가드(#42, #50). 조교 패널 화면은 자리만 있음 |
| F1312 | 지도교수 | 필수 | 🟡 | SM-2 복습 일정·오개념 과제 배정·조회 API(#49). T3 화면 미연결 |
| F1313 | CS 골든벨 | 필수 | 🟡 | 회차 생성·참가(게스트 포함)·Redis Lua 즉시 채점·Channels 방송·Celery 결과 확정(#36, #40). G1~G7 화면 미연결 |
| F1314 | 연구원 단말기 | 필수 | 🟡 | 단말기 프레임(데스크톱 오버레이/모바일 전체 화면, #51). 메뉴 화면 T1·T4~T6 미구현 |
| F1315 | 내 연구실 | 필수 | 🟡 | `/me/progress`, `/me/attempts`, `/me/submissions`, `/me/following` 등 API. S20 화면 미구현 |
| F1316 | 도서관 | 필수 | ⬜ | `library` 앱 뼈대만 있음 |
| F1317 | 관제실 | 필수 | 🟡 | Redis 기반 지표·캐시 끄기 API(#45). S24 화면 미연결 |
| F1318 | 관리자 | 필수 | 🟡 | 골든벨 회차 관리, 학회 검수, 콘텐츠 동기화, AI 연결 점검 API. A1~A4 화면 미연결 |
| F1319 | 모의 면접장 | 선택 | ⬜ | 공사 중 시설(예정 소개)로 남김 |

**비기능적 요구사항**

| 번호 | 요구사항 | 우선순위 | 상태 | 실제 구현 내용 |
|---|---|---|---|---|
| NF1301 | Git 활용 | 필수 | ✅ | GitHub Flow + Conventional Commits, 기능·화면 ID가 붙은 브랜치, PR(#1~#58) 리뷰 후 병합, GitHub → GitLab `13-pjt` 동기화(8절) |
| NF1302 | API Key 관리 | 필수 | ✅ | Django `python-dotenv`로 `.env`만 읽고 `.env.example`만 커밋, Vue는 공개 값만 `VITE_` 변수, 외부 비밀 키 API는 백엔드가 대신 호출, CI에서 gitleaks 전 브랜치 검사 |
| NF1303 | 학습 데이터 | 필수 | ✅ | 위키백과(CC BY-SA 4.0) 실제 CS 개념 600개 + 출처 URL·라이선스 600건 + 선수 개념 970건, `python manage.py loaddata fixtures/concepts.json fixtures/concept_links.json`(`backend/`에서 실행) |
| NF1304 | 페이지 다양성 | 필수 | 🟡 | URL·라우트 43개 등록, 실제 화면 10개. 커뮤니티 샘플 fixture(`community.json`)는 미포함 |
| NF1305 | 응답 속도 | 필수 | 🟡 | 공개 조회 API 응답 캐시(`apps.common` 공용 캐시, 관제실에서 끄기 가능). 지도·3D 프레임 목표는 화면 미구현으로 미측정 |
| NF1306 | 대규모 동시 접속 | 필수 | 🟡 | Channels Redis 레이어·IP 상한·드레이닝·slow consumer 처리(#37), `loadtest/` k6 스크립트. 수평 확장 시연은 미실시 |
| NF1307 | 인증·남용 방지 | 필수 | ✅ | JWT 회전, 로그인·퀴즈·AI·골든벨·글쓰기 요청 제한, CORS·CSRF, WebSocket Origin 검사, 마크다운 XSS 정화 |
| NF1308 | AI 예산 | 필수 | ✅ | `ai-proxy/` 일일 토큰 예산 상한·사용자 일일 질문 한도·의미 캐시·목업 모드, `/me/ai-usage` |
| NF1309 | 테스트·CI | 필수 | ✅ | 기능마다 정상 + 401/403/400/409 테스트, 린트·포맷·테스트·마이그레이션 검사 CI 통과 후 병합 |
| NF1310 | 상태 처리 | 필수 | 🟡 | 공용 로딩·비어 있음·에러 컴포넌트, AI 목업·예산 초과 배지(E02). 구현된 화면에만 적용 |
| NF1311 | 모바일 3D | 필수 | ⬜ | 3D 연구실 미병합으로 미구현 |

### 3. 데이터베이스 모델링 (ERD)

> 실제 Django 모델(`backend/apps/*/models.py`) 기준이다. 설계 단계의 전체 ERD와 테이블별 컬럼 설명은 [`docs/spec/03-database-erd.md`](docs/spec/03-database-erd.md)·[`docs/spec/03-database.md`](docs/spec/03-database.md)에 있다.

#### 3-1. 설계 원칙
- **DB**: PostgreSQL 16 + `pgvector`(조교 RAG 임베딩·의미 캐시 벡터, HNSW 인덱스). 캐시·요청 제한·골든벨 실시간 상태는 Redis.
- **PK**: 모든 테이블은 `bigint id` 대리 키 + `UniqueConstraint`. 예외 3건만 다르다 — `assistant_conversation.id`(UUID), `interest_profiles.user_id`(OneToOne PK), `labs_experimenttype.key`(문자열 자연 키).
- **공통 컬럼**: 모든 테이블에 `created_at`, `updated_at`(timestamptz, UTC)이 있다(그림에서는 생략).
- **삭제 정책**: 학습 기록이 걸린 실험·문제는 `PROTECT`, 사용자 소유 데이터는 `CASCADE`, 선택 관계(채택 답변·연결 게시글·에이전트 실행 등)는 `SET_NULL`. 게시글·댓글·회원은 `deleted_at` 소프트 삭제.
- **골든벨 문제 스냅샷**: `gb_questions`는 출제 시점의 문제를 복사해 두어, 원본 문제가 바뀌어도 지난 회차 결과가 흔들리지 않는다.

#### 3-2. 전체 관계도 (테이블 34개)
```mermaid
erDiagram
    accounts_user ||--o{ accounts_socialaccount : "Google 연동"
    accounts_user ||--o{ follows : "follower / following"
    accounts_user ||--o| interest_profiles : "관심사 문답"

    campus_building ||--o{ labs_experiment : ""
    campus_building |o--o{ labs_concept : ""
    labs_experimenttype ||--o{ labs_experiment : ""
    labs_concept ||--o{ labs_conceptprerequisite : "concept / prerequisite"
    labs_concept ||--o{ labs_conceptsource : "출처·라이선스"
    labs_concept ||--o{ labs_video : "YouTube"
    labs_experiment ||--o{ labs_experimentconcept : ""
    labs_concept ||--o{ labs_experimentconcept : ""

    labs_experiment ||--o{ quizzes_question : ""
    quizzes_question ||--o{ quizzes_questionconcept : ""
    labs_concept ||--o{ quizzes_questionconcept : ""
    accounts_user ||--o{ quizzes_experimentprogress : ""
    labs_experiment ||--o{ quizzes_experimentprogress : ""
    accounts_user ||--o{ quizzes_quizattempt : ""
    quizzes_question ||--o{ quizzes_quizattempt : ""

    labs_experiment ||--o{ item_similarities : "source / target"
    accounts_user |o--o{ recommendation_logs : ""
    labs_experiment ||--o{ recommendation_logs : "추천 / 출발 실험"

    accounts_user ||--o{ assistant_conversation : ""
    labs_experiment |o--o{ assistant_conversation : ""
    assistant_conversation ||--o{ assistant_message : ""
    accounts_user ||--o{ assistant_message : ""
    labs_experiment |o--o{ assistant_ragchunk : ""
    labs_concept |o--o{ assistant_ragchunk : ""
    labs_experiment ||--o{ assistant_semanticcache : ""

    accounts_user ||--o{ advisor_agentrun : ""
    accounts_user ||--o{ advisor_assignment : ""
    labs_experiment ||--o{ advisor_assignment : ""
    advisor_agentrun |o--o{ advisor_assignment : ""
    accounts_user ||--o{ advisor_reviewschedule : "SM-2"
    labs_concept ||--o{ advisor_reviewschedule : ""

    gb_events ||--o{ gb_questions : "문제 스냅샷"
    gb_events ||--o{ gb_participants : ""
    accounts_user |o--o{ gb_participants : "회원 또는 게스트"
    gb_participants ||--o{ gb_answers : ""

    accounts_user ||--o{ posts : ""
    posts ||--o{ comments : ""
    accounts_user ||--o{ comments : ""
    comments |o--o{ comments : "대댓글"
    comments |o--o| posts : "채택 답변"
    posts ||--o{ post_likes : ""
    accounts_user ||--o{ post_likes : ""

    accounts_user ||--o{ conference_submissions : ""
    labs_experimenttype ||--o{ conference_submissions : ""
    posts |o--o{ conference_submissions : "토론 글"
    conference_submissions ||--o{ submission_likes : ""
    accounts_user ||--o{ submission_likes : ""
```

#### 3-3. 핵심 테이블 (추천·데이터·커뮤니티)
```mermaid
erDiagram
    accounts_user {
        bigint id PK
        string email UK
        string nickname UK
        string role "user / admin"
        timestamptz email_verified_at
        timestamptz deleted_at
    }
    labs_concept {
        bigint id PK
        string slug UK
        string name
        text summary
        bigint building_id FK
        string origin "content / collected"
    }
    labs_conceptsource {
        bigint id PK
        bigint concept_id FK
        string source_url
        string license
        string language
    }
    labs_experiment {
        bigint id PK
        string slug UK
        bigint building_id FK
        string type_id FK
        string title
        json config
        json misconceptions
        bool is_flagship
        smallint difficulty
        string status
    }
    quizzes_quizattempt {
        bigint id PK
        bigint user_id FK
        bigint question_id FK
        string context
        json answer
        bool is_correct
        smallint hint_level
    }
    interest_profiles {
        bigint user_id PK
        json preferred_buildings
        string goal
        string level
        json weights
    }
    item_similarities {
        bigint id PK
        bigint source_experiment_id FK
        bigint target_experiment_id FK
        float score
        timestamptz computed_at
    }
    recommendation_logs {
        bigint id PK
        bigint user_id FK
        bigint experiment_id FK
        bigint source_experiment_id FK
        string context
        smallint rank
        float score
        text reason
        json signals
        timestamptz clicked_at
    }
    follows {
        bigint id PK
        bigint follower_id FK
        bigint following_id FK
    }
    posts {
        bigint id PK
        bigint user_id FK
        string category
        string title
        text body
        json simulator_state
        bigint accepted_comment_id FK
        int view_count
        int like_count
        timestamptz deleted_at
    }
    accounts_user ||--o{ quizzes_quizattempt : ""
    accounts_user ||--o| interest_profiles : ""
    accounts_user ||--o{ recommendation_logs : ""
    accounts_user ||--o{ follows : ""
    accounts_user ||--o{ posts : ""
    labs_concept ||--o{ labs_conceptsource : ""
    labs_experiment ||--o{ item_similarities : ""
    labs_experiment ||--o{ recommendation_logs : ""
```

#### 3-4. 앱별 테이블
| 앱 | 테이블 | 역할 |
|---|---|---|
| `accounts` | `accounts_user`, `accounts_socialaccount` | 회원(이메일 로그인·역할·소프트 삭제), Google 연동 계정 |
| `campus` | `campus_building` | 연구동·시설·공사 부지(지도 슬롯·테마·색) |
| `labs` | `labs_concept`, `labs_conceptprerequisite`, `labs_conceptsource`, `labs_video`, `labs_experimenttype`, `labs_experiment`, `labs_experimentconcept` | 개념 600개와 선수 관계·출처, 강의 영상, 실험 타입(시뮬레이터 설정 스키마)과 실험 |
| `quizzes` | `quizzes_question`, `quizzes_questionconcept`, `quizzes_experimentprogress`, `quizzes_quizattempt` | 예측 퀴즈·오개념 태그, 실험 진행도, 풀이 기록(힌트 단계 포함) |
| `recommendations` | `interest_profiles`, `item_similarities`, `recommendation_logs` | 관심사 문답 결과, 실험 간 유사도(협업 필터링), 추천 노출·클릭 로그 |
| `assistant` | `assistant_conversation`, `assistant_message`, `assistant_ragchunk`, `assistant_semanticcache` | 조교 대화·메시지(토큰·지연 기록), RAG 청크 임베딩, 의미 캐시 |
| `advisor` | `advisor_agentrun`, `advisor_assignment`, `advisor_reviewschedule` | 지도교수 에이전트 실행 기록, 오개념 재현 과제, SM-2 복습 일정 |
| `goldenbell` | `gb_events`, `gb_questions`, `gb_participants`, `gb_answers` | 골든벨 회차, 문제 스냅샷, 참가자(회원·게스트)·최종 순위, 답안 |
| `lounge` | `posts`, `comments`, `post_likes` | 라운지 글(시뮬레이터 상태 첨부·채택), 댓글·대댓글, 좋아요 |
| `conference` | `conference_submissions`, `submission_likes`, `follows` | 학회장 실험 설정 공유·검수, 좋아요, 연구원 팔로우 |

`library`, `control_room`은 별도 테이블 없이 다른 앱 데이터와 Redis 지표를 읽는다.

### 4. 추천 알고리즘 설명 (F1301)
- *(작성 예정 — 선수 개념 0.35 · 오개념 보강 0.30 · 아이템 기반 협업 필터링 0.20 · 팔로우 활동 0.15 가중합, 콜드 스타트·T7 관심사 문답, 노출/클릭 로그 분석)*

### 5. 핵심 기능
- *(작성 예정 — 4대 CS 시뮬레이터, AI 조교·지도교수, 실시간 CS 골든벨, 연구원 커뮤니티(라운지·학회장·팔로우), 도서관·관제실 화면 캡처, F1304 RESTful 설계 및 골든벨 상태 전이 컨트롤러 리소스 예외 근거)*

### 6. 생성형 AI 활용
- *(작성 예정 — 서비스 내 GMS 기반 AI 조교·지도교수 및 `ai-proxy/` 가드 + 개발 과정의 에이전트 협업 방식)*

### 7. 배포 URL
- *(작성 예정 — AWS 배포 URL 또는 로컬 시연 안내, F1305)*

### 8. Git 원칙 · 브랜치 용도 · 커밋 스크린샷 (NF1301)
- *(작성 예정 — GitHub Flow + Conventional Commits, GitHub → GitLab `13-pjt` 조장 매일 동기화(GitLab `main` 직접 push 금지), 브랜치 용도, 커밋 그래프·PR 스크린샷, 트러블슈팅 기록)*

### 9. 단계별 배운 점 · 어려웠던 점 · 느낀 점
- *(작성 예정 — 기획·설계·구현·테스트·배포 단계별 팀원별 회고)*
