# PostZen plugin for Claude Code

Schedule and publish social media posts across 9 platforms — X (Twitter), Instagram, TikTok, LinkedIn, Facebook, YouTube, Threads, Pinterest, and Telegram — without leaving Claude Code.

For chat, open PostZen in [Claude](https://claude.ai/directory/mcp-postzen-dev) or [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac07a221a0881918b403530f3177912). Add it to your assistant, select **Connect** and sign in to PostZen. The Claude Code plugin below adds four workflow skills.

## What you get

- **`/postzen:post`** — draft, adapt, and publish or schedule a post across platforms, with media uploads, queue slots, and best-time-to-post suggestions.
- **`/postzen:queue`** — set up recurring posting slots (at your best-performing times), preview upcoming posts, and fill the queue.
- **`/postzen:analytics`** — a readable analytics summary: post performance, follower growth, daily metrics.
- **`/postzen:connect`** — guided flow to link a new social account.
- **More than 100 MCP tools** for everything else: queue management, comments and messages, Pinterest boards, webhooks, profiles, media uploads, and more. Claude picks these up automatically. [What the PostZen tools can do](#what-the-postzen-tools-can-do) lists what they can change.

## Install

```bash
claude plugin install postzen@claude-community
```

When Claude asks to connect, sign in to PostZen and choose which profiles to share. Ask Claude to list your connected accounts to check access.

Don't have a PostZen account? Sign up at [postzen.dev](https://www.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) and connect your social accounts in the [dashboard](https://app.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) — or let Claude walk you through it with `/postzen:connect`.

## Example prompts

- "Post this launch announcement to X and LinkedIn tomorrow at 9am PT"
- "Take this blog post and turn it into a thread for X and a LinkedIn post, save both as drafts"
- "How did my posts perform this week?"
- "Add these three posts to my queue"
- "Connect my Pinterest account"

## What the PostZen tools can do

The plugin connects one MCP server, PostZen's own. Its tools act only in the PostZen workspace you sign in to and on the social accounts you connected there. At sign-in you choose read-only or read-and-write access and which profiles to share. Many of the tools only read: posts, queues, analytics, comments, messages, reviews, contacts and settings. With read-and-write access, the other tools can do the following in your name:

- **Publish:** create, schedule, edit and publish posts on your connected social accounts. Post public comments and replies on your posts. Reply to reviews, and add posts, photos and action links, on a connected Google Business Profile. Create Pinterest boards. Upload the media files you attach.
- **Send:** send direct messages and private replies to people who wrote to you or commented. Like comments, react to messages and show a typing indicator. A comment automation you create keeps sending its replies and messages by itself until you pause or delete it. A webhook sends PostZen events to a web address you choose, and the webhook test and redeliver tools send one event there.
- **Delete:** delete posts that are not yet published, comments on your posts, review replies, contacts, queues, webhooks, account groups, comment automations and profiles, and the posts, photos and action links on a Google Business Profile. Hide and unhide comments. A deletion can't be undone from Claude.
- **Change access:** create a link where you approve connecting a social account to PostZen, and disconnect an account. Choose the Pinterest board or Google Business location an account uses. Creating a webhook gives the address you name your PostZen events until you delete the webhook.
- **Edit:** change profiles, queues and their time slots, account groups, contacts, comment automations and webhooks, mark conversations read or archived, and update the details, services and attributes of a Google Business Profile.
- **Pay:** no tool takes a payment, buys anything or changes your PostZen plan. Two things can add to your PostZen bill, exactly as they would in the dashboard: connecting more accounts than your plan includes, and activity on a connected X account, which PostZen bills for separately.

## Safety

Publishing is an outward-facing action: the skills always show you the final per-platform content and timing and ask for confirmation before anything goes live. Drafts never require confirmation.

## Data and privacy

The plugin runs nothing on your computer. It has no hooks and no scripts, only the four skills and the connection to PostZen's server. What you ask for goes to PostZen: the text of your posts, replies and messages, your schedules, and any media file you choose to attach, which Claude uploads to PostZen's storage. PostZen sends that content on to the social platforms you post to. The plugin contacts no other service. See PostZen's [privacy policy](https://www.postzen.dev/privacy).

## Links

- [PostZen](https://www.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) · [Dashboard](https://app.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) · [API docs](https://docs.postzen.dev) · [Status](https://status.postzen.dev)
- Prefer a raw API? See the [agent quickstart](https://www.postzen.dev/agent-quickstart.md), the [Node SDK](https://www.npmjs.com/package/@postzen/node), [Python SDK](https://pypi.org/project/postzen-sdk/), or [CLI](https://www.npmjs.com/package/@postzen/cli).

## License

MIT
