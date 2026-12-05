# Pokobot skill

An agent skill that sets WhatsApp reminders with [Pokobot](https://www.pokobot.com), a reminder bot that lives in WhatsApp.

Ask your coding agent to remind you about something, and Pokobot pings you on WhatsApp at the right time.

## Install

### Claude Code plugin (recommended)

The plugin adds the skill and the Pokobot MCP server in one step:

```
/plugin install pokobot --marketplace Sudhanshusoni45/pokobot-skill
```

On Claude Code older than 2.1.275, run `/plugin marketplace add Sudhanshusoni45/pokobot-skill`, then `/plugin install pokobot@pokobot`.

Then type `/mcp`, pick the Pokobot server, and sign in with your WhatsApp number and the code Pokobot sends you on WhatsApp. New numbers get a 7-day free trial, no card needed.

### Other agents (skill only)

```bash
npx skills add Sudhanshusoni45/pokobot-skill
```

Then connect the Pokobot MCP server once, and your agent sets, lists, and cancels reminders for you. Add a remote MCP server at `https://mcp.pokobot.com/mcp` and sign in when asked. In Claude Code without the plugin:

```bash
claude mcp add --transport http pokobot https://mcp.pokobot.com/mcp
```

Not connected, or using Cursor? The skill still works: it gives you a WhatsApp link with the reminder typed in, and you press Send.

## Example

> **You:** Remind me on WhatsApp tomorrow at 10am to call the bank.
>
> **Agent (connected):** Set: call the bank, tomorrow (Sat 6 Dec) at 10:00 am, India time. It will arrive on your WhatsApp.
>
> **Agent (not connected):** Open this link and press Send. Pokobot will confirm in WhatsApp.
> https://wa.me/919407606251?text=Remind%20me%20tomorrow%20at%2010am%20to%20call%20the%20bank

## What it does

- One-time reminders: `Remind me in 2 hours to check the deploy`
- Repeating reminders: `Remind me every Monday at 9am to send the report`
- Repeats that pause overnight: `every 2 hours between 9am and 8pm`
- Listing and cancelling reminders (connected)
- Any language you write in

## What it runs, sends, and fetches

- **Runs:** nothing. There are no scripts, hooks, or commands. The plugin is one instruction file (`skills/pokobot/SKILL.md`) and one MCP server entry (`.mcp.json`).
- **Sends:** when connected, your agent sends the reminder text, its time, and its repeat rule to Pokobot's MCP server at `https://mcp.pokobot.com/mcp`, which delivers it to your own WhatsApp. List and cancel requests go to the same server. Nothing else from your conversation is sent.
- **Sign-in:** OAuth on a Pokobot page in your browser. You type your WhatsApp number there and a one-time code Pokobot sends on WhatsApp. Your agent never sees your number, and the server never returns it.
- **Fetches:** nothing else. Without the connection, the skill only writes a `https://wa.me/` link for you to open, and nothing happens until you press Send in WhatsApp.
- **No API keys** are stored in the plugin or read from your environment.

Privacy policy: https://www.pokobot.com/privacy. Terms: https://www.pokobot.com/terms.

## Cost

The skill is free. Pokobot is free for 7 days, then a paid plan that depends on your country. See [pricing](https://www.pokobot.com/pricing).

## License

MIT
