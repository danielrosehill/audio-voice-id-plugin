---
description: Push or pull the local voice library to/from the configured rclone cloud remote
argument-hint: [push|pull|status] [--dry-run]
---

Replicate the voice library with the cloud remote configured in `config.json`.

## Steps

1. Read `<library_root>/config.json`. If `cloud.enabled` is false, tell the user to run `/setup-voice-library --cloud <remote>:<path>` and stop.
2. Resolve remote: `<rclone_remote>:<remote_path>` and local: `<library_root>`.
3. Action dispatch:
   - **push** (local → cloud): `rclone sync <local> <remote> --progress --exclude tmp/** [--dry-run]`
   - **pull** (cloud → local): `rclone sync <remote> <local> --progress --exclude tmp/** [--dry-run]`
   - **status**: `rclone check <local> <remote> --exclude tmp/**` and summarize differences (missing/extra/mismatched files).
4. Report file counts, bytes transferred, and any errors. Never sync the `tmp/` directory.

## Safety

- Default is `push`. Confirm before `pull` if it would delete local voices that aren't on the remote.
- Always include `--dry-run` first if more than 10 files would be deleted.
- If the remote path is empty on first push, warn that it will become authoritative.
