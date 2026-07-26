# Order Status Chatbot (n8n)

## Problem

Customers constantly ask "where is my order?" Answering means looking up an order ID in a
database — a repetitive task that's easy to automate but usually still done by a human.

## Solution

A no-code n8n agent that reads a customer message, extracts the order ID, queries a Postgres
database through a tool, and replies with the order status in plain language. It refuses to
guess when the order isn't found.

## Architecture

```
Webhook (POST)  →  AI Agent  ──────────────►  Postgres (Select rows) [tool]
                       │
                       └── Google Gemini Chat Model
```

- **Webhook** — receives a JSON body with a `message` field.
- **AI Agent** — runs on `{{ $json.body.message }}` and is instructed to:
  - extract the **four-digit** order ID from the message (ignoring other numbers),
  - generate a query to fetch `customer_name` and `order_status` for that ID,
  - never invent data — if the lookup returns null, ask the customer to re-check the ID.
- **Postgres tool** — the agent calls a `select` on the orders table (the table name is
  supplied by the agent via `$fromAI`).
- **Response format**: `"order for {customer_name} has been {order_status}"`.

## Tech Stack

- n8n
- LangChain AI Agent node
- Google Gemini chat model
- Postgres (as an agent tool)
- Webhook

## How to Run

1. Import [`order-status.json`](order-status.json) into n8n.
2. Add Google Gemini credentials to the chat model node.
3. Add a Postgres credential and ensure an orders table with `order_id`, `customer_name`,
   and `order_status` columns exists.
4. Activate the workflow and `POST` a customer message to the webhook URL.

## Sample Input

```json
{ "message": "Hi, can you check my order 4821? I ordered last week." }
```

## Sample Output

```
order for Jane Doe has been shipped
```

If the ID is missing or not found:

```
I couldn't find that order. Please double-check the four-digit order ID from your confirmation email.
```

## Future Improvements

- Constrain the query to a fixed, parameterized statement instead of a model-supplied table.
- Add order-not-found and multiple-order handling as explicit branches.
- Return a structured JSON response for easier integration with a chat UI.
