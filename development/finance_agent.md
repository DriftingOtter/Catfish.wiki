# finance_agent.py

## System Topology

`src/catfish/agents/finance_agent/finance_agent.py` receives proposal dicts from `MootRunner` or `LiveLoop`, reads and writes broker memory JSON, appends paper-order JSONL lines, sizes trades from `order_notional` capped by portfolio cash, fetches last close prices through `yfinance`, and confirms/completes live portfolio trades.

## Data Mutation Ledger

- Reads `self.memory_path` JSON into `self.memory` on init.
- Writes `self.memory` JSON via `_save_memory`.
- Appends paper JSONL lines in `execute`.
- `confirm_live` / `complete_live` mutate portfolio JSON through `Portfolio`.
- Network read: Yahoo Finance daily history for live execution price.

## Interface Signatures

### `FinanceAgent.from_config(moot_cfg, portfolio=None, balance=None)` (staticmethod)

- Inputs: `moot_cfg` (`dict`), optional `Portfolio`, optional `balance` (`float`).
- Steps: Resolves memory/paper paths; builds or reuses portfolio; returns agent.
- Returns: `FinanceAgent`.

### `FinanceAgent._build_trade(self, symbol, side, score, proposals, agreeing)`

- Inputs: symbol/side/score and weighted agreeing proposals.
- Steps: Resolves price; aggregates expected return; forces sell/short expected return positive; sizes shares from `min(order_notional, available_cash)`.
- Returns: trade `dict` with `live=False` plus optional cash/spent/balance fields.

### `FinanceAgent.adjudicate(self, proposals)` / `_adjudicate_symbol(...)`

- Inputs: proposal list / symbol group.
- Steps: Trust-weights sides; reject/hold below threshold; else build trade and `execute`.
- Returns: decision `dict` or list of decisions.

### `FinanceAgent.confirm_live(self, trade)` / `complete_live(self, position_id=None, trade=None)`

- Inputs: trade dict and/or position id.
- Steps: Delegates to portfolio; updates memory `_portfolio` snapshot; increments broker trade counts on confirm.
- Returns: live trade record or closed position dict.
