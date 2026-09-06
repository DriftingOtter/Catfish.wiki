# digital_broker/hermite_signal.py

## System Topology

`src/catfish/agents/digital_broker/hermite_signal.py` exports class `Broker`. It imports `HermitianMLPModel` from `catfish.models.signal.hermitian_mlp` and `TimeIndex` from `catfish.core.time_index`. `MootRunner` imports this module when TOML sets `module = "catfish.agents.digital_broker.hermite_signal"`.

## Data Mutation Ledger

- State Mutations: None on disk.
- In-memory: constructs and trains a new `HermitianMLPModel` per `run()` call.

## Interface Signatures

### `Broker.__init__(self, broker_id, symbol, data_path, time_index, tau, window, weight_seed)`

- Inputs: `broker_id` (`str`), `symbol` (`str`), `data_path` (`str`), `time_index` (`TimeIndex`), `tau` (`float`), `window` (`int`), `weight_seed` (`float`).
- Steps: Stores fields on `self`.
- Returns: `None`.

### `Broker.from_config(cfg, moot_cfg)` (staticmethod)

- Inputs: `cfg` (`dict`), `moot_cfg` (`dict`).
- Steps: Resolves time index and CSV path; defaults `tau=0.52`, `window=504`, `weight_seed=1.0`.
- Returns: `Broker`.

### `Broker.run(self)`

- Inputs: none.
- Steps:
  1. Instantiates `HermitianMLPModel`; calls `load_data`, `set_window`, `set_tau`, `calculate_features`, `init_model`, `train_model`, `generate_signals`.
  2. Raises `Exception` if training returns `False`.
  3. Reads latest signal and probability; sets `confidence = abs(proba - 0.5) * 2`.
  4. Sets `side` to `buy` if signal `== 1` else `sell`.
  5. Sets `expected_return` to `proba - 0.5` (buy) or `0.5 - proba` (sell).
- Returns: proposal `dict` with keys `broker_id`, `symbol`, `side`, `confidence`, `weight_seed`, `last_price`, `expected_return`, `detail`.
