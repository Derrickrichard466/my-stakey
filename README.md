# Unified Stake Crash Bot

A comprehensive bot that combines all features from different implementations into a single, unified system for predicting Stake crash game outcomes.

## Features

- **WebSocket Monitoring**: Real-time monitoring of crash game data
- **Advanced Predictions**: AI-powered market analysis and prediction algorithms
- **Confidence Scoring**: Confidence levels for each prediction based on historical accuracy
- **Telegram Integration**: Real-time notifications for predictions and results
- **CSV Recording**: Automatic recording of all crash history and prediction statistics
- **Comprehensive Stats**: Detailed tracking of win/loss ratios, profit/loss, streaks, and performance metrics
- **Configurable Settings**: Environment-based configuration for all bot parameters

## Installation

1. Clone the repository or download the files
2. Install dependencies:
```bash
npm install
```

3. Configure environment variables (see [.env](file:///c:/Users/USER/Documents/stake crashbot/.env) section below)

## Configuration

Copy the example configuration and update the values:

```env
# Telegram Settings
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here

# WebSocket Settings
WS_URL=wss://api.stake.com/ws

# Prediction Settings
PREDICTION_THRESHOLD=2.0
CONFIDENCE_THRESHOLD=70.0
MAX_PREDICTIONS_PER_HOUR=30

# Betting Settings
BET_AMOUNT=0.1
MIN_BALANCE=1.0

# CSV Recording
CSV_RECORDING=true
CSV_FILE_PATH=./crash_history.csv
STATS_CSV_PATH=./prediction_stats.csv

# Market Analysis
HISTORY_SIZE=50
VOLATILITY_THRESHOLD=0.5

# Logging
LOG_LEVEL=info
LOG_TO_FILE=true
LOG_FILE_PATH=./bot.log

# Advanced Settings
ENABLE_PREDICTIONS=true
ENABLE_TELEGRAM=true
ENABLE_CSV_RECORDING=true
MONITOR_INTERVAL=1000
HEARTBEAT_INTERVAL=30000
```

## Usage

Start the bot:
```bash
npm start
```

For development with auto-restart:
```bash
npm run dev
```

## Files Structure

- [bot/index.js](file:///c:/Users\USER/Documents/stake crashbot/bot/index.js): Main bot logic and WebSocket integration
- [bot/predictor.js](file:///c:/Users\USER/Documents/stake crashbot/bot/predictor.js): Market analysis and prediction algorithms
- [bot/confidence.js](file:///c:/Users\USER/Documents/stake crashbot/bot/confidence.js): Confidence calculation based on historical performance
- [bot/stats.js](file:///c:/Users\USER/Documents/stake crashbot/bot/stats.js): Statistics tracking and performance metrics
- [bot/telegram.js](file:///c:/Users\USER/Documents/stake crashbot/bot/telegram.js): Telegram notification system

## How It Works

1. **Data Collection**: The bot connects to Stake's WebSocket API to receive real-time crash game data
2. **Historical Analysis**: Uses past crash points to identify patterns and trends
3. **Prediction Engine**: Applies statistical analysis to predict the next crash point
4. **Confidence Scoring**: Assigns confidence levels based on historical prediction accuracy
5. **Notification System**: Sends alerts via Telegram when predictions meet confidence thresholds
6. **Result Tracking**: Records all predictions and outcomes to continuously improve accuracy

## Safety Features

- Prediction limits to prevent over-trading
- Confidence thresholds to avoid low-quality predictions
- Emergency stop capabilities
- Comprehensive logging for monitoring

## Performance Tracking

The bot maintains detailed statistics including:
- Total predictions made
- Win/loss ratio
- Profit/loss calculations
- Streak tracking (win/loss streaks)
- Time-based performance metrics
- Confidence-level performance analysis

## Disclaimer

This bot is for educational purposes only. Gambling involves risk, and you should only risk money you can afford to lose. Past performance does not guarantee future results.