# Family Coordination Bot

A Telegram bot powered by Claude AI to help coordinate family schedules, reminders, and activities.

## Quick Start

### 1. Create Your Telegram Bot

1. Open Telegram and message [@BotFather](https://t.me/botfather)
2. Send `/newbot`
3. Follow the prompts to name your bot
4. Copy the API token you receive (looks like `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

### 2. Get Claude API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / Log in
3. Go to API Keys section
4. Create a new key and copy it

### 3. Local Development

```bash
# Clone the repo
git clone <your-repo-url>
cd family-bot

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export TELEGRAM_BOT_TOKEN='your_token_here'
export ANTHROPIC_API_KEY='your_key_here'

# Run the bot
python bot.py
```

### 4. Deploy to Railway

1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub
3. Click "New Project" → "Deploy from GitHub repo"
4. Select this repository
5. Add environment variables:
   - `TELEGRAM_BOT_TOKEN`: Your Telegram bot token
   - `ANTHROPIC_API_KEY`: Your Claude API key
6. Railway will auto-deploy!

### 5. Test Your Bot

1. Open Telegram
2. Search for your bot by username (from BotFather)
3. Send `/start`
4. Start chatting!

## Project Structure

```
├── bot.py              # Main bot logic
├── admin.py            # Streamlit admin interface (Phase 4)
├── database.py         # Database models and helpers (Phase 3)
├── requirements.txt    # Python dependencies
├── Procfile           # Railway deployment config
└── README.md          # This file
```

## Development Phases

- ✅ **Phase 1**: Basic bot with echoing (YOU ARE HERE)
- ⏳ **Phase 2**: Claude AI integration
- ⏳ **Phase 3**: Database & conversation memory
- ⏳ **Phase 4**: Streamlit admin dashboard
- ⏳ **Phase 5**: Scheduling & proactive reminders

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `TELEGRAM_BOT_TOKEN` | From @BotFather | Yes |
| `ANTHROPIC_API_KEY` | From console.anthropic.com | Yes (Phase 2+) |
| `DATABASE_URL` | SQLite or Postgres connection | No (defaults to SQLite) |

## Commands

- `/start` - Initialize the bot
- `/help` - Show available commands

## Cost Estimate

- **Railway**: ~$5-10/month
- **Claude API**: ~$5-15/month (family usage)
- **Telegram**: Free
- **Total**: ~$10-25/month

## Support

For issues or questions, check the Railway logs or Telegram bot messages.
