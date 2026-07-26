# n8n AI Workflow Portfolio

A collection of **no-code AI workflows built in [n8n](https://n8n.io/)**. Each workflow takes
a single practical use case — summarizing text, classifying and routing support tickets,
answering questions from documents with RAG, generating quizzes from notes, looking up order
status, scheduling meetings — and implements it as a working, exportable automation.

Every project pairs an LLM (Google Gemini or OpenAI) with real integrations such as webhooks,
Google Sheets, Google Drive, Google Calendar, Postgres, and vector stores, so each one is a
self-contained example of a different AI workflow pattern.

## Projects

| # | Project | What it does | Key AI concept |
|---|---------|--------------|----------------|
| 1 | [webhook-summarizer](webhook-summarizer/) | Receives meeting text over a webhook and returns a JSON summary + action items | Structured JSON output |
| 2 | [billing-classification](billing-classification/) | Classifies support tickets and logs billing tickets to Google Sheets | AI classification + conditional routing |
| 3 | [billing-and-jira-ticket-sim](billing-and-jira-ticket-sim/) | Extends the classifier to route tickets to Sheets **or** a simulated Jira ticket table | Multi-branch routing / agent tools |
| 4 | [chat-based-rag](chat-based-rag/) | Answers company-policy questions grounded only in source documents | No-code RAG |
| 5 | [quiz-generator-from-notes](quiz-generator-from-notes/) | Ingests PDF notes into a Supabase vector store and generates quizzes from them | RAG + vector database |
| 6 | [order-status-chabot](order-status-chabot/) | Extracts an order ID from a message and looks up its status in Postgres | Agent with a database tool |
| 7 | [meeting-scheduler](meeting-scheduler/) | Turns natural-language requests into Google Calendar events | Agent with an action tool |
| — | [policies](policies/) | Sample company policy document used as the RAG knowledge base | Supporting data |

## Tech Used Across Projects

- **n8n** — visual workflow automation
- **LLMs** — Google Gemini and OpenAI chat models via the LangChain nodes
- **Embeddings** — OpenAI and Hugging Face Inference
- **Vector stores** — in-memory (Simple Vector Store) and Supabase
- **Integrations** — Webhooks, Google Sheets, Google Drive, Google Calendar, Postgres, n8n Data Tables

## How to Use a Workflow

1. Open your n8n instance (self-hosted or cloud).
2. **Workflows → Import from File** and select the `*.json` in the project folder.
3. Reconnect credentials (LLM API key, Google, Postgres, Supabase, etc.) on the relevant nodes.
4. For webhook workflows, activate the workflow and POST the sample input to the webhook URL.
5. For chat-trigger workflows, open the built-in chat and send a message.

Each project folder has its own README with architecture and sample input/output.

## Repository Layout

```
n8n/
├── README.md                     ← you are here
├── webhook-summarizer/
├── billing-classification/
├── billing-and-jira-ticket-sim/
├── chat-based-rag/
├── quiz-generator-from-notes/
├── order-status-chabot/
├── meeting-scheduler/
└── policies/
```
