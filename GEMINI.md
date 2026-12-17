# Ling Labula (`@linglabula`) — Local Project Memory & Guardrails

## 1. Channel & Retention Standards
- **Format**: Vertical 9:16 (`1080x1920`, `30fps`), strict `< 60.0s` duration (target `35–58s`).
- **YouTube Category**: **Science & Technology** (or **Education**). Never leave on *People & Blogs*.
- **First-Frame Action Rule (`t = 0.00s`)**: Main visual subject and camera motion MUST be active on Frame 0 simultaneously with audio (non-zero initial velocity, zero black frames, no 1s ramp-up).
- **Zero Intro Fluff**: First spoken word begins at `0.10–0.35s` (`~0.16s`); zero greetings or subscribe pitches.
- **Infinite Loop Seam**: Final sentence ends on a subordinating connector (e.g., `...because...` without period) returning camera & subject pose cleanly to Frame 0.
- **Captions & Audio**:
  - Captions inside safe zone `y ∈ [1050, 1350]` px (or per `STYLE.md`), `≤ 5` words/chunk, `≥ 90px` side margins, 1 highlighted keyword (`*`), `40ms` pop lead.
  - 4-bus audio: `-15.0 ± 1.0 LUFS`, True Peak `≤ -1.0 dBFS`, `≥ 30` SFX cues (`max gap ≤ 2.0s`), music ducked `≥ 6.0 dB` during voice.
- **Instagram Hashtags**: **Exactly 5** relevant hashtags max per post.

## 2. Local Environment (Windows)
- **Workspace Root**: `c:\Users\SAYAN\Project\Video [Gemini]\faceless-shorts`
- **PowerShell `[Gemini]` Path Rule**: Brackets `[Gemini]` break wildcard path resolution. Always use `-LiteralPath` (e.g., `Set-Location -LiteralPath 'C:\Users\SAYAN\Project\Video [Gemini]\faceless-shorts'`), `[System.IO.File]`, and `scripts/py` (patched for MSYS2 paths & `PYTHONUTF8=1`).
- **Runtimes**: Node `v24.20.0`, FFmpeg/FFprobe `9.0.1`, Chrome, Git Bash.
- **Faceless Shorts Stack**: Python `3.14.7` venv at `C:\Users\SAYAN\.faceless-shorts\venv\Scripts\python.exe`; Kokoro-82M ONNX (54 voices) at `C:\Users\SAYAN\.faceless-shorts\kokoro\`; Whisper `small.en` HF cache. Styles: `deep-dive`, `inside-out`, `night-file`, `paper-atlas`, `stick-story`, `tall-tale`.
- **Shorts Factory Stack**: `../shorts-factory` (junction -> `shorts-factory-main`), `.venv` (`edge-tts`, `faster-whisper`, `soundfile`, `av==17.1.0`), Remotion `@remotion/cli 4.0.482` in `../shorts-factory/ClipPilot/remotion_explainer`, `ensure_postiz.ps1`.
- **Skills & MCP**:
  - `youtube-agent-skill` (11 `yt-*` skills incl. `/yt-script` & `hookscore.py`) in `C:\Users\SAYAN\.gemini\config\skills\` and `C:\Users\SAYAN\.gemini\skills\`.
  - `vidIQ` MCP connected in Antigravity and `C:\Users\SAYAN\.gemini\settings.json`. Use 0-credit checks when possible (`vidiq_balance`, `vidiq_get_profile`); reserve 5-credit calls (`vidiq_outliers`) for topic scouting.

## 3. On-Demand Archive
- Detailed setup notes, episode history, E2E test paths, and Top 10 vidIQ outliers summary live in [LOCAL_MEMORY.md](./LOCAL_MEMORY.md) (read only when needed to keep active context minimal).
