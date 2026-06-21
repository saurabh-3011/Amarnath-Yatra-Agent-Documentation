# 🏗️ Architecture & Technical Design

## System Overview

The Amarnath Yatra Registration Agent is a **polling-based automation system** that monitors a government registration portal and triggers multi-channel notifications when seats become available.

---

## Component Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    AMARNATH YATRA AGENT                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  POLLING ENGINE (yatra_registration_monitor.py)     │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ 1. check_registration_page()                  │ │   │
│  │  │    • Polls REGISTER_PAGE_URL                  │ │   │
│  │  │    • Detects form fields (Route, Date)        │ │   │
│  │  │    • Saves debug HTML                         │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ 2. check_quota()                              │ │   │
│  │  │    • Extracts VIEWSTATE from page             │ │   │
│  │  │    • POSTs form for each date                 │ │   │
│  │  │    • Parses quota response (regex)            │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ 3. Intelligent Logic                          │ │   │
│  │  │    • Change detection (compare with previous) │ │   │
│  │  │    • Rate limiting (WhatsApp: 4h interval)    │ │   │
│  │  │    • Threshold filtering (MIN_QUOTA)          │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  NOTIFICATION SYSTEM                                │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │   │
│  │  │ send_email() │  │send_whatsapp()│  │ Teams*    │ │   │
│  │  │              │  │               │  │ (Outlook) │ │   │
│  │  │ • Gmail SMTP │  │ • Twilio API  │  │           │ │   │
│  │  │ • Multi-recip│  │ • Rate limit  │  │ * Optional│ │   │
│  │  │ • HTML+Plain │  │ • Emoji rich  │  │           │ │   │
│  │  └──────────────┘  └──────────────┘  └───────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  CONFIGURATION & LOGGING                            │   │
│  │  • config.ini (credentials, timings)                │   │
│  │  • Structured logging (file + console)              │   │
│  │  • Proxy support (corporate networks)               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

```
START
  │
  ├──> Load Config (config.ini)
  │
  ├──> Initialize Logging
  │
  └──> MAIN POLLING LOOP
       │
       ├──> HTTP GET: agreeme.html (establish session)
       │
       ├──> HTTP GET: register.aspx
       │    ├─ Extract __VIEWSTATE
       │    ├─ Extract __VIEWSTATEGENERATOR
       │    └─ Check for Keywords: ["Route of Yatra", "Date of Yatra"]
       │
       ├──> Portal Open?
       │    │
       │    YES─> FOR EACH DATE (03 July - 15 July):
       │    │      │
       │    │      ├─> HTTP POST: register.aspx
       │    │      │    ├─ ctl00$bodyPH$ddlroute = "Pahalgam"
       │    │      │    ├─ ctl00$bodyPH$ydate = "DD July 2026"
       │    │      │    ├─ ctl00$bodyPH$Button1 = "Check Availability"
       │    │      │    └─ __VIEWSTATE = [extracted]
       │    │      │
       │    │      └─> Parse Response:
       │    │           └─ Regex: id="ctl00_bodyPH_lblquota"
       │    │              └─ Extract quota number (e.g., "45 left")
       │    │
       │    │      UPDATE VIEWSTATE FOR NEXT REQUEST
       │    │
       │    │      COMPARE WITH PREVIOUS:
       │    │      ├─ If Changed: SEND EMAIL + WhatsApp
       │    │      └─ If Unchanged: LOG ONLY
       │    │
       │    NO─> Wait interval_seconds, Retry
       │
       └──> Sleep (interval_seconds) → Loop Again
```

---

## HTTP Session Management

### ASP.NET VIEWSTATE Handling

The registration form uses **ASP.NET ViewState** for security and state management:

1. **Initial Request**: GET `/register.aspx`
   - Extract `__VIEWSTATE` and `__VIEWSTATEGENERATOR` from hidden fields
   
2. **For Each Date**: POST `/register.aspx` with:
   ```
   POST /onlineservices/register.aspx HTTP/1.1
   Content-Type: application/x-www-form-urlencoded
   
   __EVENTTARGET=
   __EVENTARGUMENT=
   __VIEWSTATE={base64_encoded}
   __VIEWSTATEGENERATOR={generator_id}
   ctl00$bodyPH$ddlroute=Pahalgam
   ctl00$bodyPH$ydate=03 July 2026
   ctl00$bodyPH$Button1=Check Availability
   ```

3. **Update ViewState**: After each POST, extract new `__VIEWSTATE` for next request
   - This ensures secure state transitions within ASP.NET

### Session Cookies

- Maintained by `requests.Session()` object
- First request to `agreeme.html` establishes session
- All subsequent requests reuse same session

---

## Notification Channel Details

### 📧 Email (Gmail SMTP)

**Flow:**
1. Connect to `smtp.gmail.com:587` with TLS
2. Create MIME message with both Plain Text and HTML versions
3. Parse available slots from quota data
4. Generate subject: `"03 July (45 left): Amarnath Yatra Registration Portal is OPEN!"`
5. Send to recipients list (supports multiple recipients)

**Email Formatting:**
```
Plain Text:
───────────
Amarnath Yatra Registration Portal is OPEN!
Route: Pahalgam
Dates with quota > 0:

Date              Quota / Availability
─────────────────────────────────────────
03 July 2026      45 left
04 July 2026      23 left

HTML (with color):
─────────────────
[Table with green rows showing available dates]
[Green: Available, Red: Full]
```

### 💬 WhatsApp (Twilio)

**Flow:**
1. Authenticate with Twilio Account SID & Auth Token
2. Build message body with emoji formatting
3. Rate limit check: Only send if >4 hours since last notification
4. Send via Twilio REST API

**Message Format:**
```
🚨 Amarnath Yatra Registration Portal is OPEN!
Route: Pahalgam
Dates with quota > 0:

📅 03 July 2026: 45 left
📅 04 July 2026: 23 left

Register here: https://jksasb.nic.in/onlineservices/register.aspx
```

### 🔵 Microsoft Teams (Optional)

**Setup:** Outlook Mail Rule
```
Rule: Subject contains "Amarnath Yatra Registration Portal is OPEN!"
Action: Forward to Teams channel email address
```
- No code integration needed (email forwarding via Outlook)
- Keeps sensitive data within organization

---

## Quota Change Detection

**Smart Logic to Avoid Notification Spam:**

```python
# Track previous quota for each date
previous_quota_data = {}

# After checking quota:
for date, quota_str in quota_data:
    current_quota = extract_number(quota_str)  # e.g., 45
    
    if date not in previous_quota_data:
        # First time seeing this date
        quota_changed = True
    elif previous_quota_data[date] != current_quota:
        # Quota number actually changed
        quota_changed = True
    else:
        # Same quota as before
        quota_changed = False

# Only send email if ANY date's quota changed
if quota_changed:
    send_email(cfg, quota_data)
    previous_quota_data = current_quota_dict  # Remember new values
```

**WhatsApp Rate Limiting:**

```python
last_whatsapp_notification_time = None
whatsapp_notification_interval = 4 * 3600  # 4 hours

if last_whatsapp_notification_time is None:
    send_whatsapp()  # First time
    last_whatsapp_notification_time = now()
elif (now - last_whatsapp_notification_time) >= 4_hours:
    send_whatsapp()  # Enough time has passed
    last_whatsapp_notification_time = now()
else:
    # Don't send yet, log time until next possible send
    log(f"Next WhatsApp in {remaining_time} hours")
```

---

## Configuration Management

### config.ini Structure

```ini
[email]
    sender_email          → Gmail account
    sender_password       → App Password (not real password)
    recipient_email       → Primary recipient
    recipient_email2      → Secondary recipient (optional)
    subject               → Email subject line

[twilio]
    account_sid          → Twilio account ID
    auth_token           → Twilio authentication token
    whatsapp_from        → Sender WhatsApp number
    whatsapp_to          → Recipient WhatsApp number
    whatsapp_to2         → Secondary recipient (optional)

[polling]
    interval_seconds     → Delay between checks (30s recommended)
    max_retries          → Max attempts (0 = unlimited)

[network]
    https_proxy          → Corporate proxy URL
    page_load_timeout    → HTTP timeout (30s default)
    proxy_user           → Proxy username

[teams]
    channel_email        → Teams channel email (for forwarding)
```

### Environment Variable Injection

For production, credentials can come from environment:
```bash
export GMAIL_PASSWORD="your_app_password"
export TWILIO_ACCOUNT_SID="your_sid"
export TWILIO_AUTH_TOKEN="your_token"
```

---

## Error Handling Strategy

### Network Errors
```python
try:
    resp = session.get(url, timeout=30)
    resp.raise_for_status()
except requests.RequestException as e:
    log.error("Failed to fetch: %s", e)
    return []  # Return empty results, continue polling
```

### Email Failures
```python
try:
    server.sendmail(sender, recipient, msg.as_string())
except smtplib.SMTPException:
    log.exception("Email failed")
    # Continue polling - transient email issues shouldn't stop monitoring
```

### Twilio Failures
```python
try:
    message = client.messages.create(...)
except Exception as e:
    log.exception("WhatsApp failed: %s", e)
    # Continue polling - notification failure isn't fatal
```

---

## Logging Architecture

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)-8s %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

# Suppress noisy Twilio logs
logging.getLogger('twilio').setLevel(logging.WARNING)
```

**Log Levels Used:**
- `INFO` - Normal operations, state changes
- `WARNING` - Configuration issues, skipped actions
- `ERROR` - Network/API failures
- `EXCEPTION` - Caught exceptions with stack trace

---

## Performance Considerations

| Aspect | Details |
|--------|---------|
| **Poll Frequency** | Configurable (default 30 seconds) |
| **HTTP Timeout** | 30 seconds per request |
| **Memory Usage** | ~50-100 MB (static) |
| **Network Bandwidth** | ~10-20 KB per poll cycle |
| **CPU Usage** | Minimal (mostly I/O waiting) |
| **Long-running** | Can run indefinitely (no memory leaks) |

---

## Security Considerations

⚠️ **Credentials in config.ini**

**Risks:**
- Config file readable by anyone with file access
- Credentials stored in plain text

**Mitigation:**
```bash
# Restrict file permissions
chmod 600 config.ini

# Use environment variables
export GMAIL_PASSWORD="..."

# Use OS credential stores (future enhancement)
```

⚠️ **Debug HTML Files**

- `debug_page.html` may contain sensitive form data
- Automatically saved but should be .gitignore'd

⚠️ **Logging Output**

- Logs may contain URLs with session tokens
- Avoid logging sensitive parameters

---

## Scalability

### Single Machine
- ✅ Works perfectly for personal use
- ✅ Low resource consumption
- ✅ Can run on Raspberry Pi, cloud VM, or laptop

### Multiple Instances
- ⚠️ Each instance independently monitors
- ✅ Can add load balancer if needed
- ⚠️ Risk of duplicate notifications (use database to deduplicate)

### Database Enhancement (Future)
```python
# Track notification history
CREATE TABLE notifications (
    id INT PRIMARY KEY,
    date_checked TIMESTAMP,
    quota_available BOOLEAN,
    notification_sent BOOLEAN,
    email_recipients TEXT
);
```

---

## Extension Points

### Adding New Notification Channels
```python
def send_slack(cfg, quota_data):
    """Add Slack integration"""
    pass

def send_discord(cfg, quota_data):
    """Add Discord integration"""
    pass
```

### Adding Data Persistence
```python
# Store quota history for analytics
db = sqlite3.connect('history.db')
db.execute("INSERT INTO quota_log VALUES (...)")
```

### Adding Dashboard
```python
# Flask web interface to view:
# - Current quota status
# - Historical trends
# - Notification history
```

---

## Testing Strategy

### Unit Tests
```python
def test_extract_quota():
    html = '<span id="ctl00_bodyPH_lblquota">45 left</span>'
    quota = extract_quota(html)
    assert quota == "45 left"

def test_email_formatting():
    quota_data = [("03 July", "45 left")]
    email = format_email(quota_data)
    assert "45 left" in email
```

### Integration Tests
```python
def test_full_cycle(mock_portal, mock_email):
    """Test polling → detection → notification"""
    main()
    assert mock_email.called
```

### Manual Testing
```bash
# Check quota once
python check_quota.py

# Run monitor with test config
python yatra_registration_monitor.py
```

---

## Deployment

### Docker Containerization
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "yatra_registration_monitor.py"]
```

### Systemd Service (Linux)
```ini
[Unit]
Description=Amarnath Yatra Registration Monitor
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/yatra-agent/yatra_registration_monitor.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Cron Job (Alternative)
```bash
# Check every 5 minutes
*/5 * * * * cd /opt/yatra-agent && python check_quota.py >> yatra.log 2>&1
```

---

## Monitoring & Alerting

### Health Checks
```bash
# Is the process still running?
ps aux | grep yatra_registration_monitor.py

# Check recent logs
tail -f yatra.log | grep "ERROR"

# Verify last check time
grep "Attempt" yatra.log | tail -1
```

### Dead Letter Alerts
- If no checks for >1 hour → Process may have crashed
- If emails fail repeatedly → Config issue
- If quota parsing fails → Portal HTML structure changed

---

## Future Enhancements

1. **Machine Learning** - Predict portal opening times
2. **Historical Analytics** - Track quota patterns over time
3. **Mobile App** - Native mobile notifications
4. **Web Dashboard** - Real-time status visualization
5. **SMS Integration** - Non-WhatsApp SMS
6. **Database Backend** - Persistent history and deduplication
7. **Kubernetes Deployment** - Scale across multiple nodes

---

## References

- [ASP.NET ViewState](https://docs.microsoft.com/en-us/previous-versions/aspnet/f7mky69k(v=vs.100))
- [Requests Documentation](https://docs.python-requests.org/)
- [Twilio Python SDK](https://www.twilio.com/docs/python/install)
- [Gmail SMTP Setup](https://support.google.com/accounts/answer/185833)

