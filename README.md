# 🏠 Home Administration System

**Enterprise-Grade Personal Home Device Monitoring & Management System**

> Complete monitoring solution for personal home devices with real-time tracking, analytics, and Telegram notifications.

---

## 📋 Features

### 🎯 Core Monitoring
- ✅ **Real-time Location Tracking** - GPS tracking with map integration
- ✅ **App Usage Analytics** - Track app usage patterns
- ✅ **Screen Recording** - Auto background recording
- ✅ **Call/SMS Logs** - Full communication history
- ✅ **Notification Monitor** - All app notifications tracking
- ✅ **Device Metrics** - Battery, storage, network info

### 📱 Multi-Platform
- 🌐 **Web Dashboard** (Next.js + React) - Admin interface
- 📱 **Android APK** (React Native) - Device agent
- 💬 **Telegram Bot** - Real-time alerts
- 🖥️ **LAN Support** - Local network access
- ☁️ **Cloud Backup** - Vercel + CouchDB

### 🔒 Security & Privacy
- 🔐 End-to-end encryption
- 📴 Offline-first architecture
- 🏠 Personal use only (home devices)
- 🔑 Secure authentication
- 💾 Local data storage priority

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│   WEB ADMIN DASHBOARD (Vercel)          │
│   Next.js + React Real-time UI          │
└────────────────┬────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
    ┌───▼────┐       ┌───▼──────┐
    │Backend  │       │ CouchDB  │
    │Node.js  │◄─────►│ Database │
    │Express  │       │(Sync)    │
    └───┬────┘       └───┬──────┘
        │                 │
        └────────┬────────┘
                 │
        ┌────────▼──────────┐
        │ Telegram Bot Alerts│
        └────────┬──────────┘
                 │
        ┌────────▼─────────────────┐
        │ Android APK Agent        │
        │ (Personal Home Device)   │
        └──────────────────────────┘
```

---

## 📁 Project Structure

```
Home_Administration/
├── web-admin/                  # Next.js Web Dashboard
│   ├── pages/
│   │   ├── index.js
│   │   ├── login.js
│   │   ├── dashboard.js
│   │   ├── location.js
│   │   ├── apps.js
│   │   ├── calls.js
│   │   ├── messages.js
│   │   ├── settings.js
│   │   └── api/
│   ├── components/
│   │   ├── Header.js
│   │   ├── Sidebar.js
│   │   ├── LocationMap.js
│   │   ├── AppChart.js
│   │   └── AlertCard.js
│   ├── styles/
│   ├── public/
│   ├── next.config.js
│   ├── package.json
│   └── vercel.json
│
├── backend/                    # Node.js REST API
│   ├── routes/
│   │   ├── auth.js
│   │   ├── devices.js
│   │   ├── location.js
│   │   ├── apps.js
│   │   ├── calls.js
│   │   ├── messages.js
│   │   └── metrics.js
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── mobile-agent/              # React Native Android APK
│   ├── src/
│   │   ├── screens/
│   │   │   ├── HomeScreen.js
│   │   │   ├── LocationScreen.js
│   │   │   └── SettingsScreen.js
│   │   ├── services/
│   │   │   ├── LocationService.js
│   │   │   ├── AppTracker.js
│   │   │   ├── CallLogger.js
│   │   │   ├── ScreenRecorder.js
│   │   │   └── SyncService.js
│   │   ├── components/
│   │   ├── utils/
│   │   ├── App.js
│   │   └── index.js
│   ├── android/
│   ├── app.json
│   ├── package.json
│   └── eas.json
│
├── telegram-bot/              # Telegram Bot Integration
│   ├── commands/
│   │   ├── status.js
│   │   ├── location.js
│   │   ├── appusage.js
│   │   ├── calls.js
│   │   ├── messages.js
│   │   └── alerts.js
│   ├── handlers/
│   ├── bot.js
│   ├── package.json
│   └── .env.example
│
├── docker-compose.yml         # CouchDB + Services
├── .env.example               # Environment template
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       └── test.yml
├── docs/
│   ├── SETUP.md
│   ├── API.md
│   ├── ARCHITECTURE.md
│   └── TROUBLESHOOTING.md
└── package.json              # Root package
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- Docker & Docker Compose
- Android Studio (for APK)
- GitHub Account
- Telegram Bot Token

### Installation

```bash
# 1. Clone repository
git clone https://github.com/flysunnah/Home_Administration.git
cd Home_Administration

# 2. Setup environment
cp .env.example .env
# Edit .env with your credentials

# 3. Install dependencies
npm install

# 4. Start CouchDB
docker-compose up -d

# 5. Run backend
cd backend && npm run dev

# 6. Run web app
cd web-admin && npm run dev

# 7. Build APK
cd mobile-agent && npm run android

# 8. Deploy to Vercel
vercel deploy
```

---

## 🔑 Required Credentials

### Telegram
- `TELEGRAM_BOT_TOKEN` - From @BotFather
- `TELEGRAM_CHAT_ID` - From @userinfobot

### Database
- `COUCHDB_URL` - Local: http://localhost:5984
- `COUCHDB_USER` - Default: admin
- `COUCHDB_PASS` - Set in docker-compose.yml

### Optional
- `GITHUB_TOKEN` - For API access
- `GOOGLE_DRIVE_API_KEY` - For backup (optional)

---

## 📊 Dashboard Features

| Feature | Details |
|---------|---------|
| **📍 Live Location** | Real-time GPS tracking on map |
| **⏱️ App Usage** | Daily/weekly app usage analytics |
| **📱 Device Status** | Battery, storage, network info |
| **📞 Call Logs** | Incoming/outgoing call history |
| **💬 SMS Logs** | Message history with contacts |
| **🔔 Notifications** | All app notifications feed |
| **📹 Screen Records** | Auto background recordings |
| **📊 Reports** | Daily/weekly/monthly reports |
| **⚠️ Alerts** | Custom trigger-based alerts |
| **⚙️ Settings** | Advanced configuration |

---

## 🤖 Telegram Bot Commands

```
/status       - Device current status
/location     - Current device location
/battery      - Battery information
/storage      - Storage information
/appusage     - Top apps today
/calls        - Last 10 calls
/sms          - Last 10 SMS
/screenshot   - Take screenshot
/startrecord  - Start screen recording
/stoprecord   - Stop recording
/notifications - Latest notifications
/alerts       - Set alert rules
/export       - Export daily report
/help         - All commands
```

---

## 📱 Android APK Permissions

```xml
INTERNET
ACCESS_FINE_LOCATION
ACCESS_COARSE_LOCATION
READ_PHONE_STATE
READ_CALL_LOG
READ_SMS
CAMERA
RECORD_AUDIO
GET_ACCOUNTS
READ_CONTACTS
READ_EXTERNAL_STORAGE
WRITE_EXTERNAL_STORAGE
ACCESS_WIFI_STATE
BATTERY_STATS
PACKAGE_USAGE_STATS
```

---

## 🔒 Security

- **Encryption:** End-to-end encrypted communication
- **Local First:** Data stored locally before cloud
- **Privacy:** Personal use only (home devices)
- **Authentication:** JWT-based secure login
- **Offline Support:** Works without internet

---

## 📖 Documentation

- [Setup Guide](docs/SETUP.md) - Installation & configuration
- [API Documentation](docs/API.md) - REST API endpoints
- [Architecture](docs/ARCHITECTURE.md) - System design
- [Troubleshooting](docs/TROUBLESHOOTING.md) - Common issues

---

## 🌐 Deployment

### Web Dashboard (Vercel)
```bash
vercel deploy
```

### Backend (Railway/Render)
- Connect GitHub repository
- Auto-deploy on push

### CouchDB (Docker)
```bash
docker-compose up -d
```

---

## ⚖️ Legal Notice

**Personal Use Only**
- This system is designed for monitoring your own personal home devices
- Monitoring third-party devices without consent is illegal in most jurisdictions
- Use responsibly and ethically

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js, React, Tailwind CSS |
| **Backend** | Node.js, Express, REST API |
| **Database** | CouchDB, PouchDB |
| **Mobile** | React Native, Expo |
| **Bot** | node-telegram-bot-api |
| **Hosting** | Vercel, Railway/Render, Docker |
| **DevOps** | GitHub Actions, Docker |

---

## 📞 Support & Issues

- 🐛 Report bugs on [GitHub Issues](https://github.com/flysunnah/Home_Administration/issues)
- 💡 Suggest features on [GitHub Discussions](https://github.com/flysunnah/Home_Administration/discussions)
- 📧 Email support: [your-email]

---

## 📄 License

MIT License - See LICENSE file for details

---

## 👨‍💻 Author

**flysunnah**  
Personal Home Administration System

---

## 🙏 Acknowledgments

- Built with open-source technologies
- Community-driven development
- Inspired by enterprise monitoring solutions

---

**Last Updated:** August 17, 2026  
**Version:** 1.0.0-beta

🚀 **Ready to deploy? Let's go!**
