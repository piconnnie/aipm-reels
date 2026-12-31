# Storyboard — aipm-050-shadow-mode-or-rollout

**Topic:** Shadow mode or a small rollout: how to launch an AI feature  
**Pillar:** A: AI Product Management · **Format:** a-vs-b · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs planning the launch of an AI feature  
**Duration:** 26.67s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** Shadow mode measures how accurate the AI is on real inputs without anyone seeing it, while a small rollout shows how people use it, so pick the launch step by what you need to learn next.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | Your AI can run live before anyone sees it. | Counter-intuitive fact | 5 | 5 | 5 | 4 | 4 | **23** |
| 2 | Don’t launch your AI feature to 5% first. | Contrarian instruction | 3 | 4 | 4 | 3 | 4 | **18** |
| 3 | Shadow mode vs canary: which first? | Jargon comparison | 4 | 4 | 3 | 4 | 3 | **18** |

**Selected:** "Your AI can run live before anyone sees it." — Highest total (23/25): names a launch option many PMs haven’t used, and the reel says exactly when to pick it.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** Your AI can run live before anyone sees it. / Shadow mode vs a small rollout.
- **Voiceover (if enabled):** Your AI can run live before anyone sees it. Shadow mode versus a small rollout.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. compare — 0:03.0 → 0:13.0 (10.0s, frames 90–389)

- **Purpose:** Side-by-side on what each launch step shows you.
- **On-screen copy:** SIDE BY SIDE / What each one shows you. / QUESTION → SHADOW → SMALL ROLLOUT / Do users see the output? → No → Yes, a few · Accuracy vs humans? → Yes, real inputs → Only if labelled · How people use it? → No → Yes / Shadow still costs inference · Neither replaces an eval set
- **Voiceover (if enabled):** In shadow mode the AI runs on real inputs, users never see the output, and you compare it with what humans did. A small rollout shows a few users, so you learn how people use it. Shadow still costs inference, and neither replaces an eval set.
- **Visual composition:** Legend QUESTION → SHADOW → SMALL ROLLOUT; 3 rows; 2 notes.
- **Animation:** Rows every 45 frames from 30; notes from 180.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 4.07s, tick @ 5.57s, tick @ 7.07s, tick @ 9.07s, tick @ 10.07s

### 3. choose — 0:13.0 → 0:21.7 (8.7s, frames 390–649)

- **Purpose:** Choose shadow when… / choose rollout when…
- **On-screen copy:** HOW TO CHOOSE / Pick by what you must learn. / Shadow: one wrong answer is costly · Shadow: humans already do this task · Rollout: you need real usage signal · Rollout: mistakes are easy to undo / Often both: shadow first, then a few users.
- **Voiceover (if enabled):** Pick shadow when one wrong answer is costly, or when humans already do the task so you can compare. Pick a small rollout when you need real usage signal and mistakes are easy to undo. Often it’s both: shadow first, then a few users.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 13.00s, tick @ 13.90s, tick @ 15.30s, tick @ 16.70s, tick @ 18.10s, chime @ 19.67s

### 4. takeaway — 0:21.7 → 0:26.7 (5.0s, frames 650–799)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Learn accuracy in the dark, then usage. / Save this for your next AI launch plan
- **Voiceover (if enabled):** Learn accuracy in the dark, then usage. Save this for your next AI launch plan.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 21.67s, chime @ 24.07s

## Voiceover edit plan

Full narration is 120 words ≈ 46.2s at a conversational 2.6 words/sec, versus 26.67s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 5.8 | no — extend by ~3.3s |
| compare | 10.0 | 17.7 | no — extend by ~8.2s |
| choose | 8.7 | 16.9 | no — extend by ~8.8s |
| takeaway | 5.0 | 5.8 | no — extend by ~1.3s |

## Claims register

- **practitioner-opinion** — Shadow mode (running the AI on real inputs with hidden output and comparing it with human decisions) measures accuracy without user risk, while a small rollout reveals real usage; teams often use shadow mode first when errors are costly.
