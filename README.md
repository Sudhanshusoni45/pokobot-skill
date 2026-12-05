# Pokobot skill

An agent skill that sets WhatsApp reminders with [Pokobot](https://www.pokobot.com), a reminder bot that lives in WhatsApp.

Ask your coding agent to remind you about something, and Pokobot pings you on WhatsApp at the right time.

## Install

```bash
npx skills add Sudhanshusoni45/pokobot-skill
```

## Connect (recommended)

Connect the Pokobot MCP server once, and your agent sets, lists, and cancels reminders for you. In Claude Code:

```bash
claude mcp add --transport http pokobot https://mcp.pokobot.com/mcp
```

Then type `/mcp`, pick `pokobot`, and sign in with your WhatsApp number and the code Pokobot sends you. Other agents: add a remote MCP server at `https://mcp.pokobot.com/mcp` and sign in when asked.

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

## Security

The skill is one instruction file, with no scripts and no API keys. When connected, your agent talks only to Pokobot's MCP server, which can see and change only your own reminders and never returns your phone number. Without the connection, nothing happens until you press Send in WhatsApp.

## Cost

The skill is free. Pokobot is free for 7 days, then a paid plan that depends on your country. See [pricing](https://www.pokobot.com/pricing).
