# Company Policy RAG Chatbot (n8n)

## Problem

Employees repeatedly ask the same questions about company policies — remote work,
vacation, reimbursements. A plain chatbot would either guess or answer from generic
knowledge, which is exactly what you don't want for policy questions.

## Solution

A no-code **RAG (Retrieval-Augmented Generation)** chatbot in n8n. Policy documents are
loaded, embedded, and stored in a vector store; a chat agent answers questions using **only**
the retrieved policy text and refuses when the answer isn't in the documents.

## Architecture

```
Google Drive (Download file)  →  Extract from File  →  Simple Vector Store (insert)
                                                            ▲
                                                  Embeddings (OpenAI)

Chat message received  →  AI Agent  ──────────────────────► Simple Vector Store (retrieve-as-tool)
                              │
                              └── Google Gemini Chat Model
```

- **Ingestion** — the source policy document is downloaded from Google Drive, its text is
  extracted, embedded with OpenAI embeddings, and stored in an in-memory vector store.
- **Chat Trigger** — the user asks a question in the n8n chat.
- **AI Agent** — uses the vector store as a retrieval tool and answers from retrieved chunks.
- **Grounding rules** in the system prompt: answer only from available policy information,
  never invent answers, and if the answer isn't found, tell the user to contact customer
  support.

The knowledge base for this bot is the sample document in [`../policies/policy.txt`](../policies/policy.txt).

## Tech Stack

- n8n
- LangChain AI Agent node
- Google Gemini chat model
- OpenAI embeddings
- Simple (in-memory) vector store
- Google Drive, Extract from File

## How to Run

1. Import [`rag-based-chat-workflow.json`](rag-based-chat-workflow.json) into n8n.
2. Add credentials: Google Gemini (chat), OpenAI (embeddings), Google Drive (source file).
3. Point the Google Drive node at your policy document (or adapt it to a local file).
4. Run the ingestion path once to populate the vector store, then open the chat and ask a question.

## Sample Interaction

**Q:** How many days can full-time employees work remotely?
**A:** Full-time employees may work remotely up to three days per week with manager approval.

**Q:** What is the health insurance policy?
**A:** I don't have enough information on that — please contact customer support.
*(The sample policy does not mention health insurance, so the bot refuses instead of guessing.)*

## Future Improvements

- Store source metadata (section, chunk id) and show citations with each answer.
- Swap the in-memory store for a persistent vector database (e.g. Supabase or Pinecone).
- Add multiple policy documents and filter retrieval by document.
