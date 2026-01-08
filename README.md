# 🚀 TeleFileStream - Railway Deployment

Telegram File Streaming & Hosting Bot with premium video player and file download pages.

## 📦 Quick Deploy to Railway

### 1. Create Railway Project
1. Go to [railway.app](https://railway.app)
2. Click "New Project" → "Deploy from GitHub repo"
3. Select this repository/folder

### 2. Set Environment Variables
In Railway dashboard → Variables, add:

| Variable | Description |
|----------|-------------|
| `API_ID` | Telegram API ID from my.telegram.org |
| `API_HASH` | Telegram API Hash |
| `BOT_TOKEN` | Bot token from @BotFather |
| `BIN_CHANNEL` | Channel ID (e.g., -1001234567890) |
| `SESSION_STRING` | Generated session string |
| `SECRET_KEY` | Random number for ID obfuscation |
| `BASE_URL` | Your Railway app URL (set after first deploy) |

### 3. Deploy & Configure
1. Railway will auto-deploy
2. Get your public URL from Railway dashboard
3. Set `BASE_URL` to that URL (e.g., `https://myapp.up.railway.app`)
4. Visit `https://your-app.up.railway.app/set_webhook` to activate the bot

## 🔧 Files Included

- `index.py` - Main FastAPI application
- `requirements.txt` - Python dependencies
- `Procfile` - Railway start command
- `railway.toml` - Railway configuration
- `.env.example` - Environment variables template

## ✨ Features

- 🎬 Premium video player with streaming
- 📦 Smart file type detection (APK, PDF, ZIP, etc.)
- ⬇️ High-speed downloads
- 🔗 Obfuscated URLs
- 📱 Mobile responsive UI

## 📡 API Endpoints

| Endpoint | Description |
|----------|-------------|
| `/` | Health check |
| `/set_webhook` | Set Telegram webhook |
| `/v/{id}` | Video player page |
| `/f/{id}` | File download page |
| `/stream/{id}` | Raw video stream |
| `/download/{id}` | Direct file download |

---
Made with ❤️ by @Sanjay_Src
