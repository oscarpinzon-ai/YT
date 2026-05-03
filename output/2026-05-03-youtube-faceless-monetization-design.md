# YouTube Faceless Monetization Engine — Design Specification

**Project:** YouTube Faceless Monetization Engine (NexLev-Powered)  
**Date:** 2026-05-03  
**Author:** The Architect (Claude Code)  
**Status:** Design Phase Complete — Ready for Implementation

---

## 1. EXECUTIVE SUMMARY

**Goal:** Build an autonomous video generation and publishing system that produces YouTube content in English, targeting monetization ($2,000 USD/month revenue) within 120-180 days post-launch.

**Approach:** Human-in-the-loop automation where Claude AI orchestrates 95% of the work (script generation, image sourcing, video rendering, YouTube uploads), while you make strategic decisions (niche selection, weekly draft approvals, pivot decisions).

**Success Criteria:**
- Week 4: 30-40 videos published, 100-300 subscribers
- Week 8: 200+ subscribers, 1,000+ total views
- Week 12: 1,000+ subscribers, 4,000 watch hours (YouTube monetization threshold)
- Week 16+: AdSense active, first revenue ($200-500 USD)
- Week 24+: $2,000 USD/month run rate (or pivot to new niche)

---

## 2. SYSTEM ARCHITECTURE

### High-Level Design

```
┌─────────────────────────────────────────────────────────┐
│  YOU (Decision Point)                                   │
│  - Pick niche manually (week 1)                          │
│  - Approve YouTube drafts 2x/week (~5 min each)         │
│  - Weekly: Pivot/continue decision (~2 min)             │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│  CLAUDE AGENT (Autonomous, runs 2x daily: 9am & 3pm)   │
├─────────────────────────────────────────────────────────┤
│  1. NexLev Research (niche validation, outlier score)   │
│  2. Script Generation (Claude Sonnet API)               │
│  3. Image Search (semantic queries → Unsplash/Pexels)  │
│  4. Voice Generation (Eleven Labs API, English)         │
│  5. Video Rendering (FFmpeg local, sync audio+images)  │
│  6. SEO Optimization (titles, descriptions, tags)       │
│  7. YouTube Upload (as DRAFT, awaiting approval)        │
│  8. Analytics Sync (weekly metrics from YouTube API)    │
│  9. State Management (tracks status, logs errors)       │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│  DATA PERSISTENCE (SQLite + GitHub)                     │
├─────────────────────────────────────────────────────────┤
│  - Video metadata (script, images, publish status)      │
│  - YouTube drafts log (video ID, approval status)       │
│  - Niche metrics (outlier score, CPM, views trend)     │
│  - Analytics history (weekly snapshots)                 │
│  - Agent logs (execution history, errors)               │
└─────────────────────────────────────────────────────────┘
```

### Data Persistence

**Local machine storage:**
```
youtube-engine/
├── config.json              # niche name, API keys, preferences
├── data.db                  # SQLite: videos, metrics, history
├── videos/                  # generated scripts, renders (mp4 + metadata)
├── logs/                    # agent execution logs
└── templates/               # Claude prompt templates, thumbnail designs
```

**Version control:** All configs + logs committed to GitHub (private repo) for history and recovery.

---

## 3. CORE COMPONENTS & WEEKLY WORKFLOW

### Component 1: Niche Selection & Validation

**Timeline: Week 1, Day 1**

- Claude analyzes top 5-10 niches from NexLev (based on: outlier score ≥2, CPM $8+, low saturation)
- You select 1 niche manually (informed by Claude's recommendation)
- Agent validates: 
  - Searches YouTube for 10 top competitors in niche
  - Analyzes their thumbnails, titles, retention patterns
  - Confirms CPM and audience size from NexLev
  - Generates 3 example scripts to validate voice/tone fit
- You approve or request new niche
- Config locked in `config.json`

### Component 2: Autonomous Video Generation Pipeline

**Timeline: Days 2-7 of each week (recurring 2x daily at 9am & 3pm)**

**Step 1: Script Generation (Claude Sonnet)**
- Input: niche context (e.g., "cheap houses in Texas"), previous week's top video themes
- Output: 8-10 minute English script with:
  - Hook (0-5s): 3 variations, you pick best
  - Pacing: visual cue every 3-5 seconds
  - Data density: surprising stat/insight every 30 seconds
  - Pattern interrupts: "Wait...", rhetorical questions, pauses
  - Call-to-action: subtle ("What would you do?")

**Step 2: Image Search & Download**
- Claude generates semantic search queries from script (e.g., "cheap Texas house exterior", "real estate investment chart")
- Unsplash/Pexels API: download images matching queries
- Fallback: generic stock footage (sunset, coffee, office) if no matches

**Step 3: Voice Generation (Eleven Labs)**
- Convert script to natural English audio (25 chars/sec reading speed = ~8-10 min)
- Voice profile: professional, engaging, slight emphasis on data points
- Output: MP3 with timing metadata (character → timestamp)

**Step 4: Video Rendering (FFmpeg)**
- Sync audio to images:
  - Image 1 (0-20s): intro hook
  - Images 2-N (20s-9:50min): stat + image + transition every 30s
  - Image final (9:50-10:00): closing CTA
- Add captions (auto-generated from transcript, synced to audio, white text)
- Add background music (royalty-free, low volume under voiceover)
- Output: MP4 (1080p, 16:9, optimized for YouTube)

**Step 5: Thumbnail Design**
- Claude analyzes top thumbnails from competitors in niche
- Generates template: bold text + contrasting colors + stock image
- Output: PNG (1280×720)

**Step 6: SEO Optimization**
- Title: 55 chars max, keyword-rich, clickable (e.g., "Cheapest Houses in Texas 2026: $30K-$50K")
- Description: 300 chars, includes 3-5 keywords, link to niche resource
- Tags: 15 tags, mix of broad (house, investment) + long-tail (cheap houses Texas 2026)
- Output: JSON metadata

**Step 7: YouTube Upload**
- Create draft (not published)
- Set: title, description, tags, thumbnail, visibility=unlisted
- Extract video ID
- Send you email with: video title, link to watch draft, [Approve] / [Reject] buttons

### Component 3: Approval & Publishing

**Timeline: Within 24 hours of receiving approval email (you decide)**

**Your Action:**
- Click "Approve" in email → Agent publishes as SCHEDULED (next 6am)
- Click "Reject" in email → Agent logs reason, regenerates script next cycle

**Agent's Action on Approval:**
- Publishes video to YouTube (public, scheduled post)
- Records video ID + publish time in `data.db`
- Stores script + images + metadata in `videos/` folder

### Component 4: Analytics & Weekly Review

**Timeline: Friday end-of-week (email), collected 2am-11:59pm**

Agent compiles metrics from YouTube API:
- Views, watch time, average view duration (retention %)
- Subscribers gained, comment count, like count
- Traffic sources (YouTube search, suggested, external)
- Audience retention graph (where people drop off)
- Top videos (by views, retention, engagement)

Email you **DIGEST** with:
```
Subject: Weekly Report — [Niche Name]

Videos Published: 12
Total Views: 487
Avg Retention: 42%
New Subscribers: 8
Est. CPM: $2.1

Top Performer: "Cheapest Houses in TX" (156 views, 45% retention)

Action Needed: Continue or Pivot?
[Click Yes to Continue] [Click No to Select New Niche]
```

### Component 5: Pivot Decision & Niche Switching

**Timeline: Friday, end of week 4, 8, 12, etc.**

**If you click "Continue":**
- Agent maintains current niche, generates 5-7 videos next week

**If you click "No, Pivot":**
- Agent pauses current niche (data preserved)
- Generates 3 new niche options from NexLev top performers
- You select 1 (or request different options)
- Agent resets: generates new 3-5 sample scripts for your approval
- Fresh week starts Monday

---

## 4. TECH STACK & EXTERNAL APIS

| Component | Tool | Monthly Cost | Purpose |
|-----------|------|--------------|---------|
| **Script & Orchestration** | Claude Sonnet API | ~$50 | Generate scripts, SEO, niche analysis |
| **Voice Generation** | Eleven Labs | ~$80 | Natural English narration |
| **Video Rendering** | FFmpeg (local) | $0 | Sync audio + images + transitions |
| **Images** | Unsplash/Pexels API | $0 | Free stock footage (no attribution) |
| **Niche Research** | NexLev Lite plan | $99 | Outlier scores, CPM, competitor analysis |
| **YouTube Upload & Analytics** | YouTube API (free tier) | $0 | Upload drafts, fetch metrics |
| **Email Notifications** | Resend or SendGrid | ~$20 | Approval emails, weekly digests |
| **Telegram Alerts** | Telegram Bot API | $0 | Critical error notifications |
| **Data Storage** | SQLite (local) + GitHub | $0 | Persist video metadata, logs |
| **Scheduling** | Node.js cron (local) | $0 | Run agent 2x daily |
| **TOTAL MONTHLY** | — | **~$250** | — |

**Language:** All content generated in English (scripts, voiceover, titles, descriptions, captions)

**Deployment:** Runs on your local machine (laptop/PC). No cloud servers required. Node.js + cron for scheduling.

---

## 5. ERROR HANDLING & MONITORING

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Claude API timeout** | Agent logs error, timestamp | Retry in 2 hours, max 3 attempts. Alert via Telegram. |
| **Image search returns 0 results** | Query validation fails | Use fallback: generic stock footage (sunset, coffee, office) |
| **Eleven Labs rate limit** | API returns 429 | Retry next cycle. Email alert: "Check ElevenLabs quota." |
| **FFmpeg render crash** | Process exit code ≠ 0 | Log error + codec info. Email details. Manual retry available. |
| **YouTube upload fails (auth)** | YouTube API returns 401 | Alert: "Check YouTube API key / OAuth token expired." |
| **YouTube upload fails (quota)** | YouTube API returns 403 | Queue for retry next day. Alert: "YouTube quota exhausted." |
| **Email sending fails** | SMTP error | Log. Retry hourly. Non-blocking (content still generated). |
| **2+ consecutive generation failures** | Agent detects pattern | Agent pauses, sends critical Telegram alert. |

### Monitoring & Alerting

**Critical Errors (immediate Telegram alert):**
- API quota exceeded (Claude, Eleven Labs, YouTube)
- 2+ consecutive generation failures
- YouTube authentication issues
- YouTube upload failures (non-quota)

**Non-Critical Errors (logged, included in weekly email):**
- Image search fallback used
- Single generation retry
- Email delivery retry

**Weekly Summary Email includes:**
- Videos generated successfully
- Total generation failures (if any)
- API usage breakdown (Claude tokens, Eleven Labs characters, YouTube API calls)
- Recommended actions (e.g., "Consider upgrading Eleven Labs quota")

**Logs stored in:**
- SQLite `logs` table (queryable)
- `logs/` folder (plaintext, timestamped)

---

## 6. VIDEO QUALITY & RETENTION STRATEGY

YouTube's algorithm prioritizes **watch time** and **retention**, not just views. Faceless stock footage videos are at a disadvantage without strong content.

### Quality Targets

**Based on successful faceless channels (NexLev data):**
- **Retention:** 50%+ average view duration (YouTube ads at 50%+ mark)
- **Engagement:** 3-5% comment rate (via pattern interrupts, CTAs)
- **Click-through rate:** 2-4% (compelling thumbnails + titles)

### Design Components for Retention

| Element | Approach | Why It Works |
|---------|----------|-------------|
| **Hook (0-5s)** | Claude generates 3 options, you pick best | Stops scroll immediately |
| **Pacing** | Visual change every 3-5 seconds (cut, zoom, text) | Prevents boredom |
| **Data Density** | Stat/insight every 30 seconds (surprising numbers) | Keeps brain engaged |
| **Captions** | Auto-synced, white text, readable | ~80% watch muted |
| **Sound Design** | Voiceover + background music (low, under-mixed) | Professional feel |
| **Pattern Interrupts** | "Wait...", pauses, rhetorical questions, graphics | Breaks monotony |
| **Call-to-Action** | Subtle (not pushy): "What would you do?" | Boosts comments, engagement |

### Thumbnail Strategy

Claude analyzes competitor thumbnails in your niche (via NexLev visual analysis):
- Extract dominant colors
- Identify text patterns (all-caps, emojis, numbers)
- Note face/emotion usage
- Generate template: bold text + contrasting colors + relevant stock image

You approve design before publishing.

---

## 7. WEEKLY OPERATIONS & TIMELINE

### Week 1: Bootstrap Phase

| Day | Task | Duration | Notes |
|-----|------|----------|-------|
| Mon | Niche selection | 15 min | You pick from Claude's top 3 |
| Tue-Wed | Niche validation | 30 min | Agent runs competitor analysis |
| Thu | Sample videos | 10 min | You review 3 sample scripts |
| Fri | Config lockdown | 5 min | System ready to generate |

### Weeks 2+: Autonomous Phase

| Day | Your Time | Agent Action |
|-----|-----------|--------------|
| Mon-Fri (9am & 3pm) | 0 min | Generate video (script → render → upload as draft) |
| Mon-Fri | 2 min per draft | You approve/reject via email |
| Wed (afternoon) | 0 min | Analytics sync (running in background) |
| Fri (morning) | 5 min | Read weekly digest |
| Fri (afternoon) | 2 min | Respond: continue or pivot |

**Total weekly time: ~20-30 minutes** (mostly approvals)

---

## 8. LAUNCH CHECKLIST

### Pre-Week 1 (Setup)
- [ ] Claude Code environment: Node.js, npm dependencies installed
- [ ] API keys secured (Claude, Eleven Labs, YouTube, NexLev, Telegram, SendGrid/Resend)
- [ ] SQLite database initialized, `schema.sql` applied
- [ ] `config.json` template created (ready for niche selection)
- [ ] GitHub repo initialized (private, for backup + history)
- [ ] Cron scheduler configured (verify 2x daily execution)
- [ ] Email template tested (send yourself sample approval email)
- [ ] Telegram bot linked (test critical alert message)
- [ ] YouTube API OAuth flow tested (can upload as draft)
- [ ] Unsplash/Pexels API keys tested

### Week 1 (Niche Validation)
- [ ] Generate 3 sample videos for your niche
- [ ] Review: script quality, hooks, pacing, captions, audio
- [ ] Approve or request tweaks to Claude's script template
- [ ] Upload 2-3 videos as PUBLIC (test real YouTube performance)

### Weeks 2-4 (Ramp-up)
- [ ] Monitor: views, retention %, watch time, comments
- [ ] If retention <40%: Claude adjusts script density + pacing
- [ ] If retention ≥50%: maintain cadence (5-7/week)
- [ ] Track: subscriber growth, audience retention graph

### Success Metrics

| Week | Target | Checkpoint |
|------|--------|------------|
| Week 4 | 30-40 videos, 100-300 subs | Review retention %, adjust if needed |
| Week 8 | 200+ subs, 1,000+ views | Check if videos are recommended |
| Week 12 | 1,000+ subs, 4,000 watch hours | YouTube monetization eligible |
| Week 16+ | $200-500 first revenue | AdSense active, first payout |
| Week 24+ | $2,000 run rate (or pivot) | Pivot to new niche if not on track |

---

## 9. PIVOT & SCALING

### Niche Pivot (if not meeting metrics)

**Decision point: End of Week 4 or Week 8**

If metrics are <50% of targets (e.g., <50 subs by week 4):
- You respond "Pivot" in weekly email
- Agent pauses current niche (saves all data)
- Recommends 3 new niches from NexLev
- You select 1
- Agent generates fresh 3-5 sample scripts
- New niche launched following Monday

**No data loss:** Previous niche videos remain live, owned by you. You can reactivate anytime.

### Scaling to Multiple Niches (Future)

Once one niche hits 1,000 subs + monetization:
- Duplicate orchestration for niche 2 (same agent, parallel runs)
- Scaling requires: additional API quota, slightly higher compute (dual FFmpeg render)
- This is **Phase 2**, not included in v1 scope

---

## 10. COMMUNICATION & NOTIFICATIONS

### Email (Weekly Digest + Approvals)

**Approval Email (2x per week):**
```
Subject: Draft Ready for Approval — [Video Title]

New YouTube Draft:
Title: [Title]
Duration: [8:32]
Thumbnail: [Preview image]

Preview: [Link to watch unlisted draft]

Action:
[Approve] — Publish tomorrow at 6am
[Reject] — Regenerate and try again

---
Questions? Reply to this email.
```

**Weekly Digest Email (Friday):**
```
Subject: Weekly Report — [Niche Name] (Week 4)

📊 This Week's Performance:
Videos Published: 12
Total Views: 487
Avg. Retention: 42%
New Subscribers: 8
Estimated CPM: $2.10

🏆 Top Video:
"Cheapest Houses in Texas" — 156 views, 45% retention

📈 Trend:
Views trending up. Retention stable. Continue generating.

💡 Action Needed:
[Yes, Continue] [No, Let me choose new niche]

---
Next update: Friday, May 10 at 6am
```

### Telegram (Critical Errors Only)

**Format:** Real-time alerts, no batching

```
⚠️ CRITICAL: YouTube API quota exceeded
Please check API limits and increase quota if needed.

Action: Agent paused. Resume when ready.
```

---

## 11. TECHNOLOGY DECISIONS & RATIONALE

### Why Claude Sonnet for Orchestration?

- **Cost:** ~$1-2 per video (script + optimization) vs $5-10 for GPT-4
- **Speed:** Fast enough for 2x daily generation (90s per run)
- **Quality:** Excellent at creative writing, SEO optimization, structured output
- **Context:** Remembers niche trends, audience patterns, previous video themes

### Why Eleven Labs for Voice?

- **Natural-sounding:** Much better than free TTS (Google, AWS Polly)
- **Cost:** ~$1 per video at current plan
- **Speed:** Real-time generation (no batch delay)
- **Languages:** English support excellent

### Why FFmpeg (Local Rendering)?

- **Cost:** $0 (no cloud rendering bills like Remotion, Synthesia)
- **Control:** Full customization of transitions, captions, music sync
- **Privacy:** Everything stays on your machine (no vendor lock-in)
- **Reliability:** Well-tested, large community, easy to debug

### Why Not Cloud Video Rendering (e.g., Remotion)?

- **Cost:** $50-300/month per niche (scales with volume)
- **Latency:** Adds 5-10 min per video vs instant local rendering
- **Dependency:** If service down, no videos generated
- **Overkill:** FFmpeg handles 95% of use cases

### Why Email + Telegram (Not a Dashboard)?

- **v1 philosophy:** Minimize complexity, maximize focus
- **Email approvals:** No additional login, works on mobile, built-in audit trail
- **Telegram alerts:** Real-time for critical issues, pushes notification to phone
- **Future dashboard:** When you scale to 3+ niches, value of unified dashboard increases

---

## 12. SCOPE & CONSTRAINTS

### What's Included in v1

- ✅ Autonomous script generation (Claude Sonnet)
- ✅ Image sourcing (Unsplash/Pexels)
- ✅ Voice generation (Eleven Labs)
- ✅ Video rendering (FFmpeg)
- ✅ YouTube drafts + upload
- ✅ Analytics sync (weekly)
- ✅ Email approvals + weekly digest
- ✅ Telegram critical alerts
- ✅ Niche pivot logic
- ✅ SQLite persistence + GitHub backup

### What's NOT Included in v1

- ❌ Dashboard UI (Lovable) — planned for Phase 2 (scaling)
- ❌ Multi-niche parallel runs — planned for Phase 2
- ❌ Sponsorship/affiliate integration — future
- ❌ Long-form content (20+ min videos) — scope constraint
- ❌ Custom video templates beyond thumbnails — scope constraint
- ❌ Live streaming — out of scope

### Known Constraints

- **Local machine dependency:** System runs on your computer. Must be online ~5 min at 9am and 3pm daily for cron execution. Can be moved to always-on machine (Raspberry Pi, cloud VM) later.
- **YouTube quota:** Free tier allows 10,000 API calls/day. Current system uses ~50 calls/day. Safe margin.
- **Eleven Labs quota:** Free tier allows 10k characters/month. Current system uses ~800 chars per video (one video/day = 24k/month). Requires paid tier (~$80/mo). Built into cost estimate.
- **NexLev access:** Free tier limited to 10 queries. Upgrade to Lite ($99/mo) recommended for weekly niche validation.

---

## 13. TESTING & VERIFICATION

### Pre-Launch Testing

1. **Unit tests:** Script generation quality (hook structure, data density)
2. **Integration tests:** Full pipeline (script → audio → render → upload as draft)
3. **Regression tests:** After niche pivot, verify old niche videos still accessible
4. **Load test:** Cron 2x daily for 7 days, verify no dropped runs

### Post-Launch Monitoring

- **Week 1:** Verify script quality, retention, thumbnail approval process
- **Week 2:** Verify approval email parsing, YouTube draft upload success rate
- **Week 4:** Verify analytics sync accuracy (YT API vs agent report)
- **Weekly:** Check error logs, review any failed generations

---

## 14. SUCCESS CRITERIA & DECISION GATES

### Gate 1: Week 1 (Niche Validation)
**Pass:** 3 sample videos generated, script quality ≥7/10, you approve niche
**Fail:** Niche doesn't feel right → select new niche, restart

### Gate 2: Week 4 (Ramp-up)
**Pass:** 30+ videos published, 100+ subs, retention ≥40%
**Fail:** <100 subs or retention <30% → pivot to new niche

### Gate 3: Week 8 (Momentum)
**Pass:** 200+ subs, 1,000+ views, retention trending up
**Fail:** Stalled growth → analyze why, pivot or adjust strategy

### Gate 4: Week 12 (Monetization)
**Pass:** 1,000+ subs, 4,000+ watch hours → YouTube monetization eligible
**Fail:** Below thresholds → likely need to pivot niche

### Final Gate: Week 24 (Revenue Target)
**Pass:** On track to $2,000/month by week 24
**Fail:** Stalled at <$500/month → pivot entire strategy or pause

---

## 15. APPENDIX: API KEY SETUP REFERENCE

| Service | Key Name | Where to Get | Required? |
|---------|----------|--------------|-----------|
| Anthropic | `ANTHROPIC_API_KEY` | console.anthropic.com | ✅ Yes |
| Eleven Labs | `ELEVEN_LABS_API_KEY` | elevenlabs.io/app/settings/api-keys | ✅ Yes |
| YouTube | `YOUTUBE_API_KEY` + OAuth token | console.cloud.google.com | ✅ Yes |
| NexLev | `NEXLEV_API_KEY` | (provided separately) | ✅ Yes |
| Unsplash | `UNSPLASH_ACCESS_KEY` | unsplash.com/developers | ⚠️ Optional (free tier works) |
| Pexels | `PEXELS_API_KEY` | pexels.com/api | ⚠️ Optional (free tier works) |
| SendGrid | `SENDGRID_API_KEY` | sendgrid.com | ⚠️ Can use Resend instead |
| Resend | `RESEND_API_KEY` | resend.com | ⚠️ Can use SendGrid instead |
| Telegram | `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` | t.me/BotFather | ⚠️ Optional (for alerts) |

---

**Spec Written:** 2026-05-03  
**Ready for Implementation:** Yes  
**User Approval Status:** Pending Review
