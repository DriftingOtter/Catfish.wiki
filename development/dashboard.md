# dashboard.py

## System Topology

`src/catfish/agents/dashboard.py` defines Textual app `MootDashboard`, imports `MootRunner` from `catfish.agents.run_moot`, runs the moot on a worker thread, and writes rows into two `DataTable` widgets.

## Data Mutation Ledger

- State Mutations: None on disk inside this file.
- In-memory: sets `self.runner`, `self.proposals`, `self.decisions`; mutates Textual widget state.
- Downstream disk writes occur inside `MootRunner` → `FinanceAgent`.

## Interface Signatures

### `MootDashboard.__init__(self, config_path=DEFAULT_CONFIG)`

- Inputs: `config_path` (`str`).
- Steps: Calls `App.__init__`; stores `config_path`; sets `runner=None`, `proposals=[]`, `decisions=[]`.
- Returns: `None`.

### `MootDashboard.compose(self)`

- Inputs: none.
- Steps: Yields `Header`, status `Static`, two bordered `DataTable` panels, `Footer`.
- Returns: compose generator for Textual.

### `MootDashboard.on_mount(self)`

- Inputs: none.
- Steps: Sets panel titles; adds broker and trade columns; calls `_start_moot()`.
- Returns: `None`.

### `MootDashboard._start_moot(self)`

- Inputs: none.
- Steps: Updates status text; clears both tables; starts worker `_run_moot` with `thread=True`, `exclusive=True`.
- Returns: `None`.

### `MootDashboard._on_proposal_thread(self, proposal)`

- Inputs: `proposal` (`dict`).
- Steps: Schedules `_append_proposal` on the UI thread via `call_from_thread`.
- Returns: `None`.

### `MootDashboard._run_moot(self)`

- Inputs: none.
- Steps: Constructs `MootRunner(self.config_path)`; calls `run(on_proposal=self._on_proposal_thread)`; schedules `_finish` on the UI thread.
- Returns: `None`.

### `MootDashboard._append_proposal(self, proposal)`

- Inputs: `proposal` (`dict`).
- Steps: Adds one broker-table row: broker_id, symbol, side, confidence, expected_return, last_price.
- Returns: `None`.

### `MootDashboard._finish(self, runner, proposals, decisions)`

- Inputs: `runner` (`MootRunner`), `proposals` (`list`), `decisions` (`list`).
- Steps: Stores references; clears trades table; adds one row per `runner.human_trades()` entry; updates status `Static` text.
- Returns: `None`.

### `MootDashboard.on_worker_state_changed(self, event)`

- Inputs: Textual worker event.
- Steps: If worker state is `ERROR`, writes error string into status.
- Returns: `None`.

### `MootDashboard.action_rerun(self)`

- Inputs: none (bound to key `r`).
- Steps: Calls `_start_moot()`.
- Returns: `None`.
