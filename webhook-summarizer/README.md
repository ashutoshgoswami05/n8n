# Webhook AI Summarizer (n8n)

## Problem

Teams generate a lot of raw text — meeting notes, chat logs, status updates — and someone
has to read through it to figure out what was decided and who owns what. That summarizing
step is slow and easy to skip.

## Solution

A no-code n8n workflow that accepts text over an HTTP webhook, sends it to an LLM with a
strict summarization prompt, and returns a **machine-readable JSON** summary with action
items and their assignees.

## Architecture

```
Webhook (POST)  →  AI Agent (summarize + extract action items)  →  Respond with JSON
                        │
                        └── Google Gemini Chat Model
```

- **Webhook** — receives a JSON body with a `message` field.
- **AI Agent** — runs on `{{ $json.body.message }}` with a system prompt that forces a fixed
  JSON schema, forbids assumptions, and returns `null` for anything unknown.
- **Google Gemini Chat Model** — the LLM backing the agent.
- The workflow responds from the last node, so the caller gets the JSON directly.

## Tech Stack

- n8n
- LangChain AI Agent node
- Google Gemini chat model
- Webhook trigger

## How to Run

1. Import [`summarizer-workflow.json`](summarizer-workflow.json) into n8n.
2. Add your Google Gemini credentials to the chat model node.
3. Activate the workflow and copy the production webhook URL.
4. `POST` a JSON body containing a `message` field (see below).

## Sample Input

```json
{
  "message": "Today we discussed project deadlines. John will finish the API by Friday. Priya will prepare the UI mockups by Wednesday. The team agreed to deploy the beta version next week."
}
```

## Sample Output

See [`output.txt`](output.txt) for the raw response. The core payload:

```json
{
  "summary": [
    "Project deadlines were discussed.",
    "The API will be finished by Friday.",
    "UI mockups will be prepared by Wednesday.",
    "The beta version will be deployed next week."
  ],
  "action_items": {
    "Finish the API":       { "assignee": "John",  "deadline": "Friday" },
    "Prepare the UI mockups": { "assignee": "Priya", "deadline": "Wednesday" },
    "Deploy the beta version": { "assignee": "Team",  "deadline": "Next week" }
  }
}
```

## Future Improvements

- Add a JSON-parse / validation node so malformed model output is caught and retried.
- Normalize `action_items` into an array of objects for easier downstream processing.
