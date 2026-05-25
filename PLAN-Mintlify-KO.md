# GitHub Agentic Workflows (gh-aw) 한국어 Mintlify 위키 구축 계획

이 문서는 `gh-aw` 리포지토리의 구조와 철학을 바탕으로, 세련되고 실용적인 한국어 Mintlify 위키를 구축하기 위한 마스터 플랜입니다. 

## 1. 목표 (Objectives)
- **최상의 사용자 경험:** 단순 번역을 넘어, 왜(Why)와 어떻게(How)를 명확히 설명하는 가이드 제공.
- **Workflow 중심 문서화:** `*.yml` (표준 GitHub Actions) 및 `*.md` (Agentic Workflows) 파일들을 철저히 분석하여, 실제 비즈니스 가치 창출로 이어지는 워크플로 템플릿과 가이드 제공.
- **Mintlify 최적화:** `<CardGroup>`, `<Steps>`, `<CodeGroup>` 등의 컴포넌트를 활용하여 시각적으로 아름답고 가독성 높은 구조 설계.

---

## 2. 위키 구조 및 목차 (Table of Contents)

Mintlify의 `mint.json` 기반으로 구축될 위키의 전체 목차 구조입니다. (위치는 `docs/ko/` 내부에 생성됩니다.)

### 🚀 시작하기 (Getting Started)
- **소개 (Introduction):** GitHub Agentic Workflows란 무엇인가? (자연어 Markdown으로 작성하고 Actions로 실행하는 혁신)
- **빠른 시작 (Quick Start):** 5분 만에 첫 AI 에이전트 워크플로 설정하기
- **설치 가이드 (Installation):** CLI 익스텐션(`gh aw`) 설치 및 환경 구성

### 🧠 핵심 개념 (Core Concepts)
- **작동 원리 (How it Works):** Markdown이 `.lock.yml`로 컴파일되고 GitHub Actions에서 실행되는 생명주기
- **보안 및 가드레일 (Security & Guardrails):** 샌드박스, `safe-outputs`, 권한 제어 등 필수 보안 모델
- **AI 엔진 설정 (AI Engines):** Copilot, Claude, Codex 등 다중 엔진 지원 및 설정법

### 🛠️ 워크플로 가이드 (Workflow Guides)
*(이 섹션은 `.github/workflows/` 내의 `*.md` 및 컴파일된 `*.yml` 파일들을 그룹화하여 실무 적용 가이드로 제공합니다.)*

- **1. 이슈 관리 자동화 (Issue Management)**
  - AI 이슈 자동 분류기 (`auto-triage-issues.yml`)
  - 이슈 정리 및 라벨링 에이전트 (`issue-arborist.yml`, `issue-monster.yml`)
- **2. 코드 리뷰 및 품질 (Code Review & Quality)**
  - PR 코드 품질 리뷰어 (`pr-code-quality-reviewer.yml`)
  - 문법 오류 및 린트 몬스터 (`lint-monster.yml`, `daily-syntax-error-quality.yml`)
- **3. 보안 및 컴플라이언스 (Security & Compliance)**
  - 데일리 보안 레드팀 (`daily-security-red-team.yml`)
  - 의존성 및 악성 코드 스캔 (`daily-malicious-code-scan.yml`)
- **4. 모니터링 및 일일 리포트 (Monitoring & Daily Reports)**
  - 일일 팀 상태 및 성과 요약 (`daily-team-status.yml`, `daily-performance-summary.yml`)
  - API 및 토큰 소비 감사 (`agentic-token-audit.yml`)
- **5. 표준 GitHub Actions 워크플로 (Standard CI/CD)**
  - CI 파이프라인 및 테스트 (`ci.yml`, `smoke-*.yml`)

### 🔌 통합 및 확장 (Integrations & MCP)
- **GitHub MCP 서버 연동:** 저장소, 이슈, PR 데이터 접근 전략
- **안전한 출력(Safe Outputs):** API 호출 및 파일 쓰기를 위한 안전한 포맷팅

### 💻 개발자 가이드 (Developer Guide)
- **기여하기 (Contributing):** 로컬 개발 환경 설정 및 `make` 커맨드 (`deps`, `build`, `agent-finish`)
- **명령어 참조 (CLI Reference):** `gh aw compile`, `run`, `mcp list` 등
- **테스트 전략 (Testing):** 단위 테스트 및 통합 테스트 작성법

---

## 3. 마크다운(MDX) 생성 가이드라인

Mintlify의 베스트 프랙티스를 적용하여 모든 페이지는 다음 규칙을 따릅니다:

1. **행동 지향적 제목:** "보안 설정" 대신 "보안 가드레일 구성하기" 사용.
2. **코드 우선(Code-First):** 개념 설명 직후, `<CodeGroup>`을 활용해 복사-붙여넣기 가능한 실제 워크플로(`*.md` 또는 `*.yml`) 스니펫 배치.
3. **진행 단계 명확화:** 3단계 이상의 과정은 반드시 `<Steps>` 컴포넌트 활용.
4. **시각적 계층화:** `<Card>`, `<Warning>`, `<Note>` 등을 사용해 정보의 경중을 구분.
5. **SEO 최적화:** 프론트매터(Frontmatter)에 `description`을 필수로 작성하여 AI 및 검색 엔진 발견성 향상.

---

## 4. 대상 파일 리스트 (Target File List)

위키 구축을 위해 분석 및 한국어화가 완료된 핵심 소스 파일들입니다. 모든 핵심 문서는 리포지토리 내에 `*-ko.md` 형태로도 제공됩니다.

### 📄 주요 가이드 및 문서 (General Docs)
- `README.md` / **`README-ko.md`**: 전체 프로젝트 소개 및 개요
- `DEVGUIDE.md` / **`DEVGUIDE-ko.md`**: 개발자 환경 설정 및 워크플로
- `AGENTS.md` / **`AGENTS-ko.md`**: AI 에이전트 개발 및 PR 가이드라인
- `INSTALL.md` / **`INSTALL-ko.md`**: 설치 프로세스 및 스크립트
- `CREATE.md` / **`CREATE-ko.md`**: 새 워크플로 생성 가이드
- `PACKAGE.md`: 워크플로 패키징 방법
- `DEBUG.md`: 문제 해결 및 디버깅 가이드
- `.github/aw/github-agentic-workflows.md`: 에이전트 워크플로 상세 레퍼런스

### 🤖 핵심 에이전트 워크플로 (Agentic Workflows - `.md`)
*실무 활용도가 높은 워크플로들을 우선적으로 한국어화 완료하였습니다.*

- **이슈 & 커뮤니티 관리**
  - `.github/workflows/auto-triage-issues.md` (**`-ko.md`**): 이슈 자동 분류
  - `.github/workflows/issue-arborist.md`: 이슈 트리 정리
- **코드 리뷰 & 품질 보증**
  - `.github/workflows/pr-code-quality-reviewer.md` (**`-ko.md`**): AI 코드 리뷰어
  - `.github/workflows/lint-monster.md`: 코드 린트 자동화
- **보안 & 취약점 분석**
  - `.github/workflows/daily-security-red-team.md` (**`-ko.md`**): 일일 보안 점검
  - `.github/workflows/daily-malicious-code-scan.md`: 악성 코드 스캐닝
- **리포트 & 인사이트**
  - `.github/workflows/daily-team-status.md` (**`-ko.md`**): 일일 팀 상태 리포트
  - `.github/workflows/agentic-token-audit.md` (**`-ko.md`**): AI 토큰 사용량 감사

### 📋 전체 워크플로 라이브러리 관리 전략
- **자동화된 참조 페이지 생성:** 100개가 넘는 모든 워크플로를 수동으로 작성하는 대신, 각 워크플로의 `description`과 `on` 트리거를 추출하여 '에이전트 사전(Agent Dictionary)' 형태의 인덱스 페이지를 구축합니다.
- **핵심 워크플로 딥다이브:** 사용자가 가장 많이 찾는 상위 20개 워크플로는 상세 사용법과 설정 팁을 포함한 심화 문서를 작성합니다.

---

### ⚙️ 표준 GitHub Actions 워크플로 (`.yml`)
- `.github/workflows/ci.yml`: 통합 빌드 및 테스트 파이프라인
- `.github/workflows/release.yml`: 릴리스 자동화 프로세스
- `.github/workflows/smoke-*.yml`: 스모크 테스트 워크플로 세트

---

## 5. 실행 계획 (Execution Plan)

- [ ] **Phase 1:** 위키 베이스 구조 생성 (`docs/ko/` 디렉토리 구조 및 `.mdx` 플레이스홀더 생성)
- [ ] **Phase 2:** '시작하기' 및 '핵심 개념' 문서 번역 및 고도화
- [ ] **Phase 3:** '워크플로 가이드' 섹션 작성 (저장소 내 `*.md` 및 `*.yml` 워크플로를 테마별로 묶어 작성)
- [ ] **Phase 4:** `mint.json` 업데이트 및 로컬 검증 (`mintlify dev`)
