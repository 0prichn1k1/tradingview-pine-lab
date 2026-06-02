# TradingView Pine Lab

Public repository for TradingView Pine Script v5 indicators, strategies, templates, and research notes.

This project is designed for a simple workflow: write scripts locally, copy them into TradingView's Pine Editor, validate them on charts, record results, then commit the tested change.

## Structure

```text
docs/       Workflow, style guide, and backtesting checklist
scripts/    Pine indicators, strategies, and library notes
templates/  Starting points for new Pine scripts
journals/   Trade ideas and test results
```

## Workflow

1. Start from a template in `templates/`.
2. Save active scripts under `scripts/indicators/` or `scripts/strategies/`.
3. Copy the `.pine` file into TradingView's Pine Editor.
4. Test on one symbol, timeframe, and session at a time.
5. Record the test in `journals/test-results.md`.
6. Commit changes with a clear message.

## Disclaimer

This repository is for research and education. Nothing here is financial advice or a guarantee of trading performance.
