# Pokobot Reminders

Set, list, and cancel reminders that arrive on your WhatsApp, just by asking Claude. [Pokobot](https://www.pokobot.com) is a reminder bot that lives in WhatsApp.

## Setup

Setup steps for Claude Code, claude.ai, and the Claude apps are at https://www.pokobot.com/claude.

You sign in to Pokobot once, with your WhatsApp number and a code Pokobot sends you on WhatsApp. New numbers get a 7-day free trial, no card needed.

## Example

> **You:** Remind me on WhatsApp tomorrow at 10am to call the bank.
>
> **Claude:** Set: call the bank, tomorrow (Sat 6 Dec) at 10:00 am, India time. It will arrive on your WhatsApp.

## What it does

- One-time reminders: "Remind me in 2 hours to check the deploy"
- Repeating reminders: "Remind me every Monday at 9am to send the report"
- Repeats that pause overnight: "every 2 hours between 9am and 8pm"
- Listing and cancelling reminders
- Any language you write in

## What it uses and sends

- **Nothing runs on your computer.** The plugin is one instruction file and one connection to Pokobot's server.
- **Sends:** the reminder text, its time, and its repeat rule go to Pokobot's server at https://mcp.pokobot.com/mcp, which delivers the reminder to your own WhatsApp. List and cancel requests go to the same server. Nothing else from your conversation is sent.
- **Sign-in:** on a Pokobot page in your browser. You type your WhatsApp number there and a one-time code Pokobot sends on WhatsApp. Claude never sees your number, and the server never returns it.
- **Not signed in:** Claude only writes a WhatsApp link with the reminder typed in. Nothing happens until you press Send in WhatsApp.

Privacy policy: https://www.pokobot.com/privacy. Terms: https://www.pokobot.com/terms.

## Cost

The plugin is free. Pokobot is free for 7 days, then a paid plan that depends on your country. See [pricing](https://www.pokobot.com/pricing).

## License

MIT
