# ETCswap Integration for Hummingbot QuantsLab

This guide explains how to use ETCswap with QuantsLab for quantitative trading research on Ethereum Classic.

## Overview

ETCswap is the leading decentralized exchange on Ethereum Classic. Through QuantsLab, you can:

- Collect and analyze price data for ETC trading pairs
- Research arbitrage opportunities between CEXs and ETCswap
- Screen pools for trading opportunities
- Backtest strategies using historical data

## Prerequisites

Before using ETCswap data in QuantsLab:

1. **Hummingbot Gateway** running with ETCswap connector (for live DEX data)
2. **MongoDB** running for data storage
3. **QuantsLab** installed and configured

## Architecture

```
QuantsLab Research
       │
       ├── CEX Data ──────────────── CLOBDataSource
       │   (gate_io, binance)              │
       │                                   ├── Candles
       │                                   ├── Order Books
       │                                   └── Funding Rates
       │
       ├── DEX Data ──────────────── GatewayDataSource
       │   (etcswap via Gateway)           │
       │                                   ├── Token Info
       │                                   ├── Prices
       │                                   └── Liquidity
       │
       └── Pool Data ─────────────── GeckoTerminal API
           (pools_screener)                │
                                          ├── Top Pools
                                          └── New Pools
```

## Setting Up for ETC Research

### Step 1: Start Infrastructure

```bash
# Start MongoDB
make run-db

# Start Gateway (in hummingbot-gateway directory)
cd ../hummingbot-gateway
pnpm start --passphrase=your_passphrase --dev
```

### Step 2: Activate QuantsLab Environment

```bash
conda activate quants-lab
```

### Step 3: Launch Jupyter for Research

```bash
jupyter lab
```

## Data Collection Strategies

### ETC Price Data from CEX

Since ETCswap doesn't provide OHLCV candles, use centralized exchanges for historical price data:

```python
from core.data_sources.clob import CLOBDataSource
import asyncio

async def get_etc_candles():
    clob = CLOBDataSource()

    # gate_io has good ETC liquidity
    candles = await clob.get_candles_last_days(
        connector_name="gate_io",
        trading_pair="ETC-USDT",
        interval="1h",
        days=30
    )

    return candles

# Run in notebook
candles = asyncio.get_event_loop().run_until_complete(get_etc_candles())
print(f"Collected {len(candles.candles_df)} candles")
```

### Available Exchanges for ETC Data

| Exchange | Trading Pair | Notes |
|----------|--------------|-------|
| `gate_io` | `ETC-USDT` | Recommended - good liquidity |
| `binance` | `ETC-USDT` | High volume |
| `kucoin` | `ETC-USDT` | Alternative source |
| `okx` | `ETC-USDT` | Additional liquidity |

### Live DEX Data via Gateway

For real-time ETCswap data:

```python
from core.data_sources.gateway import GatewayDataSource

async def check_etcswap():
    gw = GatewayDataSource(
        gateway_url="http://localhost:15888",
        network="classic"  # Ethereum Classic mainnet
    )

    # Check Gateway connection
    connected = await gw.ping_gateway()
    print(f"Gateway connected: {connected}")

    # Get token info
    wetc_info = await gw.fetch_token_info(
        "0x1953cab0E5bFa6D4a9BaD6E05fD46C1CC6527a5a",  # WETC
        network="classic"
    )

    return wetc_info
```

## Cross-Chain Arbitrage Research

### USC/USDC 1:1 Relationship

**USC (Classic USD)** is pegged 1:1 to USDC through [Brale Platform](https://brale.xyz). This enables arbitrage research between:

- **Coinbase**: ETC/USDC
- **ETCswap**: ETC/USC

### Research Notebook Example

```python
from core.data_sources.clob import CLOBDataSource
from core.data_sources.gateway import GatewayDataSource
import pandas as pd

async def analyze_arbitrage_opportunity():
    clob = CLOBDataSource()
    gw = GatewayDataSource(network="classic")

    # CEX price from Coinbase
    coinbase_candles = await clob.get_candles_last_days(
        connector_name="coinbase_advanced_trade",
        trading_pair="ETC-USD",
        interval="1m",
        days=1
    )

    # Get latest CEX price
    cex_price = coinbase_candles.candles_df['close'].iloc[-1]

    # DEX price from Gateway (ETCswap)
    dex_price = await gw.get_token_price("WETC", network="classic")

    # Calculate spread
    spread_pct = ((dex_price - cex_price) / cex_price) * 100

    return {
        'cex_price': cex_price,
        'dex_price': dex_price,
        'spread_pct': spread_pct
    }
```

## Pool Screening

### GeckoTerminal Network for ETC

GeckoTerminal supports Ethereum Classic pools. Use `network: "etc"` in configuration:

```yaml
# config/etc_pools_screener.yml
tasks:
  etc_pools_screener:
    enabled: true
    task_class: app.tasks.data_collection.pools_screener.PoolsScreenerTask

    schedule:
      type: frequency
      frequency_hours: 1.0
      timezone: UTC

    max_retries: 3
    retry_delay_seconds: 300
    timeout_seconds: 1800

    config:
      mongo_config:
        uri: "${MONGO_URI}"
        db: "strategies"
        collection: "etc_pools"

      network: "etc"              # GeckoTerminal network ID for ETC
      quote_asset: "WETC"         # or "USC"
      min_pool_age_days: 1
      min_fdv: 10000
      max_fdv: 10000000
      min_volume_24h: 1000
      min_liquidity: 5000
      min_transactions_24h: 10

    tags:
      - data_collection
      - pools
      - etc
```

### Running the Screener

```bash
# Validate configuration
make validate-config config=etc_pools_screener.yml

# Run once for testing
make trigger-task task=etc_pools_screener config=etc_pools_screener.yml

# Run continuously
make run-tasks config=etc_pools_screener.yml
```

## Key Tokens

| Token | Symbol | Address |
|-------|--------|---------|
| Wrapped ETC | WETC | `0x1953cab0E5bFa6D4a9BaD6E05fD46C1CC6527a5a` |
| Classic USD | USC | `0xDE093684c796204224BC081f937aa059D903c52a` |

## Trading Pairs

| Pair | Description | Use Case |
|------|-------------|----------|
| ETC-USC | ETC vs Classic USD | Primary DEX trading |
| WETC-USC | Wrapped ETC vs USC | Liquidity pools |
| ETC-USDT | ETC vs Tether (CEX) | Price reference |
| ETC-USDC | ETC vs USDC (CEX) | Arbitrage reference |

## Networks

| Network | Chain ID | Description |
|---------|----------|-------------|
| `classic` | 61 | Ethereum Classic mainnet |
| `mordor` | 63 | Mordor testnet |

## Research Workflow

### 1. Data Collection Phase

```python
# Collect historical CEX data
candles = await clob.get_candles_last_days(
    connector_name="gate_io",
    trading_pair="ETC-USDT",
    interval="15m",
    days=90
)

# Save to cache
clob.dump_candles_cache()
```

### 2. Analysis Phase

```python
# Load cached data
clob.load_candles_cache(
    connector_name="gate_io",
    trading_pair="ETC-USDT"
)

# Analyze with pandas
df = candles.candles_df
df['returns'] = df['close'].pct_change()
df['volatility'] = df['returns'].rolling(20).std()
```

### 3. Backtesting Phase

Use the backtesting engine in `core/backtesting/` to test strategies:

```python
from core.backtesting import BacktestEngine

engine = BacktestEngine()
results = engine.run(
    strategy=my_strategy,
    data=candles,
    initial_capital=10000
)
```

## Troubleshooting

### "Gateway not connected"
- Ensure Gateway is running: `curl http://localhost:15888/`
- Check Gateway has ETCswap connector enabled

### "No candles data"
- Verify exchange supports the trading pair
- Check date range is valid
- Try a different exchange (gate_io is recommended for ETC)

### "MongoDB connection failed"
- Start database: `make run-db`
- Check connection: `docker ps` should show MongoDB container

### "Pool screener returns empty"
- Verify GeckoTerminal network ID (`etc` for Ethereum Classic)
- Adjust filter parameters (min_volume, min_liquidity may be too high)

## Resources

- [ETCswap Website](https://etcswap.org)
- [ETCswap V3 App](https://v3.etcswap.org)
- [Brale Platform](https://brale.xyz) - USC/USDC bridge
- [Classic USD](https://classicusd.com)
- [GeckoTerminal](https://geckoterminal.com) - Pool data
- [Ethereum Classic](https://ethereumclassic.org)

## Related Documentation

- [Gateway ETCswap Docs](../../hummingbot-gateway/docs/etcswap/)
- [Dashboard ETCswap Guide](../../hummingbot-dashboard/docs/etcswap/)
- [Cross-Chain Arbitrage Tutorial](../../hummingbot-gateway/docs/etcswap/CROSS-CHAIN-ARBITRAGE.md)
