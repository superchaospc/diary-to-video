---
name: diary-to-video
description: >-
  Turn an English diary / journal entry into a finished vertical 1080×1920 short
  video (TikTok/Reels/小红书): ElevenLabs voiceover + line-by-line captions synced
  to the speech, a photographic "writing a diary" background with Ken Burns
  motion, a "Wayne's Diary" masthead, and film-grain ambience. Use this WHENEVER
  the user pastes or points to a diary/journal/日记 entry and wants it turned into
  a short video, says things like "make today's diary video", "日记转视频",
  "把这篇日记做成视频", "生成今天的日记短视频", or asks to re-render this pipeline with a
  different voice, speed, font, or background — even if they never name the
  project. Drives the existing engine at ~/diary-video-mvp. Do NOT use it for
  unrelated video work that merely shares a keyword: editing or cutting an
  existing recording, burning .srt subtitles into a finished mp4, plain
  transcription, a standalone ElevenLabs voiceover with no video, a photo
  slideshow, turning a website into a promo, or a generic HyperFrames / Remotion
  animation.
---

# Diary → short video

This skill drives the user's working pipeline at **`~/diary-video-mvp`** (a git
repo). That directory is the source of truth: the render engine, the Python 3.12
venv (Kokoro/Whisper), the gitignored `.env` (ElevenLabs key + voice + speed),
the AI portrait backgrounds in `assets/`, and the tuned `build-index.mjs`. This
skill is the *operating manual* — it captures the non-obvious knowledge needed to
run that engine correctly, not a re-implementation. Always work inside
`~/diary-video-mvp`; never copy the scripts elsewhere.

## What it produces

A ~40–60s vertical (1080×1920) MP4 in `output/`:
- ElevenLabs voiceover (Wayne's voice) of the diary text
- Captions appearing line-by-line, each synced to when those words are spoken
- A photographic background (two "writing a diary" portraits) with a slow Ken
  Burns push and one crossfade at the midpoint
- A top-centre **Wayne's Diary** masthead (Fraunces italic serif)
- Film grain, vignette, drifting dust, dark scrim for caption legibility

## The pipeline (6 steps)

```
diary.txt → ② TTS (ElevenLabs) → narration.wav
          → ③ transcribe (Whisper small.en) → transcript.json (word timing)
          → ④ build-captions.mjs (align) + build-index.mjs (emit index.html)
          → ⑤ hyperframes render → output/<name>.mp4
          → ⑥ social caption + hashtags (.txt, written by Claude)
```

Steps 2–5 are wrapped by `./run.sh [name]`, but **run them by hand the first time
for a new entry** so you can catch the word-count alignment check (see below)
before the slow render.

## Step 1 — Author `diary.txt` (THE critical step)

The whole pipeline hinges on one invariant: **`build-captions.mjs` aligns diary
lines to Whisper word timestamps by sequential word count, and aborts if the
counts don't match.** So the diary must be written as *caption units, one per
line*, where each line's whitespace-token count equals the number of words
ElevenLabs will actually speak. Get this right and everything downstream is exact
and deterministic; get it wrong and the build aborts (or, worse, captions drift).

Rules when turning a user's raw paragraph into `diary.txt`:

- **One short caption per line.** Break long sentences at natural phrase
  boundaries (3–12 words/line). Each line becomes one on-screen caption.
- **No standalone punctuation tokens.** A spaced em-dash ` — ` counts as its own
  word in the diary but Whisper emits no word for it → mismatch. Replace
  `spot her — I guess` with two lines, or `Then — of all times —` with
  `Then, of all times,`. Commas/periods/ellipses are fine because they *attach*
  to a word (no extra token).
- **No hyphenated compounds that are spoken as several words.**
  `"why-am-I-like-this"` is one token in the file but five spoken words → drift.
  Write it as `why am I like this` (drop the hyphens and the quotes).
- **Spell out anything read as multiple words** the same way it's spoken.
- Preserve the user's voice and meaning — this is light editing for the medium,
  not rewriting. The diary is personal; keep it faithful.
- Punctuation is your pacing tool: commas/periods/`...` become the voiceover's
  pauses, so break for breath where it should feel reflective.
- **Highlight the key / interesting word in each line** by wrapping it in
  `*asterisks*` — e.g. `Ran into my *crush* at the gym again today.` It renders
  in a warm-gold accent (`HL_COLOR` in build-index.mjs), like ink emphasis. This
  is a semantic call: pick the single most emotionally resonant or surprising
  word (or short phrase) per line; skip lines where nothing stands out — sparse
  reads as intentional. Asterisks are stripped before TTS and don't change the
  whitespace word count, so alignment is unaffected. Multi-word phrases work too
  (`*why am I like this*`).

Write the cleaned lines to `~/diary-video-mvp/diary.txt` (one caption per line).

## Steps 2–4 — Voice, transcribe, align (validate before rendering)

Run these from inside the repo with the venv on PATH and `.env` loaded:

```bash
cd ~/diary-video-mvp
export PATH="$PWD/.venv/bin:$PATH"          # hyperframes findPython only honours `which python3`
set -a && . ./.env && set +a                # ELEVENLABS_API_KEY, ELEVEN_VOICE_ID, ELEVEN_SPEED

node tts_elevenlabs.mjs                      # → narration.wav  (uses Wayne's voice + ELEVEN_SPEED)
npx hyperframes transcribe narration.wav --model small.en   # → transcript.json
node build-captions.mjs                      # → captions.json  (ABORTS on word-count mismatch)
```

If `build-captions.mjs` prints `WORD COUNT MISMATCH`, fix `diary.txt` (almost
always a stray em-dash or a hyphenated compound — see Step 1) and re-run from
`node build-captions.mjs` (no need to redo TTS unless you changed the text).
A clean run prints `OK: N caption lines, M words aligned.`

**Voice speed** is controlled by `ELEVEN_SPEED` in `.env` (ElevenLabs
`voice_settings.speed`, range ~0.7–1.2, default 1.0; currently **1.1**). Raise it
for a brisker read, lower for slower/more sombre. Other voice knobs:
`ELEVEN_VOICE_ID`, `ELEVEN_STABILITY`, `ELEVEN_SIMILARITY`, `ELEVEN_STYLE`
(`node list_voices.mjs` lists the account's voices). If `ELEVENLABS_API_KEY` is
absent, `run.sh` falls back to local Kokoro TTS.

## Step 5 — Build + render

```bash
DIARY_DATE=2026-06-16 node build-index.mjs   # → index.html (captions baked in, GSAP timeline)
npx hyperframes render --output output/<name>.mp4   # ~1.5–2 min; auto-finds index.html
```

Set **`DIARY_DATE=YYYY-MM-DD`** to the entry's date — it's baked into the
masthead dateline (e.g. "Tuesday, June 16, 2026"). Omit it and it defaults to
today (local). The weekday is computed at build time, so it stays in sync.

Name the output for the entry (e.g. `output/2026-06-16-gym.mp4`) so you don't
clobber previous videos. `index.html` is a generated artifact (gitignored).

The look lives in the tunable constants block at the top of `build-index.mjs`:
background Ken Burns (`BG_SCALE_*`, `BG_XFADE`), scrim depth (`SCRIM_*`), the
masthead text (`BRAND`), dust/grain/camera, plus the Fraunces font loaded via a
Google Fonts `<link>` (render has network). Captions are `.cap`; the masthead is
`.cap`-level overlay outside the scaled `.scene` so it stays crisp.

## Step 6 — Social caption

Write `output/<name>.txt` with a title/hook + a short caption + hashtags matched
to the entry's tone and platform (TikTok / Reels / 小红书). The user posts
manually — this pipeline is semi-auto by design (no platform APIs).

## Verify before declaring done

Renders are silent on visual bugs, so always spot-check frames (don't just trust
exit code). Pull the long-caption frame and an end frame and actually look:

```bash
ffmpeg -y -loglevel error -ss 5  -i output/<name>.mp4 -frames:v 1 /tmp/d1.png
ffmpeg -y -loglevel error -ss 40 -i output/<name>.mp4 -frames:v 1 /tmp/d2.png
```

Read those PNGs and confirm: captions wrap with side padding (not touching the
edge), white text legible over the photo, masthead present and crisp, crossfade
landed. Then `open output/<name>.mp4` for the user.

## Tests & conventions

- The engine has `node:test` tests: `node --test "test/*.test.mjs"` (Node 25
  needs the glob form; `node --test test/` errors). Run them after editing
  `build-index.mjs`.
- It's a git repo on `main`. Commit source changes (`*.mjs`, `test/`, `diary.txt`,
  `assets/*.jpg`) with a clear message; **never commit `.env`** (gitignored — it
  holds the API key) and don't commit `index.html`/`narration.*`/`output/*`.
- End commit messages with the project's Co-Authored-By trailer.

## Quick path for a brand-new entry

1. Sanitize the user's text into caption lines → write `diary.txt`.
2. `cd ~/diary-video-mvp && export PATH="$PWD/.venv/bin:$PATH" && set -a && . ./.env && set +a`
3. `node tts_elevenlabs.mjs && npx hyperframes transcribe narration.wav --model small.en && node build-captions.mjs` — confirm `OK: …` (fix diary.txt on mismatch).
4. `DIARY_DATE=<entry-date> node build-index.mjs && npx hyperframes render --output output/<name>.mp4`
5. Grab two frames, eyeball them, `open` the video.
6. Offer the Step 6 social caption.
