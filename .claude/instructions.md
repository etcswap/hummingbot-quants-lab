# Hummingbot QuantsLab Development Instructions

Instructions for AI coding assistants working on Hummingbot QuantsLab.

## Project Vision

QuantsLab is a **Python framework for quantitative trading research** with Hummingbot. Built for data collection, backtesting, strategy development, and automated deployment.

**Current Focus:** Supporting ETCswap connector for Ethereum Classic trading research via Gateway.

**Architecture:**
```
QuantsLab → Hummingbot Connectors → Gateway → ETCswap DEX
                    ↓
              MongoDB Storage
                    ↓
            Jupyter Notebooks
```

## Tech Stack

**Framework & Runtime:**
- Python: 3.12+
- Hummingbot: Data feeds and connectors
- Jupyter: Research notebooks
- Pandas: Data manipulation
- Plotly: Visualization

**Data Storage:**
- MongoDB: Time-series data, screener results
- Parquet: Candles cache files

**Task Orchestration:**
- Custom scheduler with YAML configuration
- Docker support for production deployment

## Quick Start

```bash
# Clone and install
git clone https://github.com/etcswap/hummingbot-quants-lab.git
cd hummingbot-quants-lab
git checkout etcswap
make install

# Activate environment
conda activate quants-lab

# Start database
make run-db

# Run Jupyter for research
jupyter lab

# Run tasks
make run-tasks config=tf_pipeline.yml
```

> **Note:** This uses the ETCswap fork. Once merged upstream, use `https://github.com/hummingbot/quants-lab.git`.

**MongoDB Access:** `mongodb://admin:admin@localhost:27017/quants_lab`

## Core Architecture

### Project Structure

```
hummingbot-quants-lab/
├── core/                  # Reusable framework
│   ├── backtesting/       # Backtesting engine + optimizer (Optuna)
│   ├── data_sources/      # Market data integrations
│   │   ├── clob.py        # CEX connectors via Hummingbot
│   │   ├── gateway.py     # DEX connectors via Gateway
│   │   └── market_feeds/  # Real-time feeds
│   ├── features/          # Feature engineering & signals
│   └── tasks/             # Task orchestration system
├── app/                   # Application layer
│   ├── tasks/             # Task implementations
│   │   ├── data_collection/
│   │   └── screeners/
│   └── data/              # Application data
├── controllers/           # Trading strategies
├── config/                # Task configurations (YAML)
├── research_notebooks/    # Jupyter notebooks
└── cli.py                 # Command-line interface
```

### Key Files

| File | Purpose |
|------|---------|
| `core/data_sources/clob.py` | CEX data via Hummingbot connectors |
| `core/data_sources/gateway.py` | DEX data via Gateway HTTP client |
| `app/tasks/data_collection/pools_screener.py` | Pool screening via GeckoTerminal |
| `config/*.yml` | Task configuration templates |

### Data Sources

**CLOBDataSource (clob.py):**
- Historical candles via `CandlesFactory`
- Order book snapshots
- Trade history
- Funding rates (perpetuals)

```python
from core.data_sources.clob import CLOBDataSource

clob = CLOBDataSource()

# Get candles
candles = await clob.get_candles(
    connector_name="binance_perpetual",
    trading_pair="BTC-USDT",
    interval="1h",
    start_time=start_ts,
    end_time=end_ts
)

# Get order book
orderbook = await clob.get_order_book_snapshot(
    connector_name="gate_io",
    trading_pair="ETC-USDT",
    depth=10
)
```

**GatewayDataSource (gateway.py):**
- Token information
- DEX prices via Gateway
- Liquidity distribution charts

```python
from core.data_sources.gateway import GatewayDataSource

# Connect to Gateway with ETC Classic network
gw = GatewayDataSource(
    gateway_url="http://localhost:15888",
    network="classic"  # Ethereum Classic mainnet
)

# Check connection
connected = await gw.ping_gateway()

# Get token info
token = await gw.fetch_token_info(token_address, network="classic")
```

## ETCswap Integration

### How ETCswap Works in QuantsLab

ETCswap is accessible through the **GatewayDataSource** class which connects to Hummingbot Gateway.

**Key Points:**
1. Gateway must be running with ETCswap connector
2. Use `network="classic"` for Ethereum Classic mainnet
3. Use `network="mordor"` for testnet

### ETC Price Data Strategy

Since ETCswap (like most DEXs) doesn't provide OHLCV candles, use CEX data for charts:

```python
from core.data_sources.clob import CLOBDataSource

clob = CLOBDataSource()

# Use gate_io for ETC price data (better ETC support than Binance)
candles = await clob.get_candles_last_days(
    connector_name="gate_io",
    trading_pair="ETC-USDT",
    interval="1h",
    days=7
)
```

### Cross-Chain Arbitrage Research

For arbitrage between CEX and ETCswap:

```python
# CEX side: Coinbase ETC/USDC prices
coinbase_candles = await clob.get_candles(
    connector_name="coinbase_advanced_trade",
    trading_pair="ETC-USDC",
    ...
)

# DEX side: ETCswap prices via Gateway
from core.data_sources.gateway import GatewayDataSource

gw = GatewayDataSource(network="classic")
price = await gw.get_token_price("ETC", network="classic")
```

**USC Stablecoin:** ETCswap uses USC (Classic USD), which is 1:1 with USDC through [Brale Platform](https://brale.xyz).

### Pool Screening for ETC

The GeckoTerminal API supports Ethereum Classic. To screen ETC pools:

```yaml
# config/etc_pools_screener.yml
tasks:
  etc_pools_screener:
    enabled: true
    task_class: app.tasks.data_collection.pools_screener.PoolsScreenerTask

    schedule:
      type: frequency
      frequency_hours: 1.0

    config:
      network: "etc"                    # Ethereum Classic on GeckoTerminal
      quote_asset: "WETC"               # or "USC"
      min_pool_age_days: 1
      min_fdv: 10000
      max_fdv: 10000000
      min_volume_24h: 1000
      min_liquidity: 5000
      min_transactions_24h: 10
```

### Key Tokens for ETC Research

| Token | Symbol | Address |
|-------|--------|---------|
| Wrapped ETC | WETC | `0x1953cab0E5bFa6D4a9BaD6E05fD46C1CC6527a5a` |
| Classic USD | USC | `0xDE093684c796204224BC081f937aa059D903c52a` |

## Configuration

### Task Configuration (YAML)

```yaml
tasks:
  my_task:
    enabled: true
    task_class: app.tasks.my_task.MyTask

    schedule:
      type: frequency        # or "interval", "cron"
      frequency_hours: 1.0
      timezone: UTC

    max_retries: 3
    retry_delay_seconds: 180
    timeout_seconds: 1800

    dependencies:
      - task_name: "prerequisite_task"
        on_completion: true
        delay_seconds: 60

    config:
      # Task-specific configuration
      connector_name: "gate_io"
      trading_pair: "ETC-USDT"
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MONGO_URI` | `mongodb://admin:admin@localhost:27017` | MongoDB connection |
| `GATEWAY_URL` | `http://localhost:15888` | Gateway API URL |
| `TELEGRAM_BOT_TOKEN` | - | Notifications |
| `TELEGRAM_CHAT_ID` | - | Notifications |

## Protected Files

Do not modify without explicit request:
- `core/tasks/base.py` - Task orchestration base
- `core/data_sources/clob.py` - CLOB data source
- `cli.py` - Command-line interface
- `Makefile` - Build commands

## Coding Style

- Python 3.12+ type hints
- Async/await for I/O operations
- Black formatter (line length 130)
- isort for imports

```bash
# Format code
black --line-length 130 .
isort --profile black --line-length 130 .
```

## Validation Requirements

**Before Any Commit:**
```bash
# Run linting
black --check --line-length 130 .
isort --check-only --profile black --line-length 130 .

# Test task configuration
make validate-config config=YOUR_CONFIG.yml

# Run task locally
make trigger-task task=TASK_NAME config=YOUR_CONFIG.yml
```

## Commit Format

```
<scope>: <description>

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Scopes:**
- `feat:` - New features
- `fix:` - Bug fixes
- `refactor:` - Code refactoring
- `docs:` - Documentation
- `data:` - Data sources/collection

**Examples:**
```
feat: add ETC pools screener configuration
docs: add ETCswap research guide
data: add gate_io ETC-USDT candles support
```

## Common Tasks

### Adding New Data Source

1. Create class in `core/data_sources/`
2. Implement async methods for data fetching
3. Add caching if needed
4. Document in this file

### Creating Research Notebook

1. Create notebook in `research_notebooks/`
2. Use data sources from `core/data_sources/`
3. Store results in MongoDB for persistence
4. Add to task pipeline if recurring

### Creating Task Configuration

1. Copy template from `config/template_*.yml`
2. Customize task class and config
3. Validate: `make validate-config config=YOUR_CONFIG.yml`
4. Test: `make trigger-task task=TASK_NAME config=YOUR_CONFIG.yml`

## Ecosystem Context

This is part of the ETCswap/Hummingbot integration:

- **hummingbot-quants-lab** (THIS PROJECT): Quantitative research framework
- **hummingbot**: Python trading bot
- **hummingbot-gateway**: TypeScript DEX middleware (ETCswap connector)
- **hummingbot-dashboard**: Web UI for strategy management
- **hummingbot-backend-api**: Backend API service

**Related Repos:**
- `hummingbot-gateway` - Gateway middleware (ETCswap connector implemented here)
- `hummingbot` - Trading bot client
- `hummingbot-dashboard` - Web dashboard

**Branch:** This ETCswap integration is on the `etcswap` branch until merged upstream.

---

Last updated: 2025-01-20
