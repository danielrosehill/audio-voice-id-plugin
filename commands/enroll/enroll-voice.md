---
description: Enroll a named voice from a clean audio clip (or multiple clips) — computes and stores an ECAPA embedding
argument-hint: <name> <audio-file> [<audio-file> ...] [--notes "..."]
---

Add `<name>` to the voice library using one or more reference clips.

## Steps

1. Verify each input file exists and is speech (warn if shorter than `min_enroll_seconds` from `config.json`, default 10 s).
2. If `<library_root>/voices/<name>/` exists, ask whether to **add** to existing enrollment (re-average embedding) or **replace**. Default: add.
3. For each clip:
   - Transcode to 16 kHz mono WAV in a tmp location.
   - Compute ECAPA embedding via SpeechBrain.
   - Copy the source clip (not the tmp WAV) to `<library_root>/voices/<name>/samples/<timestamp>_<orig-name>`.
4. Average the new embedding(s) with any existing averaged embedding (weighted by total sample seconds) and save as `embedding.npy`.
5. Update `<library_root>/voices/<name>/meta.json`:
   ```json
   {
     "name": "<name>",
     "created_at": "<iso>",
     "updated_at": "<iso>",
     "sample_count": N,
     "total_seconds": N,
     "notes": "...",
     "enrollments": [{ "date": "...", "source": "...", "seconds": ... }, ...]
   }
   ```
6. Update `library.json` top-level index.
7. Report voice name, total enrolled seconds, embedding dim, and cosine distance to any other enrolled voices (flag potential confusions below 0.3 distance).

More clean audio → better identification. Aim for 60+ seconds total across varied conditions (quiet, slightly noisy, different dates) for robust matching.
