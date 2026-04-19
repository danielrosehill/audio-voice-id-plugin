---
description: Rename an enrolled voice (updates directory, library.json, and meta.json)
argument-hint: <old-name> <new-name>
---

Rename a voice in the library atomically.

## Steps

1. Verify `<library_root>/voices/<old>` exists and `<new>` does not.
2. Rename the directory: `mv voices/<old> voices/<new>`.
3. Update `voices/<new>/meta.json` — add `previous_names` array, stamp rename date.
4. Update `library.json` — move the key, preserve all other fields.
5. Report the change.
6. If cloud sync is enabled, remind the user to run `/sync-voice-library push`.
