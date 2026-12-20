# Storyboard — aipm-045-remove-a-step-for-each-ai

**Topic:** Rolling out an AI tool without changing the workflow around it  
**Pillar:** D: Enterprise AI · **Format:** mistake · **Objective:** shares · **Depth:** beginner  
**Audience:** PMs and ops leads running internal AI rollouts  
**Duration:** 18s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** AI adoption stalls when the old process still has to be done in parallel; for each step the AI takes on, remove or merge an old one.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | The AI tool launched. The old process stayed. | Story | 4 | 5 | 4 | 5 | 4 | **22** |
| 2 | Your team is doing the work twice. | Call-out | 3 | 4 | 4 | 3 | 5 | **19** |
| 3 | AI rollouts fail in the workflow, not the model. | Thesis | 3 | 5 | 3 | 4 | 4 | **19** |

**Selected:** "The AI tool launched. The old process stayed." — Highest total (22/25): a concrete before/after story, and the reel flips each surviving step into a redesigned one.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** The AI tool launched. The old process stayed. / So people did both.
- **Voiceover (if enabled):** The AI tool launched. The old process stayed. So people did both.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. still-there — 0:03.0 → 0:06.7 (3.7s, frames 90–199)

- **Purpose:** Show the old steps that survive an AI rollout.
- **On-screen copy:** WHAT STAYED / Same steps, plus AI. / STILL THERE Manual summary still required · STILL THERE Old approval form unchanged · STILL THERE Report built the old way
- **Voiceover (if enabled):** What stayed: the manual summary is still required. The old approval form is unchanged. The report is built the old way.
- **Visual composition:** Kicker + headline; 3 tagged cards.
- **Animation:** Cards pop every 14 frames from 10.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, low @ 3.53s, low @ 4.00s, low @ 4.47s

### 3. redesign — 0:06.7 → 0:13.0 (6.3s, frames 200–389)

- **Purpose:** Show the redesigned workflow.
- **On-screen copy:** REDESIGN THE WORK / Remove a step for each AI step. / REPLACED AI draft is the record · MERGED Approve on the AI draft itself · REPLACED Report fed from AI output
- **Voiceover (if enabled):** Redesign the work: the AI draft becomes the summary of record. Approval happens on the draft itself. The report is fed from AI output.
- **Visual composition:** Same card stack (hard cut), new headline; each card flips to its counterpart.
- **Animation:** Flips every 30 frames from 24; ~2.5s hold.
- **Transition in:** cut
- **Sound cues:** tick @ 7.70s, tick @ 8.70s, chime @ 9.70s

### 4. takeaway — 0:13.0 → 0:18.0 (5.0s, frames 390–539)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** If no step goes away, AI is extra work. / Share with whoever runs the rollout
- **Voiceover (if enabled):** If no step goes away, AI is extra work. Share with whoever runs the rollout.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 13.00s, chime @ 15.40s

## Voiceover edit plan

Full narration is 72 words ≈ 27.7s at a conversational 2.6 words/sec, versus 18s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 4.6 | no — extend by ~2.1s |
| still-there | 3.7 | 8.1 | no — extend by ~4.9s |
| redesign | 6.3 | 9.2 | no — extend by ~3.4s |
| takeaway | 5.0 | 5.8 | no — extend by ~1.3s |

## Claims register

- **practitioner-opinion** — AI tool adoption stalls when the previous process still has to be done in parallel; workflows should be redesigned so AI steps replace old ones.
