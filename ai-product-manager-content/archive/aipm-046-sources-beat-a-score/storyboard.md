# Storyboard — aipm-046-sources-beat-a-score

**Topic:** Show users a confidence score or show them the sources?  
**Pillar:** A: AI Product Management · **Format:** a-vs-b · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs and designers shipping AI answers to users  
**Duration:** 23.17s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** A confidence percentage asks users to trust the answer; sources and a plain 'check this' state let them verify it, so they catch more wrong answers.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | “92% sure” doesn’t tell users what to check. | Concrete UI moment | 5 | 5 | 4 | 4 | 4 | **22** |
| 2 | Stop putting percentages on AI answers. | Instruction | 3 | 4 | 4 | 3 | 5 | **19** |
| 3 | Your confidence badge isn’t helping anyone. | Call-out | 3 | 4 | 4 | 3 | 4 | **18** |

**Selected:** "“92% sure” doesn’t tell users what to check." — Highest total (22/25): a specific UI element everyone has seen, and the reel answers what to show instead.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** “92% sure” doesn’t tell users what to check. / Show the sources instead.
- **Voiceover (if enabled):** “92% sure” doesn’t tell users what to check. Show the sources instead.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. caught — 0:03.0 → 0:08.5 (5.5s, frames 90–254)

- **Purpose:** Show the difference in caught errors with a labelled illustration.
- **On-screen copy:** SAME WRONG ANSWER [ILLUSTRATIVE] / SCORE BADGE ONLY 1 in 5 / SOURCES + “CHECK THIS” 3 in 5 / Users verify what they can see.
- **Voiceover (if enabled):** Illustrative: with only a score badge, one in five users spot the wrong answer. With sources and a check-this note, three in five do. Users verify what they can see.
- **Visual composition:** ILLUSTRATIVE badge; warning bar vs success bar; conclusion.
- **Animation:** Left at 4, right at 30 with count-up; conclusion at 84.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.33s, chime @ 4.20s, impact @ 5.87s

### 3. what-to-show — 0:08.5 → 0:18.2 (9.7s, frames 255–544)

- **Purpose:** What to show instead of, or alongside, a score.
- **On-screen copy:** WHAT TO SHOW / Help users check the answer. / Factual answer? Link each claim to its source · Weak support? Say “check this” in plain words · Show a % only if you’ve tested it’s calibrated · Make checking one click, not a new search / A number asks for trust. A source lets users check.
- **Voiceover (if enabled):** Link each claim to its source. When support is weak, say check this in plain words. Show a percentage only if you’ve tested it’s calibrated. Make checking one click. A number asks for trust; a source lets users check.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 8.50s, tick @ 9.40s, tick @ 10.80s, tick @ 12.20s, tick @ 13.60s, chime @ 15.17s

### 4. takeaway — 0:18.2 → 0:23.2 (5.0s, frames 545–694)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Show how to check, not how sure. / Save this for your next AI UX review
- **Voiceover (if enabled):** Show how to check, not how sure. Save this for your next AI UX review.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 18.17s, chime @ 20.57s

## Voiceover edit plan

Full narration is 96 words ≈ 36.9s at a conversational 2.6 words/sec, versus 23.17s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 4.6 | no — extend by ~2.1s |
| caught | 5.5 | 11.5 | no — extend by ~6.5s |
| what-to-show | 9.7 | 15.0 | no — extend by ~5.8s |
| takeaway | 5.0 | 5.8 | no — extend by ~1.3s |

## Claims register

- **practitioner-opinion** — Showing sources and a plain 'check this' state usually helps users judge AI answers better than an untested confidence percentage.
- **illustrative** — 1 in 5 users spot a wrong answer with a score badge only vs 3 in 5 with sources and a check-this note.
