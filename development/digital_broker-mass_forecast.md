# digital_broker/mass_forecast.py

## System Topology

`src/catfish/agents/digital_broker/mass_forecast.py` exports class `Broker`. It imports `BenDanielDukeModel` from `catfish.models.forecast.ben_daniel_duke` and `TimeIndex` from `catfish.core.time_index`. `MootRunner` imports this module when TOML sets `module = "catfish.agents.digital_broker.mass_forecast"`.

## Data Mutation Ledger

- State Mutations: None on disk.
- In-memory: constructs a new `BenDanielDukeModel` and mutates its wavefunction / forecast arrays per `run()` call.

## Interface Signatures

### `Broker.__init__(self, broker_id, symbol, data_path, time_index, training_period, forecast_steps, forecast_dt, forecast_snaps, weight_seed)`

- Inputs: string/path/enum/numeric fields listed above.
- Steps: Stores fields on `self`.
- Returns: `None`.

### `Broker.from_config(cfg, moot_cfg)` (staticmethod)

- Inputs: `cfg` (`dict`), `moot_cfg` (`dict`).
- Steps: Resolves path and time index; defaults `training_period=504`, `forecast_steps=150`, `forecast_dt=0.015`, `forecast_snaps=50`, `weight_seed=1.0`.
- Returns: `Broker`.

### `Broker.run(self)`

- Inputs: none.
- Steps:
  1. Instantiates model; calls `load_data`, `set_training_period`, `calculate_features`.
  2. Calls `init_psi(x_hist[-1])`, `set_forecast_params`, `forecast`.
  3. Reads terminal `xE`, `sigma`, regime, last `Close`.
  4. Sets `confidence = 1 / (1 + sigma)` clipped to `[0, 1]`.
  5. Sets `side` from sign of `xE`.
  6. Sets `expected_return = xE / price`.
- Returns: proposal `dict` with keys `broker_id`, `symbol`, `side`, `confidence`, `weight_seed`, `last_price`, `expected_return`, `detail`.
