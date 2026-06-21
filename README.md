# 🏔️ Amarnath Yatra Registration Agent

An intelligent **autonomous monitoring system** that polls the Amarnath Yatra registration portal and automatically sends multi-channel notifications when pilgrimage slots become available.

## 📌 Overview

The Amarnath Yatra is one of India's most important pilgrimage routes, attracting thousands of devotees annually. Registration slots fill up rapidly. This project automates the tedious task of manually checking portal availability by:

- **Continuously polling** the official registration portal
- **Detecting when the portal opens** (form becomes available)
- **Checking seat availability** for specific routes and dates
- **Sending instant notifications** via Email, WhatsApp, and SMS

Perfect for pilgrims who want real-time alerts without manual checking.

---

## 🎯 Key Features

✅ **Intelligent Polling** - Continuously monitors until portal opens  
✅ **Multi-Channel Notifications** - Email (Gmail SMTP), WhatsApp (Twilio), and Teams integration  
✅ **Smart Change Detection** - Only sends notifications when quota changes (avoids spam)  
✅ **Rate-Limited WhatsApp** - Prevents message flooding with configurable intervals  
✅ **Proxy Support** - Works with corporate proxies and firewalls  
✅ **Production-Ready** - Comprehensive logging, error handling, and configuration management  
✅ **ASP.NET Session Management** - Properly handles VIEWSTATE for secure form submission  

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Python 3.8+ |
| **HTTP Client** | `requests` |
| **Email** | SMTP (Gmail) |
| **WhatsApp/SMS** | Twilio API |
| **Parsing** | Regular Expressions (regex) |
| **Logging** | Python `logging` module |
| **Configuration** | INI files |

---

## 📂 Project Structure

```
Amarnath-Yatra-Agent/
├── yatra_registration_monitor.py   # Main polling agent & notifications
├── check_quota.py                   # Quota checker standalone utility
├── config.ini                       # Configuration (credentials, settings)
├── debug_page.html                  # Saved HTML for debugging
└── README.md                        # This file
```

### **yatra_registration_monitor.py**
Main orchestration script with:
- Registration page monitoring
- Quota checking
- Email notifications (multi-recipient with HTML formatting)
- WhatsApp notifications (via Twilio)
- Intelligent polling loop with change detection

### **check_quota.py**
Standalone quota checker utility for:
- One-time availability checks
- Command-line quota status
- Testing without polling

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Gmail account with App Password enabled
- Twilio account (for WhatsApp)
- Internet connectivity

### Installation

1. **Clone or download the project**
```bash
cd Amarnath-Yatra-Agent
```

2. **Create and activate virtual environment**
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install requests twilio
```

4. **Configure credentials** - Edit `config.ini`:
```ini
[email]
sender_email = your_email@gmail.com
sender_password = your_app_password  # See Gmail setup below
recipient_email = recipient@example.com

[twilio]
account_sid = your_account_sid
auth_token = your_auth_token
whatsapp_from = whatsapp:+14155238886
whatsapp_to = whatsapp:+919xxxxxxxxxx
```

5. **Run the agent**
```bash
python yatra_registration_monitor.py
```

---

## 📧 Gmail Setup (App Password)

1. Enable 2-Factor Authentication on your Google Account
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Select "Mail" and "Windows Computer"
4. Generate an App Password (16 characters)
5. Paste into `config.ini` under `sender_password`

---

## 🌐 Twilio Setup (WhatsApp)

1. Create account at [twilio.com](https://twilio.com)
2. Navigate to Console → WhatsApp
3. Get your Account SID and Auth Token
4. Configure your WhatsApp sender number
5. Update `config.ini` with credentials

---

## ⚙️ Configuration Reference

### **[polling]**
```ini
interval_seconds = 30        # Check every 30 seconds
max_retries = 0              # 0 = unlimited
```

### **[network]**
```ini
https_proxy = http://proxy:port  # Corporate proxy (optional)
page_load_timeout = 30            # Request timeout in seconds
```

### **[email]**
```ini
smtp_server = smtp.gmail.com
smtp_port = 587
no_auth = false
```

### **[teams]**
```ini
# Forward emails to Teams using Outlook rules
# Subject contains "Amarnath Yatra..." → Forward to Teams channel email
```

See [config.ini](config.ini) for complete configuration options.

---

## � How It Works

```
┌─────────────────────────────────────┐
│ 1. Poll Registration Portal         │
│    (Check if form fields exist)     │
└──────────────┬──────────────────────┘
               │
      ┌────────▼────────┐
      │ Portal Open?    │
      └────────┬────────┘
               │ YES
      ┌────────▼────────────────────┐
      │ 2. Check Quota for Dates    │
      │    (POST ASP.NET form)      │
      └────────┬───────────────────┘
               │
      ┌────────▼──────────────────┐
      │ Quota Available?           │
      │ (& Changed from before?)   │
      └────────┬──────────────────┘
               │ YES & CHANGED
      ┌────────▼────────────────────────────┐
      │ 3. Send Multi-Channel Notifications │
      │    ├─ Email (Gmail SMTP)            │
      │    ├─ WhatsApp (Twilio)             │
      │    └─ Teams (via Outlook rule)      │
      └────────┬───────────────────────────┘
               │
      ┌────────▼─────────────────┐
      │ 4. Wait & Retry          │
      │    (interval_seconds)    │
      └──────────────────────────┘
```

---

## 🔍 Logging Output

```
2026-05-21 10:30:45 INFO     === Attempt #1 ===
2026-05-21 10:30:46 INFO     Fetching registration page...
2026-05-21 10:30:48 INFO     Registration form detected! Found keyword: 'Route of Yatra'
2026-05-21 10:30:48 INFO     Checking quota for Pahalgam route...
2026-05-21 10:30:50 INFO      03 July 2026: 45 left
2026-05-21 10:30:51 INFO      04 July 2026: 0 left (Full)
2026-05-21 10:30:52 INFO     Quota > 0 found - sending email notifications...
2026-05-21 10:30:54 INFO     Email notification sent to recipient@example.com
2026-05-21 10:30:55 INFO     WhatsApp notification sent to whatsapp:+919823409300
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| `Config file not found` | Ensure `config.ini` is in same directory as scripts |
| `Failed to fetch page` | Check internet connection, proxy settings |
| `Email not sending` | Verify Gmail App Password in `config.ini` |
| `Twilio errors` | Check Account SID, Auth Token, and WhatsApp numbers |
| `SSL Certificate error` | Update certificates: `pip install --upgrade certifi` |

---

## 🎓 Learning Outcomes

This project demonstrates:

- **Web Automation** - HTTP polling, session management, form submission
- **Data Parsing** - Regex patterns for HTML extraction
- **API Integration** - Twilio (WhatsApp), Gmail SMTP, ASP.NET
- **Software Engineering** - Configuration management, logging, error handling
- **Python Best Practices** - Type hints, docstrings, modular design
- **Real-World Problem Solving** - Practical automation for a genuine use case

---

## 📋 Requirements

- Python 3.8+
- `requests` - HTTP library
- `twilio` - WhatsApp/SMS API

Install with:
```bash
pip install -r requirements.txt
```

---

## 🤝 Contributing

Suggestions for improvements:
- Add SMS notifications (non-WhatsApp)
- Web dashboard for monitoring status
- Database to track historical quota data
- Machine learning to predict portal opening times
- Slack/Discord integration

---

## ⚖️ Disclaimer

This tool is for **personal use only** to check publicly available information. Ensure your usage complies with:
- The Amarnath Shrine Board's terms of service
- Local laws regarding web scraping and automation
- Responsible polling intervals to avoid server overload

---

## 📄 License

MIT License - Feel free to use and modify for personal purposes.

---

## ✨ Author Notes

Built with ❤️ for pilgrims seeking hassle-free Amarnath Yatra registration notifications.

**Questions?** Check the [Architecture](ARCHITECTURE.md) document for detailed technical design.
