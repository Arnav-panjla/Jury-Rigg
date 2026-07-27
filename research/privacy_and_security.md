# Privacy & Security Framework

## Privacy Principles

### 1. Zero Cloud Dependency for Personal Data
- All user data, reminders, and personal context stays on the Raspberry Pi
- No telemetry, analytics, or error reporting to external services
- User is in complete control of their data

### 2. Controlled External Access
| Data | Destination | Frequency | Control |
|------|-------------|-----------|---------|
| Calendar events | Google Calendar API | 1x daily (scheduled) | User can disable anytime |
| Weather (optional) | OpenWeatherMap or similar | On-demand only | User triggers explicitly |
| News (optional) | RSS feeds or news API | On-demand only | User configurable |
| Everything else | None | N/A | Completely local |

### 3. User Ownership
- User can export all data anytime (JSON dump)
- User can delete all data with one command
- No proprietary formats; plain SQLite + JSON

---

## Data Inventory

### On-Device (Always Local)

```
/home/user/.jury-rigg/
├── tasks.db                    # SQLite: tasks, reminders, calendar cache
├── config.json                 # User settings, preferences
├── oauth_tokens/               # Google Calendar token (encrypted recommended)
│   └── google_calendar.token
└── logs/                       # Assistant logs (optional, local debug)
    └── assistant.log
```

### In Transit (Encrypted)

| Connection | Protocol | Purpose | Encryption |
|-----------|----------|---------|-----------|
| WiFi (local) | HTTP/MQTT | Home automation | TLS optional (local only) |
| Google Calendar API | HTTPS | Calendar sync | TLS (Google) |
| Weather API (optional) | HTTPS | Data fetch | TLS (API provider) |

### Never Stored Remotely

- ❌ Voice transcripts (processed locally by Whisper)
- ❌ User preferences or behavior logs
- ❌ Home automation events or device states
- ❌ Personal task descriptions

---

## Security Measures

### 1. Voice Processing (Whisper)

**Threat**: Raw audio data exposure

**Mitigation**:
- Whisper runs locally on Pi (model runs in RAM, not sent anywhere)
- Audio only stays in memory during processing
- No cloud API calls for speech-to-text
- User controls mic on/off (physical or software)

**Implementation**:
```python
import whisper

# Load model once (on startup)
model = whisper.load_model("base")  # ~1GB, runs locally

def transcribe_audio(audio_path):
    # Entire operation is local
    result = model.transcribe(audio_path)
    return result["text"]
    # Audio is not stored, not sent anywhere
```

### 2. Google Calendar Token Storage

**Threat**: OAuth token theft → attacker reads calendar

**Mitigation**:
```
# Store token with restricted file permissions
chmod 600 ~/.jury-rigg/oauth_tokens/google_calendar.token

# Optional: Encrypt token on disk (AES-256)
# Key stored in environment variable (requires admin access to Pi)
```

**Best Practice**:
- Use OAuth scope: `calendar.readonly` (read-only, not write)
- Token expires: Google's standard (~3600 sec, refreshed silently)
- User can revoke anytime: Delete local token → sync stops immediately

### 3. Home Automation (MQTT) Security

**Threat**: Attacker on local network sends malicious MQTT commands

**Mitigation**:

Option A: Local-Network Only (Recommended)
```
- Mosquitto only listens on 127.0.0.1 or 192.168.1.x (home WiFi)
- No port forwarding to internet
- No authentication required (trusted devices only)
```

Option B: Enhanced Security (Optional)
```
- Mosquitto with username/password (in mosquitto.conf)
- TLS certificates for MQTT (self-signed on Pi)
- Whitelist ESP32 device IDs (validate payload signature)
```

**Payload Validation**:
```python
def validate_automation_command(mistral_output):
    # Ensure Mistral only sends known device topics
    allowed_topics = {
        "/home/lights/*/set",
        "/home/climate/*/set",
        "/home/appliances/*/set"
    }
    
    topic = f"/home/{mistral_output['device_type']}/{mistral_output['device_location']}/set"
    
    # Reject if not in whitelist pattern
    if not any(fnmatch.fnmatch(topic, allowed) for allowed in allowed_topics):
        raise SecurityError(f"Unauthorized topic: {topic}")
    
    return True
```

### 4. Mistral Model Safety

**Threat**: Model generates harmful commands or reveals sensitive data in prompts

**Mitigation**:

**Input Filtering**:
```python
# Block certain words in prompts to prevent injection attacks
blocked_keywords = ["execute:", "sudo", "rm -rf", "*.token", "password"]

def sanitize_user_input(text):
    for keyword in blocked_keywords:
        if keyword.lower() in text.lower():
            raise ValueError(f"Potentially harmful input: {keyword}")
    return text
```

**Output Validation**:
```python
def validate_model_output(output):
    # Mistral outputs JSON (structured)
    # Validate schema before execution
    
    required_fields = ["intent", "device_type", "action"]
    for field in required_fields:
        if field not in output:
            raise ValueError(f"Missing required field: {field}")
    
    # Ensure confidence is set
    if output.get("confidence", 0) < 0.6:
        return {"needs_confirmation": True, "output": output}
    
    return output
```

**Command Whitelisting** (executed by task manager):
```python
SAFE_AUTOMATIONS = {
    "control_device": ["lights", "climate", "appliances"],
    "create_reminder": ["task", "alarm"],
    "query_calendar": ["events", "schedule"],
}

def is_safe_automation(intent, category):
    if intent not in SAFE_AUTOMATIONS:
        return False
    return category in SAFE_AUTOMATIONS[intent]
```

### 5. Local Network Segmentation

**Optional but Recommended**:
- Jury-Rigg (Pi) on main WiFi: Can access internet for calendar/weather
- ESP32 devices on separate SSID or guest network
- MQTT traffic never leaves local network

---

## Data Retention & Deletion

### User-Initiated Deletion

```bash
# Delete all tasks and reminders
jury-rigg --delete-all-tasks

# Delete calendar cache
jury-rigg --delete-calendar-cache

# Reset to factory default (delete everything except config)
jury-rigg --factory-reset

# Export all data (before deletion)
jury-rigg --export-data > my_data_backup.json
```

### Automatic Cleanup

| Data | Retention | Reason |
|------|-----------|--------|
| Completed tasks | 30 days | For history, then deleted |
| Calendar cache | 90 days | Events older than 90 days purged |
| Logs | 7 days | Debug only, not personal data |
| Snoozed reminders | Until acknowledged | User may need to re-enable |

### Implementation
```sql
-- SQLite trigger: Auto-delete completed tasks after 30 days
CREATE TRIGGER delete_old_tasks
AFTER UPDATE ON tasks
WHEN NEW.status = 'completed'
BEGIN
  DELETE FROM tasks
  WHERE status = 'completed' 
    AND datetime(updated_at) < datetime('now', '-30 days');
END;
```

---

## Transparency & User Control

### What User Can Access

```bash
# View all active tasks
jury-rigg --list-tasks

# View calendar cache
sqlite3 ~/.jury-rigg/tasks.db "SELECT * FROM calendar_cache;"

# View all stored settings
jury-rigg --show-config

# Check what external APIs are configured
jury-rigg --show-external-integrations
```

### What User Can Disable

```bash
# Disable calendar sync
jury-rigg --disable-calendar

# Disable home automation (MQTT)
jury-rigg --disable-automation

# Disable logging
jury-rigg --log-level=error  # Suppress debug logs

# Disable external data fetches (weather, news, etc.)
jury-rigg --offline-mode
```

---

## Incident Response

### If Pi is Stolen

1. User logs into Google Account
2. Revokes OAuth token via Google Account > Security
3. All Jury-Rigg calendar access stops immediately
4. Local tasks cannot be accessed (no internet connection on stolen Pi)
5. Optional: Remote wipe via home network (if accessible)

### If Home Network is Compromised

1. Attacker gains MQTT access → can send home automation commands
2. **Mitigation**: 
   - Add MQTT authentication (username/password)
   - Implement command rate-limiting
   - User can disable MQTT: `jury-rigg --disable-automation`

### If Google Calendar Token is Exposed

1. User revokes access immediately (no action needed on Pi)
2. Token is read-only (attacker can only read calendar, not modify)
3. New token auto-fetches on next sync

---

## Compliance Notes

### GDPR (EU Privacy Regulation)
- ✅ User owns all data
- ✅ User can request all data export
- ✅ User can request full deletion
- ✅ No data shared with third parties

### CCPA (California Privacy Regulation)
- ✅ User can see what data is collected (local DB)
- ✅ User can delete data anytime
- ✅ No personal information sold or shared

### General Privacy Best Practices
- ✅ Minimal data collection (only what user inputs)
- ✅ User consent (user enables calendar sync)
- ✅ Transparent processing (all code is visible)
- ✅ User control (can disable any feature)

---

## Security Checklist (For Implementation)

- [ ] Store OAuth tokens with `chmod 600` permissions
- [ ] Implement input sanitization for user commands
- [ ] Validate all Mistral outputs before execution
- [ ] Whitelist allowed MQTT topics and automations
- [ ] Log all home automation actions (for audit trail)
- [ ] Implement automatic token expiration handling
- [ ] Test network isolation (home automation on separate SSID optional)
- [ ] Document all external API calls
- [ ] Implement data export and deletion tools
- [ ] Add user consent prompts for external integrations
- [ ] Set up regular automated backups of SQLite DB
- [ ] Test Pi security (SSH key auth, firewall if needed)

