<!--

안녕하세요, 에이전트 동료 여러분! GitHub 에이전트 기반 워크플로(Actions + 에이전트 + 안전장치)에 오신 것을 환영합니다.
이 도구를 시작하는 데 도움이 되는 몇 가지 포인터는 다음과 같습니다.

- 새 워크플로 생성: https://raw.githubusercontent.com/github/gh-aw/main/create.md
- 설치: https://raw.githubusercontent.com/github/gh-aw/main/install.md
- 워크플로 리포지토리 패키징: https://raw.githubusercontent.com/github/gh-aw/main/package.md
- 참조: https://raw.githubusercontent.com/github/gh-aw/main/.github/aw/github-agentic-workflows.md

-->

# GitHub 에이전트 기반 워크플로 (GitHub Agentic Workflows)

자연어 마크다운으로 에이전트 기반 워크플로를 작성하고 GitHub Actions에서 실행하세요.

> [!NOTE]
> **0.68.4에서 0.71.3 사이의 릴리스는 사용이 중단됩니다.** 해당 버전들에 결제(billing)에 영향을 주는 버그가 발견되었습니다. 이 버전을 사용 중이라면 가능한 한 빨리 최신 릴리스로 업그레이드해 주세요.

## 목차

- [빠른 시작](#빠른-시작)
- [개요](#개요)
- [가드레일 (안전장치)](#가드레일)
- [문서](#문서)
- [자주 묻는 질문 (FAQ)](#faq)
- [기여하기](#기여하기)
- [커뮤니티 기여](#-커뮤니티-기여)
- [피드백 공유](#피드백-공유)
- [Peli의 에이전트 팩토리](#pelis-agent-factory)
- [관련 프로젝트](#관련-프로젝트)

## 빠른 시작

첫 번째 에이전트 기반 워크플로를 실행할 준비가 되셨나요? 단계별 [빠른 시작 가이드](https://github.github.com/gh-aw/setup/quick-start/)를 따라 확장 프로그램을 설치하고, 샘플 워크플로를 추가한 다음 작동하는 모습을 확인해 보세요.

## 개요

에이전트 기반 워크플로의 배후 개념을 배우고, 사용 가능한 워크플로 유형을 탐색하며, AI가 리포지토리 작업을 어떻게 자동화할 수 있는지 이해해 보세요. [작동 원리](https://github.github.com/gh-aw/introduction/how-they-work/)를 참조하세요.
GitHub Copilot, Claude (Anthropic), Codex (OpenAI), Gemini (Google)를 지원합니다. 이미 보유하고 있는 AI 계정을 선택하여 사용하세요.

## 가드레일 (Guardrails)

가드레일, 안전 및 보안은 GitHub 에이전트 기반 워크플로의 근간입니다. 워크플로는 기본적으로 읽기 전용 권한으로 실행되며, 쓰기 작업은 검증된 `safe-outputs`를 통해서만 허용됩니다. 이 시스템은 샌드박스 실행, 입력 정화, 네트워크 격리, 공급망 보안(SHA 고정 종속성), 도구 허용 목록(Allow-listing), 컴파일 타임 검증 등 다층적인 보호 체계를 구현합니다. 액세스는 팀 구성원으로만 제한할 수 있으며, 중요한 작업에는 사람의 승인 단계(Human approval gates)를 두어 AI 에이전트가 통제된 경계 내에서 안전하게 작동하도록 보장합니다. 위협 모델링, 구현 가이드라인 및 모범 사례에 대한 자세한 내용은 [보안 아키텍처](https://github.github.com/gh-aw/introduction/architecture/)를 참조하세요.

리포지토리에서 에이전트 기반 워크플로를 사용하는 것은 보안 고려 사항에 대한 세심한 주의와 신중한 인간의 감독이 필요하며, 그럼에도 불구하고 문제가 발생할 수 있습니다. 주의해서 사용하시기 바라며, 모든 위험은 사용자의 책임입니다.

## 문서

전체 문서, 예제 및 가이드는 [문서](https://github.github.com/gh-aw/)를 참조하세요. 에이전트인 경우 [llms.txt](https://github.github.com/gh-aw/llms.txt) 또는 전체 말뭉치 [llms-full.txt](https://github.github.com/gh-aw/llms-full.txt)를 다운로드하세요.

0.68.4에서 0.71.3 사이의 버전을 실행 중인 경우, 결제에 영향을 주는 버그로 인해 업그레이드를 강력히 권장합니다.

## 기여하기

개발 설정 및 기여 가이드라인은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

### 커스텀 Go 린터 (Linters)

리포지토리 커스텀 린터를 빌드하고 테스트하려면:

- `go test ./pkg/linters/<linter-name>/...`
- `go build ./cmd/linters`
- `make golint-custom`

`make golint-custom`은 `cmd/linters`를 빌드하고 커스텀 분석기를 `./cmd/...` 및 `./pkg/...`에 대해 실행합니다.

## 🌍 커뮤니티 기여

<details>
<summary>이 프로젝트에서 해결된 이슈 보고를 해주신 커뮤니티 구성원들께 감사드립니다! 이 목록은 자동으로 업데이트되며 모든 기여 내용을 반영합니다.</summary>

(기여 내역은 영문 이름을 유지합니다)
- @abillingsley: [#23736](https://github.com/github/gh-aw/issues/23736)
- @adamhenson: [#25345](https://github.com/github/gh-aw/issues/25345), [#24282](https://github.com/github/gh-aw/issues/24282)
... (생략)
- @zkoppert: [#27741](https://github.com/github/gh-aw/issues/27741)

</details>

### ⚠️ 검토가 필요한 기여 후보

다음 커뮤니티 이슈들은 이 기간 동안 종료되었으나 특정 머지된 PR과 자동으로 연결되지 않았습니다. 기여로 인정되어야 하는지 확인해 주세요.

- **@askpaisa** ([#28389](https://github.com/github/gh-aw/issues/28389)) — 2026-04-25 종료, 확인된 PR 연결 없음
- **@arthurfvives** ([#32974](https://github.com/github/gh-aw/issues/32974)) — 2026-05-22 종료, 확인된 PR 연결 없음

## 피드백 공유

GitHub 에이전트 기반 워크플로에 대한 여러분의 피드백을 기다립니다!

- [커뮤니티 피드백 토론](https://github.com/orgs/community/discussions/186451)
- [GitHub Next Discord](https://gh.io/next-discord)

## Peli의 에이전트 팩토리

에이전트 기반 워크플로의 다양한 활용 사례를 보려면 [Peli의 에이전트 팩토리](https://github.github.com/gh-aw/blog/2026-01-12-welcome-to-pelis-agent-factory/)를 방문하세요.

## 관련 프로젝트

GitHub 에이전트 기반 워크플로는 추가 보안 및 통합 기능을 제공하는 다음 프로젝트들의 지원을 받습니다.

- **[에이전트 워크플로 방화벽 (AWF)](https://github.com/github/gh-aw-firewall)** - AI 에이전트를 위한 네트워크 송신 제어, 안전한 워크플로 실행을 위한 도메인 기반 액세스 제어 및 활동 로깅 제공
- **[MCP 게이트웨이 (MCP Gateway)](https://github.com/github/gh-aw-mcpg)** - 중앙 집중식 액세스 관리를 위해 Model Context Protocol (MCP) 서버 호출을 통합 HTTP 게이트웨이로 라우팅
- **[gh-aw-actions](https://github.com/github/gh-aw-actions)** - 컴파일된 워크플로에서 사용되는 커스텀 GitHub Actions 공통 라이브러리로, MCP 서버 파일 관리와 같은 기능 제공
