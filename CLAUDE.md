# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains code examples for the book "Machine Learning for Algorithmic Trading (2nd Edition)" by Stefan Jansen. It includes **over 150 Jupyter notebooks** across **24 chapters plus an appendix** demonstrating ML techniques for trading strategies, from data sourcing and feature engineering to deep learning and reinforcement learning.

The codebase is structured around the **ML4T workflow**: data sourcing → feature engineering → ML model training → strategy backtesting → performance evaluation.

## Development Environment Setup

### Using Conda (Recommended)

The project uses **per-chapter dependencies** to avoid version conflicts. Install only what's needed for specific chapters:

```bash
# Install mamba for faster dependency resolution
conda install -n base -c conda-forge mamba

# Create the ml4t environment with Python 3.8
conda create -n ml4t python=3.8
mamba env update -n ml4t -f installation/ml4t-base.yml
conda activate ml4t
```

For OS-specific pinned versions (may have compatibility issues):
```bash
mamba env update -n ml4t -f installation/linux/ml4t.yml
mamba env update -n ml4t -f installation/windows/ml4t.yml
mamba env update -n ml4t -f installation/macosx/ml4t.yml  # deprecated; use ml4t-base.yml
```

### Using Pip (macOS/Linux only)

```bash
# Install OS-specific prerequisites first
# macOS:
brew install lightgbm swig xz ta-lib

# Linux (Ubuntu):
sudo apt install build-essential wget -y
# Then install TA-Lib from source (see installation/README.md)

# Install Python packages
pip install -U pip setuptools wheel
pip install -r installation/ml4t-base.txt
```

### Post-Installation: Zipline Data Ingestion

Zipline backtesting requires ingesting price data:

```bash
# Get a free Quandl API key from https://www.quandl.com/sign-up
export QUANDL_API_KEY=<your_key>

# Ingest data (stores in ~/.zipline by default)
zipline ingest -b quandl
```

This downloads ~3,000 US stock price series and takes several minutes.

## Running Jupyter Notebooks

The repository contains 156 notebooks. To work with them:

```bash
# Launch Jupyter Notebook
jupyter notebook --ip 0.0.0.0 --no-browser

# Or launch JupyterLab
jupyter lab --ip 0.0.0.0 --no-browser
```

**Important**: Notebooks are meant to be executed and reviewed while reading the book. Most notebooks are in an executed state and contain additional context not in the book.

### Converting Notebooks to Scripts

For longer code examples that are better run as scripts:

```bash
jupyter nbconvert --to script [YOUR_NOTEBOOK].ipynb
```

## Architecture and Code Structure

### Directory Organization

The repository follows a **chapter-based structure**:

```
machine-learning-for-trading/
├── 01_machine_learning_for_trading/     # Introduction to ML4T
├── 02_market_and_fundamental_data/      # Market data, NASDAQ ITCH, SEC filings
├── 03_alternative_data/                 # Web scraping, alternative data sources
├── 04_alpha_factor_research/            # Feature engineering, alpha factors
├── 05_strategy_evaluation/              # Portfolio optimization, pyfolio
├── 06_machine_learning_process/         # ML fundamentals, cross-validation
├── 07_linear_models/                    # Linear regression, risk factors
├── 08_ml4t_workflow/                    # Backtesting with Zipline & Backtrader
├── 09_time_series_models/               # ARIMA, GARCH, pairs trading
├── 10_bayesian_machine_learning/        # PyMC3, Bayesian methods
├── 11_decision_trees_random_forests/    # Tree-based models
├── 12_gradient_boosting_machines/       # XGBoost, LightGBM, CatBoost
├── 13_unsupervised_learning/            # PCA, clustering, manifold learning
├── 14_working_with_text_data/           # NLP, sentiment analysis
├── 15_topic_modeling/                   # LDA, topic models
├── 16_word_embeddings/                  # Word2vec, BERT
├── 17_deep_learning/                    # TensorFlow, PyTorch basics
├── 18_convolutional_neural_nets/        # CNNs for time series & images
├── 19_recurrent_neural_nets/            # RNNs, LSTMs for sequences
├── 20_autoencoders_for_conditional_risk_factors/  # Autoencoders for risk factors
├── 21_gans_for_synthetic_time_series/   # GANs for synthetic data
├── 22_deep_reinforcement_learning/      # RL trading agents
├── 23_next_steps/                       # Conclusions
├── 24_alpha_factor_library/             # 100+ alpha factors (appendix)
├── data/                                # Data sourcing notebooks
├── installation/                        # Environment configs
├── figures/                             # Color versions of book charts
└── utils.py                             # Shared utilities
```

Each chapter directory typically contains:
- **README.md**: Chapter overview, key concepts, additional resources
- **Jupyter notebooks** (`.ipynb`): Code examples with extensive commentary
- **Data subdirectories**: Chapter-specific data and preprocessing scripts
- **Python scripts** (`.py`): Standalone utilities or longer examples

### Key Libraries and Frameworks

The codebase integrates multiple specialized trading and ML libraries:

**Backtesting & Strategy Development:**
- **Zipline (zipline-reloaded)**: Production-grade event-driven backtesting engine
- **Backtrader**: Flexible local backtesting framework
- **Alphalens (alphalens-reloaded)**: Alpha factor analysis and evaluation
- **Pyfolio (pyfolio-reloaded)**: Portfolio performance and risk analysis
- **Empyrical (empyrical-reloaded)**: Financial performance metrics

**Machine Learning:**
- **scikit-learn**: Classical ML algorithms
- **TensorFlow 2.x** & **PyTorch**: Deep learning
- **XGBoost, LightGBM, CatBoost**: Gradient boosting
- **PyMC3**: Bayesian modeling
- **Gensim**: Topic modeling, word embeddings
- **NLTK, spaCy**: NLP preprocessing

**Data & Visualization:**
- **pandas, NumPy**: Data manipulation
- **TA-Lib**: Technical indicators
- **pandas-datareader**: Data acquisition
- **matplotlib, plotly, seaborn**: Visualization

### Core Utilities

**utils.py** provides shared utilities:
- `MultipleTimeSeriesCV`: Time-series cross-validation with purging for panel data
  - Handles MultiIndex data with 'symbol' and 'date' levels
  - Prevents lookahead bias with configurable lookahead periods
  - Usage: `cv = MultipleTimeSeriesCV(n_splits=5, train_period_length=126, test_period_length=21, lookahead=1)`

### The ML4T Workflow

The workflow implemented throughout the repository:

1. **Data Sourcing** (Chapters 2-3): Acquire market, fundamental, and alternative data
2. **Feature Engineering** (Chapter 4): Create alpha factors from raw data
3. **Model Development** (Chapters 6-22): Train ML models to generate signals
4. **Strategy Design** (Chapter 8): Convert predictions into trading rules
5. **Backtesting** (Chapter 8): Simulate historical performance with Zipline/Backtrader
6. **Evaluation** (Chapter 5): Analyze risk-return profile with Pyfolio

### Two-Environment Architecture

The repository uses **two conda environments** due to dependency constraints:

1. **ml4t** (Python 3.8): Used for 95% of notebooks
   - Modern ML libraries (TensorFlow 2.x, PyTorch)
   - Most data processing and modeling work

2. **backtest** (Python 3.6): Required only for legacy Zipline notebooks
   - Older Zipline version with compiled dependencies
   - Switch with: `conda activate backtest`
   - Notebooks requiring this environment contain notifications

Note: The newer `zipline-reloaded` package (available via conda-forge) mostly eliminates this need, but some older notebooks may still reference the backtest environment.

## Data Sources and Acquisition

The repository demonstrates working with multiple data sources:

- **Quandl**: Daily prices for 3,000+ US stocks (via Zipline ingest)
- **Algoseek**: Minute-bar data for NASDAQ-100 (requires purchase)
- **Stooq**: Japanese equities, US stocks/ETFs
- **Yahoo Finance**: Daily prices and fundamentals
- **NASDAQ ITCH**: Order book reconstruction from tick data
- **SEC EDGAR**: Financial filings (10-K, 10-Q)
- **Seeking Alpha**: Earnings call transcripts (via scraping)
- **Alternative data**: Yelp reviews, Twitter sentiment, satellite images

### Data Acquisition Notebooks

Located in the `data/` directory:
- `create_datasets.ipynb`: Download Quandl Wiki prices, S&P 500 data
- `create_stooq_data.ipynb`: Download international equity data
- `create_yelp_review_data.ipynb`: Prepare Yelp sentiment data
- `glove_word_vectors.ipynb`: Download pre-trained word embeddings
- `twitter_sentiment.ipynb`: Process Twitter data

**Important**: STOOQ disabled automated downloads as of Dec 2020; manual download required.

## Common Development Tasks

### Working with Specific Chapters

Dependencies vary by chapter. Install only what's needed:

```bash
# For basic chapters (linear models, time series)
pip install pandas numpy scikit-learn statsmodels

# For backtesting chapters (8, 11, 12)
pip install zipline-reloaded backtrader pyfolio-reloaded alphalens-reloaded

# For NLP chapters (14-16)
pip install nltk spacy gensim transformers

# For deep learning chapters (17-22)
pip install tensorflow torch
```

### Running Backtests

**Vectorized backtest** (simple, fast):
```python
# See 08_ml4t_workflow/02_vectorized_backtest.ipynb
returns = signals.shift(1) * market_returns
portfolio_value = (1 + returns).cumprod()
```

**Event-driven with Backtrader**:
```python
# See 08_ml4t_workflow/03_backtesting_with_backtrader.ipynb
cerebro = bt.Cerebro()
cerebro.addstrategy(MyStrategy)
cerebro.adddata(data_feed)
results = cerebro.run()
```

**Event-driven with Zipline**:
```python
# See 08_ml4t_workflow/04_ml4t_workflow_with_zipline/
# Custom bundle ingestion for ML predictions
zipline run -f my_strategy.py --start 2015-1-1 --end 2018-1-1
```

### Evaluating Strategies with Pyfolio

```python
import pyfolio as pf
pf.create_full_tear_sheet(returns,
                          positions=positions,
                          transactions=transactions,
                          benchmark_rets=benchmark_returns)
```

### Evaluating Alpha Factors with Alphalens

```python
import alphalens as al
factor_data = al.utils.get_clean_factor_and_forward_returns(
    factor=alpha_factor,
    prices=prices,
    periods=[1, 5, 10]
)
al.tears.create_full_tear_sheet(factor_data)
```

## Important Implementation Details

### Avoiding Backtesting Pitfalls

The codebase emphasizes avoiding common backtesting errors:

1. **Lookahead bias**: Never use future data in past predictions
   - `MultipleTimeSeriesCV` includes purging mechanisms
   - Zipline automatically prevents lookahead access

2. **Survivorship bias**: Use point-in-time constituent data
   - Quandl bundle includes delisted stocks
   - Be cautious with curated datasets

3. **Data snooping**: Multiple testing inflates performance
   - Use deflated Sharpe ratio (see `08_ml4t_workflow/01_multiple_testing/`)
   - Implement proper train/validation/test splits

4. **Realistic execution**: Model slippage, commissions, market impact
   - Zipline allows custom slippage models
   - Set realistic commission rates

### Time Series Cross-Validation

When using `utils.MultipleTimeSeriesCV`:
- Assumes MultiIndex with levels `'symbol'` and `'date'`
- Purges overlapping periods to prevent lookahead
- Respects temporal ordering (no random shuffling by default)

```python
from utils import MultipleTimeSeriesCV

cv = MultipleTimeSeriesCV(
    n_splits=5,
    train_period_length=252,  # ~1 year of trading days
    test_period_length=21,    # ~1 month
    lookahead=1               # 1-day prediction horizon
)

for train_idx, test_idx in cv.split(X):
    X_train, X_test = X.iloc[train_idx], X.iloc[test_idx]
    # Train and evaluate model
```

### Working with Alternative Data

Web scraping examples use Selenium and Scrapy:

```bash
# Earnings calls scraping (Chapter 3)
cd 03_alternative_data/02_earnings_calls
python sa_selenium.py  # Seeking Alpha transcripts

# OpenTable data
cd 03_alternative_data/01_opentable
scrapy crawl table_spider
```

### Custom Zipline Bundles

For ML-driven strategies, ingest custom data including predictions:

```python
# See 08_ml4t_workflow/04_ml4t_workflow_with_zipline/01_custom_bundles/
from zipline.data.bundles import register
from zipline.data.bundles.csvdir import csvdir_equities

register('my_bundle', csvdir_equities(['daily']))
```

Then ingest: `zipline ingest -b my_bundle`

## Key Differences from Typical ML Projects

This is an **educational finance repository**, not a production trading system:

1. **No automated tests**: This is a book companion, not production code
   - Focus on learning and experimentation
   - Notebooks demonstrate concepts, not robust software

2. **Per-chapter dependencies**: Install libraries as needed, not all at once
   - Reduces version conflicts
   - Each chapter README lists specific requirements

3. **Emphasis on backtesting methodology**: Avoiding false discoveries is critical
   - Multiple testing corrections
   - Realistic transaction costs
   - Proper time-series validation

4. **Data acquisition is manual**: Many datasets require:
   - API keys (Quandl, Alpha Vantage)
   - Purchased data (Algoseek)
   - Web scraping (Seeking Alpha, OpenTable)

5. **Dual environments**: Some notebooks require Python 3.6 (Zipline legacy), most use 3.8

## Community and Support

- **Online community**: https://exchange.ml4trading.io/
- **Book website**: https://ml4trading.io
- **GitHub issues**: For installation problems, data issues, or bugs
- **Chapter READMEs**: Each chapter has detailed notes and resources

## Additional Resources

- **Alpha Factor Library** (Chapter 24): 100+ formulaic alphas from WorldQuant research
- **Figures directory**: Color versions of all book charts
- **Jupyter extensions**: Configure Table of Contents (2) extension for best notebook experience
