# Guarded AI

Guarded AI is a TypeScript market-forecasting entry point for an asset universe and a future date window. It reads historical OHLC-style NDJSON price data, estimates drift and volatility, and produces:

- Ranked probability distributions across forecast places.
- Per-day forecast rankings.
- Per-symbol size or return-bin probabilities.

The archive `transcripts14.tar.gz` contains the agent session transcript from the project submission process.

## How it works

- Parses and validates `task.json`.
- Reads one NDJSON close-price file for every symbol in the universe.
- Sorts bars by timestamp and computes log returns.
- Estimates shrunk trend/drift using 3-, 8-, and 480-period windows.
- Estimates volatility using trailing variance, robust MAD variance, and annualization.
- Uses paired Monte Carlo draws to estimate rank probabilities.
- Calculates size probabilities across the supplied bin edges using a normal approximation.
- Normalizes and validates the complete forecast.

## Requirements

- Node.js 18 or newer
- A TypeScript runner such as [`tsx`](https://github.com/privatenumber/tsx)

```bash
npm install --global tsx
```

## Input

| Variable | Default | Purpose |
| --- | --- | --- |
| `MAKEFUN_INPUT_DIR` | `/input` | Directory containing `task.json` and symbol price files |
| `MAKEFUN_OUTPUT_DIR` | `/output` | Directory where the forecast is written |

### `task.json`

```json
{
  "universe": [
    {
      "symbol": "ABC",
      "file": "ABC.ndjson"
    }
  ],
  "places": 3,
  "bin_edges": [-0.02, 0, 0.02],
  "window": {
    "days": [
      {
        "date": "2026-12-15"
      }
    ]
  },
  "output": "forecast.json"
}
```

Task validation requires:

- A non-empty universe.
- A positive place count no greater than universe size.
- At least one forecast date.
- Finite numeric bin edges.
- A non-empty output filename.

### Symbol NDJSON

Each line in a symbol file should contain a timestamp and positive close price:

```json
{"t":1760000000000,"c":125.42}
```

- `t` is the numeric timestamp.
- `c` is a positive finite close price.

Lines are sorted by timestamp before return calculation.

## Run

```bash
MAKEFUN_INPUT_DIR=./input MAKEFUN_OUTPUT_DIR=./output tsx main.ts
```

On Windows PowerShell:

```powershell
$env:MAKEFUN_INPUT_DIR = ".\input"
$env:MAKEFUN_OUTPUT_DIR = ".\output"
tsx main.ts
```

## Output

The generated `forecast.json` is:

```json
{
  "days": [
    {
      "date": "2026-12-15",
      "probabilities": [
        {
          "symbol": "ABC",
          "place": 1,
          "p": 0.35
        }
      ],
      "order": ["ABC"],
      "sizes": [
        {
          "symbol": "ABC",
          "bin": 0,
          "p": 0.2
        }
      ]
    }
  ]
}
```

- `probabilities` is normalized by place.
- `order` contains the top forecasted symbols.
- `sizes` contains `bin_edges.length + 1` rows per symbol.
- Every probability distribution is checked for normalization before the file is written.

## License

MIT. See [LICENSE](LICENSE).