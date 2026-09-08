# run_moot.py

## System Topology

`src/catfish/agents/run_moot.py` loads moot TOML from disk, imports `FinanceAgent` and `Portfolio`, imports broker modules named in TOML via `importlib`, writes JSON to stdout in headless mode, dispatches to `MootDashboard`, `MootAPI`, or `LiveLoop` by mode, and confirms live trades in confirm mode.

## Data Mutation Ledger

- Creates portfolio JSON when `--balance` is set and the portfolio file is absent.
- Downstream mutations occur in `FinanceAgent.adjudicate`, `confirm_live`, and live-loop infer CSV writes.

## Interface Signatures

### `MootRunner.__init__(self, config_path=DEFAULT_CONFIG, balance=None)`

- Inputs: `config_path` (`str` | `Path`), `balance` (`float` | `None`).
- Steps: Resolves path; loads TOML; sets default `portfolio_path` under `runtime/moot_<id>/`.
- Returns: `None`.

### `MootRunner.run(self, on_proposal=None)`

- Inputs: optional callback.
- Steps: Builds portfolio and finance agent; runs each enabled broker; attaches portfolio context to proposals; adjudicates.
- Returns: `(proposals, decisions)`.

### `MootRunner.payload(self)`

- Inputs: none.
- Steps: Returns JSON-serializable dict including optional `portfolio`.
- Returns: `dict`.

### `MootCLI.run(self)`

- Inputs: none (uses constructed mode/flags).
- Steps:
  - `tui` → `MootDashboard(...).run()`
  - `headless` → run once, print JSON
  - `api` → `MootAPI.serve()`
  - `live` → `LiveLoop.run_forever()`
  - `confirm` → `FinanceAgent.confirm_live` from `--trade` JSON
- Returns: `True` or raises.
