# GitHub 에이전트 기반 워크플로 (gh-aw) 에이전트 지침

GitHub 에이전트 기반 워크플로(GitHub Agentic Workflows)는 마크다운 파일을 사용하여 자연어로 에이전트 기반 워크플로를 작성하고, 이를 GitHub Actions로 실행하기 위한 Go 기반의 GitHub CLI 확장 프로그램입니다.

## 중요 참고: gh-aw vs GitHub Copilot CLI

**gh-aw**는 마크다운 워크플로를 GitHub Actions로 컴파일하는 GitHub CLI 확장 프로그램(`gh aw`)입니다. 이것은 GitHub Copilot CLI(`copilot` 명령)가 **아닙니다**. 워크플로에서 Copilot CLI를 AI 엔진으로 사용할 수는 있지만, gh-aw 자체는 워크플로 관리 및 컴파일을 위한 별도의 도구입니다.

- 에이전트 기반 워크플로 작업을 하려면 `gh aw` 명령(예: `gh aw compile`, `gh aw run`)을 사용하세요.
- 통합된 `agentic-workflows` 커스텀 에이전트를 호출하려면 GitHub Copilot Chat에서 `/agent`를 사용하세요 (의도 명시: 생성/디버그/업데이트/업그레이드).
- `copilot` CLI 명령은 워크플로 내에서 엔진으로 지정된 경우에만 내부적으로 사용됩니다.

## 중요: 스킬(Skills) 사용 지침

**게으름을 유지하세요(BE LAZY)**: `skills/` 디렉토리의 스킬들은 특정 주제에 대한 상세하고 전문적인 지식을 제공합니다. **해당 전문 지식이 실제로 필요한 경우에만 스킬을 참조하세요**. 스킬을 미리 로드하거나 참조하지 마십시오.

**스킬을 사용해야 하는 경우:**
- 전문 지식이 필요한 특정 기술적 과제에 직면했을 때
- 코드베이스의 특정 측면(예: 콘솔 렌더링, 오류 메시지)에 대한 상세한 가이드가 필요할 때
- 특정 기술 통합(예: GitHub MCP 서버, Copilot CLI) 작업을 할 때

**스킬을 사용하지 말아야 하는 경우:**
- 전문 지식이 필요하지 않은 일반적인 코딩 작업 시
- 정보가 이미 이 AGENTS.md 파일에 있는 경우
- 간단하고 직관적인 변경 작업을 할 때

**사용 가능한 스킬 디렉토리**: `skills/`

각 스킬은 특정 주제에 집중된 가이드를 제공합니다. 모든 것을 미리 로드하지 말고 필요한 경우에만 참조하세요.

## 스킬 최적화 도구(Skill Optimizer) 설정

매일 실행되는 skill-optimizer 워크플로는 다음 위치에 커밋된 설정을 사용합니다.

- `.skill-optimizer/skill-optimizer.json`

최적화 도구 동작(모델, maxTasks, maxIterations, 통과율 목표 등)을 튜닝할 때는 변경 사항을 리뷰할 수 있도록 PR에서 이 파일을 직접 업데이트하세요.

## 필수 요구 사항

### ⚠️ 필수: 항상 풀 리퀘스트를 생성하세요 ⚠️

**🚨 귀하가 GitHub Copilot 코딩 에이전트이고 파일 변경 사항이 있다면, 예외 없이 항상 풀 리퀘스트를 생성해야 합니다.**

**report_progress** 도구를 사용하여 변경 사항을 커밋하고 푸시하세요. 이렇게 하면 풀 리퀘스트가 자동으로 생성되거나 업데이트됩니다.

**커밋되지 않은 파일 변경 사항을 남겨두지 마세요.** 작거나 "명백한" 변경 사항이라도 항상 **report_progress**를 사용하여 PR로 푸시하여 리뷰를 받을 수 있도록 하세요.

### ⚠️ 필수: 커밋 전 및 PR 생성 전 검증 ⚠️

**🚨 2단계 체크포인트 검증 전략 — 예외 없음:**

#### 체크포인트 1 — 첫 번째 유의미한 코드 수정 후

첫 번째 실질적인 코드 변경 직후에 즉시 실행하세요 (마지막까지 기다리지 마세요):

```bash
make build && make fmt   # 컴파일 오류 및 포맷팅 문제를 조기에 발견
```

**체크포인트 1이 중요한 이유:**
- 이후 수정 작업에 더 많은 문맥을 소비하기 전에 컴파일 오류를 확인 가능
- 접근 방식이 근본적으로 잘못된 경우 낭비되는 작업을 방지
- 실행 비용이 저렴(~2초)하며 즉각적인 피드백 제공

#### 체크포인트 2 — 모든 `report_progress` / PR 생성 전

**🚨 다음 명령이 통과하기 전까지는 `report_progress`(PR 생성/업데이트)를 호출하지 마세요:**

```bash
make agent-report-progress  # build + fmt + lint + test-unit — 빠른 PR 게이트
```

그 후 린트(lint) 단계에서 보고된 오류가 0개인지 확인한 뒤 `report_progress`를 호출하세요.

시간적 여유가 있다면 전체 스위트 실행을 권장합니다.

```bash
make agent-finish  # build, test, recompile, fmt, lint 실행 (전체 검증)
```

**체크포인트 2가 중요한 이유:**
- 이 단계를 건너뛰면 **CI가 실패합니다**. 이것은 자동이며 타협할 수 없습니다.
- 포맷팅되지 않은 코드는 다른 모든 작업을 차단하는 즉각적인 CI 실패를 유발합니다.
- 이것은 **하루에 5번의 CI 실패**를 유발한 적이 있습니다 - 6번째가 되지 마세요!
- 포맷팅 확인(`go fmt`)은 엄격하며 비활성화할 수 없습니다.
- 오픈 직후 CI가 실패한 PR은 머지되지 않고 닫히며, 이는 에이전트 세션의 낭비입니다.

**시간이 촉박하여** `make agent-finish`가 너무 오래 걸린다면 전용 빠른 게이트를 사용하세요:
```bash
make agent-report-progress   # build + fmt + lint + test-unit
```

**Go 코드 변경 시 (*.go 파일):**
```bash
make fmt         # 필수 - go fmt로 Go 코드를 포맷팅합니다.
```

**워크플로 변경 시 (*.md 파일):**
```bash
make recompile   # 필수 - 코드 변경 후 모든 워크플로 파일을 재컴파일합니다.
```

**JavaScript 변경 시 (*.cjs 파일):**
```bash
make fmt-cjs     # 필수 - JavaScript가 적절히 포맷팅되었는지 확인합니다.
```

**절대로 .GITIGNORE에 잠금 파일을 추가하지 마세요** - `.lock.yml` 파일은 추적되어야 하는 컴파일된 워크플로입니다.

**스키마(Schema) 변경 후에는 항상 재빌드하세요:**
```bash
make build       # pkg/parser/schemas/의 JSON 스키마 수정 후 gh-aw 재빌드
```
스키마 파일은 `//go:embed` 지시어를 사용하여 바이너리에 임베드되므로, 변경 시 바이너리 재빌드가 필요합니다.

**테스트 파일에는 항상 빌드 태그(Build Tags)를 추가하세요:**

모든 테스트 파일(`*_test.go`)은 파일의 맨 위에 빌드 태그를 **반드시** 가져야 합니다.

```go
//go:build !integration    // 유닛 테스트용 (기본값)

//go:build integration     // 통합 테스트용 (파일명에 "integration"이 포함된 파일)
```

**규칙:**
- 파일명에 "integration"이 포함된 파일은 `//go:build integration` 부여
- 그 외 모든 테스트 파일은 `//go:build !integration` 부여
- 빌드 태그는 파일의 **첫 번째 줄**이어야 하며, 그 뒤에 빈 줄이 와야 합니다.

**모든 테스트 파일에 빌드 태그를 한 번에 추가하려면:**
```bash
./scripts/add-build-tags.sh
```

**테스트 파일 추가 후에는 항상 린터(Linter)를 실행하세요:**

새로운 테스트 파일(`*_test.go`)을 추가할 때, **unused** 린터가 정의되었지만 호출되지 않은 헬퍼 함수를 찾아낼 수 있습니다. 이러한 문제를 조기에 발견하기 위해 테스트 파일 생성 후 항상 린터를 실행하세요.

```bash
make lint        # unused, testifylint, misspell, unconvert 이슈 탐지
```

**테스트 파일에서의 일반적인 린팅 이슈:**

1. **unused**: 정의되었지만 호출되지 않은 헬퍼 함수
   - ❌ 나쁨: `func hasInternalPrefix(key string) bool { ... }`를 정의하고 사용하지 않음
   - ✅ 좋음: 테스트에서 함수를 사용하거나 제거함

2. **testifylint**: 단정문(assertion) 모범 사례
   - 항상 설명적인 단정 메시지를 제공하세요.
   - 반드시 통과해야 하는 설정 단정에는 `require.*`를 사용하세요.
   - 테스트 검증에는 `assert.*`를 사용하세요.
   - `assert.NotNil(t, err)` 대신 `assert.Error(t, err, "msg")` 사용
   - `assert.Nil(t, err)` 대신 `assert.NoError(t, err, "msg")` 사용

**테스트 파일 커밋 전:**
```bash
make agent-finish  # 필수 - 린트를 포함한 전체 검증
```

**올바른 테스트 코드 예시:**
```go
// ✅ 올바름 - 헬퍼 함수 사용
func TestCompile(t *testing.T) {
    compiler := NewCompiler()
    require.NotNil(t, compiler, "컴파일러가 생성되어야 함")
    
    // 정의된 경우 헬퍼 함수 사용
    err := compiler.Compile("test.md")
    assert.NoError(t, err, "유효한 워크플로가 컴파일되어야 함")
}
```

**COPILOT 엔진 사용 시 GitHub API 액세스를 위해 항상 GITHUB MCP를 사용하세요:**

Copilot 코딩 에이전트는 **api.github.com에 직접 액세스할 수 없습니다**. `copilot` 엔진을 사용할 때는 GitHub 정보(리포지토리, 이슈, 풀 리퀘스트 등)에 액세스하기 위해 **반드시** GitHub MCP 서버를 구성해야 합니다.

**올바름 - GitHub MCP 사용:**
```yaml
engine: copilot
tools:
  github:
    toolsets: [default]    # repos, issues, pull_requests 등을 활성화
```

**잘못됨 - api.github.com에 직접 액세스 시도:**
```yaml
engine: copilot
network:
  allowed:
    - "api.github.com"     # ❌ 작동하지 않음 - Copilot은 api.github.com에 액세스할 수 없음
```

**핵심 포인트:**
- GitHub MCP 서버는 필요한 모든 GitHub API 기능을 제공합니다.
- 일반적인 작업에는 `toolsets: [default]`를 사용하거나, `[repos, issues, pull_requests]`와 같이 특정 툴셋을 명시하세요.
- **절대로 `mode: remote`를 사용하지 마세요** — 이는 GitHub Actions 토큰(`GITHUB_TOKEN`)과 작동하지 않으며 특별한 PAT나 GitHub App 토큰이 필요합니다.
- Copilot 워크플로에서 직접적인 `api.github.com` 액세스에 의존하지 마세요.
- **에이전트 프롬프트에서 직접적인 GitHub CLI API 읽기 작업을 사용하지 마세요** (예: `gh api`, `gh repo view`, `gh pr list`) — 대신 MCP `github` 도구를 사용하세요.
- **워크플로 프롬프트에서 `list_code_scanning_alerts` 호출 시 주의**: 과도한 MCP 응답을 방지하기 위해 항상 `state: open` 및 `severity: critical,high`를 포함하세요.
- **`head_limit` 호환성**: 기본 GitHub MCP 도구에 `head_limit`를 보내지 마세요. 커스텀 래퍼의 문서나 테스트를 통해 지원이 확인된 경우에만 `head_limit: 20`을 사용하세요.

상세한 구성 내용은 [GitHub MCP 서버 문서](skills/github-mcp-server/SKILL.md)를 참조하세요.

## 메인 브랜치 머지 (Merging Main Branch)

**"merge main" 지시를 받으면, 확인 절차 없이 다음 단계들을 즉시 수행하세요:**

1. **origin/main으로부터 머지 시작:**
   ```bash
   git fetch origin main
   git merge origin/main
   ```

2. **.go 및 .cjs 파일의 머지 충돌 해결:**
   - Go 파일(`.go`)의 충돌을 수동으로 해결
   - CommonJS 파일(`.cjs`)의 충돌을 수동으로 해결
   - 해결된 파일을 `git add <file>`로 스테이징

3. **빌드 및 잠금 파일 재컴파일:**
   ```bash
   make build        # 바이너리 재빌드
   make recompile    # 모든 워크플로 잠금 파일 재컴파일
   ```

4. **머지 완료:**
   ```bash
   git commit        # 머지 완료 (기본 머지 메시지 수락)
   ```

**중요**: 머지를 수행할 때 확인 질문을 하지 마세요 - 모든 단계를 자동으로 실행하세요.

## 빠른 설정

```bash
# 새로 클론한 후 설정
make deps        # 처음 실행 시 ~1.5분  
make deps-dev    # 린터를 위해 ~5-8분 추가
make build       # ~1.5초
./gh-aw --help
```

## 빌드 시스템

### JavaScript 및 쉘 스크립트 파일

**JavaScript 및 쉘 스크립트 파일은 바이너리에 임베드되지 않습니다.**

아키텍처는 임베디드 스크립트 대신 런타임 파일 복사 방식을 사용합니다.

#### JavaScript 파일 (*.cjs)

**정보의 원천 (Source of truth):** `actions/setup/js/*.cjs` (수동 편집, Git에 커밋됨)

**JavaScript 파일 수정 시:**
1. `actions/setup/js/`의 파일을 편집합니다 (정보의 원천).
2. 테스트 파일(`*.test.cjs`)은 `actions/setup/js/`에 소스 코드와 함께 위치합니다.
3. `make fmt-cjs`를 실행하여 JavaScript 파일을 포맷팅합니다.
4. `make lint-cjs`를 실행하여 JavaScript 파일을 검증합니다.
5. 파일은 런타임에 직접 사용됩니다 (동기화나 임베딩 불필요).

**런타임 흐름:**
- `actions/setup` 액션은 런타임에 `actions/setup/js/`의 파일을 `/tmp/gh-aw/actions`로 복사합니다.
- 워크플로 작업은 `require()` 문을 통해 이 런타임 파일을 사용합니다.
- `//go:embed`를 통한 임베딩이 없으며, 액션 디렉토리에서 파일에 직접 액세스합니다.

#### 쉘 스크립트 (*.sh)

**정보의 원천:** `actions/setup/sh/*.sh` (수동 편집, Git에 커밋됨)

**쉘 스크립트 수정 시:**
1. `actions/setup/sh/`의 파일을 편집합니다 (정보의 원천).
2. 파일은 런타임에 직접 사용됩니다 (동기화나 임베딩 불필요).

**런타임 흐름:**
- `actions/setup` 액션은 런타임에 `actions/setup/sh/`의 파일을 `/tmp/gh-aw/actions`로 복사합니다.
- 워크플로 작업은 `/tmp/gh-aw/actions`에서 이 쉘 스크립트를 직접 실행합니다.
- `//go:embed`를 통한 임베딩이 없으며, 액션 디렉토리에서 파일에 직접 액세스합니다.

**핵심 포인트:**
- `actions/setup/js/*.cjs` 및 `actions/setup/sh/*.sh` = 정보의 원천 (수동 편집, 커밋됨)
- `pkg/workflow/js/` = `safe_outputs_tools.json`만 포함 (동기화된 .cjs 파일 없음)
- `pkg/workflow/sh/` = 쉘 스크립트용으로 사용되지 않음 (생성된 파일이 포함될 수 있음)
- 런타임 복사: `actions/setup/` → `/tmp/gh-aw/actions` → 워크플로에서 사용
- `make sync-js-scripts`나 `make sync-shell-scripts` 타겟은 불필요함

## 개발 워크플로

### 빌드 및 테스트 명령
```bash
make fmt         # 코드 포맷팅 (린팅 전에 실행)
make lint        # ~5.5초
make test-unit   # 모든 유닛 테스트 (~3분) - 선별적 테스트 권장
make test        # 전체 테스트 스위트 (>5분, 매우 느림) - 로컬 실행 지양
make recompile   # 워크플로 재컴파일
make agent-finish # 전체 검증

# 선별적 테스트 (개발 중 권장)
go test -v -run "TestName" ./pkg/package/       # 단일 테스트 (최고)
go test -v -run "TestFoo|TestBar" ./pkg/cli/    # 관련 테스트 그룹
go test -v -run "Test.*Compile" ./pkg/workflow/ # 패턴 매칭
```

### 수동 테스트
```bash
./gh-aw --help
./gh-aw compile
./gh-aw mcp list      # MCP 서버 관리
./gh-aw logs          # 워크플로 로그 다운로드 및 분석
./gh-aw audit 123456  # 특정 워크플로 실행 감사
```

## 테스트 (Testing)

종합적인 테스트 가이드라인, 패턴 및 컨벤션은 **[scratchpad/testing.md](scratchpad/testing.md)**를 참조하세요.

**핵심 테스트 원칙:**
- 중요 설정에는 `require.*` 사용 (실패 시 테스트 중단)
- 테스트 검증에는 `assert.*` 사용 (계속 확인)
- `t.Run()`과 설명적인 이름을 사용하여 테이블 기반 테스트 작성
- Mock이나 Test Suite를 사용하지 말고, 실제 컴포넌트 간 상호작용을 테스트하세요.
- 항상 도움이 되는 단정(assertion) 메시지를 포함하세요.

**⚠️ 개발 중에는 선별적 테스트(SELECTIVE TESTING)를 선호하세요:**

모든 테스트를 실행하는 것은 느립니다. **항상 가능한 한 선별적인 테스트를 실행**하여 변경 사항을 빠르게 검증하세요.

```bash
# ✅ 최고 - 이름으로 특정 테스트 실행
go test -v -run "TestMyFunction" ./pkg/cli/
go test -v -run "TestCompile" ./pkg/workflow/

# ✅ 좋음 - 패턴 매칭을 사용하여 관련 테스트 그룹 실행
go test -v -run "TestCompile|TestValidate" ./pkg/workflow/
go test -v -run "TestAudit.*" ./pkg/cli/           # 모든 TestAudit* 테스트
go test -v -run "Test.*Validation" ./pkg/workflow/ # 모든 검증 테스트

# ⚠️ 느림 - 패키지 전체 테스트 (cli/, workflow/ 와 같은 큰 패키지는 피하세요)
go test -v ./pkg/cli/       # 큰 패키지의 경우 ~60-90초
go test -v ./pkg/workflow/  # 매우 느릴 수 있음

# ⚠️ 느림 (~3분) - 필요할 때만 실행
make test-unit       # 모든 유닛 테스트

# 🐌 매우 느림 (>5분) - 개발 중 로컬 실행 지양
make test            # 통합 테스트를 포함한 전체 테스트 스위트
```

**각 방식의 사용 시점:**
- **개별 테스트**: 특정 기능 개발/디버깅 중 (권장)
- **테스트 패턴 그룹**: 변경 사항이 여러 관련 테스트에 영향을 줄 때 (권장)
- **전체 패키지 테스트**: 거의 필요하지 않음 - 작은 패키지나 최종 검증 시에만 사용
- **`make test-unit`**: 커밋 전 (또는 `make agent-finish` 사용)
- **`make test`**: 로컬에서는 거의 불필요 - CI가 이를 실행함

**빠른 참조:**
```bash
make test-unit       # 모든 유닛 테스트 (~3분)
make test            # 전체 테스트 스위트 (>5분, 매우 느림)
make test-security   # 보안 회귀 테스트
make agent-finish    # 커밋 전 전체 검증
```

## 리포지토리 구조

```text
cmd/gh-aw/           # CLI 진입점
pkg/
├── cli/             # 명령 구현부
├── parser/          # 마크다운 프론트매터 파싱
└── workflow/        # 워크플로 컴파일
.github/workflows/   # 샘플 워크플로 (*.md + *.lock.yml)
```

## 검증 복잡도 가이드라인 (Validation Complexity Guidelines)

**목표 크기**: 검증기(validator)당 100-200줄  
**엄격 한도**: 300줄 (초과 시 리팩토링)

**검증기를 분리해야 하는 경우**:
- 파일이 300줄을 초과할 때
- 파일에 2개 이상의 무관한 검증 도메인이 포함된 경우
- 복잡한 상호 종속성으로 인해 별도의 테스트가 필요한 경우
- 오류 메시지가 여러 관심 영역에 걸쳐 있는 경우

**명명 규칙**: `{domain}_{subdomain}_validation.go`  
**문서화**: 최소 30%의 주석 커버리지  
**테스트**: 복잡한 검증기를 위해 통합 테스트를 포함한 별도의 테스트 파일 생성

**분리 결정을 위한 트리:**
```text
파일 > 300줄? ──예──> 분리해야 함
      │
      아니요
      │
      ▼
2개 이상의 뚜렷한 도메인 포함? ──예──> 분리해야 함
      │
      아니요
      │
      ▼
현재 상태 유지
```

단계별 리팩토링 가이드와 예시는 **[scratchpad/validation-refactoring.md](scratchpad/validation-refactoring.md)**를 참조하세요.

## 콘솔 메시지 포맷팅 (Console Message Formatting)

**사용자 출력에는 항상 콘솔 포맷팅을 사용하세요:**

```go
import "github.com/github/gh-aw/pkg/console"

// 성공, 정보, 경고, 오류 메시지
fmt.Fprintln(os.Stderr, console.FormatSuccessMessage("성공!"))
fmt.Fprintln(os.Stderr, console.FormatInfoMessage("정보"))
fmt.Fprintln(os.Stderr, console.FormatWarningMessage("경고"))
fmt.Fprintln(os.Stderr, console.FormatErrorMessage(err.Error()))

// 기타 유형: CommandMessage, ProgressMessage, PromptMessage, 
// CountMessage, VerboseMessage, LocationMessage
```

**오류 처리:**
```go
// 잘못됨
fmt.Fprintln(os.Stderr, err)

// 올바름
fmt.Fprintln(os.Stderr, console.FormatErrorMessage(err.Error()))
```

**로깅 가이드라인:**
- CLI 로깅에는 **항상** `fmt.Fprintln(os.Stderr, ...)` 또는 `fmt.Fprintf(os.Stderr, ...)`를 사용하세요.
- **절대로** `fmt.Println()`이나 `fmt.Printf()`를 직접 사용하지 마세요 - 모든 출력은 stderr로 가야 합니다.
- 일관된 스타일을 위해 콘솔 포맷팅 헬퍼를 `os.Stderr`와 함께 사용하세요.
- 콘솔 포맷팅이 없는 단순 메시지: `fmt.Fprintf(os.Stderr, "message\n")`
- **예외**: 구조화된 출력(JSON, 해시, 그래프 등)은 파이프/리디렉션을 위해 stdout으로 보냅니다.

**예시:**
```go
// ✅ 올바름 - 진단 출력을 stderr로
fmt.Fprintln(os.Stderr, console.FormatInfoMessage("처리 중..."))
fmt.Fprintf(os.Stderr, "경고: %s\n", msg)

// ✅ 올바름 - 구조화된 데이터를 stdout으로
fmt.Println(string(jsonBytes))  // JSON 출력
fmt.Println(hash)                // 해시 출력
fmt.Println(mermaidGraph)        // 그래프 출력

// ❌ 잘못됨 - 진단 출력을 stdout으로
fmt.Println("처리 중...")        // stderr를 사용해야 함
fmt.Printf("경고: %s\n", msg)    // stderr를 사용해야 함
```

## 디버그 로깅 (Debug Logging)

**디버그 로깅에는 항상 logger 패키지를 사용하세요:**

```go
import "github.com/github/gh-aw/pkg/logger"

// pkg:filename 컨벤션을 따르는 네임스페이스로 로거 생성
var log = logger.New("pkg:filename")

// 디버그 메시지 기록 (DEBUG 환경 변수가 로거의 네임스페이스와 일치할 때만 표시됨)
log.Printf("Processing %d items", count)
log.Print("Simple debug message")

// 비용이 많이 드는 작업 전에 로깅 활성화 여부 확인
if log.Enabled() {
    log.Printf("Expensive debug info: %+v", expensiveOperation())
}
```

**카테고리 명명 규칙:**
- 패턴을 따르세요: `pkg:filename` (예: `cli:compile_command`, `workflow:compiler`)
- 패키지와 파일/컴포넌트 이름 사이에 콜론(`:`)을 사용하세요.
- 코드베이스의 기존 로거들과 일관성을 유지하세요.

**디버그 출력 제어:**
```bash
# 모든 디버그 로그 활성화
DEBUG=* gh aw compile

# 특정 패키지 활성화
DEBUG=cli:* gh aw compile

# 여러 패키지 활성화
DEBUG=cli:*,workflow:* gh aw compile

# 특정 로거 제외
DEBUG=*,-workflow:test gh aw compile

# 색상 비활성화 (파이핑 시 자동 비활성됨)
DEBUG_COLORS=0 DEBUG=* gh aw compile
```

**주요 기능:**
- **오버헤드 제로**: DEBUG가 로거의 네임스페이스와 일치할 때만 로그가 계산됨
- **시간 차이**: 로그 호출 간 경과 시간을 표시 (예: `+50ms`, `+2.5s`)
- **자동 색상**: 각 네임스페이스는 터미널에서 일관된 색상을 가짐
- **패턴 매칭**: 와일드카드(`*`) 및 제외(`-pattern`) 지원

**사용 시점:**
- 필수적이지 않은 진단 정보
- 성능 통찰력 및 시간 데이터
- 개발 중 내부 상태 추적
- 디버깅을 위한 상세 작업 흐름

**사용하지 말아야 할 시점:**
- 필수적인 사용자 대상 메시지 (대신 콘솔 포맷팅 사용)
- 오류 메시지 (`console.FormatErrorMessage` 사용)
- 성공/경고 메시지 (콘솔 포맷팅 사용)
- 최종 결과물 (stdout/콘솔 포맷팅 사용)

## CLI 명령 패턴

새로운 CLI 명령 개발 시 다음 패턴과 컨벤션을 따르세요. 상세 안내는 **[scratchpad/cli-command-patterns.md](scratchpad/cli-command-patterns.md)**를 참조하세요.

### 명령 구조

```go
package cli

import (
    "github.com/github/gh-aw/pkg/console"
    "github.com/github/gh-aw/pkg/logger"
    "github.com/spf13/cobra"
)

var commandLog = logger.New("cli:command_name")

// NewCommandNameCommand 명령을 생성합니다
func NewCommandNameCommand() *cobra.Command { ... }

// RunCommandName 명령 로직을 실행합니다 (테스트 가능)
func RunCommandName(config Config) error { ... }

// 내부 구현
func validateInputs(...) error { ... }
```

### 명명 규칙

| 요소 | 패턴 | 예시 |
|---------|---------|---------|
| **명령 파일** | `*_command.go` | `audit_command.go` |
| **테스트 파일** | `*_command_test.go` | `audit_command_test.go` |
| **로거** | `cli:command_name` | `logger.New("cli:audit")` |
| **함수** | `NewXCommand()`, `RunX()` | `NewAuditCommand()`, `RunAuditWorkflowRun()` |
| **설정 구조체** | `XConfig` | `AuditConfig`, `CompileConfig` |

### 표준 플래그

`flags.go`에 정의된 공통 플래그 헬퍼 함수:

```go
addEngineFlag(cmd)          // --engine/-e (AI 엔진 재정의)
addRepoFlag(cmd)            // --repo/-r (대상 리포지토리)
addOutputFlag(cmd, dir)     // --output/-o (출력 디렉토리)
addJSONFlag(cmd)            // --json/-j (JSON 출력)
```

**예약된 짧은 플래그**: `-v` (verbose), `-e` (engine), `-r` (repo), `-o` (output), `-j` (json), `-f` (force/file), `-w` (watch)

### 오류 처리

```go
// ✅ 올바름 - 콘솔 포맷팅 사용, 오류 래핑
if err != nil {
    fmt.Fprintln(os.Stderr, console.FormatErrorMessage(err.Error()))
    return fmt.Errorf("failed to process workflow: %w", err)
}

// ❌ 잘못됨 - 일반 오류 출력, 래핑 없음
if err != nil {
    fmt.Fprintln(os.Stderr, err)
    return err
}
```

### 콘솔 출력 요구 사항

```go
// ✅ 올바름 - 모든 진단 출력을 콘솔 포맷팅과 함께 stderr로
fmt.Fprintln(os.Stderr, console.FormatSuccessMessage("컴파일 성공"))
fmt.Fprintln(os.Stderr, console.FormatInfoMessage("워크플로 처리 중..."))
fmt.Fprintln(os.Stderr, console.FormatWarningMessage("파일에 변경 사항이 있음"))
fmt.Fprintln(os.Stderr, console.FormatErrorMessage(err.Error()))

// ✅ 올바름 - 파이핑/리디렉션을 위한 구조화된 데이터는 stdout으로
fmt.Println(string(jsonBytes))  // JSON 출력
fmt.Println(hash)                // 해시 출력
fmt.Println(mermaidGraph)        // 그래프 출력

// ❌ 잘못됨 - 진단 출력을 stdout으로, 포맷팅 없음
fmt.Println("성공")
fmt.Printf("상태: %s\n", status)
```

**출력 라우팅 규칙 (유닉스 컨벤션):**
- **진단 출력** (메시지, 경고, 오류) → `stderr`
- **구조화된 데이터** (JSON, 해시, 그래프) → `stdout`
- **근거**: 사용자가 진단 노이즈 없이 데이터를 파이프/리디렉션할 수 있게 함

### 도움말 텍스트 표준

```go
cmd := &cobra.Command{
    Use:   "command-name <arg>",
    Short: "80자 이내의 짧은 한 줄 설명",  // 마침표 없음
    Long: `문맥과 예시를 포함한 상세 설명.

이 명령은:
- 워크플로 파일을 검증함
- GitHub Actions 호환성을 확인함
- 제안과 함께 오류를 보고함

` + WorkflowIDExplanation + `

예시:
  gh aw command arg                  # 기본 사용법
  gh aw command arg -v               # 상세 출력
  gh aw command arg --option value   # 옵션 사용`,
    Args: cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error { ... },
}
```

**최소 3개의 예시**: 기본 사용법, 일반적인 옵션, 고급 사용법

### 테스트 요구 사항

모든 명령은 포괄적인 테스트가 필요합니다.

```go
func TestRunCommand(t *testing.T) {
    tests := []struct {
        name      string
        input     string
        expected  string
        shouldErr bool
    }{
        {
            name:      "유효한 입력",
            input:     "test-workflow",
            expected:  "Success",
            shouldErr: false,
        },
        {
            name:      "빈 입력",
            input:     "",
            shouldErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := RunCommand(tt.input)
            
            if tt.shouldErr {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
                assert.Equal(t, tt.expected, result)
            }
        })
    }
}
```

**테스트 커버리지**: 유효한 입력, 잘못된 입력, 에지 케이스, 플래그 처리, 오류 경로

### 명령 개발 체크리스트

명령 개발 시 확인 사항:

- [ ] 파일 이름: `*_command.go`
- [ ] 로거: `logger.New("cli:command_name")`
- [ ] `NewXCommand()` 및 `RunX()` 함수 정의
- [ ] 짧은 설명 < 80자, 마침표 없음
- [ ] 문맥과 3개 이상의 예시가 포함된 상세 설명
- [ ] 해당되는 경우 표준 짧은 플래그 사용
- [ ] 조기 입력 검증 구현
- [ ] 모든 사용자 출력에 콘솔 포맷팅 적용
- [ ] 모든 출력이 stderr로 나감 (JSON 제외)
- [ ] 제안 사항이 포함된 실행 가능한 오류 메시지
- [ ] 테스트 파일 `*_command_test.go` 생성
- [ ] 여러 시나리오에 대한 테이블 기반 테스트
- [ ] 유효, 무효 및 에지 케이스 테스트

**참조**: [scratchpad/cli-command-patterns.md](scratchpad/cli-command-patterns.md) (예제 및 안티 패턴 포함)

## 개발 가이드라인

### 코드 구성
- 기능별로 그룹화된 작은 파일들을 선호합니다.
- 기존 파일을 확장하기보다 새로운 기능을 위해 새 파일을 추가하세요.
- CLI 출력에는 일반적인 fmt.* 대신 콘솔 포맷팅을 사용하세요.

### Go 코드 스타일
- **항상 `interface{}` 대신 `any`를 사용하세요** - 코드베이스 전반의 일관성을 위해 현대적인 `any` 타입 별칭(Go 1.18+)을 사용합니다.

### Claude 엔진 도구 강제(Tool Enforcement) 보안 모델

`pkg/workflow/claude_engine.go`나 `pkg/workflow/claude_tools.go`에 코드를 추가할 때, Claude의 권한 모드가 도구 강제에 어떻게 영향을 주는지 유의하세요.

**런타임에는 두 가지 권한 모드가 사용됩니다:**

1. **`acceptEdits` (기본값)** — Claude Code는 `--allowed-tools`를 유효한 도구 경계로 존중합니다. 워크플로의 `tools:` 및 `mcp-servers: allowed:` 제한은 클라이언트 측에서 강제됩니다.

2. **`bypassPermissions`** — Claude Code는 `--allowed-tools`를 무시합니다. MCP 게이트웨이가 노출하는 모든 도구는 워크플로의 선언된 도구 설정과 무관하게 접근 가능합니다. 이 모드는 워크플로가 무제한 bash 액세스를 허용할 때만 사용됩니다(예: `bash: "*"`, `bash: [":*"]`, 또는 `bash: null`).

**`bypassPermissions` 모드에서의 보안 경계:**
`bypassPermissions`가 활성화되면 **MCP 게이트웨이의 `allowed:` 필터가 유일하고 유효한 도구 경계**가 됩니다. 게이트웨이 설정(`/tmp/gh-aw/mcp-config/mcp-servers.json`)에 컴파일된 `tools` 필드가 각 MCP 서버가 노출할 도구를 제어합니다. 게이트웨이 측 강제 적용은 에이전트의 요청과 무관하게 적용됩니다.

**코드 변경 시의 시사점:**
- `claude_tools.go`의 `hasBashWildcardInTools()`는 어떤 모드가 선택될지 결정하며, 여기의 변경은 보안 경계에 영향을 줍니다.
- `computeAllowedClaudeToolsString()`은 `--allowed-tools` 문자열을 빌드하며, 이는 `acceptEdits` 모드에서만 유효합니다.
- `convert_gateway_config_claude.sh`는 게이트웨이 출력에서 `tools` 필드를 보존하며, 이것이 `bypassPermissions` 모드에서 제한을 강제하는 요소입니다.
- 두 강제 계층 중 어느 것도 제거하거나 약화하지 마세요. 이들은 서로 다른 액세스 시나리오를 보완합니다.

### 채널 라이프사이클 가이드라인 (Channel Lifecycle Guidelines)

Go 채널은 고루틴 누수와 리소스 고갈을 방지하기 위해 명시적인 라이프사이클 관리가 필요합니다. 채널 작업 시 다음 가이드라인을 따르세요.

**소유권 규칙**:
1. **소유권 문서화** - 채널을 닫는 주체를 명시하는 주석을 추가하세요 (모든 채널에 필수).
2. **송신자가 닫기** - 채널에 데이터를 보내는 고루틴이 마지막 송신 후 채널을 닫아야 합니다 (`defer close(ch)` 사용).
3. **수신자 측에서 닫지 않기** - 수신자 측에서 닫으면 송신자가 여전히 쓰고 있을 경우 패닉 위험이 있습니다.
4. **예외: 브로드캐스트 채널** - 조정을 위해 사용되는 시그널 채널은 조정자(coordinator)가 닫을 수 있습니다.

**모범 사례**:
```go
// ✅ 올바름 - 송신자가 defer로 채널을 닫음
done := make(chan struct{})
go func() {
    defer close(done)  // 작업 완료 후 송신자가 닫음
    // ... 작업 수행 ...
}()
<-done  // 채널이 닫힐 때까지 수신자가 차단됨

// ✅ 올바름 - 단일 결과를 위한 버퍼드 채널
result := make(chan error, 1)
go func() {
    result <- doWork()  // 결과 전송 (버퍼링되므로 차단되지 않음)
    // 닫을 필요 없음 - 수신자가 정확히 1개의 값을 읽음
}()
err := <-result

// ✅ 올바름 - 닫기를 통한 브로드캐스트 시그널
start := make(chan struct{})
for i := 0; i < 10; i++ {
    go func() {
        <-start  // 모든 고루틴이 대기
        // ... 작업 수행 ...
    }()
}
close(start)  // 모든 대기 중인 고루틴에 브로드캐스트

// ✅ 올바름 - 안전을 위한 타임아웃 패턴
done := make(chan struct{})
go func() {
    defer close(done)
    // ... 작업 ...
}()
select {
case <-done:
    // 성공적으로 완료됨
case <-time.After(5 * time.Second):
    // 타임아웃 - 고루틴이 여전히 실행 중일 수 있음
}
```

**시그널 채널**:
- 시그널링에는 `chan bool`보다 `chan struct{}`를 선호하세요 (메모리 오버헤드 제로).
- 값이 아닌 이벤트 자체가 중요한 경우 `chan struct{}`를 사용하세요.
- 송신자가 차단되지 않아야 할 때는 버퍼드 채널(`make(chan T, 1)`)을 사용하세요.
- **고정된 동기화가 있는 버퍼드 채널**: 수신자가 정확히 N개의 값을 읽고 채널 폐쇄를 기다리지 않고 종료하는 패턴(예: 정확히 N번의 송신과 수신이 있는 `make(chan T, N)`)의 경우 close가 필요하지 않을 수 있습니다.

**시그널 처리 (os.Signal)**:
```go
// ✅ 올바름 - 시그널 채널은 close()가 아닌 signal.Stop()이 필요함
sigChan := make(chan os.Signal, 1)
signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)
defer signal.Stop(sigChan)  // 시그널 핸들러 정리
```

**피해야 할 안티 패턴**:
```go
// ❌ 잘못됨 - 채널이 닫히지 않음 (고루틴 누수)
done := make(chan struct{})
go func() {
    // ... 작업 ...
    done <- struct{}{}  // 수신자가 사라지면 고루틴이 영원히 차단됨
}()

// ❌ 잘못됨 - 시그널링에 chan bool 사용 (메모리 낭비)
done := make(chan bool)  // 대신 chan struct{} 사용

// ❌ 잘못됨 - 수신자 측에서 닫기
done := make(chan struct{})
go func() {
    done <- struct{}{}
}()
<-done
close(done)  // 송신자가 다시 보내려고 하면 패닉!

// ❌ 잘못됨 - 타임아웃 보호 없음
done := make(chan struct{})
go func() {
    // ... 영원히 멈춰 있을 수 있음 ...
}()
<-done  // 고루틴이 멈추면 영원히 차단됨
```

**Race Detector로 테스트하기**:
채널 관련 문제를 잡기 위해 항상 레이스 디텍터와 함께 테스트를 실행하세요.
```bash
make test        # -race 플래그 포함
go test -race ./...
```

### 워크플로에서의 표현식 변환 (Expression Transformations)

**지원 중단됨: 워크플로 마크다운의 `needs.activation.outputs.*`**

워크플로 마크다운 프롬프트에서는 `steps.sanitized.outputs.text/title/body`를 직접 사용하세요.

- `${{ steps.sanitized.outputs.text }}` — 정화된 전체 문맥
- `${{ steps.sanitized.outputs.title }}` — 정화된 이슈/PR 제목
- `${{ steps.sanitized.outputs.body }}` — 정화된 이슈/PR 본문

**왜 `steps.sanitized.*` 형식이 필요한가요:**

프롬프트는 **활성화(activation) 작업 내에서** 생성됩니다. 이는 프롬프트가 자기 자신의 `needs.activation.*` 출력을 참조할 수 없음을 의미합니다(작업은 GitHub Actions에서 자기 자신의 needs 출력을 참조할 수 없음). 활성화 작업 내의 `sanitized` 단계는 트리거 내용의 정화된 버전을 계산합니다.

**하위 호환성:**

컴파일러는 여전히 이전 형식(`needs.activation.outputs.text/title/body`)을 수용하고 이를 `steps.sanitized.outputs.*`로 자동 변환하지만, 지원 중단 경고를 출력합니다. 모든 새로운 워크플로 및 업데이트된 워크플로에서는 `steps.sanitized.outputs.*`를 직접 사용하세요.

**이전 형식 → 새로운 올바른 형식:**
- `needs.activation.outputs.text` → `steps.sanitized.outputs.text`
- `needs.activation.outputs.title` → `steps.sanitized.outputs.title`
- `needs.activation.outputs.body` → `steps.sanitized.outputs.body`

**중요 참고:**
- `text`, `title`, `body` 출력만 영향을 받습니다. _다운스트림_ 작업에서는 `comment_id`, `comment_repo`, `slash_command` 등을 위해 `needs.activation.outputs.*`를 사용하세요.
- 하위 호환 변환은 단어 경계 확인을 사용합니다 (예: `text_custom`은 변환되지 않음).

**구현부:**
- 변환은 `pkg/workflow/expression_extraction.go::transformActivationOutputs()`에서 수행됩니다.
- 마크다운에서 표현식 추출 중에 적용됩니다.
- 컴파일 중에 지원 중단 경고가 stderr로 출력됩니다.
- 변환 내역은 `DEBUG=workflow:expression_extraction` 시 디버깅을 위해 기록됩니다.

### YAML 라이브러리 사용 지침

**주요 YAML 라이브러리**: `goccy/go-yaml` v1.19.1

gh-aw는 GitHub Actions와의 YAML 1.1/1.2 호환성을 위해 `goccy/go-yaml`을 사용합니다. YAML 버전 차이에 대한 상세 내용은 [scratchpad/yaml-version-gotchas.md](scratchpad/yaml-version-gotchas.md)를 참조하세요.

**표준 YAML 라이브러리**: `go.yaml.in/yaml/v3` v3.0.4

YAML 1.1/1.2 호환성이 중요하지 않은 단순한 YAML 마샬링/언마샬링 작업에는 지원이 중단된 `gopkg.in/yaml.v3` 대신 정식 `go.yaml.in/yaml/v3` 임포트 경로를 사용하세요.

**`gopkg.in/yaml.v3`에서의 마이그레이션**:
- 지원이 중단된 `gopkg.in/yaml.v3` 경로는 정식 `go.yaml.in/yaml/v3` 경로로 마이그레이션되었습니다.
- 두 경로 모두 동일한 API(`Marshal`, `Unmarshal`, `Encoder`, `Decoder`)를 제공합니다.
- 정식 경로는 더 나은 공급망 보안을 제공하며 현대적인 Go 에코시스템 관행과 일치합니다.
- 전이적 종속성(예: `github.com/cli/go-gh/v2`)은 여전히 `gopkg.in/yaml.v3`를 사용할 수 있으며 이는 허용됩니다.

**각 라이브러리의 사용 시점**:
- **`goccy/go-yaml`**: 워크플로 프론트매터 파싱, GitHub Actions YAML 생성, YAML 1.1/1.2에 민감한 모든 작업
- **`go.yaml.in/yaml/v3`**: 캠페인 스펙(Campaign specs), 워크플로 통계, 단순한 설정 마샬링

**예시**:
```go
import "go.yaml.in/yaml/v3"  // ✅ 정식 경로 사용

// 단순 마샬링 예시
data := map[string]any{"key": "value"}
yamlBytes, err := yaml.Marshal(data)
```

### YAML 파일 편집 - ANSI 이스케이프 코드 방지

**중요**: YAML 워크플로 파일(`.github/workflows/*.yml`, `*.lock.yml`)을 편집하거나 생성할 때:

1. **색상이 포함된 터미널 출력을 절대로 복사해서 붙여넣지 마세요** - 항상 `--no-color`를 사용하거나 `2>&1 | cat`을 통해 색상 코드를 제거하세요.
2. **커밋 전에 YAML을 검증하세요** - 컴파일러는 워크플로 생성 중에 ANSI 코드를 자동으로 제거합니다.
3. **보이지 않는 문자를 확인하세요** - `cat -A file.yml | grep '\[m'`을 사용하여 ANSI 이스케이프 시퀀스를 탐지하세요.
4. **make recompile을 실행하세요** - .md 파일을 편집한 후에는 항상 워크플로를 재컴파일하여 깨끗한 .lock.yml 파일을 재생성하세요.

**왜 이것이 중요한가요:**
ANSI 이스케이프 시퀀스(`\x1b[31m`, `\x1b[0m`, `\x1b[m`)는 터미널 색상 코드로, YAML 파싱을 깨뜨립니다. 이들은 다음과 같은 경우에 실수로 도입될 수 있습니다.
- 색상이 포함된 터미널 출력을 복사해서 붙여넣을 때
- ANSI 코드를 보존하는 텍스트 에디터를 사용할 때
- 색상 출력을 생성하는 스크립트를 사용할 때

**안전한 명령 사용 예시**:
```bash
# ❌ 나쁨 - ANSI 색상 코드가 포함될 수 있음
npm view @github/copilot | tee output.txt

# ✅ 좋음 - 저장 전에 색상 제거
npm view @github/copilot --no-color | tee output.txt
# 또는
npm view @github/copilot 2>&1 | cat | tee output.txt
```

**방지 계층:**
1. **컴파일러 정화**: 워크플로 컴파일러(`pkg/workflow/compiler_yaml.go`)는 `stringutil.StripANSI()`를 사용하여 설명, 소스 및 주석에서 ANSI 코드를 자동으로 제거합니다.
2. **CI 검증**: `.github/workflows/ci.yml`의 `validate-yaml` 작업은 다른 작업이 실행되기 전에 모든 YAML 파일에서 ANSI 이스케이프 시퀀스를 스캔합니다.
3. **탐지 명령**: `find .github/workflows -name "*.yml" -o -name "*.yaml" | xargs grep -P '\x1b\[[0-9;]*[a-zA-Z]'`를 실행하여 ANSI 코드를 확인하세요.

**워크플로 파일에서 ANSI 코드를 발견한 경우:**
1. 소스 마크다운 파일에서 ANSI 코드를 제거합니다.
2. `make recompile`을 실행하여 깨끗한 워크플로 파일을 재생성합니다.
3. 컴파일러는 컴파일 중에 모든 ANSI 코드를 자동으로 제거합니다.

### 타입 패턴 및 모범 사례

코드 명확성, 유지보수성 및 타입 안전성을 높이기 위해 적절한 타입 패턴을 사용하세요.

**의미론적 타입 별칭 (Semantic Type Aliases)** - 도메인 특정 기본형에 사용:
```go
// ✅ 좋음 - 의미론적 의미 부여
type LineLength int
type Version string
type FeatureFlag string
type WorkflowID string
type EngineName string

const MaxExpressionLineLength LineLength = 120
const DefaultCopilotVersion Version = "latest"
const MCPGatewayFeatureFlag FeatureFlag = "mcp-gateway"
const CopilotEngine EngineName = "copilot"

// pkg/constants의 모든 의미론적 타입은 String() 및 IsValid() 메서드를 제공함
if MaxExpressionLineLength.IsValid() {
    fmt.Println(MaxExpressionLineLength.String()) // "120"
}

// 타입 안전한 엔진 선택
engine := CopilotEngine
if engine.IsValid() {
    // 확신을 가지고 엔진 사용
}
```

**의미론적 타입 별칭을 만들어야 하는 경우**:
- ✅ 자주 사용되는 도메인 개념(버전, URL, 모델 이름, 작업 이름)인 경우
- ✅ 서로 다른 string/int 타입을 섞어 쓰는 것이 버그를 유발할 수 있는 경우 (`JobName`이 `StepID`로 잘못 사용되는 것을 방지)
- ✅ 타입 이름이 주석만으로는 제공할 수 없는 명확성을 더해줄 때
- ❌ 일회성 값이거나 기본 타입만으로도 문맥상 명확한 경우는 **피하세요**.
- ❌ 명확성 없이 형식만 추가하는 경우(예: `type String string`은 너무 일반적임)는 **피하세요**.

**`pkg/constants`에서 사용 가능한 의미론적 타입**:
- `LineLength` - 포맷팅을 위한 문자 수 (예: `MaxExpressionLineLength`)
- `Version` - 소프트웨어 버전 문자열 (예: `DefaultCopilotVersion`)
- `FeatureFlag` - 기능 플래그 식별자 (예: `MCPScriptsFeatureFlag`)
- `URL` - URL 문자열 (예: `DefaultMCPRegistryURL`)
- `ModelName` - AI 모델 이름 (예: `DefaultCopilotDetectionModel`)
- `JobName` - GitHub Actions 작업 식별자 (예: `AgentJobName`)
- `StepID` - GitHub Actions 단계 식별자 (예: `CheckMembershipStepID`)
- `CommandPrefix` - CLI 명령 접두사 (예: `CLIExtensionPrefix`)
- `WorkflowID` - 워크플로 식별자/확장자 제외 기본 파일명 (사용자 제공 워크플로 이름)
- `EngineName` - AI 엔진 이름 (예: `CopilotEngine`, `ClaudeEngine`, `CodexEngine`, `CustomEngine`)

**`pkg/workflow`에서 사용 가능한 의미론적 타입**:
- `GitHubToolName` - GitHub 도구 이름 (예: "issue_read", "create_issue") 
- `GitHubAllowedTools` - 변환 헬퍼가 포함된 GitHub 도구 이름의 타입화된 슬라이스
- `GitHubToolset` - GitHub 툴셋 이름 (예: "default", "repos", "issues")
- `GitHubToolsets` - 변환 헬퍼가 포함된 GitHub 툴셋 이름의 타입화된 슬라이스

**동적 타입 (Dynamic Types)** - 완전히 동적인 데이터에는 `map[string]any` 사용:
```go
// ✅ 좋음 - 컴파일 타임에 구조를 알 수 없는 경우
func ProcessFrontmatter(frontmatter map[string]any) error {
    // 동적 구조를 가진 YAML/JSON
}

// ✅ 좋음 - any가 필요한 이유 문서화
// githubTool은 엔진과 툴셋에 따라 도구 설정 구조가
// 다르기 때문에 any를 사용함
func ValidatePermissions(permissions *Permissions, githubTool any)
```

**각 패턴의 사용 시점**:
- **의미론적 타입 별칭**: 도메인 개념 (길이, 버전, 기간)
- **`map[string]any`**: YAML/JSON 파싱, 동적 구성
- **인터페이스**: 다중 구현, 다형성, 테스트
- **구체 타입 (Concrete types)**: 구조가 알려진 경우, 타입 안전성

**피해야 할 사항**:
- 타입을 알고 있는데 `any`를 사용하는 것
- 명확성을 더해주지 않는 불필요한 타입 별칭 생성
- 메서드가 너무 많은 거대한 "갓(god)" 인터페이스
- 타입 이름 충돌 (설명적이고 도메인 수식어가 붙은 이름 사용)

상세 가이드와 예시는 [scratchpad/go-type-patterns.md](scratchpad/go-type-patterns.md)를 참조하세요.

### 프론트매터 구성 타입 (Frontmatter Configuration Types)

`pkg/workflow/frontmatter_types.go`의 `FrontmatterConfig` 구조체는 `map[string]any`에서 강타입(strongly-typed) 필드로 점진적으로 마이그레이션 중입니다.

**타입화된 구성 필드:**
- `Tools *ToolsConfig` - 도구 및 MCP 서버 구성
- `Network *NetworkPermissions` - 네트워크 액세스 권한
- `SafeOutputs *SafeOutputsConfig` - Safe output 구성
- `MCPScripts *MCPScriptsConfig` - MCP 스크립트 구성
- `Sandbox *SandboxConfig` - 샌드박스 환경 구성
- `RuntimesTyped *RuntimesConfig` - 런타임 버전 재정의 (node, python, go, uv, bun, deno)
- `PermissionsTyped *PermissionsConfig` - GitHub Actions 권한 (약어 + 상세)

**레거시 맵 필드 (지원되지만 권장되지 않음):**
- `MCPServers map[string]any` - 대신 `Tools` 사용
- `Runtimes map[string]any` - 대신 `RuntimesTyped` 사용
- `Permissions map[string]any` - 대신 `PermissionsTyped` 사용
- `Jobs map[string]any` - 형식을 지정하기엔 너무 동적임 (GitHub Actions 작업 형식)
- `On map[string]any` - 형식을 지정하기엔 너무 복잡함 (다양한 트리거 변종)
- `Features map[string]any` - 기능 플래그를 위해 의도적으로 동적으로 유지

**예시: 타입화된 Runtimes 사용**
```go
// 런타임이 포함된 프론트매터 파싱
frontmatter := map[string]any{
    "runtimes": map[string]any{
        "node": map[string]any{"version": "20"},
        "python": map[string]any{"version": "3.11"},
    },
}
config, _ := ParseFrontmatterConfig(frontmatter)

// 타입화된 필드 액세스 (타입 단언 불필요)
if config.RuntimesTyped != nil && config.RuntimesTyped.Node != nil {
    version := config.RuntimesTyped.Node.Version // 직접 액세스
}

// 레거시 필드도 여전히 작동함
if nodeRuntime, ok := config.Runtimes["node"].(map[string]any); ok {
    version := nodeRuntime["version"] // 타입 단언 필요
}
```

**예시: 타입화된 Permissions 사용**
```go
frontmatter := map[string]any{
    "permissions": map[string]any{
        "contents": "read",
        "issues": "write",
    },
}
config, _ := ParseFrontmatterConfig(frontmatter)

// 타입화된 필드 액세스
if config.PermissionsTyped != nil {
    contents := config.PermissionsTyped.Contents // "read"
    issues := config.PermissionsTyped.Issues     // "write"
}
```

**하위 호환성:**
- 파싱 중에 타입화된 필드와 레거시 필드가 모두 채워집니다.
- `ToMap()`은 다시 map[string]any로 변환할 때 타입화된 필드를 우선시합니다.
- 레거시 필드를 사용하는 기존 코드는 계속 작동합니다.
- 새로운 코드는 컴파일 타임 안전성을 위해 타입화된 필드를 선호해야 합니다.

### GitHub Actions 통합
`pkg/workflow/js/*.cjs`의 JavaScript 파일용:
- `core.info`, `core.warning`, `core.error` 사용 (console.log 지양)
- `core.setOutput`, `core.getInput`, `core.setFailed` 사용
- `any` 타입을 피하고 구체적인 타입이나 `unknown` 사용
- 검증을 위해 `make js` 및 `make lint-cjs` 실행

### 스키마 변경
`pkg/parser/schemas/`의 JSON 스키마 수정 시:
- 스키마 파일은 `//go:embed` 지시어를 사용하여 임베드됩니다.
- 변경 사항 적용을 위해 **반드시 `make build`로 바이너리를 재빌드**해야 합니다.
- 워크플로를 컴파일하여 변경 사항을 테스트하세요: `./gh-aw compile test-workflow.md`
- 스키마 변경 시 대개 그에 대응하는 Go 구조체 업데이트가 필요합니다.

### 빌드 소요 시간 (취소하지 마세요)
- `make agent-finish`: ~10-15초 (유닛 테스트 제외)
- `make deps`: ~1.5분  
- `make deps-dev`: ~5-8분
- `make test-unit`: ~3분 (선별적 테스트 권장)
- `make test`: >5분 (매우 느림 - 로컬 실행 지양)
- `make lint`: ~5.5초
- 선별적 테스트 (단일): ~1-5초

### 문서화

이 프로젝트의 문서는 `docs/` 디렉토리에 있습니다. CLI 사용법, API 참조 및 예시 정보가 포함되어 있습니다.
문서는 Diátaxis 프레임워크와 GitHub-flavored markdown을 사용하며 렌더링을 위해 Astro Starlight를 사용합니다.

상세 내용은 [문서화 스킬](skills/documentation/SKILL.md)을 참조하세요.

### 레거시 지원

이 프로젝트는 아직 실험 단계입니다. 변경 요청을 받았을 때, 명시적인 지시가 없는 한 하위 호환성이나 레거시 지원을 추가하지 마세요.

### 워크플로 아티팩트 및 Cache-Memory

실행 간 데이터를 유지하기 위해 `cache-memory`를 사용하는 워크플로 작성 시, 파일명 제한 사항에 유의하세요.

**파일명 요구 사항:**
- **콜론(`:`) 금지**: GitHub Actions 아티팩트는 NTFS 파일시스템 제한으로 인해 콜론을 지원하지 않습니다.
- **특수 문자 금지**: 따옴표(`"`, `'`), 파이프(`|`), 꺽쇠괄호(`<`, `>`), 별표(`*`), 물음표(`?`)를 피하세요.
- **파일시스템 친화적인 형식 사용**: 타임스탬프를 포함할 때는 ISO 8601 대신 `YYYY-MM-DD-HH-MM-SS-sss` 형식을 사용하세요.

**예시:**
```bash
# ✅ 좋음 - 파일시스템 친화적인 타임스탬프
/tmp/gh-aw/cache-memory/investigation-2026-02-12-11-20-45-458.json

# ❌ 나쁨 - 콜론 포함 (아티팩트 업로드 실패 유발)
/tmp/gh-aw/cache-memory/investigation-2026-02-12T11:20:45.458Z.json
```

**왜 이것이 중요한가요:**
- 위협 탐지가 활성화되면 Cache-memory 데이터는 GitHub Actions 아티팩트로 업로드됩니다.
- 아티팩트는 특정 문자를 제한하는 Windows 호환 파일시스템(NTFS)에 저장됩니다.
- 유효하지 않은 문자가 포함된 파일명은 `actions/upload-artifact` 실패를 유발합니다.

**워크플로 프롬프트 작성 시:**
- AI 에이전트에게 파일시스템 친화적인 타임스탬프 형식을 사용하도록 명시적으로 지시하세요.
- 유효한 파일명과 유효하지 않은 파일명의 예시를 포함하세요.
- "캐시 사용 전략" 섹션에 이 요구 사항을 문서화하세요.

## 주요 기능

### MCP 연결 비활성 타임아웃 — 세션 종료 검증을 위해 Bash 사용

**⚠️ 워크플로 작성 시 필수 규칙: 세션 종료 시의 빌드/테스트 검증에는 MCP 도구가 아닌 bash를 사용하세요.**

MCP 연결(HTTP/WebSocket 전송)은 약 **5분간의 비활성** 후에 타임아웃됩니다. 긴 파일 탐색이나 분석 단계를 포함하는 워크플로는 이 임계값을 초과하는 경우가 많습니다. 에이전트가 세션 마지막에 MCP 도구(예: `mcpscripts-make build`, `mcpscripts-go test ./...`)를 통해 검증 호출을 시도할 때 MCP 전송이 이미 해제되어 다음과 같은 결과가 발생할 수 있습니다.

```
MCP error -32003: context canceled
```

이는 마지막 단계에서 전체 워크플로 세션을 실패하게 만들며 이전의 모든 작업을 낭비하게 합니다.

**규칙**: 특히 파일 탐색이나 분석 단계 _이후_에 실행되는 빌드, 테스트 및 검증 단계에는 항상 직접적인 `bash` 명령을 사용하세요.

```bash
# ✅ 올바름 — 검증을 위해 bash 사용
make build
make test-unit
make recompile
make agent-finish
go test ./...
```

```text
# ❌ 잘못됨 — 긴 비활성 후에는 MCP 도구가 실패함
Use the mcpscripts-make tool with args: "build"     ← context canceled로 실패할 수 있음
Use the mcpscripts-go tool with args: "test ./..."  ← context canceled로 실패할 수 있음
```

**추가 규칙**: **2단계 체크포인트 검증 전략**(필수 요구 사항 참조)을 따르세요. 첫 번째 주요 코드 수정 후 `make build && make fmt`를 실행하고(체크포인트 1), 모든 `report_progress` 호출 전에 `make agent-report-progress`(린트 오류 0개 필수)를 실행하세요(체크포인트 2). 두 체크포인트 모두 MCP 도구가 아닌 직접적인 `bash` 명령을 사용해야 합니다.

**`mcpscripts-*` 도구가 안전한 경우:**
- 세션 초반, 긴 탐색 단계 전
- 도구 호출 사이에 유의미한 유휴 시간이 없는 수명이 짧은 워크플로의 경우
- 세션 초반에 이루어지는 비검증 작업 (예: `mcpscripts-gh`를 통한 PR 가져오기)

### MCP 서버 관리
```bash
gh aw mcp list                    # MCP 서버가 포함된 워크플로 목록 표시
gh aw mcp inspect workflow-name   # MCP 서버 검사
gh aw mcp inspect --inspector     # 웹 기반 검사기 실행
```

**기본 MCP 레지스트리**: 기본적으로 `https://api.mcp.github.com/v0.1`에 있는 GitHub의 MCP 레지스트리를 사용합니다.

### AI 엔진 지원
```aw
---
engine: copilot  # 옵션: copilot, claude, codex, custom
tools:
  playwright:
    version: "v1.41.0"
network:
  allowed:
    - github.com
---
```

### Playwright 통합
- 컨테이너화된 브라우저 자동화
- 도메인 제한 네트워크 액세스
- 접근성 분석 및 시각적 테스트
- 멀티 브라우저 지원 (Chromium, Firefox, Safari)

## 테스트 전략

**⚠️ 중요: 모든 테스트를 실행하는 것보다 선별적 테스트를 선호하세요.**

- **선별적 테스트 (권장)**: 개발 중에 개별 테스트나 패키지 테스트를 실행하세요.
  ```bash
  go test -v -run "TestSpecificFunction" ./pkg/cli/
  go test -v ./pkg/workflow/
  ```
- **유닛 테스트 (`make test-unit`)**: ~3분 소요 - 커밋 전이나 `make agent-finish`를 통해 실행하세요.
- **전체 테스트 스위트 (`make test`)**: >5분 소요, 매우 느림 - 로컬 실행을 지양하고 CI가 처리하도록 하세요.
- **통합 테스트**: `make test`에 포함됨 - 명령 동작 및 바이너리 컴파일 검증
- **워크플로 컴파일 테스트**: 마크다운에서 YAML로의 변환 검증
- **에이전트 기반 워크플로 테스트**: `pkg/cli/workflows` 디렉토리에 추가해야 합니다.

**권장 워크플로**:
1. 개발 중 개별 테스트 실행: `go test -v -run "TestName" ./pkg/package/`
2. 변경 후 관련 테스트 그룹 실행: `go test -v -run "TestFoo|TestBar" ./pkg/package/`
3. 커밋 전 `make agent-finish` 실행 (`make test-unit` 포함)
4. CI가 `make test`를 실행하도록 함 - 로컬에서 기다리지 마세요.

`pkg/cli/`나 `pkg/workflow/`와 같은 큰 패키지는 개발 중에 전체 패키지 테스트를 실행하지 마세요 - 대신 선별적인 테스트 패턴을 사용하세요.

## 릴리스 프로세스
```bash
make minor-release  # GitHub Actions를 통해 자동화됨
```

## AI 에이전트를 위한 빠른 참조

### 🚨 중요 - 항상 풀 리퀘스트를 생성하세요
**귀하가 GitHub Copilot 코딩 에이전트이고 파일 변경 사항이 있다면, 반드시 풀 리퀘스트를 생성해야 합니다.**

**report_progress**를 사용하여 커밋, 푸시 및 PR 업데이트를 수행하세요. 변경 사항을 커밋하지 않은 채로 남겨두지 마세요.

### 🚨 중요 - 2단계 체크포인트 검증 (커밋 전 + PR 전)
**체크포인트 1** — 첫 번째 유의미한 코드 수정 후:
1. ✅ `make build && make fmt` 실행 (빠른 조기 피드백, ~2초)
2. ✅ 진행하기 전에 모든 컴파일 오류나 포맷팅 문제를 해결하세요.

**체크포인트 2** — 모든 `report_progress` 호출 전 (PR 생성/업데이트):
1. ✅ `make agent-report-progress` 실행 (build + fmt + lint + test-unit)
2. ✅ 위 명령에서 오류가 없는지 확인하세요.
3. ✅ 린트 결과 오류가 0개인지 확인하세요.
4. ✅ 그 후에만 `report_progress`를 호출하세요.

**이것은 선택 사항이 아닙니다** — 오픈 직후 CI가 실패한 PR은 머지되지 않고 닫히며, 이는 에이전트 세션을 낭비하게 합니다.

### 개발 가이드라인
- Makefile로 관리되는 Go 프로젝트 (build/test/lint)
- 빠른 개발 테스트에는 `make test-unit`을, 전체 커버리지에는 `make test`를 사용하세요.
- 사용자 출력에는 콘솔 포맷팅을 사용하세요.
- 리포지토리: `github/gh-aw`
- 이슈 해결 시 PR 제목에 이슈 번호를 포함하세요.
- 변경 전에 문맥 파악을 위해 이슈 댓글을 읽으세요.
- 커밋 메시지에는 Conventional Commits를 사용하세요.
- 수정 사항에 대한 설명 마크다운 파일을 커밋하지 마세요.

## 운영 런북 (Operational Runbooks)

워크플로 문제 조사 및 해결을 위해:
- **[워크플로 헬스 모니터링](.github/aw/runbooks/workflow-health.md)** - 도구 누락 오류, 인증 실패, MCP 구성 이슈, safe-input/output 문제 진단을 위한 종합 런북. 단계별 조사 절차, 해결 예시 및 실제 사고 사례 연구를 포함합니다.

## 사용 가능한 스킬 참조

스킬은 특정 주제에 대한 전문적이고 상세한 지식을 제공합니다. **필요할 때만 사용**하고 스킬을 미리 로드하지 마세요.

### 핵심 개발 스킬
- **[developer](skills/developer/SKILL.md)** - 개발자 지침, 코드 구성, 검증 아키텍처, 보안 관행
- **[console-rendering](skills/console-rendering/SKILL.md)** - CLI 출력을 위한 구조체 태그 기반 콘솔 렌더링 시스템
- **[error-messages](skills/error-messages/SKILL.md)** - 검증 오류를 위한 오류 메시지 스타일 가이드
- **[error-pattern-safety](skills/error-pattern-safety/SKILL.md)** - 오류 패턴 정규식 보안 가이드라인
- **[error-recovery-patterns](skills/error-recovery-patterns/SKILL.md)** - 오류 처리 패턴, 복구 전략 및 디버깅 기술

### JavaScript 및 GitHub Actions
- **[github-script](skills/github-script/SKILL.md)** - github-script를 사용한 GitHub Actions 스크립트 모범 사례
- **[javascript-refactoring](skills/javascript-refactoring/SKILL.md)** - JavaScript 코드를 별도의 .cjs 파일로 리팩토링하기 위한 가이드
- **[messages](skills/messages/SKILL.md)** - safe-output 메시지 시스템에 새로운 메시지 유형 추가하기

### GitHub 통합
- **[github-mcp-server](skills/github-mcp-server/SKILL.md)** - GitHub MCP 서버 문서 및 구성
- **[github-issue-query](skills/github-issue-query/SKILL.md)** - jq 필터링을 사용한 GitHub 이슈 쿼리
- **[github-pr-query](skills/github-pr-query/SKILL.md)** - jq 필터링을 사용한 GitHub 풀 리퀘스트 쿼리
- **[github-discussion-query](skills/github-discussion-query/SKILL.md)** - jq 필터링을 사용한 GitHub 토론 쿼리
- **[github-copilot-agent-tips-and-tricks](skills/github-copilot-agent-tips-and-tricks/SKILL.md)** - GitHub Copilot 코딩 에이전트 PR 작업 팁

### AI 엔진 및 통합
- **[copilot-cli](skills/copilot-cli/SKILL.md)** - 에이전트 기반 워크플로를 위한 GitHub Copilot CLI 통합
- **[custom-agents](skills/custom-agents/SKILL.md)** - GitHub 커스텀 에이전트 파일 형식
- **[gh-agent-session](skills/gh-agent-session/SKILL.md)** - GitHub CLI 에이전트 세션 확장 프로그램
- **<a>adding-new-engines</a>** - 새로운 에이전트 엔진(AI 코딩 에이전트) 추가를 위한 종합 가이드
- **[otel-queries](skills/otel-queries/SKILL.md)** - gh-aw 스팬을 위한 고정 OTEL 쿼리 루프: 로컬 JSONL 미러 또는 라이브 백엔드 사용, 텔레메트리 질문에 효율적으로 답변, 필요할 때만 후속 최적화 추진

### Safe Outputs 및 기능
- **[temporary-id-safe-output](skills/temporary-id-safe-output/SKILL.md)** - safe output 작업에 임시 ID 지원 추가
- **[http-mcp-headers](skills/http-mcp-headers/SKILL.md)** - HTTP MCP 헤더 시크릿 지원 구현

### 문서화 및 커뮤니케이션
- **[documentation](skills/documentation/SKILL.md)** - Diátaxis 프레임워크와 GitHub-flavored markdown을 사용한 문서화 가이드라인
- **[reporting](skills/reporting/SKILL.md)** - HTML details/summary 태그를 사용한 보고서 형식 가이드라인
- **[dictation](DICTATION.md)** - 받아쓰기 텍스트의 음성 인식 오류 수정
- **[agentic-chat](.github/aw/agentic-chat.md)** - 작업 설명 생성을 위한 AI 어시스턴트

### MCP 및 도구
- **[skillz-integration](skills/skillz-integration/SKILL.md)** - Docker를 사용한 Skillz MCP 서버 통합

**기억하세요**: 게으름을 유지하세요(Be LAZY) - 전문 지식이 실제로 필요할 때만 스킬을 로드하세요. 스킬을 미리 참조하지 마십시오.
