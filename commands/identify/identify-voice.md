---
description: Identify the speaker in a single-speaker audio clip against the enrolled library
argument-hint: <audio-file> [--top-k 3] [--threshold 0.70]
---

Match one clip against the voice library and report the most likely speaker.

## Steps

1. Verify the clip has speech (warn if under 3 s — embeddings degrade fast below that).
2. Transcode to 16 kHz mono WAV.
3. Compute ECAPA embedding.
4. Cosine-compare against every enrolled voice. Rank by similarity.
5. Report:
   - Top match name + similarity score
   - Whether it exceeds `--threshold` (confident match) or not (flag as unknown)
   - Top-K candidates with scores for context
6. If the clip likely contains multiple speakers (energy variance is high or duration > 60 s), suggest running `/diarize-audio` first and then `/identify-voice` on each segment.

Threshold guidance: 0.70 is safe; 0.60 is loose (more false positives); 0.80 is strict (more "unknown" for genuine matches in noisy conditions).
