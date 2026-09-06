# api.py

## System Topology

`src/catfish/agents/api.py` defines `MootAPI`, imports `MootRunner` from `catfish.agents.run_moot`, binds HTTP routes on a FastAPI app, and serves that app with uvicorn. It reads moot TOML for host, port, memory path, and paper-log path.

## Data Mutation Ledger

- `self.last_by_moot[moot_id] = payload` on successful `POST /v1/moot/run`.
- `self._locks[path] = threading.Lock()` on first lock request for a config path.
- Downstream: `MootRunner.run` triggers `FinanceAgent` disk writes to the moot’s `memory_path` and `paper_log_path`.

## Interface Signatures

### `MootAPI.__init__(self, config_path=DEFAULT_CONFIG, host=API_HOST, port=API_PORT)`

- Inputs: `config_path` (`str` | `Path`), `host` (`str`, default `"127.0.0.1"`), `port` (`int` | convertible, default `8080`).
- Steps:
  1. Sets `self.default_config` via `MootRunner.resolve_config(config_path)`.
  2. Sets `self.host`, `self.port = int(port)`.
  3. Sets `self.last_by_moot = {}`, `self._locks = {}`, `self._locks_guard = threading.Lock()`.
  4. Constructs `FastAPI(...)` as `self.app`.
  5. Calls `self._wire()`.
- Returns: `None`.

### `MootAPI.from_config(config_path=DEFAULT_CONFIG)` (staticmethod)

- Inputs: `config_path` (`str` | `Path`).
- Steps:
  1. Resolves path.
  2. Defaults host/port to `API_HOST` / `API_PORT`.
  3. If the file exists, reads `[api].host` and `[api].port` from TOML.
  4. Returns `MootAPI(config_path=path, host=host, port=port)`.
- Returns: `MootAPI`.

### `MootAPI._wire(self)`

- Inputs: none.
- Steps: Registers routes:
  - `GET /health` → `health`
  - `POST /v1/moot/run` → `run_moot`
  - `GET /v1/moot/last` → `last_moot`
  - `GET /v1/trades` → `trades`
  - `GET /v1/memory` → `memory`
- Returns: `None`.

### `MootAPI._resolve(self, config)`

- Inputs: `config` (`str` | `None`).
- Steps: Returns `self.default_config` if `config` is `None` or `""`; else `MootRunner.resolve_config(config)`.
- Returns: `Path`.

### `MootAPI._lock_for(self, path)`

- Inputs: `path` (`Path`).
- Steps: Under `_locks_guard`, creates a `threading.Lock` for `str(path.resolve())` if absent; returns that lock.
- Returns: `threading.Lock`.

### `MootAPI.health(self)`

- Inputs: none.
- Steps: Builds status dict.
- Returns: `dict` with keys `status`, `default_config`, `moots_cached`.

### `MootAPI.run_moot(self, config=None)`

- Inputs: query param `config` (`str` | `None`).
- Steps:
  1. Resolves config path; raises HTTP 404 if file missing.
  2. Acquires per-path lock non-blocking; raises HTTP 409 if held.
  3. Constructs `MootRunner(path)`, calls `run()`, builds `payload()`.
  4. Stores payload at `self.last_by_moot[runner.moot_id]`.
  5. Releases lock in `finally`.
  6. On non-HTTP errors, raises HTTP 500 with `detail=str(exc)`.
- Returns: moot payload `dict`.

### `MootAPI.last_moot(self, moot_id=None, config=None)`

- Inputs: query params `moot_id` (`str` | `None`), `config` (`str` | `None`).
- Steps:
  1. If `moot_id` set: returns cached payload or HTTP 404.
  2. Else if `config` set: loads that config’s `moot_id`, returns cache or HTTP 404.
  3. Else returns the last inserted cache entry, or HTTP 404 if empty.
- Returns: payload `dict`.

### `MootAPI.trades(self, moot_id=None, config=None)`

- Inputs: query params `moot_id`, `config`.
- Steps:
  1. Tries `last_moot`; on success returns `{"moot_id", "trades"}`.
  2. On miss, reads the paper JSONL for the resolved config and collects `record["trade"]` objects.
- Returns: `dict` with key `trades` (`list`); may include `moot_id`.

### `MootAPI.memory(self, config=None)`

- Inputs: query param `config`.
- Steps: Resolves memory file from that config’s `[moot].memory_path`; returns `{"memory": {}}` if missing; else loads JSON.
- Returns: `dict` with key `memory`.

### `MootAPI._moot_cfg(self, config_path)` / `_memory_path` / `_paper_log_path`

- Inputs: `config_path` (`str` | `Path`).
- Steps: Parse TOML `[moot]`; resolve relative paths under `PROJECT_ROOT`.
- Returns: `dict` or `Path` or `None`.

### `MootAPI.serve(self)`

- Inputs: none.
- Steps: Calls `uvicorn.run(self.app, host=self.host, port=self.port, log_level="info")`.
- Returns: does not return while the server runs.
