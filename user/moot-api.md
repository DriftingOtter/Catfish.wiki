# Moot HTTP API

## Execution Vector

```bash
cd "/Users/daksh/Documents/Coding Projects/Catfish"
poetry run python -m catfish.agents.run_moot --mode api --config configs/moot.toml
```

```bash
curl -s http://127.0.0.1:8080/health
curl -s -X POST 'http://127.0.0.1:8080/v1/moot/run'
curl -s -X POST 'http://127.0.0.1:8080/v1/moot/run?config=configs/moot_nvda.toml'
curl -s 'http://127.0.0.1:8080/v1/moot/last?moot_id=qqq_core'
curl -s 'http://127.0.0.1:8080/v1/trades?moot_id=qqq_core'
curl -s 'http://127.0.0.1:8080/v1/memory?config=configs/moot.toml'
```

`POST /v1/moot/run` executes one full moot for the selected config, returns the JSON payload, and stores it under that moot’s `id`. Concurrent calls for the same config path receive HTTP 409. Different config paths use separate locks and separate model instances.

## Variable Constraints

| Flag/Key | Expected Data Type | Default Value | System Action |
|----------|--------------------|---------------|---------------|
| query `config` on `POST /v1/moot/run` | string path | server default config | Selects which TOML `MootRunner` loads for that request. |
| query `moot_id` on `GET /v1/moot/last` | string | none | Selects cached payload key in `last_by_moot`. |
| query `config` on `GET /v1/moot/last` | string path | none | Resolves that file’s `[moot].id` then reads cache. |
| query `moot_id` on `GET /v1/trades` | string | none | Returns `trades` from cached payload when present. |
| query `config` on `GET /v1/trades` | string path | server default | Falls back to reading that moot’s `paper_log_path` JSONL. |
| query `config` on `GET /v1/memory` | string path | server default | Reads that moot’s `memory_path` JSON. |
| `[api].host` | string | `127.0.0.1` | Uvicorn bind host. |
| `[api].port` | integer | `8080` | Uvicorn bind port. |
| CLI `--host` | string | TOML / `127.0.0.1` | Overrides bind host for the process. |
| CLI `--port` | integer | TOML / `8080` | Overrides bind port for the process. |
