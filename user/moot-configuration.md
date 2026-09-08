# Moot Configuration

## Execution Vector

```bash
poetry run python -m catfish.agents.run_moot --mode headless --config configs/moot.toml
poetry run python -m catfish.agents.run_moot --mode headless --config configs/moot_nvda.toml
```

Each `--config` path loads one isolated moot. Brokers construct separate model instances. Memory and paper logs use the paths written in that file’s `[moot]` table.

## Variable Constraints

| Flag/Key | Expected Data Type | Default Value | System Action |
|----------|--------------------|---------------|---------------|
| `[moot].id` | string | config filename stem | Labels the moot in JSON payload and API cache key `last_by_moot`. |
| `[moot].symbols` | array of string | required for display | Copied into payload `symbols`; brokers may still override per-row `symbol`. |
| `[moot].time_index` | string `Date` \| `Datetime` | `Date` when broker omits override | Selects CSV time column enum for OHLCV brokers. |
| `[moot].ohlcv_interval` | string | unused by runner code path | Stored in TOML only; brokers read explicit `data` paths. |
| `[moot].memory_path` | string path | `runtime/broker_memory.json` | File `FinanceAgent` reads/writes for trust records. |
| `[moot].paper_log_path` | string path | `runtime/paper_orders.jsonl` | File `FinanceAgent.execute` appends paper trade JSON lines to. |
| `[moot].confidence_threshold` | float | `0.55` | Minimum weighted score required for decision `action=execute`. |
| `[moot].min_trades_for_history` | integer | `5` | Below this trade count, trust uses `win_rate=0.5`. |
| `[moot].order_notional` | float | `10000.0` | Dollar budget used as `shares = int(min(order_notional, cash) // execution_price)`. |
| `[moot].portfolio_path` | string path | `runtime/moot_<id>/portfolio.json` | Portfolio JSON for cash, spent, live positions. |
| `[moot].initial_balance` | float | `100000.0` | Starting cash when portfolio file is absent and CLI `--balance` is omitted. |
| `[api].host` | string | `127.0.0.1` | Bind host when mode is `api` / `MootAPI.from_config`. |
| `[api].port` | integer | `8080` | Bind port when mode is `api` / `MootAPI.from_config`. |
| `[[brokers]].id` | string | required | Broker identifier in proposals and memory keys. |
| `[[brokers]].module` | string Python module path | required | Module `importlib` loads; must define class `Broker`. |
| `[[brokers]].enabled` | boolean | `true` | If `false`, runner skips the row. |
| `[[brokers]].weight_seed` | float | `1.0` | Multiplier inside trust formula and stored in memory. |
| `[[brokers]].symbol` | string | first of `[moot].symbols` | Symbol field on the proposal. |
| `[[brokers]].data` | string path | required for OHLCV brokers | CSV path passed to model `load_data`. |
| `[[brokers]].model_type` | string `GaussianEmission` \| `GaussianMixture` | `GaussianEmission` | Selects HMM class in regime broker. |
| `[[brokers]].training_period` | integer | `504` | Trailing bar count for regime/forecast training windows. |
| `[[brokers]].tau` | float | `0.52` | MLP signal threshold in hermite broker. |
| `[[brokers]].window` | integer | `504` | Hermite embedding window. |
| `[[brokers]].forecast_steps` | integer | `150` | BenDaniel–Duke forecast loop count. |
| `[[brokers]].forecast_dt` | float | `0.015` | BenDaniel–Duke time step. |
| `[[brokers]].forecast_snaps` | integer | `50` | BenDaniel–Duke snapshot count. |
| `[[brokers]].years` | integer | `2` | SEC filing lookback years for sentiment broker. |
