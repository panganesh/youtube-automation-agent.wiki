# Google and YouTube Credentials

The agent uploads through the YouTube Data API using your own Google Cloud project. It costs nothing to set up.

## 1. Create or pick a project

In [Google Cloud Console](https://console.cloud.google.com/) create a project. If you have a Google Workspace account, set **Location: No organisation**, otherwise the app may be locked to that organisation (see `org_internal` below).

## 2. Enable the APIs

**APIs & Services → Library**, then enable:

- **YouTube Data API v3** (uploads, metadata, comments)
- **YouTube Analytics API** (retention and outcome data)

## 3. Set up the consent screen

**Google Auth Platform → Audience**:

- **User type: External**
- **Publishing status: Testing** (do not publish the app)
- **Test users:** add the Google account that owns the YouTube channel

**Branding:** set the user support email and developer contact email.

## 4. Create the OAuth client

**Google Auth Platform → Clients → Create client**:

- Application type: **Desktop app** (not Web application)
- Copy the Client ID and Client Secret into the walkthrough, or save the downloaded JSON as `config/credentials.json`.

## 5. Connect the channel

Run `node walkthrough.js` and choose the YouTube step. A browser window opens:

1. Sign in with the channel's Google account.
2. "Google hasn't verified this app" is expected for a Testing app. Click **Continue**.
3. Allow the YouTube permissions.

The walkthrough confirms with `✅ Connected to channel: <name>`. Tokens are saved in `config/tokens.json` (ignored by git).

## Things to know

| Situation | What happens |
|---|---|
| App in Testing mode | Google expires the sign-in after **7 days**. Re-run the YouTube step of `node walkthrough.js`. |
| New, unaudited API project | Videos uploaded through it can stay **private** until Google approves the project. Apply for the audit early if you want public uploads through the agent. |
| Upload quota | The default YouTube API quota allows only a few uploads per day. |

## Errors

| Error | Cause and fix |
|---|---|
| `Error 403: org_internal` ("can only be used within its organisation") | The consent screen is **Internal** but you signed in with a personal Gmail account. Audience → **Make external**, add yourself as a test user. If "Make external" is greyed out, create a new project with Location: No organisation. |
| `Error 403: access_denied` | Your account is not listed under **Test users**. |
| Sign-in suddenly fails after a week | Testing-mode token expired. Re-run the YouTube step. |

## Keep secrets out of git

`config/credentials.json`, `config/tokens.json` and `.env` are in `.gitignore`. Never paste keys into chat, issues or commits. If a key leaks, revoke it in Google Cloud Console or AI Studio immediately.
