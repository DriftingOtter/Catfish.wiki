# Moot HTTP API

## Execution Vector

```bash
poetry run python -m catfish.agents.run_moot --mode api --config configs/moot.toml
```

```bash
curl -s http://127.0.0.1:8080/health
curl -s -X POST 'http://127.0.0.1:8080/v1/moot/run'
curl -s -X POST 'http://127.0.0.1:8080/v1/moot/run?config=configs/moot_nvda.toml'
curl -s 'http://127.0.0.1:8080/v1/moot/last?moot_id=qqq_core'
curl -s 'http://127.0.0.1:8080/v1/trades?moot_id=qqq_core'
curl -s 'http://127.0.0.1:8080/v1/portfolio?config=configs/moot_mnq.toml'
curl -s 'http://127.0.0.1:8080/v1/memory?config=configs/moot.toml'
curl -s -X POST 'http://127.0.0.1:8080/v1/trades/live?config=configs/moot_mnq.toml' \
  -H 'Content-Type: application/json' \
  -d '{"symbol":"MNQ=F","side":"sell","shares":3,"execution_price":29513.5,"notional":88540.5,"brokers":["regime_pressure"]}'
curl -s -X POST 'http://127.0.0.1:8080/v1/trades/complete?config=configs/moot_mnq.toml' \
  -H 'Content-Type: application/json' \
  -d '{"position_id":"MNQ=F-short-20260908144543624489"}'
```

`POST /v1/moot/run` executes one full moot for the selected config, returns the JSON payload, and stores it under that moot’s `id`. Concurrent calls for the same config path receive HTTP 409. Different config paths use separate locks and separate model instances.

`POST /v1/trades/live` marks a trade live and updates portfolio cash/spent/positions. `POST /v1/trades/complete` closes a live position and releases reserved cash.

## Variable Constraints

| Flag/Key | Expected Data Type | Default Value | System Action |
|----------|--------------------|---------------|---------------|
| query `config` on `POST /v1/moot/run` | string path | server default config | Selects which TOML `MootRunner` loads for that request. |
| query `moot_id` on `GET /v1/moot/last` | string | none | Selects cached payload key in `last_by_moot`. |
| query `config` on `GET /v1/moot/last` | string path | none | Resolves that file’s `[moot].id` then reads cache. |
| query `moot_id` on `GET /v1/trades` | string | none | Returns `trades` from cached payload when present. |
| query `config` on `GET /v1/trades` | string path | server default | Falls back to reading that moot’s `paper_log_path` JSONL. |
| query `config` on `GET /v1/memory` | string path | server default | Reads that moot’s `memory_path` JSON. |
| query `config` on `GET /v1/portfolio` | string path | server default | Reads that moot’s portfolio JSON. |
| body on `POST /v1/trades/live` | JSON object | required | Trade fields consumed by `Portfolio.confirm_live`. |
| body on `POST /v1/trades/complete` | JSON object | required | `position_id` and/or `trade` for `Portfolio.complete_live`. |
| `[api].host` | string | `127.0.0.1` | Uvicorn bind host. |
| `[api].port` | integer | `8080` | Uvicorn bind port. |
| CLI `--host` | string | TOML / `127.0.0.1` | Overrides bind host for the process. |
| CLI `--port` | integer | TOML / `8080` | Overrides bind port for the process. |
