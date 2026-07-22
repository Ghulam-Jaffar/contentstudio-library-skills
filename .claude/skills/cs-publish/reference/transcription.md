# Transcription — engine-preference ladder

Timestamps are **mandatory** for video/audio — they're the raw material for the cut-point decision (Stage 3). Word-level is best (lets us snap cuts to pauses and trim filler); sentence/segment-level is acceptable. Write transcripts to `./transcripts/`.

Pick the **best engine available**, in this order. Probe first, then run:

```bash
if   command -v whisperx >/dev/null 2>&1; then ENGINE=whisperx
elif command -v whisper  >/dev/null 2>&1; then ENGINE=whisper
elif python3 -c "import faster_whisper" 2>/dev/null; then ENGINE=faster-whisper
elif [ -n "$ASSEMBLYAI_API_KEY" ]; then ENGINE=assemblyai
elif [ -n "$OPENAI_API_KEY" ]; then ENGINE=openai
else ENGINE=none; fi
```

If `ENGINE=none`, **don't guess — ask the user which they want** (the A/B/C flow in SKILL.md → "Preflight & setup"): **A)** install local, free, no-key `faster-whisper` (`sudo apt-get install -y python3-pip && pip3 install faster-whisper`); **B)** use a cloud key already in the env (`ASSEMBLYAI_API_KEY` / `OPENAI_API_KEY`); or **C)** skip (only viable for image content or a user-supplied transcript — a spoken long video can't be chopped without timestamps). Never install anything yourself; hand over the command and wait.

## 1. WhisperX — best (word-level timestamps + alignment)

```bash
whisperx "$ASSET" --output_format json --output_dir ./transcripts/
```
Heaviest install (pulls torch); GPU-ideal but runs on CPU.

## 2. faster-whisper — lightest local option (CPU-friendly)

```bash
python3 - "$ASSET" <<'PY'
import sys, json
from faster_whisper import WhisperModel
segments, info = WhisperModel("base").transcribe(sys.argv[1], word_timestamps=True)
out = [{"start": s.start, "end": s.end, "text": s.text} for s in segments]
json.dump(out, open("./transcripts/transcript.json", "w"), indent=2)
PY
```

## 3. openai-whisper (reference impl, segment timestamps)

```bash
whisper "$ASSET" --output_format json --output_dir ./transcripts/
```

## 4. Cloud fallback (no local install)

AssemblyAI: `POST https://api.assemblyai.com/v2/transcript` with `authorization: $ASSEMBLYAI_API_KEY` (poll for completion, request `word` timestamps). Or the OpenAI audio transcription endpoint with `$OPENAI_API_KEY`.

## Audio extraction (shared ffmpeg dependency)

Most engines accept video directly, but extracting audio first is faster and more reliable:

```bash
ffmpeg -i "$VIDEO" -ar 16000 -ac 1 -y ./transcripts/audio.wav
```

So **ffmpeg is needed for the transcription path too**, not just reframing.

## Image-only assets

Skip transcription entirely. Read each image with the agent's **vision** to understand the content, then draft captions from what's actually shown. Transcript-based chopping only catches what is *said* — it's strong for spoken-word content and weak for silent visual content; be honest about that with the user.
