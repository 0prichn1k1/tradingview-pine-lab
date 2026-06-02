# TradingView Workflow

## Local Editing

Use this repository as the source of truth for scripts and notes. TradingView is the execution environment.

Recommended loop:

1. Create a script from `templates/indicator-template.pine` or `templates/strategy-template.pine`.
2. Save the active script in `scripts/indicators/` or `scripts/strategies/`.
3. Copy the full file into TradingView's Pine Editor.
4. Add it to a chart and inspect behavior.
5. Record symbol, timeframe, session, settings, and result in `journals/test-results.md`.
6. Commit only scripts with documented context.

## Naming

Use descriptive names:

- `ema-trend-filter.pine`
- `rsi-pullback-strategy.pine`
- `session-breakout-strategy.pine`

Avoid vague names like `test.pine`, `new.pine`, or `strategy1.pine`.

## Versioning

Add a short version comment near the top of each Pine file:

```pine
// Script version: 0.1.0
```

Increase the version when logic changes, not when comments or formatting change.
