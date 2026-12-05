---
name: pokobot
description: Sets, lists, and cancels reminders that arrive on the user's WhatsApp, using Pokobot. Use when the user wants to be reminded, pinged, or nudged on WhatsApp or on their phone, including one-time reminders, repeating reminders, deadlines, follow-ups, a nudge to come back to something later, or a scheduled summary sent to their phone. Uses the Pokobot MCP server when it is connected, so the reminder is set directly. Otherwise creates a WhatsApp link with the reminder already typed in.
---

# Pokobot WhatsApp reminders

[Pokobot](https://www.pokobot.com) is a reminder bot that lives in WhatsApp. It messages people at the right time. There is no app to install.

This skill works in two ways:

1. **Connected (best):** the Pokobot MCP server is connected and signed in. You set, list, and cancel reminders yourself, and they arrive on the user's WhatsApp.
2. **Link:** no connection. You give the user a WhatsApp link with the reminder typed in, and they press Send.

## When to use

- "Remind me on WhatsApp to call the bank tomorrow at 10am"
- "Ping me in 2 hours to check this deploy"
- "Nudge me every Monday at 9am to send the report"
- "What reminders do I have?" or "Cancel the bank reminder" (connected only)

Do not use it for:

- Reminders for another person. Pokobot only sends to the user's own WhatsApp.
- Events instead of times, such as "when the build finishes". Pokobot reminds at a time, so ask the user what time to use.

## Step 1: Check for the connection

Look for the Pokobot MCP tools: `get_reminder_context`, `create_reminder`, `list_reminders`, `cancel_reminder`. Your tool list may show them with a prefix, such as `mcp__pokobot__create_reminder`.

- **Tools are there:** follow "Connected".
- **Tools are missing:** offer to connect once, as below. If the user says no, or their tool cannot connect, follow "Link".

### How to connect

The server is `https://mcp.pokobot.com/mcp` (Streamable HTTP, signs in with OAuth).

If Pokobot was installed as a Claude Code plugin, the server is already added. The user only types `/mcp`, picks the Pokobot server, and chooses to authenticate.

Otherwise, in Claude Code, the user runs:

```bash
claude mcp add --transport http pokobot https://mcp.pokobot.com/mcp
```

Then they type `/mcp`, pick `pokobot`, and choose to authenticate. A browser page opens. They enter their WhatsApp number there and type the code Pokobot sends them on WhatsApp. New numbers get a 7-day free trial with no card.

In other agents, add a remote MCP server with that URL in the agent's MCP settings, then sign in when it asks. This works in tools that sign in through a page on the user's own computer. Cursor cannot sign in yet, so use "Link" there.

Never ask for the user's phone number yourself. They type it only on the Pokobot sign-in page, and the tools never return it.

## Connected

### Set a reminder

1. Call `get_reminder_context` first, every time. It returns the user's timezone, their current local time, and `can_create`.
2. If `can_create` is false, reminders cannot be set right now, usually because the free trial has ended. Tell the user, point them to https://www.pokobot.com/pricing, and offer the link method only if they want it.
3. Work out the first time the reminder should go out, using the local time from step 1. Write it as ISO 8601 with that timezone's offset, such as `2026-12-06T10:00:00+05:30`. Never use your own machine's clock or timezone.
4. Call `create_reminder`:
   - `task`: what the user will read later, up to 1,000 characters. Make it make sense on its own, without this conversation: `review the checkout PR in the billing repo`, not `look at this`. Line breaks are kept.
   - `when`: the ISO time from step 3.
   - `recurrence`: `none`, `hourly`, `daily`, `weekly`, `monthly`, `every N minutes`, or `every N hours`.
   - `active_start` and `active_end` (optional, 24-hour `HH:MM`, both or neither): only for repeats faster than daily, to keep them quiet outside those hours. Example: every 2 hours between `09:00` and `20:00`.
5. Tell the user what was set, with the time in their timezone: "Set: call the bank, tomorrow (Sat 6 Dec) at 10:00 am, India time. It will arrive on your WhatsApp."

If the time is missing or unclear, ask one short question before creating anything. For several reminders, make one call each.

### List reminders

Call `list_reminders`. Show each one with its time in the user's timezone and whether it repeats. Keep the IDs for cancelling, but do not show them unless the user asks.

### Cancel a reminder

Call `list_reminders`, find the one the user means, and call `cancel_reminder` with its exact `reminder_id`. If more than one matches, ask which. Never guess an ID.

To change a reminder, cancel it and create a new one, and tell the user that is what you did.

## Link

1. Write one message per reminder, starting with "Remind me". Keep the time exactly as the user said it (`tomorrow at 10am`, `in 2 hours`, `every Monday at 9am`) and do not convert timezones. Use the user's language.
2. Build the link: `https://wa.me/919407606251?text=<message>`. Percent-encode the message like JavaScript's `encodeURIComponent`: spaces become `%20`, not `+`, and `&`, `#`, and `?` must be encoded too, or the message gets cut off.
3. Show the full link as a plain URL and the message it sends:

> Open this link and press Send. Pokobot will confirm in WhatsApp.
>
> https://wa.me/919407606251?text=Remind%20me%20tomorrow%20at%2010am%20to%20call%20the%20bank
>
> It will send: `Remind me tomorrow at 10am to call the bank`

Do not say the reminder is set. It is only set once the user presses Send and Pokobot confirms. They list, change, or cancel it by texting Pokobot in the same chat.

## Rules for both

- Never put passwords, API keys, or other secrets in a reminder. The text passes through WhatsApp and Pokobot.
- Use the user's language. Pokobot works in any language.

## More Pokobot facts

Share these only when they help.

- **Timezone:** Pokobot guesses it from the phone number. To fix it, the user texts `timezone <their city>` to Pokobot.
- **Managing on WhatsApp:** the user can also list, snooze, or cancel by texting Pokobot. Texting `help` shows the commands.
- **Cost:** 7 days free, then a paid plan that depends on the country. When the trial ends, reminders stop until the user subscribes. Current prices are at https://www.pokobot.com/pricing.
