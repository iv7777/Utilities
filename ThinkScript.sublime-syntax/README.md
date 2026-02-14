# ThinkScript Syntax Highlighting for Sublime Text

A comprehensive Sublime Text package for **ThinkOrSwim ThinkScript** — the scripting language used in TD Ameritrade / Charles Schwab's ThinkOrSwim platform.

## Features

- **Full syntax highlighting** for ThinkScript keywords, functions, constants, and operators
- **Dark color scheme** optimized for ThinkScript readability
- **Autocomplete snippets** for common patterns (plots, inputs, alerts, studies, etc.)
- **Case-insensitive** matching (ThinkScript is case-insensitive)

## What Gets Highlighted

| Category | Examples |
|---|---|
| **Declarations** | `input`, `def`, `plot`, `rec`, `declare`, `profile` |
| **Control flow** | `if`, `then`, `else`, `fold`, `to`, `do`, `with`, `crosses above/below` |
| **Price data** | `open`, `high`, `low`, `close`, `volume`, `hl2`, `hlc3`, `ohlc4`, `vwap` |
| **Built-in functions** | `Average`, `ExpAverage`, `RSI`, `MACD`, `BollingerBands`, `ATR`, `StDev`, etc. |
| **Date/Time** | `GetDay`, `GetYYYYMMDD`, `SecondsFromTime`, `BarNumber`, etc. |
| **Plot properties** | `SetDefaultColor`, `SetPaintingStrategy`, `AssignValueColor`, etc. |
| **Enums** | `Color.*`, `PaintingStrategy.*`, `AggregationPeriod.*`, `AverageType.*`, `Curve.*` |
| **Order types** | `OrderType.BUY_AUTO`, `SELL_TO_CLOSE`, etc. |
| **Constants** | `Double.NaN`, `yes`, `no`, `true`, `false` |
| **Comments** | `#`, `//`, `/* ... */` |

## Installation

### Manual Installation

1. Download or clone this repository
2. In Sublime Text, go to **Preferences → Browse Packages...**
3. Copy the `ThinkScript` folder into the `Packages` directory
4. Restart Sublime Text

### Directory Structure

```
Packages/
  ThinkScript/
    ThinkScript.sublime-syntax       # Syntax definition
    ThinkScript Dark.sublime-color-scheme  # Color scheme (optional)
    ThinkScript.sublime-completions   # Autocomplete snippets
    examples/
      Custom_MACD.thinkscript         # Example file
```

## Usage

- Open any `.thinkscript` file and syntax highlighting applies automatically
- To manually set the syntax: **View → Syntax → ThinkScript**
- To use the color scheme: **Preferences → Color Scheme → ThinkScript Dark**
- Type keywords and press `Tab` to expand snippets (e.g., `plot` → `plot name = expression;`)

## File Extensions

The syntax auto-activates for:
- `.thinkscript`
- `.ts` (note: may conflict with TypeScript — rename to `.thinkscript` if needed)

## Snippet Examples

| Trigger | Expansion |
|---|---|
| `plot` | `plot name = expression;` |
| `input` | `input name = value;` |
| `if-then-else` | `if condition then value1 else value2` |
| `fold` | `fold i = start to end with acc do expression` |
| `AddLabel` | Full `AddLabel()` call with placeholders |
| `AddChartBubble` | Full `AddChartBubble()` call |
| `Alert` | Full `Alert()` call |
| `SetPaintingStrategy` | `.SetPaintingStrategy(PaintingStrategy.LINE)` |

## License

MIT — free to use, modify, and distribute.
