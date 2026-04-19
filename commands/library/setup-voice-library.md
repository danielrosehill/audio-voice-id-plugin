---
description: Create the local voice-print library directory and (optionally) configure a cloud rclone remote for replication
argument-hint: [--root ~/.local/share/audio-voice-id] [--cloud <rclone-remote>:<path>]
---

One-time setup for the voice identification library.

## Steps

1. Resolve `library_root` (default `~/.local/share/audio-voice-id`). Create:
   ```
   mkdir -p <root>/voices
   mkdir -p <root>/tmp
   mkdir -p ~/.config/audio-voice-id
   ```
2. Initialize `<root>/library.json` if missing — copy from `${CLAUDE_PLUGIN_ROOT}/data/library.json` and stamp `created_at`.
3. Initialize `<root>/config.json` if missing — copy from `${CLAUDE_PLUGIN_ROOT}/data/config.json` and update `library_root` to the chosen path.
4. Prompt for Hugging Face token (needed for pyannote): save to `~/.config/audio-voice-id/hf-token` with mode 600. If the user already has one in `~/.cache/huggingface/token` or `$HF_TOKEN`, offer to reuse it.
5. Point the user at pyannote's gated-model pages and confirm they've accepted terms:
   - https://huggingface.co/pyannote/speaker-diarization-3.1
   - https://huggingface.co/pyannote/segmentation-3.0
6. **Cloud sync (optional)** — if `--cloud <remote>:<path>` given, or user answers yes:
   - Check `which rclone`. If missing, install via `sudo apt install -y rclone` or recommend `curl https://rclone.org/install.sh | sudo bash`.
   - If no remotes configured, run `rclone config` interactively (Google Drive, Dropbox, B2, S3, etc.).
   - Validate the chosen remote with `rclone lsd <remote>:`.
   - Update `config.json` `cloud` block: `enabled=true`, `rclone_remote`, `remote_path`.
   - Do an initial push (see `/sync-voice-library`).
7. Print the resolved layout, config summary, and suggested next step (`/install-diarization`).

Do not overwrite an existing library. If one is detected, show stats (voice count, total samples) and exit.
