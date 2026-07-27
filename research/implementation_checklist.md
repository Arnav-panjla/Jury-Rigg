# Implementation Checklist & Dependencies

This document outlines what's needed before implementation can begin in the separate repository.

## Pre-Build Research (✅ COMPLETED)

- [x] Hardware analysis and selection (Raspberry Pi 5, 8GB)
- [x] Model comparison and selection (Mistral 7B via Ollama)
- [x] Architecture design (voice → LLM → task manager → automation)
- [x] Google Calendar integration strategy (OAuth, local cache)
- [x] Home automation (MQTT, ESP32 bridge)
- [x] Privacy and security framework
- [x] Data models (SQLite schema)
- [x] Technology stack confirmation

## Software Stack (Ready for Implementation)

### Required Libraries & Tools

**Python Environment**:
- Python 3.9+ (available on Raspberry Pi OS)
- pip package manager

**Core Dependencies**:
```bash
ollama                  # LLM runtime (binary, not pip)
whisper                 # Speech-to-text (pip)
pyttsx3                 # Text-to-speech (pip)
apscheduler             # Task scheduling (pip)
paho-mqtt               # MQTT client (pip)
google-auth-oauthlib    # Google OAuth (pip)
google-api-python-client # Google Calendar API (pip)
sqlite3                 # Bundled with Python
```

**Optional Tools**:
```bash
mosquitto               # MQTT broker (apt on Pi OS)
ffmpeg                  # Audio processing (apt)
```

## Hardware BOM (For Reference)

| Item | Est. Cost | Status |
|------|-----------|--------|
| Raspberry Pi 5 (8GB) | $80 | Decision made |
| Power supply (27W) | $15 | Standard Pi accessory |
| microSD 64GB (U3) | $12 | Standard |
| Case + cooling | $15 | Optional but recommended |
| Quality USB mic | $30-50 | For voice input |
| USB speaker or audio jack | $15-30 | For output |
| Optional: USB SSD (256GB) | $30 | For extended storage |

**Total (minimal setup)**: ~$122

## Implementation Phases (Roadmap for Next Repo)

### Phase 1: Foundation (Week 1-2)
- [ ] Ollama setup on Pi, Mistral model loaded
- [ ] Python environment with core libraries
- [ ] Basic voice I/O (Whisper + pyttsx3)
- [ ] Simple CLI interface for testing
- [ ] First LLM call successful

**Output**: User can speak, hear back acknowledgment

### Phase 2: Task Management (Week 2-3)
- [ ] SQLite DB schema created
- [ ] APScheduler integrated
- [ ] Task create/list/complete operations
- [ ] Reminders trigger on schedule
- [ ] Voice announcements of reminders

**Output**: User can set reminders and they trigger at scheduled time

### Phase 3: Automation (Week 3-4)
- [ ] MQTT client integrated
- [ ] Mistral output parsing for home automation
- [ ] Simple device commands (lights, temperature)
- [ ] ESP32 bridge documentation

**Output**: User can control home devices via voice

### Phase 4: Calendar Integration (Week 4-5)
- [ ] Google OAuth setup flow
- [ ] Calendar sync logic (daily fetch)
- [ ] Local caching strategy
- [ ] Calendar query responses

**Output**: User can ask "What's my schedule?" and hear events

### Phase 5: Polish & Testing (Week 5-6)
- [ ] Error handling and edge cases
- [ ] Performance optimization
- [ ] Security validation
- [ ] Uptime testing (24-48 hours)
- [ ] Documentation for users

**Output**: Release-ready, stable system

## Testing Strategy

### Unit Tests
- [ ] Model output parsing (JSON validation)
- [ ] Calendar cache queries
- [ ] MQTT topic validation
- [ ] Input sanitization

### Integration Tests
- [ ] End-to-end voice command → automation
- [ ] Calendar sync doesn't break on network glitch
- [ ] Multiple simultaneous reminders
- [ ] Mistral fallback if MQTT unavailable

### System Tests
- [ ] 24-hour uptime test
- [ ] Voice latency benchmark
- [ ] Memory usage under load
- [ ] CPU usage patterns

## Configuration Files (For Implementation)

### `config.yaml` (User Settings)

```yaml
hardware:
  device: "raspberry_pi_5"
  ram_gb: 8
  
assistant:
  name: "Jury"
  voice: "default"  # pyttsx3 voice
  language: "en-US"
  
ollama:
  model: "mistral"
  api_endpoint: "http://localhost:11434"
  max_tokens: 500
  temperature: 0.7
  
audio:
  input_device: "default"
  output_device: "default"
  sample_rate: 16000
  
integrations:
  google_calendar:
    enabled: true
    sync_hour: 6  # Daily at 6am
    read_only: true
  
  home_automation:
    enabled: true
    mqtt_broker: "localhost"
    mqtt_port: 1883
  
storage:
  db_path: "~/.jury-rigg/tasks.db"
  log_path: "~/.jury-rigg/logs/assistant.log"
  
privacy:
  offline_mode: false
  collect_logs: true
  external_data_fetch: true
```

## Known Gotchas to Avoid

1. **Ollama cold start**: Model loads on first call (~2 min), then fast. Consider daemon mode.
2. **Audio input quality**: Cheap mics pick up background noise. Invest in quality USB mic.
3. **MQTT QoS**: Ensure devices reconnect if broker restarts.
4. **Calendar API throttling**: Google limits requests; implement caching strictly.
5. **SQLite locks**: Concurrent writes can cause issues; use WAL mode or task queue.
6. **Pi power**: USB power fluctuations can cause crashes; use quality PSU.

## Success Criteria

When the implementation is ready to use:

- [ ] User can create reminders by voice
- [ ] Reminders trigger and speak at scheduled time
- [ ] User can query calendar ("What's today's schedule?")
- [ ] User can control home devices by voice
- [ ] System runs stably for 24+ hours without restart
- [ ] Voice latency < 5 seconds (transcription + LLM + response)
- [ ] All personal data stays local (verified with network sniffer)
- [ ] Google Calendar can be disabled without breaking system
- [ ] System recovers gracefully from network outages

## Handoff Notes for Implementation Team

1. **Start with Phase 1**: Get Ollama running first. Everything else depends on reliable LLM access.

2. **Test on real Pi 5, not laptop**: Performance characteristics differ significantly.

3. **Audio is critical**: Spend time on this in Phase 1. Bad mic → bad UX.

4. **Security is not optional**: Implement input validation and output whitelisting from day 1, not as an afterthought.

5. **Logging is your friend**: Enable detailed logs in early phases. Will save hours of debugging.

6. **Test offline scenarios**: MQTT broker crash, network down, Google API unreachable. Graceful degradation matters.

7. **Privacy first**: No external APIs until user explicitly enables. Err on the side of local processing.

8. **Documentation**: As you build, document any deviations from this research. Future Claude sessions depend on it.

