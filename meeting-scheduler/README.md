# AI Meeting Scheduler (n8n)

## Problem

Scheduling a meeting from a casual message ("set something up next Friday afternoon for the
design review") means parsing dates, times, and intent by hand before creating a calendar
event. It's small but constant friction.

## Solution

A no-code n8n agent that turns a natural-language request into a **Google Calendar event**.
It resolves relative dates ("next Friday", "coming Saturday") against the current time,
figures out a title and location, and creates the event via a calendar tool.

## Architecture

```
Chat message received  →  AI Agent  ──────────────►  Google Calendar (Create event) [tool]
                              │
                              └── OpenAI Chat Model
```

- **Chat Trigger** — the user types the request in the n8n chat.
- **AI Agent** — a calendar assistant that:
  - assumes the user's default calendar and local timezone (`Europe/Berlin`) unless told otherwise,
  - resolves ambiguous dates from the current time,
  - marks events as **Busy** and creates a one-time event unless recurrence is requested,
  - only asks a follow-up question when a required field (like date/time) is missing,
  - defaults the location to **Google Meet** when no physical venue is mentioned,
  - extracts the agenda and uses it as the event title.
- **Google Calendar tool** — the agent calls it with computed ISO start/end times.

## Tech Stack

- n8n
- LangChain AI Agent node
- OpenAI chat model
- Google Calendar (as an agent tool)
- Chat trigger

## How to Run

1. Import [`email-scheduler.json`](email-scheduler.json) into n8n.
2. Add OpenAI credentials to the chat model node.
3. Connect a Google Calendar credential to the calendar tool.
4. Adjust the timezone in the system prompt if you're not in `Europe/Berlin`.
5. Open the chat and describe the meeting you want.

## Sample Interaction

**User:** Schedule a project sync next Friday at 3pm for one hour.
**Agent:** Creates a one-hour "Project sync" event next Friday 15:00–16:00 in the default
calendar, marked Busy, with a Google Meet link, and confirms the details.

## Future Improvements

- Detect and add guests/attendees when they're mentioned.
- Make the timezone dynamic per user instead of hard-coded.
- Add a confirmation step before the event is actually created.
