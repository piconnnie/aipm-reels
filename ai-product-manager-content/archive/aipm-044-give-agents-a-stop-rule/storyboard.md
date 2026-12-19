# Storyboard — aipm-044-give-agents-a-stop-rule

**Topic:** What stops your agent at step 40?  
**Pillar:** C: Agentic AI · **Format:** poc-to-production · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs taking an agent from demo to production  
**Duration:** 24.33s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** Production agents need explicit stop conditions — step budget, time and cost ceilings, a repeated-failure stop and a human handoff — because demos never exercise them.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | What stops your agent at step 40? | Pointed question | 5 | 5 | 5 | 4 | 4 | **23** |
| 2 | Your agent demo never had to stop. | Observation | 4 | 5 | 4 | 4 | 4 | **21** |
| 3 | Agents need a budget, not just a goal. | Rule | 3 | 4 | 3 | 4 | 5 | **19** |

**Selected:** "What stops your agent at step 40?" — Highest total (23/25): a concrete question with no comfortable answer, and the reel shows the four limits.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** What stops your agent at step 40? / Demos end. Loops don’t.
- **Voiceover (if enabled):** What stops your agent at step forty? Demos end. Loops don't.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. the-loop — 0:03.0 → 0:10.7 (7.7s, frames 90–319)

- **Purpose:** Show how a missing stop condition becomes a runaway loop.
- **On-screen copy:** THE DEMO NEVER HIT THIS / How it runs away. / Agent plans → Calls a tool → Tool times out → Retries same call → Cost grows / Nothing told it when to stop.
- **Voiceover (if enabled):** The agent plans, calls a tool, the tool times out, and it retries the same call. Again. Cost grows and the user waits. Nothing told it when to stop.
- **Visual composition:** Vertical pipeline of 5 nodes with flow pulse; amber callout on node 4.
- **Animation:** Nodes every 18 frames from 20; callout at 140.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.77s, tick @ 4.37s, tick @ 4.97s, tick @ 5.57s, tick @ 6.17s, low @ 7.73s

### 3. limits — 0:10.7 → 0:19.3 (8.7s, frames 320–579)

- **Purpose:** The production requirements.
- **On-screen copy:** PRODUCTION NEEDS / Limits the demo never hit. / A step budget per task · A time and cost ceiling · Stop after repeated failed calls · Hand off to a human, with context / Design what the user sees when it stops.
- **Voiceover (if enabled):** Production needs limits the demo never hit: a step budget per task, a time and cost ceiling, a stop after repeated failed calls, and a handoff to a human, with context. Design what the user sees when it stops.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 10.67s, tick @ 11.57s, tick @ 12.97s, tick @ 14.37s, tick @ 15.77s, chime @ 17.33s

### 4. takeaway — 0:19.3 → 0:24.3 (5.0s, frames 580–729)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Budget steps before you ship the agent. / Save this for your agent launch review
- **Voiceover (if enabled):** Budget the steps before you ship the agent. Save this for your agent launch review.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 19.33s, chime @ 21.73s

## Voiceover edit plan

Full narration is 94 words ≈ 36.2s at a conversational 2.6 words/sec, versus 24.33s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 4.2 | no — extend by ~1.7s |
| the-loop | 7.7 | 11.2 | no — extend by ~4.0s |
| limits | 8.7 | 15.0 | no — extend by ~6.8s |
| takeaway | 5.0 | 5.8 | no — extend by ~1.3s |

## Claims register

- **practitioner-opinion** — Production AI agents need explicit stop conditions such as step budgets, time and cost ceilings, repeated-failure limits and human handoff.
