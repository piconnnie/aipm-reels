# Storyboard — aipm-051-plan-the-bad-day

**Topic:** Your model API will have a bad day. Plan for it  
**Pillar:** B: GenAI Product Delivery · **Format:** poc-to-production · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs and engineers shipping features on hosted model APIs  
**Duration:** 24.33s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** A demo assumes the model API always answers fast, but in production it will sometimes be slow, rate-limited or down, so the feature needs a designed bad-day path: a timeout, one retry, a tested fallback and an honest message.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | Your model API will go down. Then what? | Inevitable scenario | 5 | 5 | 4 | 5 | 5 | **24** |
| 2 | Your AI feature has a single point of failure. | Architecture call-out | 4 | 4 | 4 | 4 | 3 | **19** |
| 3 | What happens when the AI says nothing? | Mystery | 3 | 4 | 4 | 3 | 3 | **17** |

**Selected:** "Your model API will go down. Then what?" — Highest total (24/25): a scenario every team will hit, framed as a question the reel answers with a concrete path.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** Your model API will go down. Then what? / The demo never planned for it.
- **Voiceover (if enabled):** Your model API will go down. Then what? The demo never planned for it.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. bad-day-path — 0:03.0 → 0:10.7 (7.7s, frames 90–319)

- **Purpose:** Show the request path when the primary model is slow or down.
- **On-screen copy:** THE BAD-DAY PATH / Plan it before you need it. / User asks → Primary model → Retry once → Fallback model → Honest answer / Run your eval set on the fallback too.
- **Voiceover (if enabled):** The user asks. The primary model is slow or down. Retry once, then stop. Switch to a smaller fallback model, and tell the user the answer may be limited. Run your eval set on the fallback too.
- **Visual composition:** Vertical pipeline of 5 nodes with flow pulse; amber callout on node 4.
- **Animation:** Nodes every 18 frames from 20; callout at 140.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.77s, tick @ 4.37s, tick @ 4.97s, tick @ 5.57s, tick @ 6.17s, low @ 7.73s

### 3. decide-now — 0:10.7 → 0:19.3 (8.7s, frames 320–579)

- **Purpose:** The production requirements.
- **On-screen copy:** DECIDE BEFORE LAUNCH / Not during the outage. / A timeout users can live with · One retry, then stop · A fallback you’ve evaluated · A plain message when all fails / Practise the outage before it’s real.
- **Voiceover (if enabled):** Decide before launch, not during the outage: a timeout users can live with, one retry then stop, a fallback you’ve evaluated, and a plain message when everything fails. Practise the outage before it’s real.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 10.67s, tick @ 11.57s, tick @ 12.97s, tick @ 14.37s, tick @ 15.77s, chime @ 17.33s

### 4. takeaway — 0:19.3 → 0:24.3 (5.0s, frames 580–729)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Every AI feature needs a bad-day mode. / Save this for your launch checklist
- **Voiceover (if enabled):** Every AI feature needs a bad-day mode. Save this for your launch checklist.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 19.33s, chime @ 21.73s

## Voiceover edit plan

Full narration is 98 words ≈ 37.7s at a conversational 2.6 words/sec, versus 24.33s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 5.4 | no — extend by ~2.9s |
| bad-day-path | 7.7 | 14.2 | no — extend by ~7.1s |
| decide-now | 8.7 | 13.1 | no — extend by ~4.9s |
| takeaway | 5.0 | 5.0 | no — extend by ~0.5s |

## Claims register

- **practitioner-opinion** — Production LLM features should handle slow, rate-limited or unavailable model APIs with timeouts, bounded retries, an evaluated fallback model and a clear degraded-mode message.
