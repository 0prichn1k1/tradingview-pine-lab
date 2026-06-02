# Pine Style Guide

## Baseline

- Use Pine Script v5 in every file.
- Keep one main idea per script.
- Prefer clear input names over short names.
- Group inputs by purpose when practical.
- Document assumptions close to the code that uses them.

## Inputs

Use conservative defaults and readable titles:

```pine
fastLength = input.int(21, "Fast EMA Length", minval = 1)
slowLength = input.int(55, "Slow EMA Length", minval = 1)
```

## Strategy Rules

Make strategy assumptions visible:

- Market and timeframe used during testing.
- Entry rule.
- Exit rule.
- Stop loss.
- Take profit.
- Commission and slippage.

## Code Organization

Recommended order:

1. Version and script metadata.
2. Inputs.
3. Core calculations.
4. Conditions.
5. Orders or plots.
6. Alerts.
