---
description: Delete an enrolled voice from the library (destructive — requires confirmation)
argument-hint: <name> [--force]
---

Remove a voice from the library.

## Steps

1. Verify `<library_root>/voices/<name>` exists. Show sample count and total audio.
2. Unless `--force`, prompt for explicit confirmation — this is destructive and not recoverable locally.
3. Delete: `rm -rf <library_root>/voices/<name>`.
4. Remove the key from `library.json`.
5. Report completion and remind the user that cloud copies still exist until `/sync-voice-library push` runs.
