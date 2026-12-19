# Reel Studio handoff

Read this first in a new chat. Repo: drackonious1/reel-studio. Live: https://drackonious1.github.io/reel-studio/ (GitHub Pages from main, /).

## What it is
The whole app is one file: index.html (no build step, no accounts, no GPU). Owner: Drackonious / Drackonious1Designs. The user wants zero questions and zero manual steps. Reply short and simple.

## What works
- Topic -> 5 scene script -> one picture per scene -> vertical 1080x1920 WebM/MP4 with text, handle, end card, optional music.
- Subtitles (SRT with real times), Script, Page copy, per-scene manual Picture, Settings for keys.
- Picture chain: Gemini (key's own picture models, found by GET /v1beta/models) -> Hugging Face -> Pollinations free (image.pollinations.ai, no key, 1 picture per 45 s per IP, small watermark) -> studio drawnScene().
- Settings has "Check keys and list picture models" (checkKeys) which lists valid Gemini picture models and checks the HF token with whoami-v2.

## Last commits (main)
- 96b50ef: HF model loop, separate Gemini and HF errors.
- 4eccd8e: Pollinations free pictures; this made real AI pictures work (user screenshot showed AI 2..5).
- 07231b9: geminiModels + checkKeys in Settings; geminiPicture uses the key's own picture models.
- 45837e2: recording fix, NOT TESTED in a browser (PC link was down).

## Open problem
The user's recording hung on "Recording... keep this window in front." with the canvas frozen. Commit 45837e2 adds: elapsed seconds in the status line, no speech during recording, a watchdog timeout that calls finishPlay after total duration + 2.5 s, try/catch in tick and around rec.stop(), clear watchdog in onstop and on Stop. Next: confirm in the browser that recording ends and saves a file. If the status timer stays at 0 s, the browser is not running requestAnimationFrame.

## Environment notes
- The Freebuff PC link (local tools, terminal, browser) has been down for days; only cloud tools work: GitHub integration (drackonious1 / github_peat-upturn) and read_url/web_search.
- Never commit API keys to this public repo (secret push protection blocks it, 409). Keys stay in browser localStorage key reelstudio.imgkeys.
- The user's Hugging Face token is valid but gets 402 (no pre-paid credits), so HF cannot make pictures. The Gemini AQ./AIza keys gave 400/429 earlier; the free Pollinations route is what works.
- GITHUB_CREATE_OR_UPDATE_FILE_CONTENTS replaces the whole file. read_url text output may insert odd line breaks; keep the JS/CSS clean when rewriting.

## Next steps
1. Test recording in the browser and fix any hang.
2. Asked but not built yet: Style picker (Cartoon, Anime, Comic, Realistic) for cartoon reels.
3. Asked about: voice in the saved video (preview speaks, saved video is music only), motion clips, batch reels.
