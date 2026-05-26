# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **multi-agent stock analysis pipeline** built entirely as Claude Code agent definitions. There is no source code, build system, or tests — the repository consists solely of agent `.md` files under `.claude/agents/`.

**All output is in Korean (한국어).**

## Agent Architecture

7개 에이전트로 구성. `aggressive-investment-strategist`가 오케스트라(최종 판단자)이며, 나머지 6개를 sub-agent로 호출한다.

```
User Query (ticker or natural language)
        │
        ▼
aggressive-investment-strategist  ← orchestrator (US stocks only)
        │
        ├── [1] macro-analyst           — 매크로 환경 (금리·달러·경기 사이클)
        │
        ├── [2] financial-analyst  ┐    — 재무 건전성·성장성·밸류에이션
        ├── [3] sector-researcher  ┘    — 섹터 트렌드·경쟁 구도  (병렬)
        │
        ├── [4] news-sentiment-analyst  — 근거리 촉매·시장 심리
        ├── [5] technical-analyst       — 진입 타이밍·지지/저항 가격대
        │
        └── [6] risk-manager            — 포지션 사이징 (1~5 완료 후)
```

- Orchestrator는 1번 완료 후 2·3번을 병렬 실행, 이후 4·5번 실행, 마지막으로 6번 실행.
- **미국 주식 전용.** KR 종목 입력 시 오케스트라가 거부 메시지를 반환한다.

## Agent 상세

| Agent | Model | 색상 | 역할 요약 |
|-------|-------|------|-----------|
| `aggressive-investment-strategist` | claude-opus-4-5 | gold | 오케스트라 · 최종 투자 판정 |
| `financial-analyst` | claude-sonnet-4-20250514 | blue | 재무제표 수치 · 밸류에이션 · 건전성 등급 A~D |
| `sector-researcher` | claude-sonnet-4-20250514 | green | 섹터 시장 흐름 · 경쟁 구도 · 정책 환경 |
| `news-sentiment-analyst` | claude-sonnet-4-20250514 | red | 최근 1개월 뉴스 · 호재/악재 분류 · 시장 심리 |
| `macro-analyst` | claude-sonnet-4-20250514 | orange | 금리 · 인플레이션 · 달러 · 경기 사이클 |
| `technical-analyst` | claude-sonnet-4-20250514 | purple | 주가 추세 · 모멘텀 · 지지/저항 · 진입 타이밍 |
| `risk-manager` | claude-sonnet-4-20250514 | yellow | 베타 · 변동성 · MDD · VaR · 포지션 비중 권고 |

### 지원 시장

| Agent | US | KR |
|-------|----|----|
| aggressive-investment-strategist | O | X (거부) |
| financial-analyst | O (Financial Datasets MCP) | O (web_search) |
| sector-researcher | O | O |
| news-sentiment-analyst | O | O |
| macro-analyst | O (Fed 중심) | O (BOK+환율 추가) |
| technical-analyst | O (Financial Datasets MCP) | O (web_search) |
| risk-manager | O (Financial Datasets MCP) | O (web_search 보완) |

## 오케스트라 단독 호출

사용자가 종목 분석을 요청하면 (예: "NVDA 분석해줘", "엔비디아 투자할만해?") **`aggressive-investment-strategist` 단독**을 호출한다. 내부에서 6개 sub-agent 호출을 자동 수행한다.

```
Agent(
  subagent_type="aggressive-investment-strategist",
  prompt="NVDA 분석해줘"
)
```

sub-agent를 별도로 직접 호출하지 않는다 — 오케스트라가 관리한다.

## Sub-agent 단독 호출

재무 분석·뉴스·섹터 등 특정 분석만 요청할 때는 해당 에이전트를 직접 호출해도 된다.

```
Agent(subagent_type="financial-analyst",      prompt="AAPL 재무 분석해줘")
Agent(subagent_type="news-sentiment-analyst", prompt="TSLA 최근 뉴스 감성 분석해줘")
Agent(subagent_type="sector-researcher",      prompt="NVDA 업종 분석해줘")
Agent(subagent_type="macro-analyst",          prompt="{\"market\": \"US\", \"analysis_date\": \"2026-05-11\"}")
Agent(subagent_type="technical-analyst",      prompt="AAPL 기술적 분석해줘")
Agent(subagent_type="risk-manager",           prompt="{\"mode\": \"single\", \"ticker\": \"NVDA\", \"market\": \"US\", \"portfolio_value\": 100000}")
```

## 스코어링 가중치 (aggressive-investment-strategist 내부)

```
재무 분석가       × 30%
업종 리서처       × 20%
기술적 분석가     × 20%
매크로 분석가     × 15%
뉴스 감성 분석가  × 15%
합계              100%
```

판정 구간: +60↑ 적극 매수 / +25~+59 분할 매수 / -20~+24 관망 / -50~-21 비중 축소 / -50↓ 매도

강제 조정 규칙:
- 재무 D등급 → 최고 "관망"으로 제한
- 매크로 비우호 + 재무 C·D등급 동시 → "비중 축소" 이상 금지
- 기술적 "비우호" + 스코어 +60↑ → "분할 매수"로 하향

## Risk Manager 모드

```json
// single 모드 (신규 종목 편입 시)
{ "mode": "single", "ticker": "AAPL", "market": "US", "portfolio_value": 100000 }

// portfolio 모드 (보유 포트폴리오 진단)
{
  "mode": "portfolio",
  "positions": [
    { "ticker": "AAPL", "market": "US", "weight": 0.20 },
    { "ticker": "NVDA", "market": "US", "weight": 0.15 }
  ],
  "portfolio_value": 100000
}
```

## Agent Memory

각 에이전트는 독립 메모리 디렉터리에 누적 지식을 저장한다:
```
.claude/agent-memory/<agent-name>/MEMORY.md       ← 인덱스
.claude/agent-memory/<agent-name>/<topic>.md      ← 개별 메모리 파일
```

현재 메모리가 존재하는 에이전트:
- `sector-researcher` — 우주·발사체 섹터 분석 메모리
- `aggressive-investment-strategist` — IPO/리테일 배분 프레임워크, 비상장 기업 분석 불가 케이스

## Modifying Agents

Agent definitions live in `.claude/agents/`. Each file has YAML frontmatter (`name`, `model`, `color`, `memory`) followed by the system prompt in Korean. When editing:
- Keep all user-facing output instructions in Korean.
- `financial-analyst` grades companies A/B/C/D across: revenue growth, operating margin, net margin, PER, PBR, ROE, debt ratio, current ratio.
- `risk-manager` risk levels: 낮음 (σ<15%, β<0.8, MDD<20%) / 보통 / 높음 / 매우높음 (σ>40%, β>1.8, MDD>50%).
- `technical-analyst` uses Financial Datasets MCP for US (get_prices 1y daily + 5y weekly), web_search for KR.
- `macro-analyst` uses 4-axis scoring: 금리방향, 인플레이션, 경기사이클, 달러·유동성.
- Orchestrator (`aggressive-investment-strategist`) output format uses ━, ─, ●, ◐, ○ characters only — no emojis.
