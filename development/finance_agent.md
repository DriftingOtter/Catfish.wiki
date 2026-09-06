# finance_agent.py

## System Topology

`src/catfish/agents/finance_agent/finance_agent.py` receives proposal dicts from `MootRunner`, reads and writes broker memory JSON, appends paper-order JSONL lines, and fetches last close prices through `yfinance.Ticker.history`.

## Data Mutation Ledger

- Reads `self.memory_path` JSON into `self.memory` on init.
- Writes `self.memory` JSON via `_save_memory` (creates parent dirs).
- Inserts broker keys into `self.memory` via `_ensure_broker`.
- Appends one JSON object per line to `self.paper_log_path` in `execute`.
- Network read: Yahoo Finance daily history for live execution price.

## Interface Signatures

### `FinanceAgent.__init__(self, memory_path, paper_log_path, confidence_threshold, min_trades_for_history, order_notional)`

- Inputs: `memory_path` (`str` | `Path`), `paper_log_path` (`str` | `Path`), `confidence_threshold` (numeric), `min_trades_for_history` (numeric), `order_notional` (numeric).
- Steps: Stores coerced fields; calls `_load_memory()`.
- Returns: `None`.

### `FinanceAgent.from_config(moot_cfg)` (staticmethod)

- Inputs: `moot_cfg` (`dict` from TOML `[moot]`).
- Steps: Resolves `memory_path` / `paper_log_path` under `PROJECT_ROOT` when relative; applies defaults `confidence_threshold=0.55`, `min_trades_for_history=MIN_TRADES(5)`, `order_notional=ORDER_NOTIONAL(10000.0)`.
- Returns: `FinanceAgent`.

### `FinanceAgent._load_memory(self)` / `_save_memory(self)`

- Inputs: none.
- Steps: Load sets `self.memory` from JSON or `{}`. Save creates parent dirs and dumps `self.memory` with indent 2.
- Returns: `None`.

### `FinanceAgent._ensure_broker(self, broker_id, weight_seed)`

- Inputs: `broker_id` (`str`), `weight_seed` (numeric).
- Steps: If missing, inserts `{trades:0, wins:0, pnl:0.0, weight_seed:float}`.
- Returns: `None`.

### `FinanceAgent.trust(self, broker_id, weight_seed=1.0)`

- Inputs: `broker_id` (`str`), `weight_seed` (`float`, default `1.0`).
- Steps:
  1. Ensures broker record exists.
  2. Sets `win_rate = 0.5` if `trades < min_trades_for_history`; else `wins / trades`.
  3. Returns `weight_seed_stored * (0.5 + 0.5 * win_rate)`.
- Returns: `float`.

### `FinanceAgent._live_price(symbol)` (staticmethod)

- Inputs: `symbol` (`str`).
- Steps: `yf.Ticker(symbol).history(period="5d", interval="1d")`; returns last `Close` as float, or `None` if empty.
- Returns: `float` | `None`.

### `FinanceAgent._build_trade(self, symbol, side, score, proposals, agreeing)`

- Inputs: `symbol` (`str`), `side` (`str`), `score` (`float`), `proposals` (`list`), `agreeing` (`list` of weighted proposal dicts).
- Steps:
  1. Sets price from live Yahoo close, else mean of agreeing `last_price` values; raises `ValueError` if none.
  2. Computes score-weighted mean of `expected_return`.
  3. Sets `shares = int(order_notional // price)`, `notional = shares * price`, `expected_value = notional * expected_return`.
  4. Raises `ValueError` if `shares < 1`.
- Returns: trade `dict` with keys `symbol`, `side`, `execution_price`, `shares`, `notional`, `expected_return`, `expected_value`, `score`, `brokers`.

### `FinanceAgent.adjudicate(self, proposals)`

- Inputs: `proposals` (`list` of proposal `dict`s).
- Steps: Groups by `symbol`; calls `_adjudicate_symbol` per group.
- Returns: `list` of decision `dict`s.

### `FinanceAgent._adjudicate_symbol(self, symbol, proposals)`

- Inputs: `symbol` (`str`), `proposals` (`list`).
- Steps:
  1. For each proposal computes `score = trust * confidence` and accumulates buy/sell/hold score sums.
  2. Selects side with max sum.
  3. If side is `hold` or score `< confidence_threshold`: returns decision with `action` `hold` or `reject`, `trade=None`.
  4. Else builds trade from agreeing proposals, sets `action="execute"`, calls `execute(decision)`.
- Returns: decision `dict`.

### `FinanceAgent.execute(self, decision)`

- Inputs: `decision` (`dict`).
- Steps:
  1. Creates paper-log parent dirs.
  2. Appends JSON line with `ts`, `symbol`, `side`, `score`, `action`, `trade`.
  3. Ensures each proposal’s broker exists in memory.
  4. Calls `_save_memory()`.
- Returns: `True`.
