# Lead With AI — YouTube Automation Agent

This is Ganesh Panda's working copy of the open-source [YouTube Automation Agent](https://github.com/darkzOGx/youtube-automation-agent) (MIT), set up to run the **Lead With AI** channel: practical GenAI and agentic AI playbooks for managers, practice heads and CXOs.

The agent researches topics, writes scripts, narrates, assembles MP4s, writes titles and descriptions, and uploads **only after you approve each video**. Uploads are private by default.

## Pages

| Page | What it covers |
|---|---|
| [[Getting Started on Windows]] | Install, start and stop the agent on this PC |
| [[Google and YouTube Credentials]] | Google Cloud project, OAuth client, connecting the channel |
| [[Lead With AI Channel Mandate]] | Channel profile and Autonomous operator settings |
| [[Brand Logo Overlay]] | Burning the GP logo into every video |
| [[Daily Workflow]] | Reviewing, approving and scheduling videos |
| [[Troubleshooting]] | Fixes for problems we have actually hit |

## Changes in this fork

| Change | Why |
|---|---|
| Brand logo overlay (`BRAND_LOGO_*` settings) | Every finished video carries the channel logo |
| Gemini retry and model fallback | Busy (503) or rate-limited (429) Gemini calls are retried, then sent to `gemini-3.5-flash-lite` |
| Cut-off reply retry and larger token budgets | Gemini's thinking models were truncating JSON, which silently produced template scripts |
| `script_source` quality check | Template placeholder scripts can no longer be approved or scheduled |

## Ground rules for the channel

- Every upload stays **private until Ganesh approves it**.
- No more than **2 AI-produced videos per week**; flagship videos are filmed on camera.
- AI narration and visuals are always disclosed with YouTube's altered-content setting.
- Never use real certification exam questions; never invent statistics; never name employers or clients.
