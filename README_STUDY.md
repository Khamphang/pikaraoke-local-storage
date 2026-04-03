# pikaraoke-local-storage

Study notes and documentation for PiKaraoke — a YouTube-based karaoke system using local storage.

## About This Repo

This is a **learning/study repository** — not a standalone project.
It contains usage guides and test plans for running PiKaraoke locally.

> Part of **TBW System 1** learning test by [Khamphang](https://github.com/Khamphang)

---

## Original Project (Credit)

**PiKaraoke** by [vicwomg](https://github.com/vicwomg)
- Source: https://github.com/vicwomg/pikaraoke
- License: MIT
- Description: YouTube-based Karaoke KTV system for Windows, Mac, Linux, Raspberry Pi

All core code belongs to the original author. This repo only contains study notes and documentation.

---

## Contents

| File | Description |
|------|-------------|
| `Guide_PiKaraoke.docx` | User guide — how to run and use PiKaraoke |
| `TestGuide_PiKaraoke.docx` | Test plan — 5 test cases for verifying the system |

---

## Quick Start (from original repo)

```bash
# 1. Install ffmpeg (required)
winget install ffmpeg

# 2. Install pikaraoke
pip install pikaraoke

# 3. Run
pikaraoke
```

Then open browser → `http://localhost:5555` or scan QR code on screen.
