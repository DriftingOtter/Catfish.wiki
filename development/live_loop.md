# live_loop.py

## System Topology

`src/catfish/agents/live_loop.py` defines `LiveLoop`. It constructs `MootRunner`, `Portfolio`, and `FinanceAgent`, fetches 1m or 5m bars from Yahoo Finance, merges today’s intraday OHLC into a daily infer CSV under `runtime/moot_<id>/live_data/`, and re-runs each enabled broker then adjudicates.

## Data Mutation Ledger

- Writes infer CSVs under `runtime/moot_<id>/live_data/`.
- Writes optional raw intraday CSVs for inspection.
- Downstream: `FinanceAgent.adjudicate` may append paper JSONL and update memory; portfolio JSON updates only when live confirm/complete runs.

## Interface Signatures

### `LiveLoop.__init__(self, config_path, balance=None, interval="1m", poll_seconds=60)`

- Inputs: `config_path` (`str`), `balance` (`float` | `None`), `interval` (`1m` \| `5m`), `poll_seconds` (`int`).
- Steps: Loads moot; ensures portfolio path; builds portfolio and finance agent; resolves symbols; creates live work directory.
- Returns: `None`.

### `LiveLoop.run_once(self)`

- Inputs: none.
- Steps: Builds infer CSVs from history + live bars; runs each broker; adjudicates; returns payload with `portfolio` and `live_bars`.
- Returns: payload `dict`.

### `LiveLoop.run_forever(self)`

- Inputs: none.
- Steps: Prints `live_start` JSON; loops `run_once`, prints `live_tick` or `live_error`, sleeps `poll_seconds`.
- Returns: does not return while running.
