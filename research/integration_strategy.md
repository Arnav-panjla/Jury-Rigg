# Integration Strategy: Google Calendar & Home Automation

## Google Calendar Integration

### OAuth 2.0 Setup (One-Time)

**Flow**:
1. First-time user runs: `jury-rigg --setup-calendar`
2. Browser opens → user authorizes Jury-Rigg on Google Account
3. Refresh token saved locally (only file, never transmitted)
4. Future syncs use stored token

**Security**:
- Token stored in home directory with restricted permissions (`chmod 600`)
- Token scope limited to calendar read-only
- No token ever sent to cloud (Google API only)
- Token revoked via user deleting local file

### Sync Pattern: Daily Cache Update

**Option A: Scheduled Sync (Recommended)**
```python
# Every day at 6:00 AM (or on user command)
sync_google_calendar()
  └─ Fetch events from Google (next 90 days)
  └─ Cache in SQLite `calendar_cache` table
  └─ Notify user of changes
```

**Option B: On-Demand**
```python
# When user asks "What's my schedule?"
User: "What do I have today?"
  ↓
Mistral detects calendar query intent
  ↓
If cache stale (>12 hours):
    sync_google_calendar()
  ↓
Query local cache
  ↓
Respond
```

**Recommended**: Hybrid — scheduled background sync + on-demand refresh if stale.

### Data Model: Calendar Cache

```sql
CREATE TABLE calendar_cache (
    event_id TEXT PRIMARY KEY,
    title TEXT,
    description TEXT,
    start_time DATETIME,
    end_time DATETIME,
    location TEXT,
    attendees TEXT,          -- JSON array stored as string
    last_synced DATETIME,
    synced_at DATETIME
);
```

### Example: Query User Schedule

```python
# User: "What's my schedule next Monday?"
mistral_output = {
    "intent": "query_calendar",
    "date": "next Monday",
    "filter": "all"
}

# Scheduler logic
events = query_calendar_cache(date="next Monday")
summary = format_for_speech(events)
speak(summary)
```

### Privacy Guarantees

✅ **Never sync changes back to Google**
- Local database is write-only (from user perspective)
- Calendar queries are read-only
- Changes to reminders stay in Jury-Rigg's local DB

✅ **No calendar data leaves the Pi**
- API token is local-only
- All parsing happens locally
- No external logging or telemetry

✅ **User can revoke at any time**
- Delete local token file → calendar sync stops
- Delete `calendar_cache` table → clean slate
- No persistent relationship with Google

---

## Home Automation: ESP32 Bridge

### Architecture: Local MQTT Network

```
┌─────────────────────────────────────────────┐
│        Jury-Rigg (Raspberry Pi)             │
│                                              │
│  ┌─────────────────────────────────────┐   │
│  │ Mistral 7B                          │   │
│  │ Parses: "Set living room temp to 72"│   │
│  │ Output: {device: "thermostat", ...} │   │
│  └────────────┬────────────────────────┘   │
│               │                             │
│  ┌────────────▼────────────────────────┐   │
│  │ MQTT Client (paho-mqtt)             │   │
│  │ Publishes: /home/thermostat/set     │   │
│  │ Payload: {"temperature": 72}        │   │
│  └────────────┬────────────────────────┘   │
│               │                             │
└───────────────┼─────────────────────────────┘
                │
                │ WiFi, Local Network
                │ (192.168.1.x)
                │
    ┌───────────┼──────────────┐
    │           │              │
┌───▼──┐  ┌────▼────┐  ┌─────▼──┐
│ESP32 │  │ ESP32   │  │ ESP32   │
│ Light│  │Thermostat│ │  Other  │
│Bridge│  │ Bridge   │  │ Device  │
└──────┘  └─────────┘  └─────────┘
    │          │           │
    ↓          ↓           ↓
Smart Bulbs  AC/Heater  Plugs, etc.
(Zigbee,      (WiFi)
WiFi, BLE)
```

### MQTT Topic Structure

```
/home/
  ├─ lights/
  │  ├─ living_room/
  │  │  ├─ set         (command: {"state": "on/off", "brightness": 0-100})
  │  │  └─ status      (feedback: {"state": "on/off", "brightness": 50})
  │  ├─ bedroom/
  │  │  ├─ set
  │  │  └─ status
  │  └─ kitchen/
  │     ├─ set
  │     └─ status
  │
  ├─ climate/
  │  ├─ thermostat/
  │  │  ├─ set         (command: {"temperature": 72, "mode": "heat/cool"})
  │  │  └─ status      (feedback: {"temperature": 70, "humidity": 45})
  │
  ├─ appliances/
  │  ├─ coffee_maker/
  │  │  ├─ set         (command: {"power": "on/off"})
  │  │  └─ status
  │
  └─ sensors/
     ├─ motion/
     │  └─ living_room (payload: {"motion": true, "timestamp": ...})
     └─ door/
        ├─ front       (payload: {"open": true})
        └─ garage
```

### Ollama Output Format for Automation

**Mistral processes user command → structured output**:

```json
{
  "intent": "control_device",
  "device_type": "lights",
  "device_location": "living_room",
  "action": "set",
  "parameters": {
    "state": "off",
    "brightness": null
  },
  "confidence": 0.95,
  "natural_response": "I'm turning off the living room lights"
}
```

**Scheduler validates & publishes**:

```python
def execute_automation(output):
    # Validate confidence > 0.8 and device exists
    if output["confidence"] < 0.8:
        confirm_with_user()  # Ask before acting
    
    topic = f"/home/{output['device_type']}/{output['device_location']}/set"
    payload = json.dumps(output["parameters"])
    mqtt_client.publish(topic, payload)
    
    # Speak confirmation
    speak(output["natural_response"])
```

### Example Interactions

**Scenario 1: Simple Command**
```
User: "Turn off the lights"
  ↓
Mistral: {device: "lights", location: "living_room", action: "off", confidence: 0.98}
  ↓
MQTT: Publish /home/lights/living_room/set {"state": "off"}
  ↓
ESP32 (lights): Receives, toggles smart bulb
  ↓
Response: "Living room lights turned off"
```

**Scenario 2: Ambiguous Command**
```
User: "Turn off the lights"  # (3 rooms with lights)
  ↓
Mistral: confidence: 0.65  # Too low, ambiguous
  ↓
Clarify: "Which room? Living room, bedroom, or kitchen?"
  ↓
User: "Bedroom"
  ↓
MQTT: Publish /home/lights/bedroom/set {"state": "off"}
```

**Scenario 3: Automation Routine**
```
User: "Good night" (custom trigger)
  ↓
Mistral: Recognizes goodnight routine
  ↓
Execute sequence:
  1. Publish /home/lights/bedroom/set {"state": "off", "brightness": 0}
  2. Publish /home/lights/living_room/set {"state": "off"}
  3. Publish /home/climate/thermostat/set {"temperature": 68, "mode": "night"}
  4. Set reminder: "Wake-up alarm scheduled for 7am"
  ↓
Response: "Good night! I've set everything for sleep."
```

### ESP32 Implementation Notes

**Firmware (ESP32 side)**:
- Arduino or MicroPython
- MQTT library (async WiFi connection)
- Device-specific drivers (e.g., GPIO for relay, I2C for sensor)
- Fail-safe: Hard-coded local behavior if MQTT is unavailable

**Example (Pseudo-code, Arduino)**:
```cpp
#include <WiFi.h>
#include <PubSubClient.h>

WiFiClient espClient;
PubSubClient client(espClient);

void callback(char* topic, byte* payload, unsigned int length) {
    // Parse /home/lights/living_room/set
    // Extract JSON: {"state": "off", "brightness": 50}
    // Control GPIO pin
    digitalWrite(LIGHT_PIN, LOW);
}

void setup() {
    client.setServer("192.168.1.100", 1883);  // Pi's IP
    client.setCallback(callback);
    client.subscribe("/home/lights/living_room/set");
}
```

### MQTT Broker Setup (Mosquitto on Pi)

```bash
# Installation (on Raspberry Pi)
sudo apt install mosquitto mosquitto-clients

# Start on boot
sudo systemctl enable mosquitto
sudo systemctl start mosquitto

# Check status
sudo systemctl status mosquitto
```

**Config** (`/etc/mosquitto/mosquitto.conf`):
```
listener 1883
protocol mqtt

# For local network only, no authentication
allow_anonymous true
max_connections -1
```

### Security Considerations

⚠️ **Local Network Only**:
- MQTT broker only listens on local network (`127.0.0.1` or `192.168.1.x`)
- No port forwarding to the internet
- No authentication required (trusted local devices only)

⚠️ **Device Validation**:
- Mistral only publishes to known topics
- Unknown device requests are flagged
- User must confirm before executing on new devices

⚠️ **Fallback Behavior**:
- ESP32 devices have hard-coded defaults
- If Jury-Rigg crashes, devices remain operational
- Manual override always available on physical device

---

## Data Flow: End-to-End

### Full Example: Morning Routine

```
6:30 AM: Alarm triggered (APScheduler)
  ↓
pyttsx3: "Good morning! It's 6:30."
  ↓
Calendar sync: Fetch today's events
  ↓
Mistral generates summary: "You have a 9am standup, 2pm meeting, 5pm client call"
  ↓
pyttsx3 speaks events
  ↓
User: "Set bedroom temperature to 72"
  ↓
Whisper: Transcribe
  ↓
Mistral: Parse → {device: "thermostat", room: "bedroom", temp: 72}
  ↓
MQTT publish: /home/climate/bedroom/set {"temperature": 72}
  ↓
ESP32 (bedroom thermostat): Adjust temperature
  ↓
pyttsx3: "Bedroom temperature set to 72 degrees"
  ↓
User: "Create a reminder to call mom at 10am"
  ↓
Mistral: Parse reminder
  ↓
SQLite: INSERT into tasks
  ↓
APScheduler: Schedule for 10am
  ↓
pyttsx3: "Reminder set for 10am"
```

---

## Testing & Validation (For Implementation)

### Unit Tests
- [ ] Google Calendar sync (mock API)
- [ ] MQTT publish/subscribe
- [ ] Mistral output parsing
- [ ] Calendar cache queries

### Integration Tests
- [ ] End-to-end voice command → automation
- [ ] Calendar query with stale cache
- [ ] Ambiguous device command (user confirmation)
- [ ] Network outage → graceful degradation

### System Tests
- [ ] 24-hour uptime with home automation
- [ ] Voice interface responsiveness (< 5 sec)
- [ ] Calendar sync without network lag
- [ ] Battery/UPS fail-over

