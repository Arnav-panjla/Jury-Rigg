# Architecture Decisions & Design Patterns

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Jury-Rigg Assistant                   │
│                   (Raspberry Pi 5, 8GB)                  │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐              ┌──────────────────┐     │
│  │ Voice I/O    │              │   CLI Interface  │     │
│  │ (Microphone/ │              │  (Terminal cmds) │     │
│  │  Speaker)    │              │                  │     │
│  └────────┬─────┘              └────────┬─────────┘     │
│           │                             │                │
│           └──────────────┬──────────────┘                │
│                          │                                │
│           ┌──────────────▼──────────────┐                │
│           │     Whisper + pyttsx3       │                │
│           │  (Speech-to-Text, Text-to-  │                │
│           │  Speech, Local)              │                │
│           └──────────────┬───────────────┘               │
│                          │                                │
│           ┌──────────────▼──────────────┐                │
│           │  Mistral 7B via Ollama      │                │
│           │   (Task Understanding)      │                │
│           └──────────┬──────┬───────────┘               │
│                      │      │                            │
│         ┌────────────┘      └─────────────┐             │
│         │                                  │              │
│  ┌──────▼───────┐            ┌────────────▼────┐        │
│  │ Task Manager │            │ Local Database  │        │
│  │ (APScheduler)│            │  (SQLite)       │        │
│  └──────┬───────┘            └────────┬────────┘        │
│         │                             │                   │
│    ┌────┴─────┬──────────────────┬───┴────┐             │
│    │           │                 │        │              │
│  ┌─▼─┐   ┌────▼────┐   ┌───────▼──┐   ┌─▼──────┐       │
│  │   │   │Calendar │   │ Reminders│   │ Config │       │
│  │...│   │ Cache   │   │ & Tasks  │   │ Files  │       │
│  └───┘   └─────────┘   └──────────┘   └────────┘       │
│                                                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Local Network (Home Automation)                 │   │
│  │  ┌────────────────────────────────────────────┐ │   │
│  │  │ ESP32 Bridge (HTTP/MQTT)                   │ │   │
│  │  │ → Lights, Temperature, Appliances, etc.   │ │   │
│  │  └────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────┘   │
│                                                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │  External (Fetch-On-Demand)                      │   │
│  │  ┌──────────────────────────────────────────┐   │   │
│  │  │ Google Calendar API (via OAuth, once daily)   │   │
│  │  │ → Cache locally, never upload back       │   │   │
│  │  └──────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────┘   │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Voice Interface (Whisper + pyttsx3)

**Speech-to-Text**:
- OpenAI Whisper (base model, ~1GB, runs locally)
- Latency: ~1-2 sec per 10 sec of audio
- No network dependency

**Text-to-Speech**:
- pyttsx3 (offline, open-source)
- Alternative: espeak-ng (lighter, more CPU efficient)
- Local, no API calls

**Why not cloud TTS?**
- Privacy: voice never leaves home
- Reliability: works offline
- Cost: free, no API limits
- Latency: acceptable (<1 sec synthesis)

### 2. Task Understanding (Mistral 7B via Ollama)

**Model Capabilities**:
- Parse natural language reminders ("remind me to water plants tomorrow at 3pm")
- Decompose complex requests into subtasks
- Suggest automation patterns
- Conversational context (remember past interactions)

**Integration Point**:
```
User speech → Whisper → Text → Mistral → Structured Output (JSON)
                                            ↓
                                    Task Scheduler
                                            ↓
                                    Stored in SQLite
```

**Ollama REST API** (`http://localhost:11434/api/generate`):
```json
{
  "model": "mistral",
  "prompt": "remind me to water plants tomorrow at 3pm",
  "stream": false
}
```

### 3. Task Manager (APScheduler)

**Responsibilities**:
- Store reminders/tasks in local SQLite DB
- Schedule recurring tasks (daily, weekly, at specific times)
- Trigger voice notifications
- Execute home automation actions

**Database Schema**:
```sql
CREATE TABLE tasks (
    id TEXT PRIMARY KEY,
    title TEXT,
    description TEXT,
    scheduled_time DATETIME,
    recurrence TEXT,  -- null, daily, weekly, monthly
    status TEXT,      -- pending, completed, snoozed
    created_at DATETIME,
    updated_at DATETIME
);

CREATE TABLE reminders (
    id TEXT PRIMARY KEY,
    task_id TEXT,
    title TEXT,
    message TEXT,
    scheduled_time DATETIME,
    acknowledged BOOLEAN,
    FOREIGN KEY(task_id) REFERENCES tasks(id)
);

CREATE TABLE calendar_cache (
    event_id TEXT PRIMARY KEY,
    title TEXT,
    start_time DATETIME,
    end_time DATETIME,
    description TEXT,
    synced_at DATETIME
);
```

### 4. Local Data Storage (SQLite + JSON)

**SQLite**: Tasks, reminders, recurring schedules
**JSON configs**: User preferences, home automation rules
**Calendar cache**: Google Calendar events (read-only, local)

**Privacy guarantee**: Zero upload back to any cloud service.

### 5. Google Calendar Integration

**Pattern: Fetch-Once, Cache-Local**

```
Daily sync (triggered by user or scheduler):
  1. User authorizes once with OAuth 2.0
  2. Token stored locally (never transmitted again)
  3. Fetch calendar events for next 30 days
  4. Cache in `calendar_cache` table
  5. Never sync changes back to Google
```

**Why read-only cache?**
- User edits reminders in Jury-Rigg, not Google Calendar
- Simplifies sync logic
- Prevents conflicting changes

**Implementation**:
```python
# Pseudo-code
oauth_token = load_cached_token()  # Local file
events = fetch_google_calendar(oauth_token)
for event in events:
    insert_calendar_cache(event)
```

### 6. Home Automation (ESP32 Bridge)

**Pattern: Local HTTP/MQTT, No Cloud**

```
User: "Set living room temperature to 72°F"
  ↓
Mistral: Parse → {"device": "thermostat", "action": "set", "value": 72}
  ↓
Local MQTT Broker (or HTTP) → ESP32 on home WiFi
  ↓
ESP32 → Smart device (Z-Wave, WiFi, BLE)
  ↓
Action executed
```

**Why MQTT over HTTP?**
- Publish-Subscribe pattern suits home automation
- Lighter on network, easier scaling (multiple devices)
- Standard in home automation community (Home Assistant, OpenHAB)

**Optional**: Mosquitto MQTT broker (lightweight, runs on Pi)

### 7. Command Execution Safety

**Whitelist Model**: Only allow predefined command categories

```python
ALLOWED_COMMANDS = {
    "file_read": ["cat", "head", "tail"],
    "scheduling": ["crontab", "at"],
    "automation": ["mqtt_publish"],
    "info": ["date", "uptime", "temperature"],
}

def execute_safe_command(cmd, category):
    if category not in ALLOWED_COMMANDS:
        raise PermissionError("Command category not allowed")
    # Sanitize and execute with subprocess.run(..., shell=False)
```

**Rationale**: LLM can suggest commands, but only safe ones execute.

---

## Data Flow Examples

### Example 1: Voice Reminder

```
User: "Remind me to call mom on Tuesday at 2pm"
  ↓
Whisper: Transcribe to text
  ↓
Mistral: Parse intent
  Output: {
    "action": "create_reminder",
    "title": "call mom",
    "time": "next Tuesday 14:00",
    "recurrence": null
  }
  ↓
APScheduler: Schedule task
  ↓
SQLite: INSERT into tasks
  ↓
pyttsx3: Speak confirmation "Reminder set for Tuesday at 2pm"
```

### Example 2: Calendar Query

```
User: "What's my schedule today?"
  ↓
Whisper: Transcribe
  ↓
Mistral: Recognize query intent
  ↓
Task Manager: Query calendar_cache for today's events
  ↓
Format results for speech
  ↓
pyttsx3: "You have three meetings: 9am standup, 2pm client call, 4pm review"
```

### Example 3: Home Automation

```
User: "Turn off the living room lights"
  ↓
Whisper: Transcribe
  ↓
Mistral: Parse → {"device": "lights", "room": "living_room", "action": "off"}
  ↓
MQTT: Publish to topic `/home/living_room/lights/set` with payload `{"state": "off"}`
  ↓
ESP32: Receives, controls smart bulb
  ↓
pyttsx3: "Living room lights turned off"
```

---

## Deployment Strategy

### On First Boot

1. **OS Setup**: Raspberry Pi OS Lite (minimal, ~500MB)
2. **Dependencies**: Python 3.9+, Ollama, system libraries
3. **Models Download**: Mistral 7B, Whisper (one-time, ~4GB)
4. **Configuration**: 
   - User sets up Google Calendar OAuth (one-time)
   - Configures home devices (ESP32 IPs/MQTT topics)
   - Personalizes voice assistant name/preferences

### On Startup

1. **Ollama**: Loads Mistral model into memory (~2 mins cold start)
2. **Task Scheduler**: Scans SQLite for pending tasks
3. **Voice Listener**: Begins monitoring microphone
4. **Optional**: Daily calendar sync (if scheduled)

### System Resilience

- **Model fails**: Fall back to CLI interface
- **Network down**: Reminders still work (local only)
- **Whisper unavailable**: Accept text input via CLI
- **Database corruption**: Load from backup (manual trigger)

---

## Development Roadmap (For Implementation Repo)

1. **Phase 1**: Core agent loop (Ollama + Whisper + pyttsx3)
2. **Phase 2**: SQLite task storage + APScheduler
3. **Phase 3**: Google Calendar sync
4. **Phase 4**: MQTT home automation bridge
5. **Phase 5**: Web dashboard (optional, Raspberry Pi is headless)
6. **Phase 6**: Advanced features (learning from corrections, NLU improvements)

---

## Technical Stack Summary

| Component | Technology | Reason |
|-----------|-----------|--------|
| **LLM** | Mistral 7B (Ollama) | Best balance of planning + speed on ARM |
| **Speech-to-Text** | Whisper (base) | Local, offline, 1-2 sec latency |
| **Text-to-Speech** | pyttsx3 | Lightweight, no external deps |
| **Task Scheduling** | APScheduler | Python native, cron-like syntax |
| **Database** | SQLite | Zero-setup, local file-based |
| **Home Automation** | MQTT (Mosquitto) | Standard, lightweight, pub-sub |
| **Calendar Integration** | Google Calendar API | OAuth, read-only cache |
| **OS** | Raspberry Pi OS (Lite) | Lightweight, Pi-optimized |
| **Language** | Python 3.9+ | Rich ecosystem, easy to modify |

---

## Known Constraints & Workarounds

| Issue | Workaround |
|-------|-----------|
| **Mistral cold start (~2 min)** | Daemon mode: Ollama runs always, instant API calls |
| **Audio quality issues** | Quality microphone ($30+) with USB interface |
| **WiFi reliability** | Use Ethernet adapter for calendar sync; voice uses local mic |
| **Power consumption** | UPS or battery backups for alarm clock robustness |
| **Model hallucination** | Validate outputs before storing in DB (e.g., confirm dates) |

