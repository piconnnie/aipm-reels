# Storyboard — aipm-047-smallest-tool-that-does-the-job

**Topic:** Give your agent the smallest tools that do the job  
**Pillar:** C: Agentic AI · **Format:** architecture · **Objective:** shares · **Depth:** intermediate  
**Audience:** PMs and engineers designing tools for AI agents  
**Duration:** 24.33s @ 30fps · 1080×1920 · **Voiceover:** off

**Core insight (one sentence):** Agents will sometimes make the wrong call, so design each tool with the least privilege it needs: split read from write, scope credentials, and enforce caps in code so a wrong call can only do small damage.

## Hook options

| # | Hook | Angle | Spec | Rel | Cur | Cred | Comp | Total |
|---|---|---|---|---|---|---|---|---|
| 1 ✅ | Why does your agent have admin keys? | Pointed question | 5 | 5 | 5 | 4 | 4 | **23** |
| 2 | Your agent can do anything its tools can. | Thesis | 3 | 5 | 4 | 5 | 4 | **21** |
| 3 | One bad tool call shouldn’t cost you much. | Outcome | 3 | 4 | 3 | 4 | 5 | **19** |

**Selected:** "Why does your agent have admin keys?" — Highest total (23/25): a specific, slightly uncomfortable question, and the reel shows where the limits should live instead.

## Scene-by-scene

### 1. hook — 0:00.0 → 0:03.0 (3.0s, frames 0–89)

- **Purpose:** State the idea so it is clear from frame 0.
- **On-screen copy:** Why does your agent have admin keys? / Smaller tools, smaller mistakes.
- **Voiceover (if enabled):** Why does your agent have admin keys? Smaller tools, smaller mistakes.
- **Visual composition:** Display headline with highlighted phrase; slate sub-line.
- **Animation:** Readable on frame 0; underline sweep at 6; sub rises at 18.
- **Transition in:** none (first frame fully composed)
- **Sound cues:** impact @ 0.20s

### 2. flow — 0:03.0 → 0:10.7 (7.7s, frames 90–319)

- **Purpose:** Show where an agent's permissions are actually enforced.
- **On-screen copy:** TOOL PERMISSIONS / Where the limits live. / Agent asks → Read or write? → Scoped key → Limit check → Runs or escalates / Caps on amount and target live in code, not in the prompt.
- **Voiceover (if enabled):** The agent asks for a tool call. Is it a read or a write? Use a key scoped to this user only. Your code checks the limits. Then it runs, or goes to a human.
- **Visual composition:** Vertical pipeline of 5 nodes with flow pulse; amber callout on node 4.
- **Animation:** Nodes every 18 frames from 20; callout at 140.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 3.00s, tick @ 3.77s, tick @ 4.37s, tick @ 4.97s, tick @ 5.57s, tick @ 6.17s, low @ 7.73s

### 3. shrink — 0:10.7 → 0:19.3 (8.7s, frames 320–579)

- **Purpose:** How to shrink each tool's blast radius.
- **On-screen copy:** SHRINK EACH TOOL / A wrong call does small damage. / Separate read tools from write tools · Scope each key to this user and this task · Cap amounts and targets in code · Log every call with its arguments / A prompt asks nicely. A permission enforces.
- **Voiceover (if enabled):** Separate read tools from write tools. Scope each key to this user and this task. Cap amounts and targets in code. Log every call with its arguments. A prompt asks nicely; a permission enforces.
- **Visual composition:** 4 numbered items; cyan rule box.
- **Animation:** Items every 42 frames from 24; rule at 198.
- **Transition in:** fade-up
- **Sound cues:** whoosh @ 10.67s, tick @ 11.57s, tick @ 12.97s, tick @ 14.37s, tick @ 15.77s, chime @ 17.33s

### 4. takeaway — 0:19.3 → 0:24.3 (5.0s, frames 580–729)

- **Purpose:** Memorable rule + one CTA.
- **On-screen copy:** Size each tool for its worst call. / Send this to whoever wires your tools
- **Voiceover (if enabled):** Size each tool for its worst call. Send this to whoever wires your tools.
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
| flow | 7.7 | 13.5 | no — extend by ~6.3s |
| shrink | 8.7 | 13.1 | no — extend by ~4.9s |
| takeaway | 5.0 | 5.4 | no — extend by ~0.9s |

## Claims register

- **practitioner-opinion** — Agent tools should follow least privilege: separate read and write tools, task-scoped credentials, and limits enforced in code rather than in prompts.
