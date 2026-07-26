# AI Ticket Classifier with Multi-Branch Routing (n8n)

## Problem

Classifying a ticket is only half the job. Different ticket types belong in different
systems: billing issues go to the finance team's sheet, while technical and urgent issues
need to become engineering tickets. Routing this by hand is error-prone.

## Solution

An extended version of the [billing classifier](../billing-classification/) that classifies a
ticket and then **routes it to a different destination based on category** — Google Sheets
for billing, and a simulated Jira ticket table for urgent/technical issues.

## Architecture

```
Webhook (POST)
    │
    ▼
AI Agent (classify ticket)  ── Google Gemini Chat Model
    │
    ▼
Switch (on category)
    ├── "billing"            →  Edit Fields  →  Append row in Google Sheets
    └── "urgent" | "technical" →  Code (add UUID id)  →  Insert row in Data Table (Jira sim)
```

- **AI Agent** — classifies `{{ $json.body.ticket }}` into the standard schema
  (`category`, `priority`, `summary`, `recommended_action`, `confidence_score`).
- **Switch** — routes on the classified `category`:
  - billing → Google Sheets append.
  - urgent/technical (matched with a `\b(urgent|technical)\b` pattern) → the Jira simulation.
- **Code node** — attaches a `crypto.randomUUID()` as the ticket `id`, imitating how a
  ticketing system assigns a unique key.
- **Data Table (Insert row)** — stands in for creating a Jira ticket without needing a real
  Jira account.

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

## Tech Stack

- n8n
- LangChain AI Agent node
- Google Gemini chat model
- Webhook, Switch (multi-branch routing), Code (JavaScript), Google Sheets, n8n Data Table

## How to Run

1. Import [`jira-sim.json`](jira-sim.json) into n8n.
2. Add Google Gemini credentials to the chat model node.
3. Connect Google Sheets and make sure the target **Data Table** exists in your instance.
4. Activate the workflow and `POST` a ticket to the webhook URL.

## Sample Inputs

```json
{ "ticket": "My payment was deducted twice and I need help immediately." }
```
→ routed to **Google Sheets** (billing).

```json
{ "ticket": "The production system is down and customers cannot place orders." }
```
→ routed to the **Jira simulation** table with a generated UUID (urgent).

## Future Improvements

- Replace the Data Table with a real Jira / Linear "create issue" node.
- Add explicit branches (and fallbacks) for `general` and `spam`.
- Set the created ticket's priority field from the model's `priority` output.
