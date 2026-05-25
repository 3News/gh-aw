# 에이전트 기반 워크플로 및 기타 작업 생성

이 프롬프트는 코딩 에이전트인 귀하가 리포지토리에서 **GitHub 에이전트 기반 워크플로 (gh-aw)**를 생성, 디버깅, 업데이트하거나 기타 관련 작업을 수행하는 방법을 안내합니다.

## 1단계: GitHub 에이전트 기반 워크플로 CLI 확장 프로그램 설치

다음 명령을 실행하여 `gh aw`가 설치되어 있는지 확인합니다.

```bash
gh aw version
```

설치되어 있다면 다음을 실행하여 최신 버전으로 업그레이드합니다.

```bash
gh extension upgrade aw
```

설치되어 있지 않다면 gh-aw 리포지토리의 main 브랜치에서 설치 스크립트를 실행합니다.

```bash
curl -sL https://raw.githubusercontent.com/github/gh-aw/main/install-gh-aw.sh | bash
```

**수행 내용**: gh-aw 바이너리를 다운로드하여 `~/.local/share/gh/extensions/gh-aw/`에 설치합니다.

**설치 확인**:

```bash
gh aw version
```

버전 정보가 표시되어야 합니다. 오류가 발생하면 다음을 확인하세요.

- GitHub CLI (`gh`)가 설치되어 있고 인증되었는지 확인
- 설치 스크립트가 오류 없이 완료되었는지 확인
- `~/.local/share/gh/extensions` 경로가 PATH에 포함되어 있는지 확인

## 2단계: 워크플로 생성 또는 기타 작업 수행

사용자의 요청에 따라 적절한 프롬프트 파일의 지침을 주의 깊게 따르세요. 작업을 수행하기 전에 해당 프롬프트 파일의 모든 지침을 읽으십시오.

아래에서 ROOT는 이 파일을 찾은 위치입니다. 예를 들어:

- 이 파일이 `https://raw.githubusercontent.com/github/gh-aw/main/create.md`에 있다면 ROOT는 `https://raw.githubusercontent.com/github/gh-aw/main`입니다.
- 이 파일이 `https://raw.githubusercontent.com/github/gh-aw/v0.35.1/create.md`에 있다면 ROOT는 `https://github.com/github/gh-aw/v0.35.1/main`입니다.

요청받을 수 있는 일반적인 작업과 해당 프롬프트 파일 링크는 다음과 같습니다.

### 새 워크플로 생성

**로드 시점**: 사용자가 처음부터 새 워크플로를 생성하거나, 자동화를 추가하거나, 아직 존재하지 않는 워크플로를 설계하고 싶어 할 때

**프롬프트 파일**: `ROOT/.github/aw/create-agentic-workflow.md`

**활용 사례**:

- "이슈를 분류하는 워크플로를 만들어줘"
- "풀 리퀘스트에 라벨을 붙이는 워크플로가 필요해"
- "주간 조사 자동화를 설계해줘"

### 기존 워크플로 업데이트

**로드 시점**: 사용자가 기존 워크플로를 수정, 개선 또는 리팩토링하고 싶어 할 때

**프롬프트 파일**: `ROOT/.github/aw/update-agentic-workflow.md`

**활용 사례**:

- "issue-classifier 워크플로에 web-fetch 도구를 추가해줘"
- "PR 리뷰어가 이슈 대신 토론(discussions)을 사용하도록 업데이트해줘"
- "weekly-research 워크플로의 프롬프트를 개선해줘"

### 워크플로 디버깅

**로드 시점**: 사용자가 워크플로를 조사, 감사, 디버깅 또는 이해해야 하거나, 문제를 해결하고 로그를 분석하거나 오류를 수정해야 할 때

**프롬프트 파일**: `ROOT/.github/aw/debug-agentic-workflow.md`

**활용 사례**:

- "이 워크플로가 왜 실패하나요?"
- "워크플로 X의 로그를 분석해줘"
- "실행 번호 #12345에서 누락된 도구 호출을 조사해줘"

### 에이전트 기반 워크플로 업그레이드

**로드 시점**: 사용자가 워크플로를 새로운 gh-aw 버전으로 업그레이드하거나 지원 중단(deprecations) 사항을 수정하고 싶어 할 때

**프롬프트 파일**: `ROOT/.github/aw/upgrade-agentic-workflows.md`

**활용 사례**:

- "모든 워크플로를 최신 버전으로 업그레이드해줘"
- "워크플로에서 지원 중단된 필드를 수정해줘"
- "새 릴리스의 파괴적 변경 사항(breaking changes)을 적용해줘"

### 공유 에이전트 기반 워크플로 생성

**로드 시점**: 사용자가 재사용 가능한 워크플로 구성 요소를 생성하거나 MCP 서버를 래핑(wrap)하고 싶어 할 때

**프롬프트 파일**: `ROOT/.github/aw/create-shared-agentic-workflow.md`

**활용 사례**:

- "Notion 연동을 위한 공유 구성 요소를 만들어줘"
- "Slack MCP 서버를 재사용 가능한 구성 요소로 래핑해줘"
- "데이터베이스 쿼리를 위한 공유 워크플로를 설계해줘"

요구 사항을 명확히 하거나 옵션을 논의해야 하고, 대화형 에이전트 채팅 시스템에서 작업 중이라면 사용자에게 직접 물어보세요. 비대화형(non-interactive)으로 실행 중이라면 리포지토리 문맥에 따라 합리적인 가정을 내리십시오.

## 3단계: 변경 사항 검토

변경되거나 생성된 파일을 확인합니다.

```bash
git status
```

워크플로를 생성하는 경우 실제 생성된 파일은 `.github/workflows/` 아래에 있습니다. 최소한 하나의 워크플로 파일과 하나의 잠금(lock) 파일이 있어야 합니다.

- `.github/workflows/<workflow-name>.md`
- `.github/workflows/<workflow-name>.lock.yml`

워크플로를 생성할 때 `.gitattributes` 파일을 확인하여 파일이 존재하고 최소한 다음 줄을 포함하고 있는지 확인하세요.

```text
.github/workflows/*.lock.yml linguist-generated=true merge=ours
```

워크플로 생성 과정에서 `gh aw init`을 실행할 필요는 없습니다. 하지만 이미 실행했다면 다음과 같은 파일들도 보일 수 있습니다.

- `.github/agents/agentic-workflows.agent.md`
- `.vscode/settings.json`
- `.github/mcp.json`
- 기타 여러 구성 파일

기존에 있던 파일들을 제거하지 마되, 리포지토리에 아직 없는 경우라면 추가하지 마세요. 별도의 지시가 없는 한 `.gitattributes` 파일과 워크플로 파일 외의 다른 파일들은 커밋하지 마십시오.

- `.gitattributes`
- `.github/workflows/<workflow-name>.md`
- `.github/workflows/<workflow-name>.lock.yml`

## 4단계: 변경 사항 커밋 및 푸시

변경 사항을 커밋합니다. 예:

```bash
git add .gitattributes .github/workflows/<workflow-name>.md .github/workflows/<workflow-name>.lock.yml
git commit -m "Initialize repository for GitHub Agentic Workflows"
git push
```

기본 브랜치에 브랜치 보호 규칙이 설정되어 있는 경우, 대신 풀 리퀘스트를 생성하고 해당 링크를 보고하세요.

## 문제 해결

일반적인 문제에 대한 해결 방법은 별도의 문제 해결 가이드를 참조하세요.

## 지침

사용자가 귀하와 상호작용할 때:

1. 사용자의 요청에서 **작업 유형을 식별**하세요.
2. **적절한 프롬프트를 가져와서 읽으세요**.
3. 로드된 프롬프트의 **지침을 정확하게 따르세요**.
4. **확신이 서지 않는다면**, 올바른 프롬프트를 결정하기 위해 확인 질문을 하세요.

## 빠른 참조

```bash
# 새 워크플로 생성
gh aw new <workflow-name>

# 워크플로 컴파일
gh aw compile [workflow-name]

# 워크플로 실행 디버깅
gh aw logs [workflow-name]
gh aw audit <run-id>

# 워크플로 업그레이드
gh aw fix --write
gh aw compile --validate
```

## gh-aw의 주요 특징

- **자연어 워크플로**: YAML 프론트매터가 포함된 마크다운으로 워크플로 작성
- **AI 엔진 지원**: Copilot, Claude, Codex 또는 커스텀 엔진
- **MCP 서버 통합**: 도구 사용을 위해 Model Context Protocol 서버에 연결
- **안전한 출력 (Safe Outputs)**: AI와 GitHub API 간의 구조화된 통신
- **엄격 모드 (Strict Mode)**: 보안 우선 검증 및 샌드박싱
- **공유 구성 요소**: 재사용 가능한 워크플로 빌딩 블록
- **리포지토리 메모리**: 에이전트를 위한 지속적인 git 기반 저장소

## 중요 참고 사항

- 워크플로는 GitHub Actions에서 실행되기 전에 `.lock.yml` 파일로 컴파일되어야 합니다.
- 최소 권한 원칙, 명시적 네트워크 액세스, 템플릿 주입 금지 등 보안 모범 사례를 따르세요.
