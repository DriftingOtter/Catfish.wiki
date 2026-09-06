# Model Structure

## System Topology

New models live under `src/catfish/models/<family>/<name>.py`. Family directories in use are `regime`, `signal`, `forecast`, and `sentiment`. A moot-facing wrapper lives at `src/catfish/agents/digital_broker/<name>.py` and exports class `Broker`. `MootRunner` imports that module string from TOML and calls `Broker.from_config` then `Broker.run`. Optional package export goes through `src/catfish/__init__.py` via `__getattr__`.

## Data Mutation Ledger

- Creates file `src/catfish/models/<family>/<name>.py`.
- Creates file `src/catfish/agents/digital_broker/<broker_name>.py`.
- Creates or edits empty `src/catfish/models/<family>/__init__.py` if the family directory is new.
- Adds one `[[brokers]]` table to a moot TOML under `configs/`.
- Optional: adds a name branch in `src/catfish/__init__.py` `__getattr__` and `__all__`.
- Optional: creates a new `configs/moot_<id>.toml` with its own `memory_path` and `paper_log_path`.
- State Mutations from the model itself: none on disk unless the model class writes files; broker `run` trains in memory and returns a proposal dict.

## Interface Signatures

### Model class contract (`src/catfish/models/<family>/<name>.py`)

#### Module layout

1. stdlib imports
2. third-party imports
3. local imports (`catfish.*`)
4. `ALL_CAPS: final = ...` constants
5. optional `enum.Enum` types
6. model class
7. optional `if __name__ == '__main__':` pipeline

#### `__init__(self, ...)`

- Inputs: constructor args required by the model (example: `time_index: TimeIndex`).
- Steps:
  1. Assigns every instance attribute used later (`self.data = pd.DataFrame()`, `self.model = None`, …).
  2. Aligns `=` within semantic groups; blank line between groups.
  3. Raises `ValueError` on invalid enum/args before further work.
- Returns: `None`.

#### Public pipeline methods (names vary by family; OHLCV models use this order)

| Method | Inputs | Steps | Returns |
|--------|--------|-------|---------|
| `load_data` | `path: str` | Validates `.csv`; parses `Date` or `Datetime`; sorts; de-duplicates index; sets `self.data` / ticker | `None` or `True` |
| `set_training_period` | `period: int \| None` | Sets `self.training_data` to full copy or trailing `period` rows | `True` or raises |
| `calculate_features` | none | Mutates training frame via `_feature_` helpers; builds feature matrix / state | `True` or raises |
| `init_model` | none | Constructs estimator into `self.model` | `None` or `True` |
| `train_model` | none | Fits estimator; returns `False` on recoverable non-convergence; else `True` | `bool` |
| query methods | none | Read trained state (predict, forecast, sentiment, …) | domain values |

#### Private method naming

| Pattern | Rule | Example |
|---------|------|---------|
| `_name_(self, data)` | Mutates DataFrame argument in place and returns it | `_log_return_` |
| `_name(self, ...)` | Computes without mutating caller-owned frames as the primary contract | `_state_emission_means` |
| `@staticmethod _name(...)` | No instance state | `_future_trading_dates` |

#### Exceptions

| Exception | Condition |
|-----------|-----------|
| `ValueError` | Nulls / impossible values in computed data |
| `RuntimeError` | Method called before required init |
| `Exception` | Bad path, wrong format, period out of range |

#### Docstrings and type hints

The model file omits docstrings and omits type hints.

---

### Broker class contract (`src/catfish/agents/digital_broker/<broker_name>.py`)

The broker file is a separate module. It does not subclass a shared base. It copies the same surface as other brokers.

#### `Broker.from_config(cfg, moot_cfg)` (staticmethod)

- Inputs: `cfg` (`dict` from one `[[brokers]]` row), `moot_cfg` (`dict` from `[moot]`).
- Steps: Reads knobs from `cfg` with fallbacks to `moot_cfg`; resolves relative `data` under `PROJECT_ROOT`; returns `Broker(...)`.
- Returns: `Broker`.

#### `Broker.run(self)`

- Inputs: none.
- Steps:
  1. Constructs a **new** model instance (no shared singleton across moots).
  2. Runs that model’s pipeline to a scored state.
  3. Maps model output to `side` ∈ {`buy`, `sell`, `hold`}.
  4. Sets `confidence` ∈ `[0, 1]`.
  5. Sets `expected_return` as a float (signed fractional return estimate used by `FinanceAgent`).
  6. Sets `last_price` to a float close when OHLCV exists, else `None`.
- Returns: proposal `dict`:

```text
{
  "broker_id":       str,
  "symbol":          str,
  "side":            "buy" | "sell" | "hold",
  "confidence":      float,
  "weight_seed":     float,
  "last_price":      float | None,
  "expected_return": float,
  "detail":          dict
}
```

---

### TOML broker row

```toml
[[brokers]]
id = "<broker_id>"
module = "catfish.agents.digital_broker.<broker_name>"
enabled = true
weight_seed = 1.0
symbol = "TICKER"
# broker-specific keys consumed only by that Broker.from_config
```

`MootRunner` imports `module`, requires attribute `Broker`, calls `from_config` then `run`.

---

### Placement checklist (deterministic)

1. Add `src/catfish/models/<family>/<name>.py` with class + pipeline.
2. Add `src/catfish/agents/digital_broker/<broker_name>.py` with `Broker`.
3. Add `[[brokers]]` row to an existing moot TOML, or create `configs/moot_<id>.toml` with unique `id`, `memory_path`, and `paper_log_path`.
4. Run `poetry run python -m catfish.agents.run_moot --mode headless --config <that toml>`.
5. Optional: register lazy export in `src/catfish/__init__.py`.

### Isolation rule

Each `Broker.run` constructs its own model object. Two moots that list the same `module` string still train separate instances. Shared state appears only if two TOML files point at the same `memory_path` or `paper_log_path`.
