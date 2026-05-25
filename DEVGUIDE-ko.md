# 개발자 가이드 (Developer Guide)

## 개발 환경 설정

### 1. 리포지토리 클론 및 설정

```bash
# 리포지토리 클론
git clone https://github.com/github/gh-aw.git
cd gh-aw
```

### 2. 개발 종속성 설치

```bash
# 기본 Go 종속성 설치
make deps

# 전체 개발 환경용 (린터 포함)
make deps-dev
```

### 3. 개발 환경 빌드 및 검증

```bash
# GitHub CLI 인증 상태 확인
gh auth status

# 모든 테스트를 실행하여 정상 작동 확인
make test

# 코드 포맷팅 확인
make fmt-check

# 린터 실행 (golangci-lint 설치가 필요할 수 있음)
make lint

# 바이너리 빌드 및 테스트
make build
./gh-aw --help
```

### 4. 테스트를 위한 확장 프로그램 로컬 설치

```bash
# 로컬 버전의 gh-aw 확장 프로그램 설치
make install

# 설치 확인
gh aw --help
```

## 일반적인 개발 작업

이 섹션은 일반적인 개발 시나리오에 대한 빠른 답변을 제공합니다. 리포지토리에는 75개 이상의 Makefile 타겟이 있으며, 이 가이드는 적절한 명령을 빠르게 찾을 수 있도록 도와줍니다.

### 다음을 수행하고 싶을 때...

#### 코드 변경 사항을 빠르게 테스트하고 싶을 때
```bash
make test-unit  # 빠른 유닛 테스트 (~25초, 개발 중 권장)
```
**사용 시점**: 개발 중에 변경 사항에 대한 빠른 피드백을 받고 싶을 때.

#### 커밋하기 전에 모든 테스트를 실행하고 싶을 때
```bash
make test  # 통합 테스트를 포함한 모든 테스트 (~30초)
```
**사용 시점**: PR을 생성하기 전에 종합적인 검증을 수행하고 싶을 때.

#### gh-aw 바이너리를 빌드하고 싶을 때
```bash
make build  # sync-templates 및 sync-action-pins 포함 (~1.5초)
```
**사용 시점**: 코드 변경 후 바이너리를 컴파일하고 싶을 때.

**참고**: 빌드 시 다음 사항이 자동으로 동기화됩니다.
- `.github/`의 템플릿이 `pkg/cli/templates/`로 동기화됨
- `.github/aw/actions-lock.json`의 액션 핀이 `pkg/actionpins/data/action_pins.json` 및 `pkg/workflow/data/action_pins.json`으로 동기화됨

#### 커밋 전에 모든 것을 검증하고 싶을 때
```bash
make agent-finish  # 전체 검증 완료 (~10-15초)
```
**수행 내용**: deps-dev, fmt, lint, build, test-all, fix, recompile, dependabot, generate-schema-docs, generate-agent-factory, security-scan을 실행합니다.

**사용 시점**: 커밋 전에 모든 CI 체크를 통과하는지 확인하고 싶을 때.

#### 코드 포맷을 맞추고 싶을 때
```bash
make fmt  # Go, JavaScript, JSON 파일 포맷팅
```
**사용 시점**: 커밋 전 또는 린터가 포맷팅 문제를 보고했을 때.

#### 린터를 실행하고 싶을 때
```bash
make lint  # 전체 린팅 (포맷 확인 포함) (~5.5초)
```
**사용 시점**: 커밋 전에 코드 품질 문제를 잡고 싶을 때.

#### 변경된 파일에 대해서만 린터를 실행하고 싶을 때 (더 빠름)
```bash
make golint-incremental BASE_REF=origin/main  # PR에서 50-75% 더 빠름
```
**사용 시점**: 개발 중에 변경 사항에 대한 빠른 피드백을 받고 싶을 때.

#### 특정 워크플로를 컴파일하고 싶을 때
```bash
./gh-aw compile .github/workflows/my-workflow.md
```
**사용 시점**: 개별 워크플로 컴파일을 테스트할 때.

#### 다른 액션 리포지토리를 대상으로 컴파일하고 싶을 때

`github/gh-aw-actions`의 변경 사항을 개발 중일 때, 변경 사항이 릴리스되기 전에 사용자의 포크나 브랜치를 대상으로 워크플로를 컴파일해 보세요.

```bash
# 특정 브랜치나 SHA가 있는 포크를 대상으로 컴파일
./gh-aw compile --action-mode action \
  --actions-repo myorg/my-aw-actions \
  --action-tag my-feature-branch \
  .github/workflows/my-workflow.md

# 특정 SHA에 고정된 기본 리포지토리를 대상으로 컴파일
./gh-aw compile --action-mode action \
  --action-tag abc123def456 \
  .github/workflows/my-workflow.md
```

플래그 설명:
- `--action-mode action` — `--actions-repo` 사용 시 필수입니다. 스크립트를 로컬에 인라이닝하는 대신 외부 리포지토리의 GitHub Actions로 참조합니다.
- `--actions-repo <owner/repo>` — 기본 `github/gh-aw-actions` 리포지토리를 재정의합니다 (예: 개인 포크).
- `--action-tag <tag-or-sha>` — 액션 참조를 특정 태그, 브랜치 또는 커밋 SHA에 고정합니다.

**사용 시점**: 릴리스 전에 `github/gh-aw-actions`의 기능 브랜치에 대해 워크플로 컴파일을 검증할 때.

#### 변경 사항 발생 시 워크플로를 감시하고 자동 컴파일하고 싶을 때
```bash
make watch  # 또는: ./gh-aw compile --watch
```
**사용 시점**: 라이브 리로드(live reload)로 워크플로를 개발할 때.

#### 코드 변경 후 모든 워크플로를 재컴파일하고 싶을 때
```bash
make recompile  # 모든 .md 워크플로를 .lock.yml로 재컴파일
```
**사용 시점**: 컴파일러 코드나 워크플로 템플릿을 수정한 후.

**중요**: 워크플로 컴파일 로직을 변경한 후에는 항상 이 명령을 실행하세요.

#### 종속성을 처음으로 설치할 때
```bash
make deps      # Go 및 npm 종속성 설치 (첫 실행 시 ~1.5분)
make deps-dev  # 린터와 같은 개발 도구 추가 (첫 실행 시 ~5-8분)
```
**사용 시점**: 새로 클론한 후 또는 종속성이 변경되었을 때.

#### 빌드 결과물을 삭제하고 싶을 때
```bash
make clean  # 바이너리, 커버리지 파일, 보안 보고서 등 제거
```
**사용 시점**: 깨끗한 상태에서 시작하거나 빌드 문제를 해결할 때.

#### 보안 스캔을 실행하고 싶을 때
```bash
make security-scan  # gosec 및 govulncheck 실행
```
**사용 시점**: 릴리스 전 또는 취약점을 확인할 때.

#### 성능 벤치마크를 실행하고 싶을 때
```bash
make bench               # 모든 벤치마크 실행 (~30초)
make bench-compare       # benchstat 비교를 위해 더 많은 반복 횟수로 실행
make bench-memory        # pprof 출력을 포함한 메모리 프로파일링
```
**사용 시점**: 컴파일 성능 측정, 회귀 탐지 또는 최적화 시.

**결과 해석**:
- **ns/op**: 작업당 나노초 (낮을수록 좋음)
- **B/op**: 작업당 할당된 바이트 (낮을수록 좋음)
- **allocs/op**: 작업당 할당 횟수 (낮을수록 좋음)

**성능 기준선**:
- 단순한 워크플로: 컴파일 시간 100ms 미만
- 복잡한 워크플로: 컴파일 시간 500ms 미만
- MCP 사용이 많은 워크플로: 컴파일 시간 1초 미만

**벤치마크 결과 비교**:
```bash
make bench                    # 기준선 실행, bench_results.txt에 저장
# 코드 변경 수행
make bench-compare            # 비교 실행, bench_compare.txt에 저장
benchstat bench_results.txt bench_compare.txt  # 결과 비교
```

**메모리 프로파일링**:
```bash
make bench-memory                # mem.prof 및 cpu.prof 생성
go tool pprof -http=:8080 mem.prof  # 대화형 메모리 분석
go tool pprof -http=:8080 cpu.prof  # 대화형 CPU 분석
```

#### 느린 테스트를 확인하고 싶을 때
```bash
make test-perf  # 실행 시간이 가장 긴 10개의 테스트 표시
```
**사용 시점**: 테스트 스위트 성능을 최적화할 때.

#### actionlint로 워크플로를 검증하고 싶을 때
```bash
make actionlint  # 빌드에 의존함
```
**사용 시점**: 컴파일된 워크플로가 유효한 GitHub Actions인지 확인하고 싶을 때.

#### GitHub Actions를 최신 버전으로 업데이트하고 싶을 때
```bash
make update  # 액션 업데이트, 핀 동기화, 재빌드
```
**사용 시점**: 워크플로의 액션 버전을 업데이트할 때.

### 권장 개발 경로 (The Golden Path)

대부분의 개발 작업에서 다음 순서를 따르세요.

```bash
# 1. 최초 1회만 - 종속성 설치
make deps deps-dev  # 처음 실행 시 ~6-10분

# 2. 코드 변경 후 - 빌드
make build  # ~1.5초

# 3. 개발 중 - 빠른 피드백
make test-unit  # ~25초

# 4. 커밋 전 - 종합 검증
make agent-finish  # ~10-15초
```

### 테스트 타겟 선택 가이드

이 프로젝트에는 다양한 시나리오에 최적화된 여러 테스트 타겟이 있습니다.

| 타겟 | 속도 | 테스트 내용 | 사용 시점 |
|--------|-------|---------------|----------|
| `test-unit` | ~25초 | 유닛 테스트 전용 (통합 테스트 제외) | **권장**: 개발 중 빠른 반복 작업 시 |
| `test` | ~30초 | 유닛 + 모든 통합 테스트 | 커밋 전 종합 검증 시 |
| `test-integration-compile` | 가변적 | 워크플로 컴파일 통합 테스트 | 컴파일러 변경 사항을 구체적으로 테스트할 때 |
| `test-integration-mcp-playwright` | 가변적 | MCP Playwright 통합 테스트 | Playwright MCP 기능을 테스트할 때 |
| `test-integration-mcp-other` | 가변적 | 기타 MCP 통합 테스트 | GitHub/Config MCP 기능을 테스트할 때 |
| `test-integration-logs` | 가변적 | 로그 파싱 및 분석 테스트 | 로그 관련 기능을 테스트할 때 |
| `test-integration-workflow` | 가변적 | 워크플로 패키지 통합 테스트 | 워크플로 컴파일을 처음부터 끝까지 테스트할 때 |
| `test-all` | ~30초 | Go + JavaScript 테스트 | 전체 테스트 커버리지 확인 시 |
| `test-js` | 가변적 | JavaScript 전용 테스트 | JS 액션 코드를 테스트할 때 |
| `test-security` | 가변적 | 보안 회귀 테스트 | 보안 수정 사항을 검증할 때 |
| `test-coverage` | 가변적 | 커버리지 보고서 포함 테스트 | 테스트 커버리지를 분석할 때 |
| `test-perf` | 가변적 | 모든 테스트 + 실행 시간 분석 | 느린 테스트를 찾을 때 |

**빠른 결정 가이드**:
- **기능 개발 중인가요?** → `make test-unit`
- **커밋할 준비가 되었나요?** → `make test` 또는 `make agent-finish`
- **컴파일러 코드를 변경했나요?** → `make test-integration-compile`
- **JavaScript 작업을 하고 있나요?** → `make test-js`
- **보안에 민감한 변경인가요?** → `make test-security`

### 예상 출력 및 소요 시간

| 명령 | 예상 시간 | 예상 결과 |
|---------|-----------------|-----------------|
| `make build` | ~1.5초 | 바이너리 생성됨: `./gh-aw` |
| `make test-unit` | ~25초 | 모든 유닛 테스트 통과 |
| `make test` | ~30초 | 모든 테스트 통과 (유닛 + 통합) |
| `make lint` | ~5.5초 | 코드 품질 체크 통과 |
| `make fmt` | ~2초 | 코드 포맷팅 성공 |
| `make deps` | ~1.5분 (최초) | 종속성 설치됨 |
| `make deps-dev` | ~5-8분 (최초) | 개발 도구 설치됨 |
| `make agent-finish` | ~10-15초 | 전체 검증 통과 |
| `make recompile` | 가변적 | 모든 워크플로 컴파일됨 |
| `make clean` | ~5초 | 빌드 결과물 제거됨 |

### 일반적인 오류 시나리오

#### "golangci-lint is not installed"
**해결책**: `make deps-dev`를 실행하여 개발 종속성을 설치하세요.

#### "Node.js version X is not supported"
**해결책**: Dev Container 또는 GitHub Codespace를 사용하세요. 일반적인 개발 환경은 지원되지 않습니다 ([CONTRIBUTING.md](CONTRIBUTING.md#prerequisites) 참조).

#### `git pull` 후 테스트 실패
**해결책**: 종속성과 바이너리를 재빌드하세요.
```bash
make deps
make build
make test
```

#### 워크플로 컴파일 실패
**해결책**: 최신 바이너리를 빌드하고 템플릿을 동기화했는지 확인하세요.
```bash
make build
make recompile
```

#### "cannot find package" 오류
**해결책**: 정리 후 종속성을 재설치하세요.
```bash
make clean
make deps
make build
```

## 워크플로 컴파일 (Workflow Compilation)

### 워크플로 유형 및 컴파일 기대 사항

리포지토리에는 두 가지 유형의 워크플로 파일이 있습니다.

#### 1. 독립형 워크플로 (메인 워크플로)
- 위치: `.github/workflows/*.md`
- **필수**: 실행 시점을 정의하는 `on:` 트리거가 있어야 함
- `./gh-aw compile <workflow>.md`로 직접 컴파일 가능
- **예상 컴파일 성공률**: 독립형 워크플로의 100%가 성공적으로 컴파일되어야 함

예시:
```yaml
---
on:
  issues:
    types: [opened]
engine: copilot
---
```

#### 2. 공유 워크플로 구성 요소 (Shared Workflow Components)
- 위치: `.github/workflows/shared/**/*.md`
- **주의**: `on:` 트리거가 없음 (부분적인 구성 파일임)
- 다른 워크플로의 `imports:` 필드를 통해 가져오도록 설계됨
- **직접 컴파일할 수 없음** (이는 의도된 동작임)

공유 워크플로 예시:
```yaml
---
safe-outputs:
  app:
    app-id: ${{ vars.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}
---
```

공유 워크플로 사용 방법:
```yaml
---
on:
  issues:
    types: [opened]
imports:
  - .github/workflows/shared/app-config.md
engine: copilot
---
```

### 컴파일 성공률

최신 감사 결과:
- **전체 워크플로 파일**: 175개
- **독립형 워크플로**: 127개 (100% 컴파일 성공)
- **공유 구성 요소**: 48개 (의도적으로 직접 컴파일 불가능)

### 공유 워크플로가 컴파일되지 않는 이유

공유 워크플로는 다음과 같은 재사용 가능한 구성 조각입니다.
1. 공통 구성 제공 (예: safe-outputs, MCP 서버 구성)
2. 컴파일 중에 독립형 워크플로에 병합됨
3. 이를 가져오는 워크플로로부터 문맥을 상속받으므로 트리거가 필요 없음

공유 워크플로를 직접 컴파일하려고 하면 이 패턴을 설명하는 안내 메시지가 표시됩니다.

## 빌드 도구 (Build Tools)

이 프로젝트는 `tools.go`를 사용하여 빌드 시 도구 종속성을 추적합니다. 이를 통해 모든 개발자가 동일한 버전의 도구를 사용하도록 보장합니다.

### 도구 설치

```bash
make tools
```

이 명령은 `go.mod`에 지정된 버전으로 `tools.go`에 나열된 모든 도구를 설치합니다.

- **golangci-lint**: 종합적인 체크 기능을 갖춘 Go 린터
- **actionlint**: GitHub Actions 워크플로 린터
- **gosec**: Go 보안 린터
- **gopls**: IDE 지원을 위한 Go 언어 서버
- **govulncheck**: Go 취약점 스캐너

### 새 도구 추가하기

1. `tools.go`에 빈 임포트(blank import)를 추가합니다.
   ```go
   _ "github.com/example/tool/cmd/tool"
   ```

2. 종속성을 업데이트합니다.
   ```bash
   go get github.com/example/tool/cmd/tool@latest
   go mod tidy
   ```

3. 설치: `make tools`

### 도구 버전 관리

도구 버전은 `go.mod` 및 `go.sum`에 고정되어 다음을 보장합니다.

- **일관성**: CI와 로컬 개발 환경에서 동일한 도구 버전 사용
- **재현성**: 도구 버전이 버전 제어 시스템(Git)에 의해 관리됨
- **단순함**: 단일 명령으로 모든 도구 설치
- **가시성**: `tools.go`를 통해 모든 빌드 도구를 한눈에 파악 가능

```bash
# 로컬 버전의 gh-aw 확장 프로그램 설치
make install

# 설치 확인
gh aw --help
```

## 테스트 (Testing)

### 테스트 구조

이 프로젝트는 여러 레벨에서 종합적인 테스트를 수행합니다.

#### 유닛 테스트 (Unit Tests)
```bash
# 특정 패키지 테스트 실행
go test ./pkg/cli -v
go test ./pkg/parser -v  
go test ./pkg/workflow -v

# 모든 유닛 테스트 실행
make test
```

#### 엔드 투 엔드 테스트 (End-to-End Tests)
```bash
# 종합적인 테스트 검증
make test-script
```

### 새 테스트 추가하기

1. **유닛 테스트**: `pkg/*/package_test.go`에 추가하세요.
2. **기존 패턴 준수**: 현재 테스트의 구조를 참고하세요.

### CI 테스트 결과물 (Artifacts)

CI 워크플로는 다운로드하여 분석할 수 있는 시간 정보가 포함된 JSON 테스트 결과물을 생성합니다.

#### 사용 가능한 결과물

- **test-result-unit.json**: 시간 데이터가 포함된 유닛 테스트 결과
- **test-result-integration-*.json**: 각 테스트 그룹별 통합 테스트 결과

#### JSON 형식

각 테스트 결과 파일은 테스트 이벤트가 포함된 줄바꿈 구분 JSON (ndjson) 형식입니다.

```json
{"Time":"2025-12-12T13:17:30Z","Action":"pass","Package":"github.com/github/gh-aw/pkg/logger","Elapsed":0.022}
```

주요 필드:
- `Time`: ISO 8601 타임스탬프
- `Action`: 테스트 이벤트 (`start`, `run`, `pass`, `fail`, `output`)
- `Package`: 테스트 중인 Go 패키지
- `Test`: 테스트 이름 (해당하는 경우)
- `Elapsed`: 테스트 소요 시간 (초)
- `Output`: 테스트 출력 (`output` 액션인 경우)

#### 테스트 시간 분석

결과물에서 시간 정보를 추출하려면:

```bash
# 워크플로 실행에서 결과물 다운로드
gh run download <run-id>

# 가장 느린 테스트 추출
cat test-result-unit.json | jq -r 'select(.Action == "pass" and .Test != null) | "\(.Elapsed)s \(.Test)"' | sort -rn | head -20

# 패키지 레벨 시간 확인
cat test-result-unit.json | jq -r 'select(.Action == "pass" and .Test == null) | "\(.Elapsed)s \(.Package)"' | sort -rn
```

#### 테스트 데이터 활용

JSON 형식을 통해 다양한 분석이 가능합니다.
- 여러 실행에 걸쳐 느린 테스트 식별
- 시간에 따른 테스트 성능 추세 추적
- 결과 비교를 통한 불안정한 테스트(flaky tests) 탐지
- 테스트 실행 보고서 생성

## CLI 명령 개발 (CLI Command Development)

`gh aw`를 위한 새로운 CLI 명령을 개발할 때는 코드베이스 전반의 일관성을 유지하기 위해 확립된 패턴과 컨벤션을 따르세요.

### 빠른 시작 가이드

1. **명령 파일 생성**: `pkg/cli/command_name_command.go`
2. **테스트 파일 생성**: `pkg/cli/command_name_command_test.go`
3. **구조 패턴 준수** (아래 참조)
4. **표준 플래그 사용**: `flags.go`에 정의된 플래그 활용
5. **종합적인 테스트 구현**
6. **검증 실행**: `make agent-finish`

### 표준 명령 구조

```go
package cli

import (
    "fmt"
    "os"
    
    "github.com/github/gh-aw/pkg/console"
    "github.com/github/gh-aw/pkg/logger"
    "github.com/spf13/cobra"
)

// cli:command_name 컨벤션을 따르는 로거 네임스페이스
var commandLog = logger.New("cli:command_name")

// NewCommandNameCommand 명령을 생성합니다
func NewCommandNameCommand() *cobra.Command {
    cmd := &cobra.Command{
        Use:   "command-name <arg>",
        Short: "80자 이내의 짧은 설명 (마침표 없음)",
        Long: `문맥과 예시를 포함한 상세 설명.

이 명령은:
- 유용한 작업을 수행함
- 입력을 검증함
- 유용한 피드백을 제공함

예시:
  gh aw command-name arg              # 기본 사용법
  gh aw command-name arg -v           # 상세 출력
  gh aw command-name arg --flag val   # 옵션 사용`,
        Args: cobra.ExactArgs(1),
        RunE: func(cmd *cobra.Command, args []string) error {
            // 플래그 파싱
            verbose, _ := cmd.Flags().GetBool("verbose")
            flagValue, _ := cmd.Flags().GetString("flag-name")
            
            // 메인 함수 호출
            return RunCommandName(args[0], flagValue, verbose)
        },
    }
    
    // 플래그 추가
    cmd.Flags().StringP("flag-name", "f", "default", "플래그 설명")
    
    return cmd
}

// RunCommandName 명령 로직을 실행합니다 (테스트 가능)
func RunCommandName(arg string, flagValue string, verbose bool) error {
    commandLog.Printf("Starting: arg=%s, flag=%s", arg, flagValue)
    
    // 조기 입력 검증
    if arg == "" {
        return fmt.Errorf("argument cannot be empty")
    }
    
    // 로직 실행
    result, err := processCommand(arg, flagValue)
    if err != nil {
        commandLog.Printf("Failed: %v", err)
        return fmt.Errorf("failed to process: %w", err)
    }
    
    // 결과 출력
    fmt.Fprintln(os.Stderr, console.FormatSuccessMessage(result))
    
    commandLog.Print("Completed successfully")
    return nil
}
```

### 명명 규칙 (Naming Conventions)

| 요소 | 패턴 | 예시 |
|---------|---------|---------|
| **명령 파일** | `*_command.go` | `audit_command.go` |
| **테스트 파일** | `*_command_test.go` | `audit_command_test.go` |
| **로거** | `cli:command_name` | `logger.New("cli:audit")` |
| **생성자** | `NewXCommand()` | `NewAuditCommand()` |
| **실행기** | `RunX(...)` | `RunAuditWorkflowRun(...)` |
| **설정** | `XConfig` | `AuditConfig` |

### 표준 플래그

일관성을 위해 `flags.go`의 헬퍼 함수를 사용하세요.

```go
import "github.com/github/gh-aw/pkg/cli"

// 공통 플래그 추가
addEngineFlag(cmd)          // --engine/-e (AI 엔진 재정의)
addRepoFlag(cmd)            // --repo/-r (대상 리포지토리)
addOutputFlag(cmd, dir)     // --output/-o (출력 디렉토리)
addJSONFlag(cmd)            // --json/-j (JSON 출력)
```

**예약된 짧은 플래그**: `-v` (verbose), `-e` (engine), `-r` (repo), `-o` (output), `-j` (json), `-f` (force/file), `-w` (watch)

### 출력 및 오류 처리

**모든 출력은 stderr로 가야 합니다** (JSON 제외).

```go
// ✅ 올바름 - 콘솔 포맷팅 사용, stderr
fmt.Fprintln(os.Stderr, console.FormatSuccessMessage("Success"))
fmt.Fprintln(os.Stderr, console.FormatInfoMessage("Processing..."))
fmt.Fprintln(os.Stderr, console.FormatWarningMessage("Warning"))
fmt.Fprintln(os.Stderr, console.FormatErrorMessage(err.Error()))

// ❌ 잘못됨 - 일반 출력, stdout
fmt.Println("Success")
fmt.Printf("Status: %s\n", status)
```

**문맥을 포함한 오류 래핑 (Error Wrapping)**:

```go
// ✅ 올바름 - 문맥 + 래핑
if err != nil {
    return fmt.Errorf("failed to process workflow: %w", err)
}

// ❌ 잘못됨 - 문맥 없음
if err != nil {
    return err
}
```

### 테스트 요구 사항

모든 명령은 포괄적인 테이블 기반 테스트가 필요합니다.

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
            input:     "test",
            expected:  "Success",
            shouldErr: false,
        },
        {
            name:      "빈 입력",
            input:     "",
            shouldErr: true,
        },
        {
            name:      "잘못된 형식",
            input:     "invalid@",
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

**테스트 커버리지 필수 항목**:
- 유효한 입력
- 잘못된 입력 (비어 있음, 잘못된 형식, 범위를 벗어남)
- 에지 케이스 (nil, 빈 배열, 경계값)
- 플래그 조합
- 오류 조건

### 도움말 텍스트 가이드라인

**짧은 설명 (Short description)**:
- 80자 이내
- 행동 중심 (동사로 시작)
- 끝에 마침표 없음
- 명확하고 간결하게

**상세 설명 (Long description)**:
- 개요 (무엇을 하는지)
- 문맥 (언제 사용하는지)
- 상세 내용 (동작 방식, 옵션)
- 최소 3개의 실용적인 예시

워크플로 명령의 경우 **WorkflowIDExplanation**을 포함하세요.

```go
import "github.com/github/gh-aw/pkg/cli"

Long: `설명...

` + cli.WorkflowIDExplanation + `

예시:
  ...`,
```

### 명령 개발 체크리스트

새 명령을 생성할 때 다음 사항을 확인하세요.

- [ ] `pkg/cli/`에 `*_command.go`로 명명된 파일
- [ ] 로거: `logger.New("cli:command_name")`
- [ ] `NewXCommand()` 및 `RunX()` 함수 정의됨
- [ ] 짧은 설명 80자 미만, 마침표 없음
- [ ] 상세 설명과 3개 이상의 예시
- [ ] 해당되는 경우 표준 플래그 사용
- [ ] 조기 입력 검증 구현됨
- [ ] 모든 출력에 콘솔 포맷팅 적용됨
- [ ] 모든 출력이 stderr로 나감 (JSON 제외)
- [ ] 오류가 문맥과 함께 래핑됨
- [ ] 테스트 파일 `*_command_test.go` 생성됨
- [ ] 여러 시나리오가 포함된 테이블 기반 테스트
- [ ] 유효, 무효, 에지 케이스 테스트 완료
- [ ] `make test-unit` 통과
- [ ] `make agent-finish` 통과

### 파일 구성 패턴

**단순한 명령** (500줄 미만): 단일 파일
```
command_name_command.go
command_name_command_test.go
```

**복잡한 명령** (500줄 이상): 관심사별로 파일 분리
```
command_name_command.go       # 명령 정의
command_name_config.go        # 설정 타입
command_name_helpers.go       # 유틸리티 함수
command_name_validation.go    # 검증 로직
command_name_orchestrator.go  # 메인 오케스트레이션
```

### 상세 문서

다음을 포함한 완전한 명령 개발 패턴은 아래 파일을 참조하세요.
- 피해야 할 안티 패턴
- 테스트가 포함된 완전한 예제
- 오류 처리 모범 사례
- 복잡한 명령을 위한 고급 패턴

참조: **[scratchpad/cli-command-patterns.md](scratchpad/cli-command-patterns.md)**

### 관련 가이드라인

- **테스트**: [scratchpad/testing.md](scratchpad/testing.md) - 종합 테스트 프레임워크
- **콘솔 출력**: [skills/console-rendering/SKILL.md](skills/console-rendering/SKILL.md) - 출력 포맷팅
- **오류 메시지**: [skills/error-messages/SKILL.md](skills/error-messages/SKILL.md) - 오류 메시지 스타일
- **코드 구성**: [scratchpad/code-organization.md](scratchpad/code-organization.md) - 파일 구조 패턴

## 디버깅 및 문제 해결

### 일반적인 개발 문제

#### 빌드 실패
```bash
# 정리 후 재빌드
make clean
make deps-dev  # 전체 개발 종속성을 위해 deps-dev 사용
make build
```

#### 테스트 실패
```bash
# 상세 출력과 함께 특정 테스트 실행
go test ./pkg/cli -v -run TestSpecificFunction

# 테스트 종속성 확인
go mod verify
go mod tidy
```

#### 린터 문제
```bash
# 포맷팅 문제 수정
make fmt

# 린터 경고 해결
make lint

# actionlint로 워크플로 검증
make actionlint
```

### 로컬 증분 린팅 (Incremental Linting)

변경된 파일만 체크하여 린팅 속도를 높입니다.

```bash
# origin/main 이후의 변경 사항 린팅
make golint-incremental BASE_REF=origin/main

# 이는 CI에서 PR에 사용하는 것과 동일하며 50-75% 더 빠릅니다!
```

이는 전체 리포지토리 스캔을 기다리지 않고 변경 사항에 대한 빠른 피드백을 원하는 PR 작업 시 특히 유용합니다.

증분 방식은 `golangci-lint --new-from-rev`를 사용하여 지정된 기준점과 다른 파일만 분석하여 상당한 성능 향상을 제공합니다.
- **전체 린트** (`make lint`): 전체 리포지토리 스캔
- **증분 린트** (`make golint-incremental`): 변경된 파일만 스캔 - PR에서 보통 50-75% 빠름

**각 방식의 사용 시점:**
- 빠른 피드백을 위해 개발 중에는 `make golint-incremental BASE_REF=origin/main` 사용
- 최종 커밋 전에는 종합적인 확인을 위해 `make lint` 사용

## 보안 스캔 (Security Scanning)

이 프로젝트는 취약점, 코드 스멜(code smells), 종속성 문제를 탐지하기 위한 자동 보안 스캔을 포함합니다.

### 로컬에서 보안 스캔 실행하기

```bash
# 모든 보안 스캔 실행 (gosec, govulncheck)
make security-scan

# 개별 스캔 실행
make security-gosec      # Go 보안 린터
make security-govulncheck # Go 취약점 데이터베이스 체크
```

### 보안 스캔 도구

- **gosec**: 소스 코드의 보안 문제를 탐지하는 Go용 정적 분석 도구
- **govulncheck**: 종속성의 알려진 취약점을 확인하는 Go 공식 도구

### 결과 해석

#### Gosec 결과
- 결과는 `gosec-report.json`에 저장됩니다.
- 심각도(HIGH, MEDIUM, LOW)별로 결과를 검토하세요.
- 오탐(False positive)은 `// #nosec G<rule-id>` 주석으로 억제할 수 있습니다.

#### Govulncheck 결과
- 직접 및 간접 종속성의 취약점을 보여줍니다.
- 취약한 코드 경로가 실제로 호출되는지 여부를 나타냅니다.
- 영향을 받는 종속성을 업데이트하여 문제를 해결하세요.

### 오탐(False Positive) 억제하기

#### Gosec
```go
// 특정 규칙 억제
// #nosec G104
err := someFunction() // 오류를 명시적으로 무시함

// 여러 규칙 억제
// #nosec G101 G102
secret := "example" // 알려진 테스트 값
```

#### Govulncheck
- 인라인 억제 기능은 제공되지 않습니다.
- 종속성을 업데이트하거나 보안 리뷰에서 수용된 위험으로 문서화하세요.

### CI/CD 통합

보안 스캔은 다음 시점에 자동으로 실행됩니다.
- 일일 예약 스캔 (06:00 AM UTC)
- 수동 워크플로 실행 (workflow dispatch)

결과는 SARIF 형식으로 GitHub Security 탭에 업로드됩니다.

### 보안 스캔 제외 항목

gosec 보안 제외 항목에 대한 상세 문서는 **<a>Gosec Security Exclusions</a>**를 참조하세요.

이 문서는 다음을 제공합니다.
- 글로벌 및 파일별 제외 항목의 전체 목록
- 컴플라이언스 추적을 위한 CWE 매핑
- 상세한 근거 및 완화 전략
- `#nosec` 주석을 위한 억제 가이드라인
- 컴플라이언스 및 감사 추적 정보

### 개발 팁

1. **상세 테스트 사용**: 상세한 출력을 위해 `go test -v`를 사용하세요.
2. **자주 테스트 실행**: 변경 사항이 기존 기능을 깨뜨리지 않는지 확인하세요.
3. **포맷팅 확인**: 커밋 전에 `make fmt`를 실행하세요.
4. **철저한 검증**: 풀 리퀘스트 전에 `go run test_validation.go`를 실행하세요.

## 릴리스 프로세스

## 아키텍처 패턴 (Architectural Patterns)

이 코드베이스에서 사용되는 아키텍처 패턴을 이해하면 일관성 있는 기여를 하는 데 도움이 됩니다.

### 핵심 디자인 패턴

#### 1. 생성 함수 패턴 (Create Functions Pattern)

코드베이스는 GitHub API 작업을 위해 일관된 패턴을 사용합니다.

- **엔티티 타입당 하나의 파일**: `create_issue.go`, `create_pull_request.go`, `create_discussion.go`
- **일관된 구조**: 설정 파싱, 검증, 작업 생성
- **병렬 개발**: 각 생성 유형은 독립적임

**구조 예시**:
```go
// create_issue.go 에서
type CreateIssuesConfig struct { ... }
func (c *Compiler) parseCreateIssuesConfig(...) *CreateIssuesConfig
func (c *Compiler) generateCreateIssuesJob(...) map[string]any
```

#### 2. 엔진 아키텍처

각 AI 엔진은 일관된 패턴을 따릅니다.

- **개별 파일**: `copilot_engine.go`, `claude_engine.go`, `codex_engine.go`
- **공통 유틸리티**: `engine_helpers.go`에 공통 기능 포함
- **명확한 인터페이스**: 모든 엔진은 공통 메서드를 구현함

**주요 파일**:
- `agentic_engine.go` - 기본 엔진 인터페이스
- `<engine>_engine.go` - 엔진별 구현
- `engine_helpers.go` - 공유 헬퍼 함수
- `engine_helpers_test.go` - 공통 테스트 유틸리티

#### 3. 컴파일러 아키텍처

컴파일러는 책임에 따라 구성됩니다.

- `compiler.go` - 메인 컴파일 오케스트레이션
- `compiler_yaml.go` - YAML 생성 로직
- `compiler_jobs.go` - 작업 생성 로직
- `compiler_test.go` - 종합적인 테스트 커버리지

이러한 분리를 통해 서로 충돌 없이 다양한 측면에서 작업할 수 있습니다.

#### 4. 표현식 빌딩 (Expression Building)

표현식 시스템(`expressions.go`)은 응집력 있는 설계를 보여줍니다.

- 모든 표현식 관련 로직이 한 파일에 있음
- 복잡한 조건을 위한 트리 기반 구조
- 깔끔한 추상화 (ConditionNode 인터페이스)
- `expressions_test.go`의 종합적인 테스트

### 파일 구성 모범 사례

#### ✅ 좋은 패턴

1. **집중된 파일**: 각 파일은 명확하고 단일한 책임을 가짐
2. **설명적인 이름**: 파일 이름이 용도를 명확히 나타냄
3. **함께 위치한 테스트**: 테스트가 구현 코드 옆에 있음
4. **적절한 크기**: 대부분의 파일이 500줄 미만임

#### ❌ 피해야 할 안티 패턴

1. **갓 파일 (God files)**: 하나의 파일이 너무 많은 일을 함
2. **모호한 명명**: 문맥 없는 `utils.go`, `helpers.go`
3. **관심사 혼합**: 한 파일에 서로 무관한 기능이 섞여 있음
4. **방대한 테스트**: 모든 테스트가 하나의 거대한 파일에 있음

### 언제 새 파일을 만들어야 하나요?

이 결정 트리를 사용하세요.

1. **새로운 safe output 유형인가요?** → `create_<entity>.go`
2. **새로운 AI 엔진인가요?** → `<engine>_engine.go`
3. **새로운 도메인 기능인가요?** → `<feature>.go`
4. **파일이 800줄을 넘나요?** → 분리 고려
5. **독립적인 기능인가요?** → 새 파일 생성

### 코드 구성 가이드라인

#### 파일 크기 목표

- **소형** (50-200줄): 단순 유틸리티, 헬퍼
- **중형** (200-500줄): 기능 구현
- **대형** (500-800줄): 복잡한 기능
- **초대형** (800줄 이상): 핵심 인프라 전용

#### 명명 규칙

- **생성 작업**: `create_<entity>.go`
- **엔진**: `<engine>_engine.go`
- **기능**: `<feature>.go`
- **헬퍼**: `<subsystem>_helpers.go`
- **테스트**: `<feature>_test.go`, `<feature>_integration_test.go`

### 패키지 구조

```text
pkg/workflow/
├── create_*.go              # GitHub 엔티티 생성
├── *_engine.go              # AI 엔진 구현
├── engine_helpers.go        # 공유 엔진 유틸리티
├── compiler*.go             # 컴파일 로직
├── expressions.go           # 표현식 빌딩
├── validation.go            # 스키마 검증
├── strings.go               # 문자열 유틸리티
└── *_test.go                # 코드 옆에 있는 테스트
```

### 테스트 아키텍처

#### 테스트 구성

- **유닛 테스트**: `feature_test.go` - 빠르고 집중된 테스트
- **통합 테스트**: `feature_integration_test.go` - 컴포넌트 간 테스트
- **시나리오 테스트**: `feature_scenario_test.go` - 특정 유스케이스 테스트

#### 테스트 명명

테스트 내용을 설명하는 명확한 이름을 사용하세요.
- ✅ `create_issue_assignees_test.go` - 명확한 목적
- ✅ `engine_error_patterns_infinite_loop_test.go` - 특정 시나리오
- ❌ `test_utils.go` - 너무 모호함

### 아키텍처에 기여하기

새로운 기능을 추가할 때:

1. **기존 패턴 준수** - 비슷한 기능을 먼저 찾아보세요.
2. **파일을 집중된 상태로 유지** - 파일당 하나의 책임을 부여하세요.
3. **설명적인 이름 사용** - 미래의 자신과 동료를 위해 중요합니다.
4. **코드와 함께 테스트 작성** - 테스트를 미루지 마세요.
5. **패턴 문서화** - 새로운 패턴을 도입할 때 이 가이드를 업데이트하세요.

상세 내용은 [Code Organization Patterns](scratchpad/code-organization.md)를 참조하세요.



### 릴리스 필수 조건

릴리스를 생성하기 전에 다음 사항을 확인하세요.

- GitHub 리포지토리에 대한 **메인테이너 권한**
- 태그 생성을 위한 **푸시 권한**
- GitHub 릴리스 생성을 위한 **쓰기 권한**
- main 브랜치에서 **모든 테스트 통과**

### 릴리스 유형

이 프로젝트는 시맨틱 버저닝(semver)을 사용합니다.
- **메이저** (v2.0.0): 파괴적인 API 변경, 호환되지 않는 업데이트
- **마이너** (v1.1.0): 새로운 기능, 하위 호환성 유지
- **패치** (v1.0.1): 버그 수정, 하위 호환성 유지

### 공식 릴리스 프로세스

릴리스는 Git 태그를 생성할 때 **GitHub Actions에 의해 자동으로 처리**됩니다. 프로세스는 다음과 같습니다.

#### 1. 릴리스 준비

```bash
# 최신 변경 사항이 포함된 main 브랜치인지 확인
git checkout main
git pull origin main

# 안정성 확보를 위해 모든 테스트 실행
make test
make lint
make fmt-check

# 로컬에서 빌드 테스트
make build-all
```

#### 2. 릴리스 태그 생성 및 푸시

패치 릴리스(버그 수정)의 경우 자동화된 Makefile 타겟을 사용할 수 있습니다.

```bash
# 자동 패치 릴리스 - 현재 버전을 찾아 패치 번호를 올림
make patch-release

# 자동 마이너 릴리스 - 현재 버전을 찾아 마이너 번호를 올림
make minor-release
```

또는 수동으로 태그를 생성합니다.

```bash
# 시맨틱 버저닝을 따르는 새 태그 생성
# x.y.z를 실제 버전 번호로 교체
git tag -a v1.0.0 -m "Release v1.0.0"

# 태그를 푸시하여 릴리스 워크플로 트리거
git push origin v1.0.0
```

#### 3. 자동화된 릴리스 프로세스

`v*.*.*` 패턴과 일치하는 태그를 푸시하면 GitHub Actions가 자동으로 다음을 수행합니다.

1. **테스트 실행**: 코드 품질 보장
2. **교차 플랫폼 바이너리 빌드**: `gh-extension-precompile` 사용
3. **GitHub 릴리스 생성**:
   - Linux용 프리컴파일 바이너리 (amd64, arm64)
   - macOS용 프리컴파일 바이너리 (amd64, arm64) 
   - Windows용 프리컴파일 바이너리 (amd64)
   - 자동 변경 이력(Changelog) 생성

#### 4. 릴리스 확인

GitHub Actions 워크플로가 완료된 후:

```bash
# 릴리스가 성공적으로 생성되었는지 확인
gh release list

# 기존 확장 프로그램 제거 (있는 경우)
gh extension remove gh-aw || true

# GitHub CLI 확장 프로그램으로 설치 테스트
gh extension install github/gh-aw@v1.0.0
gh aw --help
```

### 릴리스 워크플로 상세 내용

릴리스는 `.github/workflows/release.yml`에 의해 오케스트레이션됩니다.
- **트리거**: `v*.*.*` 패턴의 Git 태그 또는 수동 실행
- **환경**: `go.mod`의 Go 버전이 설치된 최신 Ubuntu
- **권한**: Contents (쓰기), packages (쓰기), ID token (쓰기)
- **결과물**: 교차 플랫폼 바이너리, Docker 이미지, 체크섬(checksums)

### 롤백(Rollback) 프로세스

릴리스에 심각한 문제가 있는 경우:

1. **즉각 조치**: GitHub에서 해당 릴리스 삭제
   ```bash
   gh release delete v1.0.0 --yes
   git tag -d v1.0.0
   git push origin :refs/tags/v1.0.0
   ```

2. **장기 조치**: 수정 사항이 포함된 새 릴리스 생성

### 현재 릴리스 인프라 상태

프로젝트에는 완전한 자동 릴리스 시스템이 갖춰져 있습니다.

- ✅ **GitHub Actions 워크플로** (`.github/workflows/release.yml`)
- ✅ **교차 플랫폼 바이너리 빌드** (`gh-extension-precompile` 활용)
- ✅ **시맨틱 버저닝** (Git 태그 기반)

이 시스템은 **운영 환경 적용 준비**가 완료되었으며, GitHub CLI 확장 프로그램에 권장되는 공식 `gh-extension-precompile` 액션을 사용합니다.

### 릴리스 노트 및 변경 이력

릴리스 노트는 다음을 기반으로 자동 생성됩니다.
- 릴리스 간의 **커밋 메시지**
- **풀 리퀘스트 제목** 및 설명
- 더 나은 변경 이력 생성을 위해 **Conventional Commits** 형식을 권장합니다.

변경 이력 품질을 높이려면 다음과 같은 커밋 메시지를 사용하세요.
```bash
git commit -m "feat: 새 워크플로 명령 추가"
git commit -m "fix: Windows에서의 경로 처리 문제 해결"
git commit -m "docs: 설치 지침 업데이트"
```

### 버전 관리

- **버전 정보**는 빌드 시 자동으로 주입됩니다.
- **현재 버전**은 Git 태그(`git describe --tags`)에서 가져옵니다.
- **수동 버전 파일**을 업데이트할 필요가 없습니다.
- **빌드 메타데이터**에 커밋 해시와 빌드 날짜가 포함됩니다.
