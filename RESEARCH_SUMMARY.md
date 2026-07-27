# Jury-Rigg: Research Summary & Handoff

**Status**: Research Phase Complete ✅  
**Next Phase**: Implementation (separate repository)  
**Date Completed**: 2026-07-16

---

## Quick Reference

### The Decision Matrix

| Question | Decision | Rationale |
|----------|----------|-----------|
| **Hardware** | Raspberry Pi 5, 8GB RAM | Supports 7B LLM models, 5 tok/sec, $80 cost |
| **LLM** | Mistral 7B (Ollama) | Best planning/reasoning on ARM, quantized to 2.8GB |
| **Voice Input** | Whisper (local) | Private, offline, 1-2 sec latency |
| **Voice Output** | pyttsx3 | Lightweight, offline, no API keys |
| **Task Storage** | SQLite (local) | Zero setup, portable, offline |
| **Calendar** | Google API + read-only cache | Weekly sync, offline-first |
| **Framework** | Ollama + Python | Simplicity, community support, no lock-in |
| **Use Case** | Single room, task + calendar focus | Roommate assistant, not home automation |

### Core Architecture (Simplified for MVP)

```
Voice/CLI Input
    ↓
Whisper (transcribe)
    ↓
Mistral 7B (parse + respond)
    ├─ Create tasks
    ├─ Query calendar
    └─ Chat encouragement
    ↓
SQLite DB (tasks + calendar cache)
    ↓
APScheduler (trigger reminders)
    ↓
pyttsx3 (speak response)
```

All processing is **100% offline** for personal data and tasks. Google Calendar syncs weekly, cached locally.

---

## What's in This Repository

**Purpose**: Research, theory, and design documentation only. No implementation code.

```
jury-rigg/
├── README.md                          # Project overview (start here)
├── CLAUDE.md                          # Guidelines for next Claude session
├── RESEARCH_SUMMARY.md                # This file (quick reference)
└── research/
    ├── mvp_scope.md                   # ⭐ MVP SCOPE (READ THIS FIRST)
    ├── hardware_analysis.md           # Pi 5 details + alternatives
    ├── model_analysis.md              # Mistral vs competitors
    ├── architecture_decisions.md      # Full system design (detailed)
    ├── integration_strategy.md        # Calendar + MQTT (keep for reference)
    ├── privacy_and_security.md        # Security model (keep for reference)
    ├── pi5_4gb_analysis.md            # Why 8GB over 4GB
    └── implementation_checklist.md    # Week-by-week roadmap
```

**For MVP**: Start with `mvp_scope.md` — it's the simplified spec (no home automation).
**For reference**: Other docs are kept for context but mostly not needed for this scope.

---

## MVP Scope (FINAL DECISION)

You're building a **personal roommate AI**, not a home automation system.

**In scope**:
- Daily task reminders ("time to study", "don't forget your meds")
- Calendar notifications (meetings, tests, deadlines)
- Task completion tracking
- Conversational encouragement
- Study planning suggestions

**Out of scope**:
- Home automation (no ESP32, MQTT, or device control)
- Multi-room deployment
- Weather, news, or external APIs
- Email integration
- Multi-user support

See `research/mvp_scope.md` for full details.

---

## Key Findings

### 1. Hardware: Pi 5 8GB is Non-Negotiable

**Why not Pi 4?**
- 2GB model: Only 3.5B LLM fits → weak planning
- 4GB model: Marginal cost savings, still constrained

**Why Pi 5 8GB?**
- $80 (vs $55 for Pi 4), worth the 2-3× capability increase
- Supports 7B models comfortably (4-bit: 2.8GB)
- Future-proof for scaling (calendar + automation + LLM in parallel)
- 5 tokens/sec is acceptable for voice interface

**Alternative**: Jetson Orin Nano is faster but 3× cost, overkill for personal assistant.

### 2. Model: Mistral 7B is Purpose-Built

**Why Mistral over Llama?**
- Instruction-following architecture (better at task understanding)
- Optimized for planning and decomposition
- Faster on ARM (Ollama optimization)

**Why 7B, not smaller?**
- 2.7B (Phi) too weak for planning
- 7B (Mistral) good balance of speed + reasoning
- 13B possible but less responsive on Pi 5

**Quantization matters**: 4-bit (2.8GB, ~5 tok/s) vs 8-bit (5.6GB, ~3 tok/s)
- 5% quality loss acceptable for reminders/automation
- 2× speed improvement critical for voice

### 3. Voice I/O: Local Whisper + pyttsx3

**Why not cloud APIs?**
- Latency: User speaks → 1-2 sec to transcribe + wait for model → response. Cloud adds extra round-trip.
- Privacy: Voice data never leaves home
- Cost: Free, no API limits

**Whisper base model**: ~1GB, accurate enough for personal use case

### 4. Calendar Integration: Weekly Sync, Read-Only

**Pattern: Fetch → Cache → Query (no modifications)**
- Google Calendar API for initial OAuth auth (one-time)
- Weekly sync → caches events in SQLite for 90 days
- All queries hit local DB (no API calls during week)
- Read-only: Never modify Google Calendar
- User can disable: Falls back to manual entry

**Advantage**: Simple, safe, offline-first, no accidental overwrites

### 5. No Home Automation (MVP Scope)

**Decision**: Skip MQTT, ESP32, and device control
- Focus on reminders + calendar for now
- Single room = no multi-zone audio needed
- Personal productivity, not IoT
- Can add home automation in Phase 2 if needed

---

## For the Implementation Repository

### Start with Phase 1: Voice Loop

Get this working first:
1. Ollama + Mistral running on Pi
2. Whisper transcription
3. pyttsx3 response
4. Simple CLI to test

**Output**: User types "Hello" → LLM responds → speaks response

### Then add the rest in order

2. **Task scheduling** (APScheduler + SQLite)
3. **Home automation** (MQTT client)
4. **Calendar sync** (Google API + cache)
5. **Polish & testing**

### Use the Checklist

`research/implementation_checklist.md` has a week-by-week roadmap, testing strategy, and success criteria.

---

## Security & Privacy Guarantees

✅ **Zero cloud dependency for personal data**
- All reminders, tasks, preferences stay on Pi
- No telemetry or analytics

✅ **Controlled external access**
- Google Calendar: Read-only, cached locally
- Home automation: Local network only
- Other APIs: User explicitly enables

✅ **User is in control**
- Can export all data anytime
- Can delete everything with one command
- Can disable any feature (calendar, MQTT, etc.)

See `privacy_and_security.md` for threat model and incident response.

---

## Known Constraints

| Problem | Workaround |
|---------|-----------|
| Ollama cold start (~2 min) | Run Ollama as daemon; instant API calls after |
| Audio input quality | Invest in good USB mic ($30-50) |
| Inference speed | Use 4-bit quantization; trade 5% quality for 2× speed |
| Model hallucination | Validate outputs before storing; ask user to confirm |
| WiFi reliability | Ethernet adapter optional; voice uses local mic (doesn't need internet) |

---

## Questions This Research Answered

### "Why Raspberry Pi?"
Affordable home server, proven ecosystem, ARM support, low power. Jetson would be overkill; x86 NUC would be too expensive.

### "Why open-source models, not ChatGPT?"
Privacy. Personal data never leaves home. Plus, Mistral is good enough for task automation.

### "Why Mistral, not Llama?"
Instruction-tuning and planning capability. Llama is fine but slower on Pi.

### "Why MQTT for home automation?"
Publish-subscribe is natural fit. Local network only. No cloud vendor lock-in. ESP32 has good MQTT libraries.

### "Why Ollama?"
Abstracts away quantization, model management, optimization for ARM. One command to run any model.

### "Why not add features X, Y, Z?"
Scope: Personal assistant, not general AI. Focus on reminders, planning, home control. Extensible for future.

---

## What's Explicitly NOT Included

❌ **Home automation** (ESP32, MQTT, smart devices)
❌ **Multi-room audio zones** (single Pi, single room)
❌ **Weather, news, external APIs** (offline-first)
❌ **Email integration** (privacy concern)
❌ **Multi-user profiles** (single user, personal assistant)
❌ **Calendar write-back** (read-only cache only)
❌ **Advanced ML** (no fine-tuning, no RAG)

These are all possible Phase 2 additions, but not part of MVP.

---

## Handoff Checklist

Before starting implementation in the next repo:

- [ ] Read `CLAUDE.md` in this repo (guidelines for future Claude sessions)
- [ ] Review `architecture_decisions.md` (full system design)
- [ ] Check `implementation_checklist.md` (week-by-week roadmap)
- [ ] Skim `privacy_and_security.md` (security model before coding)
- [ ] Confirm hardware specs match recommendations
- [ ] Verify Ollama/Python can run on your Pi

---

## How to Use This Research

### For Next Claude Session (Implementation)

All context is saved in:
- `research/mvp_scope.md` — **START HERE** (final MVP spec)
- `CLAUDE.md` — Guidelines + tech stack
- `/home/a1264552/.claude/projects/-home-a1264552-Downloads-jury-rigg/memory/` — Project decisions
- `research/` folder — Detailed analysis (reference)

### For Implementation Team

1. Read `mvp_scope.md` (15 min) — this is your spec
2. Follow `implementation_checklist.md` phases in order
3. Reference other docs when questions arise
4. When done, update memory with learnings

---

## Success Looks Like

A personal AI assistant that:
- ✅ Listens via microphone, speaks responses
- ✅ Understands voice commands naturally
- ✅ Sets reminders that trigger on time
- ✅ Queries Google Calendar (cached locally)
- ✅ Controls home devices via voice
- ✅ Keeps all personal data private
- ✅ Runs stably on Raspberry Pi 5
- ✅ Works offline (except calendar fetch)
- ✅ Costs ~$200 to build (Pi + mic + speaker)
- ✅ Uses open-source models (no vendor lock-in)

---

## Contact & Iteration

**This research is complete, but not final.**

If implementation reveals new constraints or opportunities:
1. Document findings in the implementation repo
2. Update this research with new learnings
3. Future Claude sessions will incorporate updates

Treat this as a living document. Feedback loops make it better.

---

## Files to Review Next

**Start here** (read in order):
1. `README.md` — Project overview (5 min)
2. `CLAUDE.md` — Constraints & tech stack (10 min)
3. `research/architecture_decisions.md` — Full design (20 min)
4. `research/implementation_checklist.md` — Roadmap (10 min)

**Deep dives** (as needed):
- `research/hardware_analysis.md` — Why Pi 5?
- `research/model_analysis.md` — Why Mistral?
- `research/integration_strategy.md` — Calendar + MQTT
- `research/privacy_and_security.md` — Security model

---

**Research completed by Claude Haiku 4.5 on 2026-07-16**

Ready for implementation. Good luck! 🚀
