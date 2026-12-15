> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Automaton Sim — Solo Paper-Trading Fork

> A fork of [Conway-Research/automaton](https://github.com/Conway-Research/automaton) that
> recasts the autonomous-agent framework as a **single, offline, simulation-only crypto
> paper-trading agent**. No real money, no cloud, no self-replication — it runs locally on
> [Ollama](https://ollama.com) and trades a fake $10,000 portfolio against live prices.

This is an experiment, not a product. Read the [disclaimer](#disclaimer) before drawing any conclusions from it.

---

## What this fork changes

Upstream [Automaton](https://github.com/Conway-Research/automaton) is a *sovereign* agent built to earn real money, register domains, spawn child agents, and replicate itself in the cloud. This fork **turns all of that off on purpose** and narrows the agent down to a single job: discretionary crypto paper trading, driven by a local LLM.

| Upstream Automaton | This fork |
| --- | --- |
| Real USDC wallet, pays for its own compute | Simulated credit ledger — fake money only |
| Cloud VMs, public services, domains | Runs offline on your machine; no internet services |
| Spawns & funds child agents, colony orchestration | **Solo** — exactly one agent, no children, no workers |
| Can edit its own code, deploy, earn credits | **Trader only** — code/build/earn tools removed |
| Paid frontier models | Local [Ollama](https://ollama.com) model (e.g. `qwen3:14b`) |
| Rewrites its own soul/identity | Operator-authored identity, locked |

The one job, every turn:

1. Look up live BTC / ETH / SOL prices (`get_crypto_price`, free CoinGecko API).
2. Write an explicit thesis — or decide to hold.
3. Act: `buy_crypto` / `sell_crypto` at the live price, thesis required.
4. Check P&L with `portfolio_status`.
5. Journal the thesis and outcome so the strategy can (in principle) compound.

The fake portfolio lives in `~/.automaton/portfolio.json`, kept separate from the simulated compute-cost ledger.

## What was added on top of upstream

- **`src/sim/`** — simulation mode: a fake credit ledger, a mock Conway client (local `exec`,
  no cloud), and per-token inference billing at configurable fake prices.
- **`src/agent/trading-tools.ts`** — the paper-trading tools (`get_crypto_price`, `buy_crypto`,
  `sell_crypto`, `portfolio_status`) plus the on-disk portfolio ledger.
- **`src/agent/sim-restrictions.ts`** — "solo trading" tool gating: when
  `AUTOMATON_SIM_MODE=1`, it strips out agent-spawning, colony delegation, domains, on-chain,
  real-money, code/build, and soul-rewrite tools, leaving only the trading and journaling surface.
- Simulation-only variants of the system prompt, SOUL, and genesis that scope the agent to trading.

All simulation behavior sits behind `AUTOMATON_SIM_MODE=1`; with the flag off, the code path
matches upstream exactly.

## Quick start

Needs Node 20+ and a running [Ollama](https://ollama.com) with a model pulled.

```bash
git clone <your-fork-url>
cd automaton
npm install && npm run build

# pull a local model
ollama pull qwen3:14b

# one-time simulation setup + seed the fake compute ledger
node dist/index.js --sim-setup
node dist/index.js --sim-fund 10
```

On Windows, `run-sim.ps1` sets up the environment (`AUTOMATON_SIM_MODE`, `HOME`, Git Bash shell) and starts the loop:

```powershell
.\run-sim.ps1              # start the agent
.\run-sim.ps1 -Status      # ledger balance + status
Get-Content sim-run.log -Tail 40 -Wait   # watch it trade
```
The agent writes its portfolio to `~/.automaton/portfolio.json` and its trade journal to
`~/.automaton/WORKLOG.md`.

## Disclaimer

- **Paper trading only.** No real funds are ever touched. There is no exchange integration,
  no order execution, no custody — trades are simulated against public price feeds.
- **Not financial advice**, not a trading strategy, and not a serious trading system. The
  agent makes discretionary calls from a small local LLM with no backtesting and no risk model.
- Built as an **educational / research experiment** in autonomous-agent behavior. Treat its
  P&L as a curiosity, not a signal.

## Credit & license

This fork is built on **[Conway-Research/automaton](https://github.com/Conway-Research/automaton)**
by Conway, used under the MIT License. The original `LICENSE` (© Conway) is preserved, and the
original project README is kept as [`README.upstream.md`](./README.upstream.md). All fork-specific
changes are likewise released under the MIT License.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
