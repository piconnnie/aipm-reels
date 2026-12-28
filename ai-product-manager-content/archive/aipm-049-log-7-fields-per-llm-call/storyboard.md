# Storyboard — aipm-049-log-7-fields-per-llm-call

**Topic:** Log one LLM call so you can debug it next month  
**Pillar:** B: GenAI Product Delivery · **Format:** build-with-me · **Objective:** saves · **Depth:** intermediate  
**Audience:** PMs and engineers running LLM features in production  
**Duration:** 22.5s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** To explain or reproduce a bad AI answer you need the prompt version, model, input, retrieved documents, exact output, latency/tokens and the user's next action logged for every call.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | You can’t fix an answer you didn’t log. | Rule | 4 | 5 | 4 | 5 | 4 | **22** |
| 2 | A user says the AI was wrong. Now what? | Scenario | 4 | 5 | 4 | 4 | 4 | **21** |
| 3 | Seven fields every LLM call should log. | List promise | 4 | 4 | 3 | 4 | 5 | **20** |

**Selected:** "You can’t fix an answer you didn’t log." — Highest total (22/25): a crisp rule that the log template and the illustrative comparison then make concrete.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** You can’t fix an answer you didn’t log. / Log these 7 fields per call.
- **Voiceover (if enabled):** You can’t fix an answer you didn’t log. Log these seven fields per call.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. log — 0:03.0 → 0:12.0 (9.0s, frames 90–359)

- **Purpose:** Show the fields of one logged LLM call (fictional values).
- **On-screen copy:** ONE CALL, LOGGED / Seven fields, every call. / prompt_version: v14 · model: small-v2 · input: user msg + context · retrieved: doc_118, doc_402 · output: exactly what was shown · latency 2.1 s · 3.1k tokens · user_next: edited, then copied
- **Voiceover (if enabled):** Seven fields, every call: prompt version, model, the input, which documents were retrieved, the exact output, latency and tokens, and what the user did next. Example values only.
- **Visual composition:** Terminal window 'llm_call.log' with deterministic typing.
- **Animation:** Lines type in at their cue frames.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 4.33s, tick @ 5.33s, tick @ 6.33s, tick @ 7.33s, tick @ 8.33s, tick @ 9.33s

### 3. debug — 0:12.0 → 0:17.5 (5.5s, frames 360–524)

- **Purpose:** Show how much faster a logged failure is to explain (illustrative).
- **On-screen copy:** SAME BAD ANSWER [ILLUSTRATIVE] / NO CALL LOG ~2 days / WITH CALL LOG ~20 min / Log it before you need it.
- **Voiceover (if enabled):** Illustrative: about two days to find the cause without a call log, about twenty minutes with one. The wrong document was retrieved. Log it before you need it.
- **Visual composition:** ILLUSTRATIVE badge; warning bar vs success bar; conclusion.
- **Animation:** Left at 4, right at 30 with count-up; conclusion at 84.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 12.00s, tick @ 12.33s, chime @ 13.20s, impact @ 14.87s

### 4. takeaway — 0:17.5 → 0:22.5 (5.0s, frames 525–674)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Log the call before the complaint. / Send this to whoever owns your logs
- **Voiceover (if enabled):** Log the call before the complaint. Send this to whoever owns your logs.
- **Visual composition:** Takeaway lines, last highlighted; CTA pill; end card.
- **Animation:** Lines rise; CTA at 40; end card at 70.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 17.50s, chime @ 19.90s

## Voiceover edit plan

Full narration is 83 words ≈ 31.9s at a conversational 2.6 words/sec, versus 22.5s of picture.
Voiceover is OFF for this cut (no TTS provider configured). To add it: generate or record one file per the SRT below, save to public/audio/<id>-vo.wav, set audio.voiceover and brief.voiceover=true, lower audio.bedVolume to ~0.25, and re-render. If any scene narration runs longer than its picture, extend that scene's durationInFrames rather than speeding up the read.

| Scene | Picture (s) | Narration est. (s) | Fits? |
|---|---|---|---|
| hook | 3.0 | 5.4 | no — extend by ~2.9s |
| log | 9.0 | 10.8 | no — extend by ~2.3s |
| debug | 5.5 | 10.8 | no — extend by ~5.8s |
| takeaway | 5.0 | 5.0 | no — extend by ~0.5s |

## Claims register

- **practitioner-opinion** — Logging prompt version, model, input, retrieved documents, exact output, latency/tokens and the user's next action per LLM call makes bad answers reproducible and explainable.
- **illustrative** — About 2 days to find the cause of a bad answer without a call log vs about 20 minutes with one.
