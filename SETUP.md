# 🚀 Setup Instructions

**Note:** This is the PUBLIC documentation repository. The actual source code is in a private repository.

For **complete setup with source code**, contact the author at:
- 📧 saurabh3011@gmail.com
- 💼 https://www.linkedin.com/in/saurabh-srivastava-b7456516/  
- 🐙 https://github.com/saurabh-3011

---

## 📖 Documentation Available Here

1. **[README.md](README.md)** - Full feature documentation
2. **[ARCHITECTURE.md](ARCHITECTURE.md)** - Technical design & implementation details
3. **[PORTFOLIO.md](PORTFOLIO.md)** - Project overview for hiring/portfolio
4. **[config.ini.example](config.ini.example)** - Configuration template

---

## 🔑 To Use The Application

You'll need:
1. ✅ Python 3.8+
2. ✅ Gmail account with App Password
3. ✅ Twilio account
4. ✅ Access to private source repository

### Get Started:

1. **Contact the author for private repo access**

2. **Clone private repository:**
   ```bash
   git clone https://github.com/saurabh-3011/Amarnath-Yatra-Agent.git
   cd Amarnath-Yatra-Agent
   ```

3. **Create virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Configure credentials:**
   ```bash
   cp config.ini.example config.ini
   # Edit config.ini with your Gmail & Twilio credentials
   ```

6. **Run the agent:**
   ```bash
   python yatra_registration_monitor.py
   ```

---

## 🔐 Credentials Setup

### Gmail App Password:
1. Enable 2-Factor Authentication: https://accounts.google.com/signin/v2/sl/pwd
2. Go to: https://myaccount.google.com/apppasswords
3. Select "Mail" and "Windows Computer"
4. Generate password (16 characters)
5. Paste into `config.ini`

### Twilio Credentials:
1. Sign up: https://www.twilio.com/
2. Go to: https://console.twilio.com/
3. Copy Account SID
4. Copy Auth Token
5. Paste into `config.ini`

---

## ❓ Questions?

- See [ARCHITECTURE.md](ARCHITECTURE.md) for technical details
- See [README.md](README.md) for troubleshooting
- See [PORTFOLIO.md](PORTFOLIO.md) for project overview

---

**For source code access:** Contact the author
