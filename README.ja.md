<div align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="cyp-agent Logo" />
  <h1>cyp-agent</h1>

<p align="center">
  <img src="docs/cover.png" alt="cyp-agent cover" width="800" />
</p>
  <p><strong>リスク管理優先・Human-in-the-Loop の暗号資産マルチエージェント取引アシスタント（Go バックエンド + React）</strong></p>

  <p>
    <a href="https://github.com/wangchaozhi/cyp-agent/releases"><img src="https://img.shields.io/github/v/release/wangchaozhi/cyp-agent?color=007aff&label=Release" alt="Release" /></a>
    <a href="https://github.com/wangchaozhi/cyp-agent/stargazers"><img src="https://img.shields.io/github/stars/wangchaozhi/cyp-agent?style=flat&color=f59e0b" alt="Stars" /></a>
  </p>

  <p>
[简体中文](README.md) | [English](README.en.md) | **日本語**
  </p>

  <p>
    <a href="https://github.com/wangchaozhi/cyp-agent/releases/latest">最新版をダウンロード</a>
  </p>
</div>

---

`cyp-agent` は、リスク管理を最優先し、人間の承認を組み込んだ（Human-in-the-Loop）暗号資産マルチエージェント取引アシスタントです。現在の `main` ブランチは Go バックエンド + React + Vite フロントエンドで構成されており、デフォルトでは決定論的な合成マーケットデータと `PaperVenue` を使用するため、取引所の API キーなしで「データ収集 → 分析 → 意思決定 → リスク検証 → 承認 → ペーパー実行 → 振り返り」の一連のループを完結できます。

> **安全境界:** デフォルト設定では実注文を一切送信しません。OKX での本番取引は USDT リニア無期限先物のみに対応しており、明示的な live/OKX/非 Demo 設定、完全な認証情報と確認フラグ、API 認証、アラート、PostgreSQL、OKX リアルタイム相場、無期限先物および分離マージン制限、Kill Switch 無効化がすべて必須です。起動時にはサーバー時刻、アカウントモード／ティア、API 権限、IP ホワイトリストも検証し、アカウント単位の単一インスタンス実行リースを取得します。いずれかが失敗すると起動または取引所への書き込み操作を拒否します。Binance およびオンチェーンの実発注はハード無効化されており、実行中のプロセスを `live` に切り替えることもできません。本番運用前に必ず [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) をお読みください。

## 主な機能

| モジュール | 状態 |
| --- | --- |
| Go サービス | `net/http` REST、SSE、React 静的ファイル配信、グレースフルシャットダウン |
| マルチエージェント | テクニカル・デリバティブ・センチメント・オンチェーン分析を並列実行、ストラテジスト・リスク管理官・レビュー担当を直列実行 |
| リスク管理 | 決定論的ハードガードレール、Kill Switch、承認後の再検証、起動時の台帳／ポジション突合、保護注文欠落時の新規エントリー凍結 |
| 注文執行 | Paper 現物／無期限シミュレーション；本番ゲート付き OKX Demo／本番 USDT 無期限発注、部分約定の残量キャンセル、不明発注の照会復旧、ネイティブ TP/SL 検証、保護注文の再付与、緊急全決済 |
| マーケットデータ | 合成データ；Binance／OKX 読み取り専用フィード；確定済みローソク足の非同期アーカイブ、停止期間の補完、ギャップ修復 |
| 永続化 | メモリ／アトミック JSON／PostgreSQL 状態管理；チェックポイント保持制限；TimescaleDB への独立 OHLCV アーカイブ |
| ランタイム | 起動時突合、ウォッチリストスキャン、ポジション監視、アラート、メトリクス |
| バックテスト | 決定論的合成バックテスト、パラメータスイープ、OOS、PBO、PSR/DSR、ウォークフォワード、Purged K-Fold |
| フロントエンド | React 18 + TypeScript + Vite ダッシュボード（イベント、承認、ポジション、リスク、市場、バックテスト） |

## 技術スタックとディレクトリ構成

- **Go 1.25**: サーバー、ドメイン契約、エージェント、リスク管理、ベニュー、バックテスト、永続化、ランタイム。
- **React 18 / TypeScript / Vite**: `apps/web` ダッシュボード。
- **PostgreSQL / TimescaleDB**: 任意のチェックポイント、経験ログ、OHLCV アーカイブ。

```text
cmd/cyp-server/       REST/SSE サーバーおよび React 静的アセットのエントリポイント
cmd/cyp/              config / backtest / sweep / flatten / version CLI
internal/contracts/   高精度 Decimal とドメイン／API 契約
internal/agents/      アナリスト、ストラテジスト、リスク管理官、レビュー担当
internal/orchestrator/取引ループ全体のオーケストレーション
internal/risk/        決定論的ハードリスクルール
internal/venue/       Paper / Binance / OKX / オンチェーン安全スケルトン
internal/runtime/     突合、スキャン、ポジション監視
internal/backtest/    バックテストと統計検定
internal/ohlcv/       ローソク足検証、非同期アーカイブ、保持、補完
internal/persistence/ memory / file / PostgreSQL リポジトリ
internal/api/         REST / SSE / 静的アセットハンドラー
apps/web/             React ダッシュボード
api/                  OpenAPI および JSON Schema
db/migrations/        PostgreSQL マイグレーション
```

## クイックスタート

動作要件：Go 1.25+（標準ライブラリの脆弱性を修正した Go 1.26.5 ツールチェーンを自動選択）。ダッシュボード開発には Node.js 20.19+（または 22.12+）、PostgreSQL 永続化やデフォルト OHLCV アーカイブには PostgreSQL/TimescaleDB が必要です。

```powershell
Copy-Item .env.example .env
go run ./cmd/cyp-server -host 127.0.0.1 -port 8000
```

起動後、`http://127.0.0.1:8000/api/health` にアクセスし、`/api/ready` で新規エントリー可否を確認できます。デフォルトでは `data/cyp-state.json` に状態が保存され、初回書き込み時にディレクトリとファイルが自動作成されます。

Windows ではバックエンドと Vite 開発サーバーを同時に起動できます：

```powershell
.\start-dev.bat

# オプション：ポート指定や既存プロセスの維持
.\start-dev.bat -BackendPort 8001 -FrontendPort 5174
.\start-dev.bat -NoKill

# 分離インスタンスが明示的に必要な場合のみ複数バックエンドを許可（重複スキャン／発注防止のためデフォルトは拒否）
.\start-dev.bat -BackendPort 8001 -FrontendPort 5174 -AllowMultipleBackends
```

### ローカルアラート受信サーバー

ローカルループバック専用のアラート受信サーバーは、受信した JSON アラートを `data/alerts.jsonl` に追記します：

```powershell
.\start-alert-receiver.bat
# ヘルスチェック: http://127.0.0.1:8081/health
# 最近のアラート: http://127.0.0.1:8081/alerts
```

`.env` の `CYP_ALERT_WEBHOOK` に `http://127.0.0.1:8081/webhook/alerts` を設定すると、アラートがこのサーバーへ送信されます。非ループバック待受はデフォルトで拒否されるため、リモート通知には HTTPS と認証を備えたリバースプロキシ配下に配置してください。

その他の OS では個別に起動します：

```bash
go run ./cmd/cyp-server -host 127.0.0.1 -port 8000

cd apps/web
npm ci
VITE_BACKEND_URL=http://127.0.0.1:8000 npm run dev
```

フロントエンドをビルドすると、Go サーバーが `apps/web/dist` を直接配信します：

```bash
cd apps/web
npm ci
npm run build
cd ../..
go run ./cmd/cyp-server -web-dir apps/web/dist
```

## 取引ループと API

デフォルトの承認チャネルは `dashboard`（旧 `cli` は非推奨エイリアス）で、数学的自動承認がデフォルト有効です。銘柄ホワイトリスト、リスク、金額、信頼度、リスクリワード比、および正の Kelly 期待値条件を満たす提案は自動承認され、満たさない場合は手動キューに入れず自動却下されます。数学的自動承認を無効にすると、ダッシュボードまたは API での承認・却下・修正待ちになります：

```bash
# 1 サイクルの分析を実行
curl -X POST http://127.0.0.1:8000/api/run \
  -H "Content-Type: application/json" \
  -d '{"symbol":"BTC/USDT"}'

# 承認待ち一覧を取得
curl http://127.0.0.1:8000/api/pending
```

主なエンドポイント：

| エンドポイント | 説明 |
| --- | --- |
| `GET /api/health`, `GET /api/ready` | 死活監視、実行準備状態、突合凍結理由 |
| `POST /api/run`, `GET /api/runs/{run_id}` | 取引ループの開始と結果照会 |
| `GET /api/events?replay=160` | SSE リアルタイムイベントストリーム（履歴リプレイ・再接続対応） |
| `GET /api/pending` | 手動承認待ちリスト |
| `POST /api/approvals/{run_id}` | 提案の承認・却下・修正 |
| `GET /api/positions`, `POST /api/positions/close` | 現在のポジション照会と決済 |
| `GET /api/risk`, `GET /api/portfolio` | リスク状況とポートフォリオ概要 |
| `GET /api/trades` | 永続化された売買台帳 |
| `GET /api/market`, `GET /api/venues` | 市場集約データとベニュー機能 |
| `POST /api/backtest` | 合成／過去ローソク足のバックテスト |
| `GET /api/metrics` | ループおよびランタイムメトリクス |
| `GET/POST /api/killswitch` | Kill Switch の確認・切替 |

完全な仕様は [api/openapi.yaml](api/openapi.yaml) を参照してください。

## CLI とバックテスト

```bash
# マスク済み設定とバージョン確認
go run ./cmd/cyp config
go run ./cmd/cyp version

# 再現可能な合成相場バックテスト
go run ./cmd/cyp backtest --symbol BTC/USDT --bars 300 --window 60

# パラメータスイープ（OOS リターン、PBO、Deflated Sharpe を出力）
go run ./cmd/cyp sweep --symbol BTC/USDT --bars 300 --top 5
```

`cyp backtest` CLI は合成データのみを実行します。サーバーの `POST /api/backtest` は実際の履歴ローソク足をページネーション取得し、有効時は PostgreSQL アーカイブを再利用します。バックテスト自体は一切発注しません。

## 設定

環境変数は `.env` より優先されます。全項目は [.env.example](.env.example) を参照してください。主な設定：

| 変数 | デフォルト | 説明 |
| --- | --- | --- |
| `CYP_MODE` | `paper` | `paper` または `live`。`live` は OKX 本番ゲート全通過が必須で実行中切替不可 |
| `CYP_EXECUTION_VENUE` | `paper` | `paper` または `okx`（Demo または明示有効化の本番対応、`binance` 実行はハード無効） |
| `CYP_DATA_SOURCE` | `synthetic` | `synthetic` または `cex` |
| `CYP_OKX_REGION` | `global` | OKX 登録リージョン：`global`、`us`、`eea`（公式 API ドメインへマップ） |
| `CYP_APPROVAL` | `dashboard` | `dashboard` または旧互換 `auto`（`cli` は非推奨エイリアス） |
| `CYP_KILL` | `0` | 有効時は新規エントリーを全拒否（減額・決済パスは維持） |
| `CYP_AUTOMATION_ENABLED` | `true` | 自動スキャン、フラクショナル Kelly 発注、利益逓減追撃、数学承認、能動決済、制御反転のマスタースイッチ |
| `CYP_AUTO_ENTRY` / `CYP_AUTO_ADD` / `CYP_AUTO_REVERSE` | `true` / `true` / `true` | 自動エントリー・追撃・反転の個別スイッチ（決定論的リスク制約下） |
| `CYP_RUNTIME_AUTOSTART` | `false` | ポジション監視などのバックグラウンドループを起動 |
| `CYP_PERSISTENCE` | `file` | `memory`、`file`、または `postgres` |
| `CYP_STATE_FILE` | `data/cyp-state.json` | アトミック JSON 状態ファイル |
| `CYP_DB_URL` | ローカル `5433/cyp` | 状態永続化および OHLCV アーカイブ用 PostgreSQL DSN |
| `CYP_OHLCV_ARCHIVE_ENABLED` | `true` | 確定ローソク足の非同期保存と欠損補完（DB 障害時も取引継続） |
| `CYP_OHLCV_RETENTION_DAYS` | `730` | OHLCV デフォルト保持日数（30–3650） |
| `CYP_LLM_PROVIDER` | `anthropic` | `anthropic` または `deepseek`（キー未設定時はルールベースへフォールバック） |
| `CYP_TOKEN_USAGE_ENABLED` | `true` | マルチプロバイダ LLM 呼び出しメタデータを記録（プロンプト・本文は非保存） |
| `CYP_TOKEN_USAGE_RETENTION_DAYS` | `90` | PostgreSQL 呼び出し詳細の保持日数（日次集計は長期保存） |
| `CYP_DAILY_TOKEN_BUDGET` | `2000000` | 日次トークン上限（100% 到達時は新規 LLM 分析のみ一時停止） |
| `CYP_DAILY_COST_BUDGET_USD` | `50` | 日次推定コスト上限（USD） |
| `CYP_API_TOKEN` | 空 | 非ループバック待受時は必須。全書き込みリクエストを認証 |
| `CYP_CORS_ORIGINS` | `http://127.0.0.1:5173,http://localhost:5173` | 許可するフロントエンドオリジン（カンマ区切り） |

**OKX Demo** 実行には `CYP_ALLOW_PERP=1`、`CYP_DATA_SOURCE=cex`、`CYP_CEX_ID=okx`、`CYP_OKX_DEMO=true` を設定し、OKX Demo Trading で発行した `OKX_API_KEY`、`OKX_API_SECRET`、`OKX_PASSWORD` を指定します。対象銘柄は `BTC/USDT:USDT` のような無期限形式を使用し、起動時に Demo 残高・ポジション・ストップロス保護注文を突合します。

**OKX 本番** 実行にはさらに `CYP_MODE=live`、`CYP_OKX_DEMO=false`、`CYP_LIVE_ACK=1`、適切な `CYP_OKX_REGION`、本番認証情報に加え、Bearer API 認証、リスクアラート、PostgreSQL 永続化、OKX リアルタイム相場、無期限先物・分離マージン強制が必要です。アカウントは net mode（portfolio margin 不可）、API キーは読み取り／取引権限のみかつ IP ホワイトリスト必須です。本番前に必ず [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) のチェックリスト（`scripts/regression.ps1` の Demo 回帰テストおよび緊急決済訓練を含む）を完了してください。

すべての秘密情報は設定スナップショットおよび構造化ログでマスクされます。`CYP_LLM_BASE_URL` は起動時のみ変更可能で、HTTP 設定 API からロード済みキーを別ホストへ転送することはできません。OKX キーは出金権限を無効化し、IP 制限を設定してください。

モデル使用量は `provider + model + Agent + symbol + source` で統一記録されます。予算が 70%/90% に達すると SSE アラートを発行し、100% に達すると以降の LLM 呼び出しのみを停止し、決定論的分析・ポジション監視・取引所ネイティブ保護注文・自動決済はそのまま継続します。

## Docker

React と Go サービスをビルドし、TimescaleDB/PostgreSQL を起動します：

```bash
export CYP_API_TOKEN="$(openssl rand -hex 32)"
docker compose up --build
```

PowerShell では事前に `$env:CYP_API_TOKEN = "<強力なランダム文字列>"` を設定してください。アプリは `http://127.0.0.1:8000`、DB はローカル `5433` にマップされます。ダッシュボード設定画面に同じトークンを入力すると書き込み操作に Bearer トークンが自動付与されます。コンテナは `0.0.0.0` で待ち受け、トークン未設定時は fail-closed で起動を拒否します。

## 開発と CI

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

CI ではワークフロー検証、Go フォーマット、`go vet`、race テスト、両バイナリビルド、OpenAPI リント、Web 依存監査／型チェック／ビルド、コンテナビルドを検証します。

## ドキュメント

| ドキュメント | 内容 |
| --- | --- |
| [docs/KICKOFF.md](docs/KICKOFF.md) | 開発者ガイド、境界、完了基準 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Go レイヤー構造と依存方向 |
| [docs/AGENTS.md](docs/AGENTS.md) | エージェントの責務・インターフェース・フォールバック |
| [docs/RUNTIME.md](docs/RUNTIME.md) | 起動突合、スキャン、監視、復旧 |
| [docs/RISK.md](docs/RISK.md) | 決定論的リスク管理ルール |
| [docs/QUANT.md](docs/QUANT.md) | 実装済みクオンツコアと今後のロードマップ |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Go 版マイルストーン |
| [docs/GO_OPERATIONS.md](docs/GO_OPERATIONS.md) | Go サービス運用マニュアル |
| [docs/GO_ROLLBACK.md](docs/GO_ROLLBACK.md) | リリースおよびアーカイブブランチのロールバック |

## 免責事項

本プロジェクトは研究および取引支援ツールであり、投資助言ではありません。OKX Demo 操作はデモ口座の注文・ポジションを変更します。OKX 本番を明示的に有効化すると実資金で発注され、実際の損失が生じる可能性があります。本番有効化前に独立監査・Demo 検証・少額検証を完了し、全額損失を許容できる資金のみで運用してください。
