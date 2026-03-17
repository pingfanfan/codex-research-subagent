# Codex Research Subagents

Reusable `.codex` configuration for running a multi-step research workflow with specialized subagents.

## Included

- `.codex/config.toml`
- `.codex/agents/research-planner.toml`
- `.codex/agents/web-researcher.toml`
- `.codex/agents/source-evaluator.toml`
- `.codex/agents/fact-checker.toml`
- `.codex/agents/data-synthesizer.toml`
- `.codex/agents/trend-analyst.toml`
- `.codex/agents/risk-opportunity-analyst.toml`
- `.codex/agents/report-writer.toml`

## Workflow

The subagents are designed to work in this order:

1. `research_planner`
2. `web_researcher`, `source_evaluator`, `fact_checker` in parallel
3. `data_synthesizer`, `trend_analyst`, `risk_opportunity_analyst`
4. `report_writer`

## Notes

- The checked-in files come from a local `.codex` setup and only include the canonical `config` and `agents` definitions.
- Two agent configs use `gpt-5.3-codex-spark`. If that model is unavailable for your account, switch them to `gpt-5.4`.
- All agents are configured with `sandbox_mode = "read-only"` by default.

## Repository Layout

```text
.codex/
  config.toml
  agents/
    data-synthesizer.toml
    fact-checker.toml
    report-writer.toml
    research-planner.toml
    risk-opportunity-analyst.toml
    source-evaluator.toml
    trend-analyst.toml
    web-researcher.toml
```
