# diary-to-video

A [Claude Code](https://claude.com/claude-code) / Codex **skill** that turns an
English diary entry into a finished vertical **1080×1920 short video** for
TikTok / Reels / 小红书 — ElevenLabs voiceover, line-by-line captions synced to
the speech, a photographic "writing a diary" background with slow Ken Burns
motion, a serif masthead with a dated journal line, film-grain ambience, and
auto-coloured key words.

https://github.com/superchaospc/diary-to-video

> **What this repo is.** This is the *operating manual* (a `SKILL.md`), not a
> standalone app. It teaches an agent how to drive a local
> [HyperFrames](https://www.npmjs.com/package/hyperframes)-based render engine
> correctly — the non-obvious parts that are easy to get wrong (caption↔speech
> alignment, voice pacing, deterministic rendering, emphasis markup). The render
> engine itself (a small Node project that emits the HyperFrames composition) is
> personal and lives outside this repo. The skill assumes that engine exists at
> `~/diary-video-mvp`; adapt the path/commands to your own setup.

## The pipeline

```
diary.txt → ② TTS (ElevenLabs) → narration.wav
          → ③ transcribe (Whisper) → word timing
          → ④ align captions + emit the HyperFrames composition
          → ⑤ render → output/<name>.mp4
          → ⑥ social caption + hashtags
```

## What the skill encodes

The value here is the hard-won, non-obvious knowledge:

- **Caption ↔ speech alignment.** Captions are aligned to Whisper word
  timestamps by sequential word count, so the diary must be written as caption
  units (one short line each) whose whitespace-token counts match the spoken
  words. The skill spells out the traps that silently break this: standalone
  em-dashes, and hyphenated compounds that are spoken as several words.
- **Emphasis colouring.** Wrap the key/interesting word in each line in
  `*asterisks*`; it renders in a warm-gold accent. Asterisks are stripped before
  TTS and add no token, so alignment is untouched. Multi-word phrases work.
- **Voice pacing.** `ELEVEN_SPEED` (ElevenLabs `voice_settings.speed`) controls
  how fast the read is, without re-authoring anything.
- **Deterministic, dated masthead.** The weekday + date line is computed at build
  time from `DIARY_DATE=YYYY-MM-DD` and baked in, so the composition stays
  seek-deterministic (no runtime `Date`).
- **Verify before done.** Renders are silent on visual bugs, so always grab a
  couple of frames and actually look before shipping.

See [`SKILL.md`](./SKILL.md) for the full manual.

## Install

**Claude Code** — clone into your skills directory:

```bash
git clone https://github.com/superchaospc/diary-to-video \
  ~/.claude/skills/diary-to-video
```

**Codex** — Claude Code and Codex share the identical skill format, so symlink it
into Codex's skill dirs (don't rewrite it into `AGENTS.md` — that strips the
frontmatter Codex needs to auto-discover it):

```bash
ln -s ~/.claude/skills/diary-to-video ~/.codex/skills/diary-to-video
ln -s ~/.claude/skills/diary-to-video ~/.agents/skills/diary-to-video
```

Then start a new session. The skill auto-triggers whenever you paste a diary /
journal entry and ask for a short video ("日记转视频", "make today's diary
video", "把这篇日记做成视频"), or ask to re-render with a different voice, speed,
font, or background.

## Requirements

- An agent that loads `SKILL.md` skills (Claude Code or Codex)
- A local HyperFrames diary render engine (the skill drives `~/diary-video-mvp`)
- [HyperFrames](https://www.npmjs.com/package/hyperframes) CLI, a Python venv for
  Whisper, and an ElevenLabs API key (in the engine's gitignored `.env`)

## License

[MIT](./LICENSE) © superchaospc
