---
emoji: "📅"
timeout-minutes: 10
strict: true
on:
  schedule:
  - cron: "daily around 9:00 on weekdays"
  stop-after: +1mo
  workflow_dispatch: null
permissions:
  contents: read
  issues: read
  pull-requests: read
tracker-id: daily-team-status
network: defaults
imports:
  - uses: shared/daily-audit-base.md
    with:
      title-prefix: "[team-status] "
      expires: 1d
  - shared/otlp.md
safe-outputs:
  create-issue:
    expires: 1d
    title-prefix: "[team-status] "
    labels: [automation, daily-report]
description: |
  이 워크플로는 매일 활기찬 활동 요약을 작성하는 일일 팀 상태 보고 에이전트를 생성합니다.
  최근 리포지토리 활동(이슈, PR, 릴리스, 코드 변경 사항)을 수집하고,
  생산성 통찰력, 커뮤니티 하이라이트 및 프로젝트 권장 사항이 포함된 흥미로운 GitHub 이슈를 생성합니다.
  팀 사기를 북돋우기 위해 긍정적이고 격려하는 어조를 사용하며 적절하게 이모지를 활용합니다.
source: githubnext/agentics/workflows/daily-team-status.md@d3422bf940923ef1d43db5559652b8e1e71869f3
tools:
  cli-proxy: true
  github: null


---

{{#runtime-import? .github/shared-instructions.md}}

{{#runtime-import .github/shared/editorial.md}}

# 일일 팀 상태 (Daily Team Status)

팀을 위해 활기찬 일일 상태 보고서를 GitHub 이슈로 생성합니다.

## 포함할 내용

- 최근 리포지토리 활동 (이슈, PR, 릴리스, 코드 변경 사항)
- 팀 생산성 제안 및 개선 아이디어
- 커뮤니티 참여 하이라이트
- 프로젝트 투자 및 기능 권장 사항

## 스타일

- 긍정적이고 격려하며 도움이 되는 태도를 유지하세요 🌟
- 참여도를 높이기 위해 이모지를 적절히 사용하세요
- 간결함을 유지하되, 실제 활동량에 따라 길이를 조절하세요

## 프로세스

1. 리포지토리에서 최근 활동을 수집합니다.
2. 발견한 내용과 통찰력을 바탕으로 새 GitHub 이슈를 생성합니다.

{{#runtime-import shared/noop-reminder.md}}
