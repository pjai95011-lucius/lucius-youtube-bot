# Lucius — 6-Bot Autonomous YouTube System

Cloud-hosted on **GitHub Actions** for a zero-budget single-channel workflow featuring Hinglish narration, burned-in captions, synchronized Hindi/Hinglish + US English `.srt` subtitles, and localized English metadata.

## Quick Setup
1. Upload this repository to GitHub (make sure `.github/workflows/setup_assets.yml` and `.github/workflows/lucius_pipeline.yml` are present).
2. Add `GEMINI_API_KEY`, `PEXELS_API_KEY`, `ELEVENLABS_API_KEY`, `YT_CLIENT_ID`, `YT_CLIENT_SECRET`, and `YT_REFRESH_TOKEN` under **Settings → Secrets and variables → Actions**.
3. Run **Actions → Lucius Auto-Asset Populator** once to automatically generate `whoosh.mp3`, `pop.mp3`, `boom.mp3`, `bgm.mp3`, and fetch initial fallback/reaction clips from Pexels.
4. Run **Actions → Lucius 6-Bot Autonomous YouTube System** (`short`) in `private` mode to verify your first upload, then set `DEFAULT_PRIVACY` to `"public"`.
