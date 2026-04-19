---
description: Match diarization speakers against the enrolled voice library and rewrite labels with real names
argument-hint: <diarization-json> [--threshold 0.70] [--dry-run]
---

Auto-label a `diarize-audio` result against enrolled voices.

## Steps

1. Load `<diarization-json>` and `<library_root>/library.json`. If the library is empty, stop and suggest `/enroll-voice`.
2. Load the original audio referenced in the JSON's `source` field (resolve relative paths from the JSON's location).
3. For each unique speaker label (`speaker_0`, `speaker_1`, …):
   - Concatenate that speaker's segments into a tmp WAV (or use the top 3 longest segments, up to 30 s).
   - Compute ECAPA embedding via SpeechBrain `EncoderClassifier.from_hparams("speechbrain/spkrec-ecapa-voxceleb")`.
   - Cosine-compare against every enrolled voice's `embedding.npy`.
   - If the top match exceeds `--threshold` (default 0.70), label as that voice; else keep the anonymous label but attach top-3 candidates with scores.
4. Write `<name>.labeled.json` next to the input JSON. Also rewrite an `.rttm` with the new labels.
5. Report a mapping table: `speaker_0 → daniel (0.82)`, `speaker_1 → unknown (best: sarah 0.61)`, etc.
6. For unknowns, suggest `/enroll-from-diarization <json> <speaker> <name>` to add them.

Pass `--dry-run` to preview the mapping without writing files.
