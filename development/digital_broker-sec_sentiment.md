# digital_broker/sec_sentiment.py

## System Topology

`src/catfish/agents/digital_broker/sec_sentiment.py` exports class `Broker`. It imports `MarketSentimentModel` from `catfish.models.sentiment.sec_finbert`. That model reads SEC text under `datasets/SEC` and scores with local FinBERT under `ExternalModels/finbert`. `MootRunner` imports this module when TOML sets `module = "catfish.agents.digital_broker.sec_sentiment"`.

## Data Mutation Ledger

- State Mutations: None written by this broker file.
- Downstream: `MarketSentimentModel` may trigger `SECCollector` network fetches when `analyse_latest` is used; `run()` here calls `load_filings` and `analyse_filing` on local files only.

## Interface Signatures

### `Broker.__init__(self, broker_id, symbol, years, weight_seed)`

- Inputs: `broker_id` (`str`), `symbol` (`str`), `years` (`int`), `weight_seed` (`float`).
- Steps: Stores fields on `self`.
- Returns: `None`.

### `Broker.from_config(cfg, moot_cfg)` (staticmethod)

- Inputs: `cfg` (`dict`), `moot_cfg` (`dict`).
- Steps: Defaults `years=2`, `weight_seed=1.0`; uppercases symbol.
- Returns: `Broker`.

### `Broker.run(self)`

- Inputs: none.
- Steps:
  1. Instantiates `MarketSentimentModel(symbol)`.
  2. Calls `load_filings(years=self.years)`; raises `ValueError` if no filings.
  3. Analyses the newest filing.
  4. Reads dominant tone and scores; sets `confidence = dominant / 100` clipped to `[0, 1]`.
  5. Maps tone `positive`→`buy`, `negative`→`sell`, else `hold`.
  6. Sets `expected_return` to `confidence * 0.01` for buy/sell, else `0.0`.
  7. Sets `last_price` to `None`.
- Returns: proposal `dict` with keys `broker_id`, `symbol`, `side`, `confidence`, `weight_seed`, `last_price`, `expected_return`, `detail`.
