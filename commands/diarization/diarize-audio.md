---
description: Run pyannote speaker diarization on an audio file and emit RTTM + JSON with per-segment speaker labels
argument-hint: <input-file> [--min-speakers 1] [--max-speakers 10] [--num-speakers <exact>]
---

Diarize `$1` — produce `<name>.rttm` and `<name>.diarization.json` next to the input.

## Steps

1. Verify `/install-diarization` has been run (HF token + pyannote importable).
2. `ffprobe` the input. If not 16 kHz mono WAV, transcode to a tmp file (`ffmpeg -ar 16000 -ac 1 -c:a pcm_s16le`).
3. Run the pipeline via a small Python one-shot:
   ```
   from pyannote.audio import Pipeline
   import os, json
   pipe = Pipeline.from_pretrained("pyannote/speaker-diarization-3.1",
                                   use_auth_token=os.environ["HF_TOKEN"])
   diar = pipe("$TMPWAV", min_speakers=..., max_speakers=..., num_speakers=...)
   with open("$RTTM", "w") as f: diar.write_rttm(f)
   segments = [{"start": float(t.start), "end": float(t.end), "speaker": s}
               for t, _, s in diar.itertracks(yield_label=True)]
   json.dump({"source": "$INPUT", "segments": segments,
              "speakers": sorted({s["speaker"] for s in segments})},
             open("$JSON", "w"), indent=2)
   ```
4. Report: unique speaker count, total speaking time per speaker, longest/shortest segment, output paths.
5. Suggest next step: `/label-diarization <json>` if any voices are already enrolled, or `/enroll-from-diarization <json> <speaker> <name>` to enroll.

On GPU, a 1-hour file takes 1–3 minutes. CPU-only: 15–40 minutes. Warn accordingly.
