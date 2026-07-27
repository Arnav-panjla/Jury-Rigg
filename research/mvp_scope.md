# MVP Scope: Personal Roommate AI (Final)

**Date**: 2026-07-16  
**Status**: Finalized ✅

---

## What Jury-Rigg Does (In Scope)

### 1. Daily Task Reminders
```
User: "Jury, remind me to study for 1 hour every day at 3pm"
Jury: "Got it! I'll remind you daily at 3pm."

[Every day at 3pm]
Jury: "Time to study! You've done this 4 out of 5 days this week. Keep it up!"
```

**Implementation**:
- Parse natural language scheduling ("every day at 3pm", "in 2 hours", "every weekday")
- Store in SQLite with recurrence rules
- APScheduler triggers reminders
- pyttsx3 speaks the reminder

### 2. Calendar Notifications
```
User: "What's my schedule this week?"
Jury: "You have 3 events: Tuesday at 2pm (CS midterm), Thursday at 10am (group project meeting), Friday at 9am (lab work)"

[Day before event]
Jury: "You have your CS midterm tomorrow at 2pm. Want me to suggest a study plan?"
```

**Implementation**:
- Google Calendar OAuth setup (one-time)
- Weekly sync to SQLite `calendar_cache` table
- Query cache for upcoming events
- Alert 24 hours before, 1 hour before

### 3. Habit Tracking & Encouragement
```
Jury: "You've completed your morning routine 6 days in a row! Amazing!"
Jury: "You usually study at 3pm. Want to set that as a recurring reminder?"
Jury: "You're 4/5 on your workout goals this week. One more to go!"
```

**Implementation**:
- Track completion count per task
- Show statistics: days completed, streaks, weekly %
- Encouraging responses based on performance
- Suggest patterns based on user behavior

### 4. Study Planning Assistance
```
User: "I have a test next Friday. Help me plan."
Jury: "How long is the test?"
User: "2 hours, covers chapters 5-8"
Jury: "That's 10 days. If you study 1 hour daily, you'll cover all chapters by day 8. Start Monday at 3pm?"
User: "Yeah, that works"
Jury: "Perfect! I'll remind you daily 3-4pm starting Monday."
```

**Implementation**:
- Parse test/deadline info from user input
- Calculate study schedule (days available, chapters per day)
- Create recurring reminders for study sessions
- Track progress toward deadline

### 5. Conversational Chat (Like a Roommate)
```
User: "How's it going, Jury?"
Jury: "Going well! How are you?"
User: "Stressed about my exams"
Jury: "I get it. You've been studying hard. Want to take a break and go for a walk?"
```

**Implementation**:
- General conversation mode (voice or CLI)
- Supportive/encouraging tone
- Remember context within conversation
- Optional: Suggest breaks based on reminder history

---

## What Jury-Rigg Does NOT Do (Out of Scope)

### ❌ Home Automation
- No controlling lights, temperature, appliances
- No ESP32 devices or MQTT
- No motion sensors or occupancy detection
- **Why**: Single room, personal productivity focused, not IoT

### ❌ Multi-Room / Multi-Device
- Only one Pi in one room
- No audio zones, no distributed system
- No syncing across devices
- **Why**: MVP is personal, not household

### ❌ Weather / News / External Data
- No weather alerts
- No news digests
- No sports scores, stock prices, etc.
- **Why**: Out of scope; user can ask externally if needed

### ❌ Email Integration
- No email access
- No sending emails
- No email reminders
- **Why**: Privacy concern; reading emails is complex

### ❌ Multi-User Support
- One user per Pi
- No family profiles
- No shared calendars
- **Why**: Personal assistant, not household management

### ❌ Calendar Write-Back
- Cannot create events on Google Calendar
- Cannot modify Google Calendar
- Read-only cache only
- **Why**: Simplicity; user edits calendar manually if needed

### ❌ Advanced ML Features
- No fine-tuning on user's voice
- No predictive reminders
- No learning from corrections
- **Why**: Out of scope for MVP; can be Phase 2

---

## Data Model (Simple)

### Tasks Table
```sql
CREATE TABLE tasks (
    id TEXT PRIMARY KEY,
    title TEXT,
    description TEXT,
    scheduled_time DATETIME,
    recurrence TEXT,              -- null, daily, weekday, weekly, monthly
    status TEXT,                  -- pending, completed, snoozed
    completion_count INTEGER,
    created_at DATETIME
);
```

**Example**:
- "Study for CS midterm", Monday-Friday at 3pm, recurring daily, 4 completions

### Calendar Cache Table
```sql
CREATE TABLE calendar_cache (
    event_id TEXT PRIMARY KEY,
    title TEXT,
    start_time DATETIME,
    end_time DATETIME,
    description TEXT,
    event_type TEXT,              -- meeting, test, deadline, other
    synced_at DATETIME
);
```

**Example**:
- "CS Midterm", Friday 2026-07-19 14:00, "Chapters 5-8", test

---

## Technology Stack (Confirmed)

| Component | Tech | Notes |
|-----------|------|-------|
| **Hardware** | Raspberry Pi 5, 8GB | Stationary, single room |
| **OS** | Raspberry Pi OS Lite | ~500MB, minimal footprint |
| **LLM** | Mistral 7B (Ollama) | 4-bit quantized, 2.8GB |
| **Speech-to-Text** | Whisper (base) | ~1GB, local, 1-2 sec latency |
| **Text-to-Speech** | pyttsx3 | Lightweight, offline |
| **Storage** | SQLite | Tasks, calendar cache |
| **Scheduling** | APScheduler | Cron-like syntax |
| **Calendar** | Google Calendar API | OAuth, read-only cache |
| **Language** | Python 3.9+ | Rich ecosystem, RPi native |

---

## Implementation Phases

### Phase 1: Core (Week 1-2)
**Goal**: Voice loop + task creation
- [ ] Ollama + Mistral running on Pi
- [ ] Whisper transcription working
- [ ] pyttsx3 speaking back
- [ ] Create tasks via voice
- [ ] List tasks
- [ ] CLI fallback

**Success criteria**: User can say "Remind me to study at 3pm" → Jury confirms

### Phase 2: Task Management (Week 2-3)
**Goal**: Scheduling + reminders
- [ ] SQLite schema
- [ ] APScheduler integration
- [ ] Recurring schedules (daily, weekday, custom)
- [ ] Mark tasks complete
- [ ] Reminders trigger on schedule
- [ ] Completion tracking

**Success criteria**: Daily reminders trigger at scheduled time; completion tracked

### Phase 3: Calendar (Week 3-4)
**Goal**: Google Calendar integration
- [ ] OAuth setup (one-time user flow)
- [ ] Weekly sync to SQLite
- [ ] Calendar queries ("What's my schedule?")
- [ ] Event alerts (24hr, 1hr before)
- [ ] Test/deadline notifications

**Success criteria**: User can ask about upcoming events; gets alerted before tests

### Phase 4: Polish (Week 4-5)
**Goal**: Stability + UX
- [ ] Encouraging responses
- [ ] Habit statistics
- [ ] Error handling
- [ ] 24-hour uptime test
- [ ] Study planning suggestions
- [ ] Conversational chat mode

**Success criteria**: System stable, feels like a friendly roommate

---

## Cost Breakdown

| Item | Price | Notes |
|------|-------|-------|
| Raspberry Pi 5 (8GB) | $80 | Main hardware |
| Power supply (27W) | $15 | Official Pi supply |
| microSD 64GB (U3) | $12 | Fast card, better reliability |
| Case + cooling | $15 | Passive cooling recommended |
| USB microphone | $30 | Quality mic important |
| USB speaker / audio jack | $20 | Optional if Pi audio out works |
| **Total** | **~$172** | Minimal setup |

**Optional**:
- USB SSD (256GB): $30 (extended storage)
- Ethernet adapter: $10 (better stability)
- Better mic ($50+): worth it for audio quality

---

## Success Criteria (When Done)

✅ User can create reminders via voice (natural language)
✅ Reminders trigger at scheduled time with voice alert
✅ Tasks marked complete via voice
✅ Completion statistics shown (% this week, streak)
✅ Google Calendar events displayed
✅ Alerts for upcoming meetings/tests
✅ Conversational responses (encouraging, supportive)
✅ System runs 24+ hours without crash
✅ Voice latency < 5 seconds
✅ All personal data stays local (offline)
✅ User can export/delete all data

---

## Known Constraints

| Issue | Impact | Mitigation |
|-------|--------|-----------|
| Ollama cold start (~2 min) | Delay on first use | Run as daemon; instant after |
| Whisper inference (~1-2 sec) | Voice latency | Acceptable for reminders |
| Mistral inference (~3-5 sec) | Total latency 5-10 sec | Reasonable for voice UI |
| Audio input quality | Transcription errors | Buy decent USB mic ($30+) |
| Pi power stability | Crashes on bad power | Use quality power supply |
| Google API limits | Rare, won't hit | Cache locally; weekly sync |

---

## What's NOT in This MVP (Phase 2+)

- Weather forecasts
- News digests
- Home automation
- Email access
- Fitness tracking
- Multi-user profiles
- Mobile app
- Cloud backup
- Fine-tuning on user's voice
- Predictive reminders
- Advanced NLU/RAG
- Web dashboard

These are all possible future phases, but kept out of MVP for scope control.

---

## Handoff to Implementation

When starting the implementation repo, keep these principles:

1. **Local-first**: All personal data stays on Pi
2. **Simple UI**: Voice + CLI, no fancy web interfaces
3. **Reliable**: Better stable than feature-rich
4. **Scalable**: Code structure allows easy Phase 2 additions
5. **Private**: No analytics, telemetry, or cloud calls for core features
6. **User-owned**: User can export/delete/disable anything

**Start with Phase 1**. Don't skip ahead to calendar or fancy features. Get the voice loop solid first.

Good luck! 🚀
