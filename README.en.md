<div align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="cyp-agent Logo" />
  <h1>cyp-agent</h1>

<p align="center">
  <img src="docs/cover.png" alt="cyp-agent cover" width="800" />
</p>
  <p><strong>Risk-first, human-in-the-loop multi-agent crypto trading assistant with Go backend and React dashboard.</strong></p>

  <p>
    <a href="https://github.com/wangchaozhi/cyp-agent/releases"><img src="https://img.shields.io/github/v/release/wangchaozhi/cyp-agent?color=007aff&label=Release" alt="Release" /></a>
    <a href="https://github.com/wangchaozhi/cyp-agent/stargazers"><img src="https://img.shields.io/github/stars/wangchaozhi/cyp-agent?style=flat&color=f59e0b" alt="Stars" /></a>
  </p>

  <p>
[简体中文](README.md) | **English** | [日本語](README.ja.md)
  </p>

  <p>
    <a href="https://github.com/wangchaozhi/cyp-agent/releases/latest">Download Latest</a>
  </p>
</div>

---

`cyp-agent` is a risk-first, human-in-the-loop multi-agent cryptocurrency trading assistant. The `main` branch backend is fully written in Go with a React + Vite frontend. By default, it runs on deterministic synthetic market data and `PaperVenue`, completing the full loop (**Collect → Analyze → Decide → Risk Check → Approve → Paper Execute → Review**) without requiring exchange API keys.

> **Safety Boundary:** The default configuration never places real orders. OKX live trading is restricted to USDT linear perpetuals and requires explicit live/OKX/non-Demo configuration, complete credentials and acknowledgments, API authentication, alerting, PostgreSQL, OKX live market data, perpetual + isolated margin enforcement, and a disabled Kill Switch. On startup, it also verifies server clock sync, account mode/tier, API permissions, and IP allowlist, and acquires an account-level single-instance execution lease. Any failed check aborts startup or blocks exchange write operations. Binance and on-chain live execution remain hard-disabled, and a running process cannot switch to `live`. Please read [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) before going live.

## Capabilities

| Module | Status |
| --- | --- |
| Go Service | `net/http` REST, SSE, React static hosting, graceful shutdown |
| Multi-Agent | Parallel technical, derivatives, sentiment, and on-chain analysts; sequential strategist, risk officer, and reviewer |
| Risk Control | Deterministic hard guardrails, Kill Switch, post-approval re-validation, startup ledger/position reconciliation, protection-gap freeze gate |
| Execution | Paper spot/perp simulated matching; production-gated OKX Demo/Live USDT perpetual execution, partial-fill remainder cancellation, unknown-submission order lookup recovery, native TP/SL verification, protective order re-attachment, and emergency flatten |
| Market Data | Synthetic data; Binance/OKX read-only feeds; async closed-candle archiving, downtime backfill, and gap repair |
| Persistence | Memory / atomic JSON / PostgreSQL runtime state; bounded checkpoint retention; independent OHLCV archiving to TimescaleDB |
| Runtime | Startup reconciliation, watchlist scanning, position monitoring, alerting, and runtime metrics |
| Backtesting | Deterministic synthetic backtesting, parameter sweeps, OOS, PBO, PSR/DSR, walk-forward, purged K-fold |
| Frontend | React 18 + TypeScript + Vite dashboard covering events, approvals, positions, risk, market, and backtesting |

## Tech Stack & Layout

- **Go 1.25**: HTTP service, domain contracts, agents, risk engine, venues, backtesting, persistence, and runtime.
- **React 18 / TypeScript / Vite**: `apps/web` dashboard.
- **PostgreSQL / TimescaleDB**: Optional runtime checkpoints, experience storage, and OHLCV archiving.

```text
cmd/cyp-server/       REST/SSE server and React static assets entry point
cmd/cyp/              CLI for config, backtest, sweep, flatten, version
internal/contracts/   Exact Decimal types and domain/API contracts
internal/agents/      Analysts, strategist, risk officer, reviewer
internal/orchestrator/Full trading loop orchestration
internal/risk/        Deterministic hard risk rules
internal/venue/       Paper, Binance, OKX, and on-chain safety skeletons
internal/runtime/     Reconciliation, scanning, position monitoring
internal/backtest/    Backtesting and statistical validation
internal/ohlcv/       Candle validation, async archiving, retention, backfill
internal/persistence/ memory/file/PostgreSQL repositories
internal/api/         REST, SSE, and static asset handlers
apps/web/             React dashboard
api/                  OpenAPI and JSON Schema
db/migrations/        PostgreSQL migrations
```

## Quick Start

Requirements: Go 1.25+ (the project automatically selects the patched Go 1.26.5 toolchain). Developing the dashboard requires Node.js 20.19+ (or 22.12+). PostgreSQL/TimescaleDB is required when enabling PostgreSQL persistence or default OHLCV archiving.

```powershell
Copy-Item .env.example .env
go run ./cmd/cyp-server -host 127.0.0.1 -port 8000
```

Once started, visit `http://127.0.0.1:8000/api/health` and check `/api/ready` to verify whether new positions are allowed. By default, state is persisted in `data/cyp-state.json`, created automatically on first write.

On Windows, you can launch both the backend and Vite dev server together:

```powershell
.\start-dev.bat

# Optional: specify ports or keep existing processes
.\start-dev.bat -BackendPort 8001 -FrontendPort 5174
.\start-dev.bat -NoKill

# Only allow multiple backends when isolated instances are explicitly needed (blocked by default to prevent duplicate scans/orders)
.\start-dev.bat -BackendPort 8001 -FrontendPort 5174 -AllowMultipleBackends
```

### Local Alert Receiver

An optional loopback-only alert receiver appends incoming JSON alerts to `data/alerts.jsonl`:

```powershell
.\start-alert-receiver.bat
# Health check: http://127.0.0.1:8081/health
# Recent alerts: http://127.0.0.1:8081/alerts
```

Set `CYP_ALERT_WEBHOOK=http://127.0.0.1:8081/webhook/alerts` in `.env` to route alerts there. The receiver rejects non-loopback bindings by default; for remote delivery, place it behind an authenticated HTTPS reverse proxy.

On other platforms, start backend and frontend separately:

```bash
go run ./cmd/cyp-server -host 127.0.0.1 -port 8000

cd apps/web
npm ci
VITE_BACKEND_URL=http://127.0.0.1:8000 npm run dev
```

After building the frontend, the Go server serves `apps/web/dist` directly:

```bash
cd apps/web
npm ci
npm run build
cd ../..
go run ./cmd/cyp-server -web-dir apps/web/dist
```

## Trading Loop & API

The default approval channel is `dashboard` (legacy `cli` is deprecated and kept as an alias), with mathematical auto-approval enabled by default: proposals passing symbol allowlist, risk, notional, confidence, risk-reward ratio, and positive Kelly expectancy bounds are auto-approved; others are auto-rejected without queuing for manual review. Disable mathematical auto-approval to hold proposals for manual approval, rejection, or modification via the dashboard or API:

```bash
# Trigger one analysis cycle
curl -X POST http://127.0.0.1:8000/api/run \
  -H "Content-Type: application/json" \
  -d '{"symbol":"BTC/USDT"}'

# List pending manual approvals
curl http://127.0.0.1:8000/api/pending
```

Key endpoints:

| Endpoint | Description |
| --- | --- |
| `GET /api/health`, `GET /api/ready` | Liveness, execution readiness, and reconciliation freeze reasons |
| `POST /api/run`, `GET /api/runs/{run_id}` | Start and inspect a trading loop run |
| `GET /api/events?replay=160` | SSE live event stream with bounded history replay and reconnect |
| `GET /api/pending` | Pending manual approval queue |
| `POST /api/approvals/{run_id}` | Approve, reject, or modify a proposal |
| `GET /api/positions`, `POST /api/positions/close` | Active venue positions and position closing |
| `GET /api/risk`, `GET /api/portfolio` | Risk state and portfolio summary |
| `GET /api/trades` | Persisted open/close trade ledger |
| `GET /api/market`, `GET /api/venues` | Aggregated market view and venue capabilities |
| `POST /api/backtest` | Synthetic or historical candle backtesting |
| `GET /api/metrics` | Loop and runtime metrics |
| `GET/POST /api/killswitch` | Query or toggle the Kill Switch |

See [api/openapi.yaml](api/openapi.yaml) for the complete API contract.

## CLI & Backtesting

```bash
# View redacted config and version
go run ./cmd/cyp config
go run ./cmd/cyp version

# Reproducible synthetic backtest
go run ./cmd/cyp backtest --symbol BTC/USDT --bars 300 --window 60

# Parameter sweep with OOS return, PBO, Deflated Sharpe, and summary
go run ./cmd/cyp sweep --symbol BTC/USDT --bars 300 --top 5
```

The `cyp backtest` CLI runs synthetic data only. The server endpoint `POST /api/backtest` can paginate real historical candles and reuse PostgreSQL archives when enabled. Backtests never place orders.

## Configuration

Process environment variables take precedence over `.env`. See [.env.example](.env.example) for the full list. Key variables:

| Variable | Default | Description |
| --- | --- | --- |
| `CYP_MODE` | `paper` | `paper` or `live`; `live` requires full OKX live gates and cannot be toggled at runtime |
| `CYP_EXECUTION_VENUE` | `paper` | `paper` or `okx`; `okx` supports Demo or explicitly gated live, `binance` execution is hard-disabled |
| `CYP_DATA_SOURCE` | `synthetic` | `synthetic` or `cex` |
| `CYP_OKX_REGION` | `global` | OKX account region: `global`, `us`, or `eea` (mapped to official API domains) |
| `CYP_APPROVAL` | `dashboard` | `dashboard` or legacy `auto`; `cli` is a deprecated alias |
| `CYP_KILL` | `0` | Blocks all new positions when enabled while keeping reduce/close paths active |
| `CYP_AUTOMATION_ENABLED` | `true` | Master toggle for auto-scan, fractional Kelly sizing, profit-scaling adds, math approval, active exit, and controlled reversal (toggleable in Dashboard) |
| `CYP_AUTO_ENTRY` / `CYP_AUTO_ADD` / `CYP_AUTO_REVERSE` | `true` / `true` / `true` | Independent switches for auto entry, add, and reverse under deterministic risk constraints |
| `CYP_RUNTIME_AUTOSTART` | `false` | Starts background runtime loops such as position monitoring |
| `CYP_PERSISTENCE` | `file` | `memory`, `file`, or `postgres` |
| `CYP_STATE_FILE` | `data/cyp-state.json` | Atomic JSON state file |
| `CYP_DB_URL` | Local `5433/cyp` | PostgreSQL DSN for state persistence or independent OHLCV archiving |
| `CYP_OHLCV_ARCHIVE_ENABLED` | `true` | Asynchronously archives closed candles and backfills gaps; trading continues if DB fails |
| `CYP_OHLCV_RETENTION_DAYS` | `730` | Default OHLCV retention in days (30–3650) |
| `CYP_LLM_PROVIDER` | `anthropic` | `anthropic` or `deepseek`; falls back to rule-based logic when key is missing |
| `CYP_TOKEN_USAGE_ENABLED` | `true` | Records multi-provider LLM call metadata for Dashboard trends/breakdowns (never stores prompts or responses) |
| `CYP_TOKEN_USAGE_RETENTION_DAYS` | `90` | PostgreSQL call-detail retention days; daily provider/model aggregates are kept long-term |
| `CYP_DAILY_TOKEN_BUDGET` | `2000000` | Daily token cap across runs; at 100%, only new LLM analyses pause |
| `CYP_DAILY_COST_BUDGET_USD` | `50` | Daily estimated LLM cost cap (USD) |
| `CYP_API_TOKEN` | Empty | Required for non-loopback bindings; authenticates all write requests |
| `CYP_CORS_ORIGINS` | `http://127.0.0.1:5173,http://localhost:5173` | Comma-separated allowed frontend origins |

For **OKX Demo** execution, set `CYP_ALLOW_PERP=1`, `CYP_DATA_SOURCE=cex`, `CYP_CEX_ID=okx`, and `CYP_OKX_DEMO=true`, and provide `OKX_API_KEY`, `OKX_API_SECRET`, and `OKX_PASSWORD` created specifically in OKX Demo Trading. Use perpetual symbols such as `BTC/USDT:USDT`. Private requests attach the OKX simulated trading header, and startup reconciles Demo balances, positions, and stop-loss protective orders.

For **OKX Live** execution, additionally set `CYP_MODE=live`, `CYP_OKX_DEMO=false`, `CYP_LIVE_ACK=1`, select the matching `CYP_OKX_REGION`, and supply real account credentials along with Bearer API auth, alerting, PostgreSQL persistence, OKX live market data, perpetuals, and forced isolated margin. The account must use net mode (not portfolio margin), and API keys must be read/trade-only with IP allowlisting. Complete the [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) checklist (including `scripts/regression.ps1` Demo end-to-end regression and emergency flatten drills) beforehand. Partial fills cancel remaining quantity and confirm terminal state; every filled quantity is verified for matching direction, client ID, reduce-only, full-coverage protective orders, with automatic re-attachment and emergency flatten + new-entry freeze if protection fails.

All secrets are redacted in config snapshots and structured logs. `CYP_LLM_BASE_URL` can only be set at startup, preventing HTTP settings endpoints from redirecting loaded keys to another host. OKX API keys (Demo or Live) must only have read/trade permissions with withdrawals disabled and IP allowlisting enabled.

Model usage is tracked by `provider + model + Agent + symbol + source`. Anthropic, DeepSeek, and future providers implementing the same interface automatically feed into unified reports. Budget alerts fire via SSE at 70%/90%; at 100%, only further LLM calls are rejected while deterministic analysis, position monitoring, exchange-native protective orders, and auto-closing continue operating.

## Docker

Build the React and Go services and start TimescaleDB/PostgreSQL persistence:

```bash
export CYP_API_TOKEN="$(openssl rand -hex 32)"
docker compose up --build
```

On PowerShell, set `$env:CYP_API_TOKEN = "<strong-random-token>"` first. The app binds to `http://127.0.0.1:8000` and the database to local port `5433`. Enter the same token in the Dashboard settings page to authenticate write operations. The container listens on `0.0.0.0` and fails closed if no token is set.

## Development & CI

```bash
gofmt -w cmd internal
go vet ./...
go test -race -count=1 ./...
go build ./cmd/cyp-server ./cmd/cyp

cd apps/web
npm ci
npm audit --audit-level=high
npx --yes @redocly/cli@2.38.0 lint ../../api/openapi.yaml
npm run typecheck
npm run build
```

CI validates workflows, Go formatting, `go vet`, race tests, both binaries, OpenAPI linting, web dependency audit/typecheck/build, and container builds.

## Documentation

| Document | Contents |
| --- | --- |
| [docs/KICKOFF.md](docs/KICKOFF.md) | Developer onboarding, boundaries, and completion criteria |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Go layered architecture and dependency direction |
| [docs/AGENTS.md](docs/AGENTS.md) | Agent responsibilities, interfaces, and fallback paths |
| [docs/RUNTIME.md](docs/RUNTIME.md) | Startup reconciliation, scanning, monitoring, and recovery |
| [docs/RISK.md](docs/RISK.md) | Deterministic risk rules |
| [docs/QUANT.md](docs/QUANT.md) | Quantitative core and future roadmap |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Go milestones |
| [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) | Go service operations manual |
| [docs/GO_ROLLBACK.md](docs/GO_ROLLBACK.md) | Release and archive branch rollback |

## Disclaimer

This project is a research and trading-assistance tool and does not constitute investment advice. OKX Demo operations modify simulated orders and positions; explicitly enabling OKX Live places orders with real funds and carries real risk of loss. Complete independent audits, Demo staging, and small-capital validation before enabling live trading, and only risk capital you can afford to lose completely.
