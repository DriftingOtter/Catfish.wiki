# Moot Execution

## Execution Vector

```bash
poetry run python -m catfish.agents.run_moot --mode tui --config configs/moot.toml --balance 250000
```

```bash
poetry run python -m catfish.agents.run_moot --mode headless --config configs/moot.toml --balance 250000
```

```bash
poetry run python -m catfish.agents.run_moot --mode live --config configs/moot_mnq.toml --balance 250000 --live-interval 1m --poll-seconds 60
```

```bash
poetry run python -m catfish.agents.run_moot --mode confirm --config configs/moot_mnq.toml --trade '{"symbol":"MNQ=F","side":"sell","shares":3,"execution_price":29513.5,"notional":88540.5,"brokers":["regime_pressure"]}'
```

```bash
poetry run python -m catfish.agents.run_moot --mode api --config configs/moot.toml
```

```bash
poetry run python -m catfish.agents.dashboard --config configs/moot_mnq.toml --balance 250000
```

TUI keys: `l` marks the selected trade live; `c` completes a live trade; `h` opens help; `r` reruns; `q` quits.

## Variable Constraints

| Flag/Key | Expected Data Type | Default Value | System Action |
|----------|--------------------|---------------|---------------|
| `--config` | string path | `configs/moot.toml` | Selects the TOML file `MootRunner` parses for `[moot]`, `[[brokers]]`, and optional `[api]`. |
| `--mode` | string enum `tui` \| `headless` \| `api` \| `live` \| `confirm` | `tui` | `tui` starts Textual UI; `headless` prints JSON; `api` starts HTTP server; `live` polls 1m/5m bars and re-infers; `confirm` marks a trade live in the portfolio. |
| `--balance` | float | none (uses portfolio file or `100000`) | Sets initial cash when the portfolio file does not exist yet. |
| `--live-interval` | string `1m` \| `5m` | `1m` | Intraday bar size for `--mode live`. |
| `--poll-seconds` | integer | `60` | Sleep between live inference cycles. |
| `--trade` | JSON object string | none | Trade payload for `--mode confirm`. |
| `--host` (api module only) | string | value from `[api].host` or `127.0.0.1` | Sets uvicorn bind address. |
| `--port` (api module only) | integer as string | value from `[api].port` or `8080` | Sets uvicorn bind port. |
