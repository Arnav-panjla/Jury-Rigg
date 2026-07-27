# CLAUDE.md — Jury-Rigg Research Repository

This repository is **research and theory only**. No implementation code yet.

## Repository Purpose
- Store research, architecture decisions, and design theory
- Document all decisions for handoff to implementation repo
- Save context and rationale for future Claude sessions

## Scope (MVP - Final)

✅ **In scope**:
- Daily task reminders
- Calendar event notifications (meetings, tests, deadlines)
- Natural language scheduling ("remind me in 2 hours", "every weekday")
- Task completion tracking and habit formation
- Conversational interaction (voice + CLI)
- Encouraging/supportive responses (like a roommate)
- Study planning suggestions

❌ **Out of scope** (Phase 2+):
- Home automation (no ESP32, MQTT, or device control)
- Multi-room deployment
- Weather, news, or external data
- Email integration
- Multi-user support
- Calendar write-back (read-only only)

## Key Decisions (Finalized)

### Hardware Recommendation: Raspberry Pi 5 (8GB)
**Why**: Necessary for Mistral 7B without performance degradation
- 8GB RAM: Mistral 7B (4-bit) = 2.8GB, leaves 1.2GB headroom for OS + tasks
- Pi 4 (2GB): Too constrained; only 3.5B models fit, weak reasoning
- Pi 4 (4GB): OOM risk under concurrent load (voice + LLM + MQTT)
- Pi 5 (8GB): $80 USD, stable inference at 5 tok/sec, recommended
- Single room: Stationary Pi, no multi-zone audio needed

### Model Selection: Mistral 7B (via Ollama)
**Why**: Best fit for task automation + planning on edge hardware
- **Speed**: ~5 tokens/sec on Pi 5 (acceptable for voice interface)
- **Reasoning**: Strong at planning, task decomposition, reminders
- **Size**: 7B params → 4-bit quantized = ~2.8GB on disk, ~1.8GB loaded in RAM
- **Alternatives considered**:
  - Llama 2 7B: Good but slower on ARM64
  - Phi-2 2.7B: Fast but weak on planning tasks
  - Qwen 7B: Multilingual but overkill for personal assistant
  - Ollama framework: Handles quantization, model management, API automatically

### Integration Pattern: Local-First, Calendar Read-Only

**Personal Data Storage**:
- Tasks, reminders, habits: 100% offline in SQLite
- No cloud sync, no telemetry, user owns all data

**Google Calendar Sync**:
- One-time OAuth setup (user authorizes once)
- Weekly sync: Fetch events for next 90 days → cache locally
- Read-only: Never modify Google Calendar
- User can disable: Falls back to manual entry

**External APIs**:
- None required for MVP
- All core features work completely offline

### Input/Output Strategy
- **Voice**: Whisper (OpenAI's open-source model, runs locally) for transcription
- **Text CLI**: Direct command interface for quick tasks
- **Output**: Speak via TTS (pyttsx3 or espeak, both open-source)

## Technology Stack (Final)

When building the actual system, use:
1. **Framework**: Python 3.9+ (widely available on RPi)
2. **LLM Backend**: Ollama (Mistral 7B, 4-bit quantized)
3. **Voice I/O**: Whisper (speech-to-text) + pyttsx3 (text-to-speech)
4. **Storage**: SQLite (tasks, reminders, calendar cache)
5. **Scheduling**: APScheduler (task scheduler)
6. **Calendar Integration**: Google Calendar API (read-only, weekly sync)
7. **Optional Web UI**: Flask (lightweight dashboard for task viewing)

## Safety & Privacy Guarantees

✅ **Zero cloud dependency for personal data**
- All reminders, tasks, habits stay on Pi
- No analytics, telemetry, or error reporting

✅ **Google Calendar: Read-Only Cache**
- One-time OAuth token stored locally
- Weekly fetch → cache in SQLite
- Never modify or upload calendar events
- User can disable calendar → system still works

✅ **User owns all data**
- Can export as JSON anytime
- Can delete everything with one command
- No proprietary formats

## Implementation Priority

**Phase 1 (Week 1-2)**: Voice loop + task management
- Ollama + Mistral running
- Create/complete tasks via voice
- Daily reminders trigger on schedule

**Phase 2 (Week 2-3)**: Calendar integration
- Google OAuth setup
- Weekly calendar sync
- Test/meeting alerts

**Phase 3 (Week 3-4)**: Polish & tracking
- Habit statistics ("You've completed 4/5 tasks this week")
- Encouraging responses
- 24-hour uptime test

See `research/implementation_checklist.md` for detailed roadmap.
