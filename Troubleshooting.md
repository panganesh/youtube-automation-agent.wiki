# Troubleshooting

Problems we have actually hit, with the fix that worked.

## Setup

| Symptom | Cause | Fix |
|---|---|---|
| `npm : File ...npm.ps1 cannot be loaded because running scripts is disabled` | PowerShell execution policy | Use `npm.cmd`, or run `node walkthrough.js` / `node index.js` directly. Don't change the policy. |
| `git` is not recognized | Git is bundled with GitHub Desktop, not on PATH | Use GitHub Desktop or its `git.exe` path |
| npm warns that install scripts are not covered by `allowScripts` | npm 11 blocks install scripts | `npm.cmd install-scripts approve sqlite3 ffmpeg-static sharp protobufjs @google/genai`, then `npm.cmd rebuild` |
| Dashboard banner "Finish setup to activate your agents" | A credential is missing | Re-run `node walkthrough.js`, then restart the agent |
| Google sign-in `Error 403: org_internal` | Consent screen is Internal | See [[Google and YouTube Credentials]] |

## Video generation

| Symptom | Cause | Fix |
|---|---|---|
| Quality check "Only a simulated video was produced"; `.mp4.info` / `.assembly.json` files instead of an MP4 | Playwright Chromium is not installed | `node node_modules\playwright\cli.js install chromium`, restart, regenerate |
| Script says "Hey everyone, welcome back", "This section covers important aspects of…", "Example 1: [Specific case study]" | The AI step failed and the agent used its template | Fixed in this fork; such videos are now blocked by `script_source`. Reject them and regenerate. |
| Log: `This model is currently experiencing high demand` (503) | Gemini is overloaded | Now retried with backoff, then sent to `gemini-3.5-flash-lite` |
| Log: `Unterminated string in JSON` or `Expected ',' or ']'` | Gemini's thinking used up the reply budget and the JSON was cut off | Now retried with a larger budget; token limits were raised |
| Off-topic video (for example "Simple Habits That Improve Focus") | Strategy fell back to an evergreen template topic | Same fix as above; reject the video |
| Plain gradient backgrounds instead of pictures; log `gemini-3.1-flash-image failed [429 RESOURCE_EXHAUSTED]` | Gemini image models are not on the free tier | Turn on billing for the Google Cloud project that owns the API key |
| Walkthrough key test fails with 429 on `gemini-4-argon` | That model has no free-tier quota on the key | Harmless; the agent uses `gemini-3.8-flash` |

## Publishing

| Symptom | Cause | Fix |
|---|---|---|
| **Approve & schedule** does nothing | A blocking quality check failed | Read the quality checks; fix the cause or reject the video |
| Scheduled video did not upload at the exact minute | The publish queue runs every 15 minutes | Wait up to 15 minutes |
| Upload stays private | Unaudited Google Cloud project, or a future publish time | Apply for the API audit; scheduled videos go public at their time |
| YouTube sign-in fails after about a week | Testing-mode OAuth tokens expire after 7 days | Re-run the YouTube step of `node walkthrough.js` |

## Operator

| Symptom | Cause | Fix |
|---|---|---|
| "An autonomous operator run is already active" | A previous run is still running or cancelling | Wait for it to finish cancelling, or restart the agent (it marks the run interrupted) |
| Plan topics look like "Pillar: a practical guide for <audience>" | The AI plan failed and the fallback plan was used | Fixed by the retry and token-budget changes; cancel the run and start again |
| A generic video appears at 6 AM | Operator left in Draft, so the agent used the "Daily" posting frequency | Activate the operator or pause automation |

## Getting more detail

- The terminal running `node index.js` shows every step. Warnings mentioning `fallback` mean an AI step failed.
- **Production readiness → Run verified check** tests text, narration, video assembly and YouTube access without uploading.
