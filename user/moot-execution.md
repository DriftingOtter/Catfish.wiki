# Moot Execution

## Execution Vector

```bash
cd "/Users/daksh/Documents/Coding Projects/Catfish"
poetry run python -m catfish.agents.run_moot --mode tui --config configs/moot.toml
```

```bash
poetry run python -m catfish.agents.run_moot --mode headless --config configs/moot.toml
```

```bash
poetry run python -m catfish.agents.run_moot --mode api --config configs/moot.toml
```

```bash
poetry run python -m catfish.agents.dashboard --config configs/moot_nvda.toml
```

```bash
poetry run python -m catfish.agents.api --config configs/moot.toml --host 127.0.0.1 --port 8080
```

## Variable Constraints

| Flag/Key | Expected Data Type | Default Value | System Action |
|----------|--------------------|---------------|---------------|
| `--config` | string path | `configs/moot.toml` | Selects the TOML file `MootRunner` parses for `[moot]`, `[[brokers]]`, and optional `[api]`. |
| `--mode` | string enum `tui` \| `headless` \| `api` | `tui` | `tui` starts Textual UI; `headless` prints one JSON payload to stdout; `api` starts HTTP server. |
| `--host` (api module only) | string | value from `[api].host` or `127.0.0.1` | Sets uvicorn bind address. |
| `--port` (api module only) | integer as string | value from `[api].port` or `8080` | Sets uvicorn bind port. |
