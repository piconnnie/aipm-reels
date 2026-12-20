# Storyboard — aipm-043-check-the-models-json

**Topic:** The model returned JSON. Validate it anyway  
**Pillar:** B: GenAI Product Delivery · **Format:** architecture · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs and engineers wiring LLM output into product logic  
**Duration:** 24.33s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** Treat model output as untrusted input: validate shape and meaning, retry once with the error, fall back safely, and only then let code act on it.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | The model returned JSON. Check it anyway. | Practical warning | 5 | 5 | 4 | 5 | 4 | **23** |
| 2 | Valid JSON, wrong refund amount. | Failure example | 5 | 4 | 5 | 4 | 3 | **21** |
| 3 | Don’t let model output touch your database. | Rule | 3 | 4 | 4 | 3 | 5 | **19** |

**Selected:** "The model returned JSON. Check it anyway." — Highest total (23/25): names a moment every builder hits, and the reel shows exactly where the check goes.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** The model returned JSON. Check it anyway. / Valid format isn’t valid data.
- **Voiceover (if enabled):** The model returned JSON. Check it anyway.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. flow — 0:03.0 → 0:10.7 (7.7s, frames 90–319)

- **Purpose:** Show where validation sits between the model and the app.
- **On-screen copy:** STRUCTURED OUTPUT / Where the check sits. / Model output → Schema check → Retry with error → Safe fallback → App acts on it / Never pass unchecked output to code.
- **Voiceover (if enabled):** The model returns JSON text. Your code checks it against a schema. If it fails, retry once with the error. Still invalid? Use a safe fallback. Only then does your app act on it.
- **Visual composition:** Vertical pipeline of 5 nodes with flow pulse; amber callout on node 2.
- **Animation:** Nodes every 18 frames from 20; callout at 140.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.77s, tick @ 4.37s, tick @ 4.97s, tick @ 5.57s, tick @ 6.17s, low @ 7.73s

### 3. beyond-shape — 0:10.7 → 0:19.3 (8.7s, frames 320–579)

- **Purpose:** What to validate beyond the schema.
- **On-screen copy:** CHECK MORE THAN SHAPE / Valid JSON can still be wrong. / Required fields present and typed · Values inside allowed ranges · IDs exist in your system · Log every failure and retry / Strict output modes fix the shape. Your code checks the meaning.
- **Voiceover (if enabled):** Valid JSON can still be wrong. Check required fields are present and typed, values are in allowed ranges, and IDs exist in your system. Log every failure and retry. Strict output modes fix the shape; your code checks the meaning.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 10.67s, tick @ 11.57s, tick @ 12.97s, tick @ 14.37s, tick @ 15.77s, chime @ 17.33s

### 4. takeaway — 0:19.3 → 0:24.3 (5.0s, frames 580–729)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Trust the check, not the model. / Send this to your backend lead
- **Voiceover (if enabled):** Trust the check, not the model. Send this to your backend lead.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 19.33s, chime @ 21.73s

## Voiceover edit plan

Full narration is 93 words ≈ 35.8s at a conversational 2.6 words/sec, versus 24.33s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 2.7 | yes |
| flow | 7.7 | 13.1 | no — extend by ~5.9s |
| beyond-shape | 8.7 | 15.4 | no — extend by ~7.2s |
| takeaway | 5.0 | 4.6 | yes |

## Claims register

- **practitioner-opinion** — LLM structured output should be validated for schema and semantic correctness before application code acts on it, with retry and fallback paths.
