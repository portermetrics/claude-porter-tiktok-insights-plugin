# TikTok Insights by Porter Metrics

Learn from the videos you already posted. Claude finds the openings, topics and lengths your audience prefers, and helps you publish and answer comments.

## What you can ask

- "Which of my videos took off, and why?"
- "Which topics bring new followers?"
- "Compare my last ten videos."
- "Which comments should I answer?"
- "Publish this video to my account."
- "Connect my TikTok account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `top-videos` and `publish`.
- **Skills:** tiktok reporting, tiktok audit and tiktok publishing and comments, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `social-media-content-brief-writer`, `short-form-video-script-interview`, `short-form-video-storyboard`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses TikTok's official API for business accounts with the access you grant when you sign in. Through it, Claude can:

- **Read** the account, videos, comments, audience and insights.
- **Create** posts and comments.
- **Change** whether comments are hidden or liked, and the ad authorization of a post.
- **Delete** comments and ad authorizations. Deleting cannot be undone.
- **Publish** to TikTok, where people see it, the videos, photos and replies you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-tiktok-insights --marketplace portermetrics/claude-porter-tiktok-insights-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the TikTok account you want to use.

Support: support@portermetrics.com
