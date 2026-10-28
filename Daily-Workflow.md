# Daily Workflow

## What runs on its own

While `node index.js` is running (times are the PC's local time):

| When | What |
|---|---|
| Daily 06:00 | Content generation, following the active operator's cadence |
| Every 15 minutes | Publish queue: uploads approved videos that are due |
| Daily 09:00 | Analytics collection |
| Daily 22:00 | Optimization |
| Every 4 hours | Comment sync and growth-experiment refresh |
| Sundays 08:00 | Weekly strategy review |

Nothing is uploaded without approval.

## Reviewing a video

1. Open **Pipeline** and pick a video marked **needs review**.
2. **Watch the whole video.** Listen to the narration; check the visuals and that the GP logo is in the corner.
3. Read the **quality checks**. Any red blocking check stops approval:
   - `script_source` — the script is template placeholder text. Reject or regenerate; do not try to fix the title.
   - `video` — only a placeholder was produced (see [[Troubleshooting]]).
   - `provenance` — factual claims still need sources.
   - `narration` — narration is missing.
4. Open the **Evidence desk** and check every factual claim against an official source. For certification facts use Anthropic's own pages.
5. Edit the **title, description and tags**:
   - No placeholders such as `[Your Channel URL]`.
   - Mention **Lead With AI** in the description's first lines.
   - The length in the title must match the video.
6. Leave **Contains synthetic media** ticked for AI narration or visuals.
7. Turn on **Facts and claims reviewed** and **Media rights confirmed**.
8. Set the publish time and click **Approve & schedule**.

If Approve & schedule does nothing, a blocking check failed. The reason appears in the quality checks and review notes.

## How scheduling works

- The publish queue runs every **15 minutes**, so a video scheduled 5 minutes ahead may upload up to 15 minutes later.
- A video scheduled for the future is uploaded as **private** with a scheduled publish time; YouTube makes it public at that time.
- `DEFAULT_PRIVACY_STATUS=private` keeps everything private unless you choose otherwise.

## After publishing

- Pin a comment and reply to comments in the first two hours.
- **Engagement** shows comment themes and reply drafts. Replies post only after you approve them.
- **Learning** proposes changes based on 24-hour and 7-day results. Approve or reject each one.

## Weekly rhythm

| Day | Task |
|---|---|
| Mon–Thu | Review and approve the operator's videos; film your own flagship video |
| Fri | Upload your filmed video in YouTube Studio, scheduled for Saturday 10:00 IST |
| Sun | Check Analytics and approve or reject learning recommendations |
