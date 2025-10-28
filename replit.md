# SpikeTrade - Sophisticated Spike Trading Application

## Overview
SpikeTrade is a machine learning-powered trading signal analysis system designed to identify and act on market spikes. Its core purpose is to generate intelligent trading signals by filtering out noise and preventing multiple trades from the same market event through a standard deviation-based cooldown override. The application aims to provide a robust, configurable, and performance-optimized platform for both day trading and swing trading strategies.

## Recent Changes
**October 28, 2025**
- **SQLite Database System**: Implemented unified SQLite database manager (`database_manager.py`) replacing fragmented JSON/Excel save system. Single database file (`spiketrade_data.db`) with tables for trades, spike_records, backtest_results, and optimization_results.
- **Integrated SQLite Support**: Updated `TradeTracker` and `TradeOptimizer` to support SQLite backend with automatic fallback to JSON for backward compatibility. All components now share the same `DatabaseManager` instance.
- **Standard File Operations**: Added export/import functionality for entire database, individual table access, and database summary statistics. Provides desktop-app-like save/load experience.
- **Analytics Filtering Enhancement**: Modified `get_analytics_data()` method to filter analytics display based on enabled spike types from signals tab. Only spike types that are enabled (via enable_price_roc_spike, enable_rsi_roc_spike, etc.) will now appear in the analytics subcomponent spike tree view.
- **Improved Trade Timing Diagnostics**: Added millisecond-precision timestamps to warmup completion and trade opening log events to clarify timing behavior when multiple stocks trigger simultaneously after warmup period.
- **Logging Level Adjustment**: Changed global logging level from ERROR to INFO to enable diagnostic logging for debugging and analysis (as per user preference for comprehensive logging).

## User Preferences
- Conservative approach to spike filtering (avoid false positives)
- Comprehensive logging for debugging and analysis
- Configuration-driven behavior (avoid hard-coded values)
- Machine learning enhanced when training data available
- Compact, efficient UI with minimal resource usage
- Only show relevant indicators based on 8-indicator ROC system

## System Architecture

### UI/UX Decisions
The application features a Tkinter GUI with a modern popup-style interface for the Analytics tab. Metrics are clickable, leading to detailed dialogs. Data is presented in TreeViews with color-coding (e.g., green for high-quality spikes, red for low). UI components like buttons are minimalist for performance. GUI performance has been optimized by reducing update frequencies, simplifying styling, and throttling chart updates.

### Technical Implementations
- **SQLite Database System**: The `DatabaseManager` class provides unified data persistence with separate tables for trades, spike analytics, backtest results, and optimization results. Thread-safe operations with automatic schema creation. Supports export/import of entire database and individual table access.
- **ML Model Persistence**: The `ModelRepository` class handles saving and loading trained RandomForest classifiers and StandardScaler models using `joblib` for efficient serialization. Models are stored in `data/models/` and auto-load on startup and auto-save after training.
- **AI Integration Layer**: A `GeminiAdvisor` service stub is in place for future integration with the Google Gemini API (Firebase AI Logic) to facilitate AI-powered settings optimization.
- **Performance Optimizations**: Reduced GUI update frequencies, optimized chart rendering, migrated data structures to NumPy-backed `CircularBuffer`, and implemented incremental TreeView updates.
- **Day Trading Mode**: Provides aggressive intraday settings with adaptive `spike_window`, reduced warmup, 1-min candles, tight risk management, short cooldowns, relaxed spike thresholds, and focused indicators.
- **Spike Detection & Filtering**: Requires positive price momentum (`price_roc > 0`) and utilizes RandomForest ML models. Configurable parameters prevent re-trading the same spike using a standard deviation threshold. Maintains rolling statistics for each symbol/spike_type pair.
- **AI-Powered Settings Optimizer**: A comprehensive ML-based parameter optimization system that uses backtest results, Random Forest for parameter importance, Bayesian Optimization for exploration, and Association Rule Mining for signal rules. It considers multiple objectives, includes overfitting protection, and features an adaptive learning mode.
- **Configuration System**: A centralized `config_validator.py` handles validation, type safety, range validation, and legacy parameter migration for all trading parameters, externalized in `trading_settings.json`.

### Feature Specifications
- **Trading Signal Analysis**: Uses machine learning to analyze market spikes for trading signals.
- **Intelligent Spike Filtering**: Prevents over-trading on market spikes.
- **Day/Swing Trading Modes**: Supports different trading styles with optimized parameter sets.
- **Comprehensive Notifications**: Provides detailed signal information including 8 ROC metrics and raw indicator values in Windows toast notifications.
- **Intra-Day Backtesting**: Allows backtesting within a single day using near real-time data including extended hours trading.

### System Design Choices
- **Modularity**: Core components include `config_validator`, `spike_analyzer`, `questrade_client`, `spike_labeler`, and `trade_tracker`.
- **Configuration-Driven**: All critical trading parameters are externalized in `trading_settings.json`.
- **ML Integration**: RandomForest classifiers are used for spike detection and quality gating.
- **Windows Desktop Application**: Designed to run locally on Windows with Python 3.11+ using Tkinter for the GUI.

## External Dependencies
- **Python Libraries**: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `requests`, `yfinance`, `Pillow`, `joblib`, `bayesian-optimization`, `scikit-optimize`, `mlxtend`, `sqlite3` (built-in)
- **Package Manager**: `uv` for Python dependency management
- **Database**: SQLite 3 for data persistence (built-in to Python)
- **Broker API**: Questrade (`questrade_client.py`)
- **Future Integrations**: Google Gemini API / Firebase AI Logic (placeholder ready in `src/gemini_advisor.py`)

## Data Storage
- **Primary Storage**: SQLite database (`spiketrade_data.db`) - Single file containing all application data
- **Legacy Support**: JSON export/import still available for backward compatibility
- **Database Tables**: `trades`, `spike_records`, `backtest_results`, `optimization_results`
- **File Operations**: Standard save/load/export/import via `DatabaseManager` class