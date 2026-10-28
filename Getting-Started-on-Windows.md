# Getting Started on Windows

## What you need

- **Node.js 18.17 or newer** (this PC runs Node 24).
- **Git**. On this PC Git comes with GitHub Desktop and is not on the terminal's PATH. Use GitHub Desktop, or call it directly:
  `C:\Users\<you>\AppData\Local\GitHubDesktop\app-<version>\resources\app\git\cmd\git.exe`
- A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey).
- A **Google Cloud OAuth client** for YouTube. See [[Google and YouTube Credentials]].

## 1. Get the code

Clone with GitHub Desktop (it uses `Documents\GitHub\youtube-automation-agent`), or:

```
git clone https://github.com/panganesh/youtube-automation-agent.git
```

## 2. Install dependencies

Windows PowerShell blocks `npm.ps1` by default ("running scripts is disabled on this system"). Do **not** change the execution policy; call the `.cmd` versions instead:

```
& "C:\Program Files\nodejs\npm.cmd" install
```

Newer npm versions skip package install scripts until you approve them. The agent needs five of them (database, FFmpeg, image processing):

```
& "C:\Program Files\nodejs\npm.cmd" install-scripts approve sqlite3 ffmpeg-static sharp protobufjs @google/genai
& "C:\Program Files\nodejs\npm.cmd" rebuild sqlite3 ffmpeg-static sharp protobufjs
```

This adds an `allowScripts` block to `package.json`. Keep it local; do not commit it.

## 3. Install the slideshow renderer

Videos are rendered with Playwright's Chromium. Without it, every video comes out as a **placeholder** ("Only a simulated video was produced").

```
node node_modules\playwright\cli.js install chromium
```

## 4. Run the setup walkthrough

```
node walkthrough.js
```

It checks your system, asks for the AI provider (choose **Google Gemini**), the video provider, and connects YouTube. Every step can be skipped and re-run later. Keys are stored in `config/credentials.json` and `.env`, both ignored by git.

## 5. Start the agent

```
node index.js
```

Open **http://localhost:3456**. The startup log should show:

```
🔎 Capability check:
  ✓ Script & strategy generation
  ✓ Image generation (visuals/thumbnails)
  ✓ Voice narration (TTS)
  ✓ Video assembly (FFmpeg)
  ✓ YouTube upload
```

If it says **"Dashboard started in setup mode"**, a credential is missing. Re-run `node walkthrough.js`.

## 6. Check readiness

In the dashboard open **Production readiness → Run verified check**. It makes small live requests and builds a test MP4 without uploading anything. "Warning" is normal when the paid image and video probes have not been run.

## Stopping and restarting

- Stop: `Ctrl+C` in the terminal running `node index.js`.
- The agent only works while it is running. Scheduled generation (6 AM) and the publish queue (every 15 minutes) pause when it is stopped.
- Restart after any change to `.env`.

## Tests

`node test.js` runs the full suite, but it **writes to the live database** (`data/youtube_automation.db`). Stop the agent and copy that file first, then restore it after the run.
