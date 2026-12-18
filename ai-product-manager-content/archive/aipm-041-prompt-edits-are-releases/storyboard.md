# Storyboard — aipm-041-prompt-edits-are-releases

**Topic:** Myth: a prompt tweak is a small change  
**Pillar:** A: AI Product Management · **Format:** myth-vs-reality · **Objective:** shares · **Depth:** intermediate  
**Audience:** PMs and engineers who edit production prompts  
**Duration:** 21s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** A prompt edit changes behaviour across every case, not just the one you looked at, so version it, re-run the eval set and roll it out like a release.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | That one-line prompt edit is a release. | Reframe | 4 | 5 | 4 | 5 | 5 | **23** |
| 2 | Your prompt tweak broke something you didn’t test. | Warning | 4 | 5 | 4 | 3 | 4 | **20** |
| 3 | Why “just tweak the prompt” goes wrong. | Explainer | 3 | 4 | 3 | 4 | 5 | **19** |

**Selected:** "That one-line prompt edit is a release." — Highest total (23/25): reframes a casual habit in five words, and the reel gives the release routine.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** That one-line prompt edit is a release. / Treat it like one.
- **Voiceover (if enabled):** That one-line prompt edit is a release. Treat it like one.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. what-happens — 0:03.0 → 0:07.3 (4.3s, frames 90–219)

- **Purpose:** Show how a small prompt edit can fix one case and break another (illustrative).
- **On-screen copy:** EXAMPLE · ILLUSTRATIVE / Fix one case, break others. / EDIT Added “keep answers short” · FIXED Long-answer complaints fixed · BROKE How-tos lost safety steps
- **Voiceover (if enabled):** An illustrative example. The edit: keep answers short. Fixed: the long-answer complaints. Broke: how-tos lost their safety steps.
- **Visual composition:** Kicker + headline; 3 tagged cards.
- **Animation:** Cards pop every 22 frames from 10.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.53s, tick @ 4.27s, tick @ 5.00s

### 3. ship-like-code — 0:07.3 → 0:16.0 (8.7s, frames 220–479)

- **Purpose:** The release routine for prompt changes.
- **On-screen copy:** SHIP PROMPTS LIKE CODE / Before a prompt change ships: / Version it, with a note on why · Re-run the full eval set · Compare with the last version · Roll out to a slice; keep rollback / No eval run, no prompt change in production.
- **Voiceover (if enabled):** Before a prompt change ships: version it, with a note on why. Re-run the full eval set. Compare with the last version. Roll out to a slice, and keep a rollback. No eval run, no prompt change in production.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 7.33s, tick @ 8.23s, tick @ 9.63s, tick @ 11.03s, tick @ 12.43s, chime @ 14.00s

### 4. takeaway — 0:16.0 → 0:21.0 (5.0s, frames 480–629)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Prompt edits are product changes. / Share with whoever owns the prompt
- **Voiceover (if enabled):** Prompt edits are product changes. Share with whoever owns the prompt.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 16.00s, chime @ 18.40s

## Voiceover edit plan

Full narration is 79 words ≈ 30.4s at a conversational 2.6 words/sec, versus 21s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 4.2 | no — extend by ~1.7s |
| what-happens | 4.3 | 6.9 | no — extend by ~3.1s |
| ship-like-code | 8.7 | 15.0 | no — extend by ~6.8s |
| takeaway | 5.0 | 4.2 | yes |

## Claims register

- **practitioner-opinion** — Prompt changes can affect behaviour beyond the case they target, so they should be versioned, evaluated against the full eval set and rolled out gradually.
- **illustrative** — Example: adding 'keep answers short' fixed long answers but removed safety steps from how-to answers.
