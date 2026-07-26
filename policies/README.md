# Policies — Sample Knowledge Base

*Supporting data for the RAG projects*

This folder holds the sample company policy document used as the knowledge base for the
no-code RAG work in this repo, primarily the
[Company Policy RAG Chatbot](../chat-based-rag/).

## Contents

| File | Description |
|------|-------------|
| [`policy.txt`](policy.txt) | A short company remote-work / vacation / reimbursement policy |

## What it covers

`policy.txt` describes:
- **Remote work** — up to three days per week with manager approval (interns must be in-office at least three days).
- **Laptop reimbursement** — up to $1,200 after 30 days of employment.
- **Vacation** — 15 paid vacation days per year for full-time employees.

## How it's used

In the RAG workflow, this text is chunked, embedded, and stored in a vector store. When a
user asks a policy question, the agent retrieves the relevant lines and answers **only** from
this content. Questions the document doesn't cover (for example, health insurance) should be
refused rather than answered — which is exactly how the RAG bot is designed to behave.

This is deliberately small so the retrieval and grounding behavior is easy to test and
verify by hand.
