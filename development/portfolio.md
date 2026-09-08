# portfolio.py

## System Topology

`src/catfish/agents/portfolio.py` defines `Portfolio`. `MootRunner`, `LiveLoop`, `FinanceAgent`, the TUI, and the HTTP API read and write the portfolio JSON path from `[moot].portfolio_path`.

## Data Mutation Ledger

- Creates/updates portfolio JSON: `balance`, `cash`, `spent`, `realized`, `positions`, `live_trades`.
- `confirm_live` decreases cash, increases spent, appends a live position and live trade record.
- `complete_live` restores cash, decreases spent, removes the live position, marks the live trade completed.

## Interface Signatures

### `Portfolio.__init__(self, path, balance=DEFAULT_BALANCE)`

- Inputs: `path` (`str` | `Path`), `balance` (`float`, default `100000`).
- Steps: Stores fields; calls `_load()`.
- Returns: `None`.

### `Portfolio.from_moot(moot_cfg, balance=None)` (staticmethod)

- Inputs: `moot_cfg` (`dict`), `balance` (`float` | `None`).
- Steps: Resolves `portfolio_path` under project root; uses `initial_balance` or `balance`.
- Returns: `Portfolio`.

### `Portfolio.confirm_live(self, trade)`

- Inputs: `trade` (`dict` with `symbol`, `side`, `shares`, `execution_price`, optional `notional`, `brokers`).
- Steps: Reserves notional from cash; appends long/short position with `id`; appends live trade with `position_id`; saves.
- Returns: live trade `dict`.

### `Portfolio.complete_live(self, position_id=None, trade=None)`

- Inputs: `position_id` (`str` | `None`) and/or `trade` (`dict` | `None`).
- Steps: Locates matching live position; restores cash; removes position; marks matching live trade completed; saves.
- Returns: closed position `dict`.

### `Portfolio.context_for_inference(self)`

- Inputs: none.
- Steps: Builds cash/spent/exposure/positions snapshot for broker proposals and payloads.
- Returns: `dict`.
