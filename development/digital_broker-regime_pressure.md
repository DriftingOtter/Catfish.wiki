# digital_broker/regime_pressure.py

## System Topology

`src/catfish/agents/digital_broker/regime_pressure.py` exports class `Broker`. It imports `MarketPressureModel` and `ModelType` from `catfish.models.regime.hmm`, `TimeIndex` from `catfish.core.time_index`, and resolves CSV paths under `PROJECT_ROOT`. `MootRunner` loads this module when a TOML broker row sets `module = "catfish.agents.digital_broker.regime_pressure"`.

## Data Mutation Ledger

- State Mutations: None on disk.
- In-memory: constructs and trains a new `MarketPressureModel` per `run()` call.

## Interface Signatures

### `Broker.__init__(self, broker_id, symbol, data_path, time_index, model_type, training_period, weight_seed)`

- Inputs: `broker_id` (`str`), `symbol` (`str`), `data_path` (`str`), `time_index` (`TimeIndex`), `model_type` (`ModelType`), `training_period` (int-like), `weight_seed` (`float`).
- Steps: Stores fields on `self`.
- Returns: `None`.

### `Broker.from_config(cfg, moot_cfg)` (staticmethod)

- Inputs: `cfg` (`dict` broker TOML row), `moot_cfg` (`dict` `[moot]`).
- Steps: Maps `time_index` / `model_type` enums; resolves `data` path; builds `Broker`.
- Returns: `Broker`.

### `Broker.run(self)`

- Inputs: none.
- Steps:
  1. Instantiates `MarketPressureModel`.
  2. Calls `load_data`, `set_training_period`, `calculate_features`, `init_model`, `train_model`.
  3. Raises `Exception` if training returns `False`.
  4. Reads current state, state probabilities, state summary mean `r`, last training `Close`.
  5. Sets `side` to `buy` / `sell` / `hold` from sign of mean `r`.
  6. Sets `confidence` to current-state probability; `expected_return` to mean `r`.
- Returns: proposal `dict` with keys `broker_id`, `symbol`, `side`, `confidence`, `weight_seed`, `last_price`, `expected_return`, `detail`.
