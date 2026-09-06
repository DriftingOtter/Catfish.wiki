# run_moot.py

## System Topology

`src/catfish/agents/run_moot.py` loads moot TOML from disk, imports `FinanceAgent` from `catfish.agents.finance_agent.finance_agent`, imports broker modules named in TOML via `importlib`, writes JSON to stdout in headless mode, and dispatches to `MootDashboard` or `MootAPI` by mode.

## Data Mutation Ledger

- State Mutations: None inside `MootRunner` or `MootCLI` themselves.
- Downstream mutations occur when `FinanceAgent.adjudicate` runs and when broker models train in memory only.

## Interface Signatures

### `MootRunner.__init__(self, config_path=DEFAULT_CONFIG)`

- Inputs: `config_path` (`str` | `Path`, default `"configs/moot.toml"`).
- Steps:
  1. Assigns `self.config_path` as `Path(config_path)`.
  2. If path is relative, prefixes `PROJECT_ROOT`.
  3. Sets `self.config = {}`, `self.moot = {}`, `self.moot_id = None`, `self.proposals = []`, `self.decisions = []`.
  4. Calls `self._load_config()`.
- Returns: `None`.

### `MootRunner._load_config(self)`

- Inputs: none.
- Steps:
  1. Raises `Exception` if `self.config_path` is missing.
  2. Opens the file as binary and parses TOML into `self.config`.
  3. Sets `self.moot` from `config["moot"]` or `{}`.
  4. Sets `self.moot_id` from `moot["id"]` or `config_path.stem`.
- Returns: `None`.

### `MootRunner.run_brokers(self, on_proposal=None)`

- Inputs: `on_proposal` (`callable` | `None`).
- Steps:
  1. Clears `self.proposals`.
  2. Iterates each table in `config["brokers"]`.
  3. Skips rows where `enabled` is false.
  4. Imports `cfg["module"]` and requires attribute `Broker`.
  5. Constructs `Broker.from_config(cfg, self.moot)`.
  6. Calls `broker.run()`, appends the proposal dict to `self.proposals`.
  7. If `on_proposal` is set, calls `on_proposal(proposal)`.
- Returns: `list` of proposal `dict`s (`self.proposals`).

### `MootRunner.run(self, on_proposal=None)`

- Inputs: `on_proposal` (`callable` | `None`).
- Steps:
  1. Calls `self.run_brokers(on_proposal=on_proposal)`.
  2. Raises `Exception` if `self.proposals` is empty.
  3. Builds `FinanceAgent.from_config(self.moot)`.
  4. Sets `self.decisions = agent.adjudicate(self.proposals)`.
- Returns: `tuple` `(self.proposals, self.decisions)`.

### `MootRunner.human_trades(self)`

- Inputs: none.
- Steps:
  1. Collects `decision["trade"]` for each decision where `action == "execute"` and `trade` is not `None`.
- Returns: `list` of trade `dict`s.

### `MootRunner.payload(self)`

- Inputs: none.
- Steps:
  1. Builds a dict with keys `moot_id`, `config`, `symbols`, `proposals`, `decisions`, `trades`.
  2. Passes that dict through `_jsonable`.
- Returns: JSON-serializable `dict`.

### `MootRunner.resolve_config(config_path)` (staticmethod)

- Inputs: `config_path` (`str` | `Path`).
- Steps:
  1. Builds `Path(config_path)`.
  2. If relative, prefixes `PROJECT_ROOT`.
- Returns: absolute `Path`.

### `MootRunner._jsonable(obj)` (staticmethod)

- Inputs: `obj` (any).
- Steps:
  1. Recursively converts `dict`, `list`, `tuple`, `Path`, numpy scalars via `.item()`, and leaves `str`/`bool`/`None`/`int`/`float`.
  2. Converts unknown objects with `str(obj)`.
- Returns: JSON-serializable value.

### `MootCLI.__init__(self, config_path=DEFAULT_CONFIG, mode="tui")`

- Inputs: `config_path` (`str`), `mode` (`str`).
- Steps: Stores `self.config_path` and `self.mode`.
- Returns: `None`.

### `MootCLI.run(self)`

- Inputs: none.
- Steps:
  1. If `mode == "tui"`: constructs `MootDashboard` and calls `.run()`; returns `True`.
  2. If `mode == "headless"`: constructs `MootRunner`, calls `.run()`, prints `json.dumps(runner.payload(), indent=2)`; returns `True`.
  3. If `mode == "api"`: constructs `MootAPI.from_config(...)` and calls `.serve()`; returns `True`.
  4. Else raises `Exception`.
- Returns: `True` or raises.
