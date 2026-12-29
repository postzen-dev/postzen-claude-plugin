# PostZen plugin for Claude Code

Schedule and publish social media posts across 10 platforms — X (Twitter), Instagram, TikTok, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, and Telegram — without leaving Claude Code.

For chat, open PostZen in [Claude](https://claude.ai/directory/mcp-postzen-dev) or [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac07a221a0881918b403530f3177912). Add it to your assistant, select **Connect** and sign in to PostZen. The Claude Code plugin below adds four workflow skills.

## What you get

- **`/postzen:post`** — draft, adapt, and publish or schedule a post across platforms, with media uploads, queue slots, and best-time-to-post suggestions.
- **`/postzen:queue`** — set up recurring posting slots (at your best-performing times), preview upcoming posts, and fill the queue.
- **`/postzen:analytics`** — a readable analytics summary: post performance, follower growth, daily metrics.
- **`/postzen:connect`** — guided flow to link a new social account.
- **41+ MCP tools** for everything else: queue management, Pinterest boards, webhooks, profiles, media presigns, and more. Claude picks these up automatically.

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

## Safety

Publishing is an outward-facing action: the skills always show you the final per-platform content and timing and ask for confirmation before anything goes live. Drafts never require confirmation.

## Links

- [PostZen](https://www.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) · [Dashboard](https://app.postzen.dev/?utm_source=claude&utm_medium=plugin&utm_campaign=postzen-claude-plugin) · [API docs](https://docs.postzen.dev) · [Status](https://status.postzen.dev)
- Prefer a raw API? See the [agent quickstart](https://www.postzen.dev/agent-quickstart.md), the [Node SDK](https://www.npmjs.com/package/@postzen/node), [Python SDK](https://pypi.org/project/postzen-sdk/), or [CLI](https://www.npmjs.com/package/@postzen/cli).

## License

MIT
