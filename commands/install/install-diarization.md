---
description: Install pyannote.audio and SpeechBrain for diarization and speaker embeddings
---

Install the Python stack needed for diarization and voice identification.

## Steps

1. Check `ffmpeg` (`which ffmpeg`). Install if missing: `sudo apt install -y ffmpeg`.
2. Check `pipx` (`which pipx`). Install if missing: `sudo apt install -y pipx && pipx ensurepath`.
3. Create a dedicated venv with both packages:
   ```
   pipx install --include-deps "pyannote.audio>=3.1"
   pipx inject pyannote.audio speechbrain soundfile
   ```
   On CPU-only systems, this will install the CPU build of PyTorch (~2.5 GB). Warn the user.
4. If a recent NVIDIA GPU is available (`nvidia-smi`), offer to reinstall with CUDA wheels:
   ```
   pipx install --include-deps --pip-args "--extra-index-url https://download.pytorch.org/whl/cu121" "pyannote.audio>=3.1"
   ```
5. Verify imports:
   ```
   pipx runpip pyannote.audio install --quiet --upgrade huggingface_hub
   pipx run --spec pyannote.audio python -c "from pyannote.audio import Pipeline; from speechbrain.inference.speaker import EncoderClassifier; print('OK')"
   ```
6. Confirm HF token is present at `~/.config/audio-voice-id/hf-token` (set by `/setup-voice-library`). If missing, prompt for it.
7. Prefetch models into the HF cache:
   ```
   HF_TOKEN=$(cat ~/.config/audio-voice-id/hf-token) \
     pipx run --spec pyannote.audio python -c "
       from pyannote.audio import Pipeline
       Pipeline.from_pretrained('pyannote/speaker-diarization-3.1', use_auth_token=True)"
   ```
   If this fails with a 401, the user hasn't accepted the model's terms on Hugging Face — link them to the model pages.
8. Report install location, versions (`pyannote.audio`, `speechbrain`, `torch`), and device (CPU/CUDA).

Never `sudo pip`. Never pollute system Python. If the user already has these in another venv, offer to reuse it via a `config.json.python_env` override instead of reinstalling.
