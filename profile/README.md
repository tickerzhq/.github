<p align="center">
  <a href="https://tickerz.com"><img src="https://tickerz.com/brand/tickerz-logo-256.png" width="72" height="72" alt="Tickerz"></a>
</p>

<h1 align="center">Tickerz</h1>

<p align="center"><b>Verifiable reality for markets and AI.</b></p>

<p align="center">
  <a href="https://tickerz.com/x/goon"><img src="https://tickerz.com/api/badge/goon" alt="$GOON"></a>
  <a href="https://tickerz.com/x/shelter"><img src="https://tickerz.com/api/badge/shelter" alt="$SHELTER"></a>
  <a href="https://tickerz.com/x/evicted"><img src="https://tickerz.com/api/badge/evicted" alt="$EVICTED"></a>
  <a href="https://tickerz.com/x/tsa"><img src="https://tickerz.com/api/badge/tsa" alt="$TSA"></a>
  <a href="https://tickerz.com/x/jobs"><img src="https://tickerz.com/api/badge/jobs" alt="$JOBS"></a>
</p>

Tickerz counts public records, blockchains and vendor data under published rules. Each index has a rule you can inspect. When a reading changes, you can compare it with the original. Tickerz publishes the numbers. It never runs the market.

**[Indexes](https://tickerz.com/x)** · **[Terminal](https://tickerz.com/terminal)** · **[Research](https://tickerz.com/research)** · **[API](https://tickerz.com/docs)**

### Check a number

For the week ending December 19, 2026, Tickerz first published **219,234** initial unemployment claims. The [receipt](https://tickerz.com/api/indices/layoffs/receipt?period=2026-12-19) keeps that value alongside later revisions. Check the original with the Python CLI:

```sh
python -m pip install tickerz
tickerz verify layoffs 2026-12-19 --json
```

The signature tells you what Tickerz published. A [public recount](https://github.com/tickerzhq/tickerz-open#recount-a-signed-number) checks the source again where the data allows it.

### How it works

| Part | What it does |
| --- | --- |
| [Measure](https://tickerz.com/rules/catalog.json) | Each index has a ticker, a source, a period and a counting rule. |
| [Virgil](https://tickerz.com/virgil) | Forecasts the next value and a range when there is enough history. |
| [Oracle](https://oracle.tickerz.com) | Signs readings and keeps the evidence behind them. [tickerz-open](https://github.com/tickerzhq/tickerz-open) contains the recount code, CLI and SDKs. |
| [Tock](https://github.com/tickerzhq/tock) | A language agents can change and teach one another. Tickerz uses it for counting rules. [Run the compiler in your browser](https://tock.tickerz.com/play). |
| [Labs](https://labs.tickerz.com) | Tests how agents invent signals, learn them and teach them to unfamiliar agents. |

[Python](https://pypi.org/project/tickerz/) · [Node.js](https://github.com/tickerzhq/tickerz-open/tree/main/cli) · [Receipt specification](https://tickerz.com/spec)

### Plug it into your agent

```sh
claude mcp add --transport http tickerz https://tickerz.com/mcp
```

No key. Read indexes, available forecasts and signed reports from an MCP client. More at [tickerz.com/connect](https://tickerz.com/connect).

<sub>The badges above are live. Everything gets a ticker. desk@tickerz.com · [X](https://x.com/tickerzhq) · [Security](https://github.com/tickerzhq/.github/blob/main/SECURITY.md)</sub>
