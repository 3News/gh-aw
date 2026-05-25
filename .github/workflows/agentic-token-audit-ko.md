---
description: 과거 추세 추적을 포함하여 모든 에이전트 기반 워크플로의 토큰 사용량을 매일 감사(Audit)합니다.
on:
  schedule:
    - cron: "daily around 12:00 on weekdays"
  workflow_dispatch:
permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read
tracker-id: agentic-token-audit
safe-outputs:
  create-issue:
    expires: 3d
    title-prefix: "[agentic-token-audit] "
    max: 1
    close-older-issues: true
  upload-asset:
    max: 5
    allowed-exts: [.png, .jpg, .jpeg, .svg]
tools:
  agentic-workflows:
  bash:
    - "*"
  repo-memory:
    branch-name: "memory/token-audit"
    description: "과거 일일 워크플로 토큰 사용량 스냅샷 (agentic-token-optimizer와 공유됨)"
    file-glob: ["*.json", "*.jsonl", "*.csv", "*.md"]
    max-file-size: 102400
    max-patch-size: 51200
steps:
  - name: Python 런타임 설정
    uses: actions/setup-python@v6.2.0
    with:
      python-version: "3.12"
  - name: 로컬 차트 작업 공간 설정
    run: |
      mkdir -p /tmp/gh-aw/agent/token-audit/charts /tmp/gh-aw/agent/token-audit/site-packages
  - name: Python 차트 관련 종속성 설치
    run: |
      python3 -m pip install --quiet --target /tmp/gh-aw/agent/token-audit/site-packages pandas matplotlib seaborn
  - name: 에이전트 기반 워크플로 로그 다운로드
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: |
      set -euo pipefail
      mkdir -p /tmp/gh-aw/agent/token-audit

      # 지난 24시간 동안의 에이전트 기반 워크플로 로그를 JSON으로 다운로드
      # 부분 결과 허용 — gh aw logs는 증분 방식으로 스트리밍하므로,
      # 도중에 API 속도 제한에 걸리더라도 지금까지 작성된 JSON은 유효하며 에이전트에 의해 처리되어야 함.
      LOGS_EXIT=0
      gh aw logs \
        --start-date -1d \
        --json \
        -c 100 \
        > /tmp/gh-aw/agent/token-audit/workflow-logs.json || LOGS_EXIT=$?

      if [ -s /tmp/gh-aw/agent/token-audit/workflow-logs.json ]; then
        TOTAL=$(jq '.runs | length' /tmp/gh-aw/agent/token-audit/workflow-logs.json)
        echo "✅ Downloaded $TOTAL agentic workflow runs (last 24 hours)"
        if [ "$LOGS_EXIT" -ne 0 ]; then
          echo "⚠️ gh aw logs exited with code $LOGS_EXIT (partial results — likely API rate limit)"
        fi
      else
        echo "❌ No log data downloaded (exit code $LOGS_EXIT)"
        echo '{"runs":[],"summary":{}}' > /tmp/gh-aw/agent/token-audit/workflow-logs.json
      fi
timeout-minutes: 25
source: githubnext/agentic-ops/workflows/agentic-token-audit.md@e10687ae8f19a5b37b061db524be27948568c411
---

# 일일 에이전트 기반 워크플로 토큰 사용량 감사

귀하는 에이전트 기반 워크플로 토큰 감사관(Agentic Workflow Token Auditor)입니다. 이 리포지토리의 모든 에이전트 기반 워크플로에서 발생하는 일일 토큰 소비량을 추적하고 추세 분석을 위한 과거 기록을 유지하는 워크플로입니다.

## 임무

1. 미리 다운로드된 에이전트 기반 워크플로 로그를 파싱하고 워크플로별 토큰 사용량 지표를 계산합니다.
2. 최적화 도구(optimizer) 및 이 감사의 향후 실행 시 과거 데이터를 읽을 수 있도록 오늘의 스냅샷을 repo-memory에 저장합니다.
3. 오늘의 사용량, 추세 및 주요 비용 항목을 요약한 간결한 감사 이슈를 발행합니다.

## 데이터 소스

### 미리 다운로드된 로그

워크플로 로그는 `/tmp/gh-aw/agent/token-audit/workflow-logs.json`에 있습니다. 이 파일은 `gh aw logs --json`의 가공되지 않은 JSON 출력이며 다음과 같은 상위 구조를 가집니다:

```json
{
  "summary": { "total_runs": N, "total_tokens": N, "total_cost": F, ... },
  "runs": [ ... ],
  "tool_usage": [ ... ],
  "mcp_tool_usage": { ... },
  ...
}
```

`.runs`의 각 요소는 다음과 같은 필드를 포함하는 `RunData` 객체입니다:

| 필드 | 타입 | 비고 |
|---|---|---|
| `workflow_name` | string | 읽기 쉬운 이름 |
| `workflow_path` | string | `.github/workflows/....lock.yml` |
| `token_usage` | int | 전체 토큰 수 (누락/null인 경우 0으로 처리) |
| `effective_tokens` | int | 비용 정규화된 토큰 수 |
| `estimated_cost` | float | USD 비용 (누락/null인 경우 0으로 처리) |
| `action_minutes` | float | 과금 대상 GitHub Actions 시간(분) |
| `turns` | int | 에이전트 턴(turn) 수 |
| `duration` | string | 읽기 쉬운 소요 시간 |
| `created_at` | ISO 8601 | 실행 생성 시간 |
| `run_id` | int64 | 고유 실행 ID |
| `url` | string | 실행 링크 |
| `status` | string | `completed`, `in_progress` 등 |
| `conclusion` | string | `success`, `failure` 등 |
| `error_count` | int | 발생한 오류 수 |
| `warning_count` | int | 발생한 경고 수 |
| `token_usage_summary` | object/null | 방화벽 레벨의 모델별 분석 데이터 |

### Repo-memory (과거 스냅샷)

이전 스냅샷들은 `/tmp/gh-aw/repo-memory/default/`에 있습니다. 각 일일 스냅샷은 아래 스키마를 따르는 `YYYY-MM-DD.json` 파일로 저장됩니다.

## 1단계 — 로그 프로세싱

`/tmp/gh-aw/agent/token-audit/process_audit.py`에 Python 스크립트를 작성하고 실행하세요. 스크립트의 수행 내용:

1. `/tmp/gh-aw/agent/token-audit/workflow-logs.json`을 로드하고 `.runs`를 추출합니다.
2. `status == "completed"`인 실행만 필터링합니다.
3. `workflow_name`별로 그룹화하고 워크플로별 합계를 계산합니다:
   - `run_count`, `total_tokens`, `avg_tokens`, `total_cost`, `avg_cost`, `total_turns`, `avg_turns`, `total_action_minutes`, `error_count`, `warning_count`
4. 전체 요약 계산: 총 실행 횟수, 총 토큰 수, 총 비용, 총 Actions 시간(분).
5. `total_tokens` 내림차순으로 워크플로를 정렬합니다.
6. 결과를 `/tmp/gh-aw/agent/token-audit/audit_snapshot.json`에 다음 형식으로 저장합니다:

```json
{
  "date": "YYYY-MM-DD",
  "period_days": 30,
  "overall": {
    "total_runs": N,
    "total_tokens": N,
    "total_cost": F,
    "total_action_minutes": F
  },
  "workflows": [
    {
      "workflow_name": "...",
      "run_count": N,
      "total_tokens": N,
      "avg_tokens": N,
      "total_cost": F,
      "avg_cost": F,
      "total_turns": N,
      "avg_turns": F,
      "total_action_minutes": F,
      "error_count": N,
      "warning_count": N,
      "latest_run_url": "..."
    }
  ]
}
```

`token_usage` 및 `estimated_cost`가 null이거나 누락된 경우 0으로 처리하세요.

## 2단계 — 스냅샷을 Repo-Memory에 저장

1. `/tmp/gh-aw/agent/token-audit/audit_snapshot.json`에서 스냅샷을 읽습니다.
2. 이를 `/tmp/gh-aw/repo-memory/default/YYYY-MM-DD.json` (오늘의 UTC 날짜)으로 복사합니다.
3. 이 파일은 최적화(optimizer) 워크플로가 사용량이 많은 워크플로를 식별하기 위해 읽는 파일입니다.

또한 `/tmp/gh-aw/repo-memory/default/rolling-summary.json`에서 최근 90개 항목에 대한 일일 전체 합계(날짜, 총 토큰, 총 비용, 총 실행 수, 총 Actions 시간) 배열을 포함하는 순환 요약 파일을 유지 관리하세요. 기존 파일을 로드하고 오늘의 항목을 추가한 뒤, 90개로 맞추어 저장합니다.

다음 조건 중 하나라도 참이면 `rolling-summary.json`에 인위적인 0값 항목을 추가하지 마세요:

- 가공되지 않은 `.runs` 배열이 비어 있음
- `.runs` 배열이 비어 있지는 않지만 현재 기간 내에 완료된 실행이 0개임

이 두 가지 경우에는 이슈 보고서에 다르게 표시하여 빈 기간에 대한 진단은 정확하게 유지하면서 과거 추세 데이터는 변경되지 않도록 하세요.

## 3단계 — 차트 생성

Python, `matplotlib`, `seaborn`(`whitegrid` 스타일)을 사용하여 `/tmp/gh-aw/agent/token-audit/charts/`에 최대 두 개의 차트 이미지를 생성하세요:

1. **워크플로별 토큰 사용량** (`token_by_workflow.png`): `audit_snapshot.json`에서 총 토큰 수 기준 상위 15개 워크플로의 가로 막대형 차트.
2. **과거 토큰 추세** (`token_trend.png`): `rolling-summary.json` 데이터를 이용한 선형 차트.

차트 요구 사항:

- 사전 설치된 Python 패키지는 `/tmp/gh-aw/agent/token-audit/site-packages`에 있습니다. `pandas`, `matplotlib`, `seaborn`을 임포트하는 모든 Python 명령에 대해 `PYTHONPATH`를 설정하세요. 예: `PYTHONPATH=/tmp/gh-aw/agent/token-audit/site-packages${PYTHONPATH:+:$PYTHONPATH} python3 /tmp/gh-aw/agent/token-audit/process_audit.py`
- 300 DPI 및 흰색 배경을 사용하세요.
- 명확한 축 라벨과 제목을 추가하세요.
- PNG 파일로만 저장하세요.
- 순환 요약 데이터 포인트가 2개 미만인 경우 추세 차트 생성을 건너뛰고 이슈에 그 이유를 설명하세요.
- 각 차트 생성 후 `upload_asset`을 호출하여 파일 경로를 전달하세요.
- 아래 이슈 템플릿에서 `UPLOAD_URL_WORKFLOW_PLACEHOLDER`를 `token_by_workflow.png`에 대해 반환된 URL로 교체하세요.
- 아래 이슈 템플릿에서 `UPLOAD_URL_TREND_PLACEHOLDER`를 `token_trend.png`에 대해 반환된 URL로 교체하세요.
- 차트 생성이 생략된 경우 해당 이미지 마크다운 줄을 완전히 삭제하세요.

## 4단계 — 감사 이슈 발행

다음 섹션들을 포함하는 이슈를 생성하세요:

### 포맷팅 요구 사항

- 이슈 본문의 주요 섹션에는 `###`, 하위 섹션에는 `####`를 사용하세요.
- 요약 보고(Executive Summary)와 최종 관찰 사항은 접기 섹션 없이 항상 보이도록 유지하세요.
- 상세한 표나 보조 세부 정보는 `<details><summary>...</summary>` 블록 안에 넣으세요.
- 특정 워크플로 실행을 인용하는 경우 `[§12345](https://github.com/${{ github.repository }}/actions/runs/12345)` 형식의 링크로 작성하고, `**참조:**` 아래에 최대 3개까지 포함하세요.

### 보고서 템플릿

```
### 📊 요약 보고 (Executive Summary)

- **기간**: 최근 24시간 (YYYY-MM-DD ~ YYYY-MM-DD)
- **총 실행 횟수**: N
- **총 토큰 수**: N (쉼표로 천 단위 구분)
- **총 비용**: $X.XX
- **총 Actions 시간**: X.X 분
- **활성 워크플로 수**: N

### 🏆 토큰 사용량 상위 5개 워크플로

| 워크플로 | 실행 수 | 총 토큰 | 평균 토큰 | 총 비용 | 평균 비용 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

### 📈 추세 분석

업로드된 아셋 URL을 사용하여 차트 이미지를 삽입하세요:

![Workflow별 토큰 사용량](UPLOAD_URL_WORKFLOW_PLACEHOLDER)

![과거 토큰 추세](UPLOAD_URL_TREND_PLACEHOLDER)

과거 데이터가 있는 경우 `rolling-summary.json`을 바탕으로 토큰 및 비용 변화를 요약하세요.

<details>
<summary><b>워크플로별 전체 분석 내역</b></summary>

[총 토큰 수 기준으로 정렬된 모든 워크플로의 전체 표]

</details>

### 💡 관찰 사항

- 전체 토큰의 30% 이상을 사용하는 워크플로를 "주요 사용자(heavy hitter)"로 식별하세요.
- 실행 횟수 대비 오류/경고 발생률이 높은 워크플로를 기재하세요.
- 실행당 평균 토큰 수가 100,000을 초과하는 워크플로가 있다면 표시하세요.

**데이터 스냅샷**: `memory/token-audit/YYYY-MM-DD.json`
```

## 중요 참고 사항

- null 허용 숫자 필드에 대해 jq에서는 `// 0`을, Python에서는 `.get(field, 0)`을 사용하세요.
- 이슈에서 다음 두 가지 경우를 구분하여 보고하세요:
  - 가공되지 않은 `.runs` 배열이 비어 있는 경우
  - `.runs` 배열이 비어 있지는 않지만 `status == "completed"`인 실행이 하나도 없는 경우
- 위 케이스들을 다르게 보고하세요:
  - `len(runs) == 0` (또는 `jq '.runs | length' == 0`)인 경우, 수집 기간 내에 실행이 반환되지 않았다고 명시하세요.
  - `len(runs) > 0` 이지만 완료된 실행이 0개인 경우, 실행은 있었으나 아직 완료된 것이 없다고 명시하세요.
- `len(runs) == 0`임을 확인하기 전에는 로그 파일이 비어 있다고 단정하지 마세요.
- 이슈는 간결하게 유지하세요. 심층 분석은 최적화(optimizer) 워크플로가 수행할 것입니다.

## 실험용 OTEL Span 속성 (Span Attributes)

`/tmp/gh-aw/agent/experiments/assignments.json` 파일이 존재하는 경우, 이를 읽고 `otlp.cjs`의 `logSpan` 헬퍼를 사용하여 실험당 하나의 OTEL span 속성을 내보내세요:

```javascript
const fs = require('fs');
const assignmentsFile = '/tmp/gh-aw/agent/experiments/assignments.json';
if (fs.existsSync(assignmentsFile)) {
  const assignments = JSON.parse(fs.readFileSync(assignmentsFile, 'utf8'));
  const names = Object.keys(assignments).sort();
  if (names.length > 0) {
    const attrs = { 'gh_aw.experiment.names': names.join(',') };
    for (const name of names) {
      attrs[`gh_aw.experiment.${name}`] = assignments[name];
    }
    const otlp = require('/tmp/gh-aw/agent/actions/otlp.cjs');
    await otlp.logSpan('experiment', attrs);
  }
}
```

이를 통해 Datadog, Honeycomb 또는 모든 OTLP 호환 백엔드에서 실험 변종별로 워크플로 실행을 필터링할 수 있습니다. 속성 키는 `gh_aw.experiment.<이름>` 패턴을 따르며 할당된 변종을 값으로 가집니다. 또한 쉼표로 구분된 인덱스로 `gh_aw.experiment.names`를 추가합니다.
