# YouTube Digest

An Orca bot that turns a YouTube video into a short digest and answers
follow-up questions about it.

## Requirements

- **Handy** (`/Applications/Handy.app`) with at least one transcription model
  downloaded and selected in the app. `yt-transcribe` uses whichever model is
  currently selected in Handy (no model is hardcoded; override with
  `--model /path/to/model.gguf` if needed). Tested with Parakeet Ultra (Q8_0)
  and Handy 0.10.3. The Handy app does not need to be open while transcribing.
- **Python 3**
- **ffmpeg** (`brew install ffmpeg`)
- **yt-dlp** for YouTube URLs (`brew install yt-dlp`) — if missing, the tool
  falls back to `uvx yt-dlp` when `uv` is available. Current YouTube extraction
  may also need `yt-dlp-ejs` and a JS runtime (e.g. Deno or Node); if a link
  fails, check yt-dlp's error output first.

## Files

- `SOUL.md` — the bot's soul / system prompt.
- `TEMPLATE.md` — the response template for digests and follow-up questions (Russian).
- `bin/yt-transcribe` — the local transcription tool the bot runs.

## Connect to an Orca bot

Orca keeps each bot in its own home folder, `~/.orca/bots/<bot-folder>/`, with
`SOUL.md`, `MEMORY.md`, `AGENTS.md`, `memory/`, and any files the bot uses.
This repository is the source of truth; after creating the bot, copy the soul,
template and tool into its home folder.

### 1. Create the bot in Orca

1. In the sidebar, **Bots** → **+** → **New bot** → **Start from scratch**.
2. Name it `YouTube Digest`.
3. In **Who it is and what it does**, put one sentence:
   `Turns YouTube links into short Russian digests and answers follow-up questions about the video.`
4. Check the computer/agent/model line (Local Mac; any shell-capable agent,
   e.g. Codex) and click **Create**.
5. Do not send the bot a message yet.

### 2. Install the bot files into its home

Find the folder Orca created:

```bash
ls -1 ~/.orca/bots/
```

Then copy the files. Run these commands from the repository root and replace
`youtube-digest` in `BOT_HOME` if Orca named the bot folder differently:

```bash
BOT_HOME="$HOME/.orca/bots/youtube-digest"
SRC="/path/to/orca-bots/youtube-digest"

cp "$SRC/SOUL.md" "$BOT_HOME/SOUL.md"
cp "$SRC/TEMPLATE.md" "$BOT_HOME/TEMPLATE.md"
mkdir -p "$BOT_HOME/bin"
cp "$SRC/bin/yt-transcribe" "$BOT_HOME/bin/yt-transcribe"
chmod +x "$BOT_HOME/bin/yt-transcribe"

# Optional: make the command available everywhere too
ln -sf "$BOT_HOME/bin/yt-transcribe" "$HOME/.local/bin/yt-transcribe"
```

Leave Orca's `AGENTS.md`, `MEMORY.md` and `memory/` in place. If you already
chatted with the bot, check `SOUL.md` afterwards and copy it again if Orca's
starter text replaced it.

### 3. Verify and start

```bash
"$HOME/.orca/bots/youtube-digest/bin/yt-transcribe" --help
```

Open the bot's chat and send one public YouTube video link:

```text
https://www.youtube.com/watch?v=VIDEO_ID
```

The bot runs `bin/yt-transcribe '<url>'`, reads the transcript and replies with
the digest from `TEMPLATE.md`. Follow-up questions use the same transcript.

### Behavior and limits

- Only a single public YouTube video URL is accepted; playlists, channels,
  other sites and live links are rejected before any download.
- Audio is capped at 4 hours by default (`--max-seconds 14400`); raise it when
  needed. Audio stays in memory and is never written to disk.
- The transcription model is whatever is selected in Handy. To use a specific
  model file, call `bin/yt-transcribe --model /path/to/model.gguf '<url>'`.
- Missing dependencies or a missing Handy model fail before any download.

### Troubleshooting

- `yt-transcribe: yt-dlp not found` — install `yt-dlp` (`brew install yt-dlp`)
  or make sure `uvx` is on PATH.
- `model file for '...' not found` — open Handy and download/select a model, or
  pass `--model /path/to/model.gguf`.
- `Handy executable not found` — install Handy at `/Applications/Handy.app` or
  pass `--handy /path/to/handy`.
- Bot ignores `SOUL.md` / `TEMPLATE.md` — make sure both files sit in the bot's
  home folder next to `AGENTS.md`, and that `SOUL.md` contains our content.
