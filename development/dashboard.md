# dashboard.py

## System Topology

`src/catfish/agents/dashboard.py` defines Textual app `MootDashboard` and modal `HelpScreen`. It imports `MootRunner` and `FinanceAgent`, runs a moot on a worker thread, renders broker and trade tables, and writes live/complete actions into the moot portfolio.

## Data Mutation Ledger

- Calls `FinanceAgent.confirm_live` which updates portfolio JSON cash/spent/positions and broker memory.
- Calls `FinanceAgent.complete_live` which closes a live position and restores cash in portfolio JSON.
- In-memory: `self.runner`, `self.proposals`, `self.decisions`, `self.trade_by_row`.

## Interface Signatures

### `MootDashboard.__init__(self, config_path=DEFAULT_CONFIG, balance=None)`

- Inputs: `config_path` (`str`), `balance` (`float` | `None`).
- Steps: Stores config and balance; initializes empty proposal/decision/trade maps.
- Returns: `None`.

### `MootDashboard.compose(self)` / `on_mount(self)`

- Inputs: none.
- Steps: Builds header, status, portfolio line, broker table, trade table (row cursor), footer; starts moot worker.
- Returns: compose generator / `None`.

### `MootDashboard.action_mark_live(self)`

- Inputs: none (uses selected trade row).
- Steps: Reads cursor trade; calls `agent.confirm_live(trade)`; reloads trade table and portfolio line.
- Returns: `None`.

### `MootDashboard.action_complete_live(self)`

- Inputs: none (uses selected trade row).
- Steps: Reads cursor trade; calls `agent.complete_live(position_id=..., trade=...)`; reloads tables.
- Returns: `None`.

### `MootDashboard.action_help(self)`

- Inputs: none.
- Steps: Pushes `HelpScreen`.
- Returns: `None`.

### Bindings

| Key | Action |
|-----|--------|
| `q` | Quit |
| `r` | Rerun moot |
| `h` | Help |
| `l` | Mark selected trade live |
| `c` | Complete selected live trade |
