---
description: Enroll a voice by extracting a specific diarized speaker's segments from the original audio
argument-hint: <diarization-json> <speaker-label> <name> [--max-seconds 60] [--notes "..."]
---

Pull segments for `<speaker-label>` (e.g. `speaker_0`) from a diarization and enroll them as `<name>`.

## Steps

1. Load `<diarization-json>`. Verify `<speaker-label>` appears in it.
2. Locate the source audio via the JSON's `source` field.
3. Select segments for that speaker, longest-first, until accumulated duration reaches `--max-seconds` (default 60). Skip segments shorter than 1.5 s to avoid fragment artifacts.
4. Extract each selected segment with ffmpeg (`-ss ... -to ... -c:a pcm_s16le -ar 16000 -ac 1`) into `<library_root>/tmp/`.
5. Call the same enrollment path as `/enroll-voice <name> <segment1> <segment2> ...` — compute embedding, update library.
6. Keep the extracted segment files in `<library_root>/voices/<name>/samples/` with descriptive names (`from_<source-stem>_<start>-<end>.wav`).
7. Report: number of segments used, total seconds enrolled, and a suggestion to re-run `/label-diarization` on future recordings.

Ideal for building the library incrementally from real recordings rather than asking people for clean enrollment samples.
