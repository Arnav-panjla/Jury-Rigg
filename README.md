# Jury-Rigg: Personal Roommate AI Assistant

A locally-running, privacy-first personal assistant designed to remind you about daily tasks and upcoming meetings—like a helpful roommate.

## Project Status
**Phase**: Research & Theory (Documentation Only)

Building will occur in a separate repository after research is finalized.

## Vision
Your personal AI roommate that:
- **Reminds** you about daily tasks ("Time to study!", "Don't forget your meds")
- **Alerts** about upcoming meetings and tests ("Your exam is tomorrow at 2pm")
- **Suggests** study plans and tracks your progress
- **Encourages** you with friendly responses
- **Runs locally** on Raspberry Pi (completely private)
- **Speaks** via voice + responds to commands

## Core Features (MVP)
✅ Daily task reminders with natural scheduling ("remind me in 2 hours", "every weekday at 8am")
✅ Calendar notifications (meetings, tests, deadlines)
✅ Task completion tracking and habit statistics
✅ Conversational chat (like talking to a roommate)
✅ Study planning suggestions
✅ Completely offline (all data stays on your Pi)

## What's NOT Included (Out of Scope for MVP)
❌ Home automation (no smart devices, ESP32, or MQTT)
❌ Multi-room deployment
❌ Weather, news, or external data
❌ Email integration
❌ Multi-user support

## Quick Start (When Building)

**Hardware**:
- Raspberry Pi 5 (8GB RAM)
- USB microphone (~$30)
- Speaker or audio jack (~$20)
- microSD card 64GB

**Setup** (see implementation repo):
1. Install Python 3.9+
2. Download Ollama + Mistral 7B model
3. Set up Google Calendar OAuth (optional)
4. Configure tasks in SQLite
5. Start the voice assistant

**Total cost**: ~$170 | **Setup time**: ~2 hours

## Documentation Structure
- `CLAUDE.md` — Context for next implementation phase
- `RESEARCH_SUMMARY.md` — Quick reference guide
- `research/` — Detailed analysis, decisions, and rationale
