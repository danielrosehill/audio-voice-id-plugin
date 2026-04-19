---
description: List all enrolled voices in the local library with sample counts, durations, and last-updated dates
---

Print the enrolled voice library as a table.

## Steps

1. Read `<library_root>/library.json`.
2. For each voice, gather from `<library_root>/voices/<name>/meta.json`:
   - sample count
   - total enrolled audio seconds
   - last enrollment date
   - notes
3. Render a table: `name | samples | total_sec | last_enrolled | notes`.
4. Report total voices and total enrolled audio. If the library is empty, suggest `/enroll-voice` or `/enroll-from-diarization`.
