# 에이전트 기반 워크플로를 위한 리포지토리 설정

이 프롬프트는 코딩 에이전트인 귀하가 **GitHub 에이전트 기반 워크플로 (gh-aw)**를 사용하도록 리포지토리를 구성하는 방법을 안내합니다.

## 귀하의 작업

다음을 수행하여 이 리포지토리에서 에이전트 기반 워크플로를 사용하도록 구성하세요.

1. gh-aw CLI 확장 프로그램 설치
2. 초기화 명령 실행
3. 변경 사항 커밋 및 푸시

## 1단계: gh-aw CLI 확장 프로그램 설치

gh-aw 리포지토리의 main 브랜치에서 설치 스크립트를 실행합니다.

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

## 2단계: 에이전트 기반 워크플로를 위한 리포지토리 초기화

초기화 명령을 실행합니다.

```bash
gh aw init
```

**수행 내용**:

- `.lock.yml` 파일을 생성된 파일로 표시하도록 `.gitattributes` 구성
- AI 워크플로를 위한 디스패처 에이전트로 `.github/agents/agentic-workflows.agent.md` 생성
- `.vscode/settings.json`에서 VSCode 설정 구성
- `.github/mcp.json`에서 GH-AW MCP 서버 구성 생성
- 설정 지침이 포함된 `.github/workflows/copilot-setup-steps.yml` 생성

**참고**: 명령 실행 중 추가 구성이나 비밀(secrets) 입력을 요청할 수 있습니다. 비밀이 필요한 경우 `gh aw init`이 설정 지침을 제공할 것입니다. 초기 설정 단계에서 비밀을 구성할 필요는 없습니다.

## 3단계: 변경 사항 검토

생성된 파일을 확인합니다.

```bash
git status
```

다음을 포함하여 새로 생성되거나 수정된 파일이 보여야 합니다.

- `.gitattributes`
- `.github/agents/agentic-workflows.agent.md`
- `.vscode/settings.json`
- `.github/mcp.json`

초기화 변경 사항을 커밋합니다.

```bash
git add .
git commit -m "Initialize repository for GitHub Agentic Workflows"
git push
```

기본 브랜치에 브랜치 보호 규칙이 설정되어 있는 경우, 대신 풀 리퀘스트를 생성하고 해당 링크를 보고하세요.

## 문제 해결

### 설치 실패

- **증상**: `gh aw version` 실행 시 "unknown command" 표시
- **해결책**: `gh --version`으로 GitHub CLI 설치를 확인한 후 설치 스크립트 재실행

### 인증 누락

- **증상**: GitHub API 속도 제한 또는 인증 오류
- **해결책**: `gh auth status`로 GitHub CLI 인증 상태 확인

### 권한 오류

- **증상**: 설치 디렉토리에 쓸 수 없음
- **해결책**: `~/.local/share/gh/extensions`에 쓰기 권한이 있는지 확인하거나 적절한 권한으로 실행

## 다음 단계는?

성공적으로 초기화한 후 사용자는 다음을 수행할 수 있습니다.

- **다른 리포지토리에서 워크플로 추가**: `gh aw add githubnext/agentics`
- **새 워크플로 생성**: `gh aw new <workflow-name>` 또는 에이전트 사용
- **AI 에이전트 사용**: GitHub Copilot Chat에서 `/agent`를 입력하고 `agentic-workflows` 선택
- **문서 읽기**: `https://github.github.com/gh-aw/` 방문

## 참조

- **설치 스크립트**: `https://raw.githubusercontent.com/github/gh-aw/main/install-gh-aw.sh`
- **문서**: `https://github.github.com/gh-aw/`
- **리포지토리**: `https://github.com/github/gh-aw`
- **상세 설정 가이드**: gh-aw 리포지토리의 `install.md` 참조
