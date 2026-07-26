# No-Code AI Ticket Classifier → Google Sheets (n8n)

## Problem

Support teams receive many incoming tickets and need to sort them by type and urgency
quickly. Doing this manually is slow and inconsistent.

## Solution

A no-code n8n workflow that receives a support ticket over a webhook, classifies it with an
LLM into a structured JSON result, and logs billing tickets to a Google Sheet for the
finance team.

## Architecture

```
Webhook (POST)  →  AI Agent (classify ticket)  →  If (category contains "billing")
                        │                              │ true
                        └── Google Gemini              └──  Edit Fields  →  Append row in Google Sheets
```

- **Webhook** — receives a JSON body with a `ticket` field.
- **AI Agent** — classifies `{{ $json.body.ticket }}` and returns JSON with `category`,
  `priority`, `summary`, `recommended_action`, and `confidence_score`.
- **If node** — checks whether `category` contains `billing`.
- **Edit Fields + Google Sheets** — billing tickets are shaped and appended as a new row.

## Classification Schema

```json
{
  "category": "technical | billing | urgent | general | spam",
  "priority": "low | medium | high",
  "summary": "",
  "recommended_action": "",
  "confidence_score": 0.0
}
```

Prompt rules baked into the agent:
- Anything about money (payment, invoice, bill) → `billing`.
- If immediate action is required → `priority: high`.
- `confidence_score` must be between 0 and 1.
- Return only valid JSON, no markdown.

## Tech Stack

- n8n
- LangChain AI Agent node
- Google Gemini chat model
- Webhook, If (conditional), Google Sheets

## How to Run

1. Import [`billing-classification-to-sheet.json`](billing-classification-to-sheet.json) into n8n.
2. Add Google Gemini credentials to the chat model node.
3. Connect a Google Sheets credential and point the **Append row** node at your sheet.
4. Activate the workflow and `POST` a ticket to the webhook URL.

## Sample Input

```json
{ "ticket": "My credit card was charged twice. Please fix this urgently." }
```

## Sample Output

```json
{
  "category": "billing",
  "priority": "high",
  "summary": "Customer was charged twice and needs an urgent fix.",
  "recommended_action": "Investigate the duplicate charge and issue a refund.",
  "confidence_score": 0.95
}
```

This ticket matches the `billing` branch, so a row is appended to the Google Sheet.

## Future Improvements

- Add branches for `technical`, `urgent`, `general`, and `spam` instead of only billing.
- Validate the JSON before the If node so bad output does not silently fall through.
