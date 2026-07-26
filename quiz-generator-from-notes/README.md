# Quiz Generator from Notes — PDF → Vector Store → RAG Quiz (n8n)

## Problem

Students have long PDFs of notes and need a fast way to test themselves. Reading everything
again to make quiz questions is slow, and a generic AI quiz would ask about things that
aren't even in the notes.

## Solution

Two connected no-code workflows in n8n:

1. **Ingestion** — take a PDF of study notes from Google Drive, chunk and embed it, and store
   it in a **Supabase vector store**.
2. **Quiz generation** — a RAG agent retrieves relevant chunks and generates quiz questions
   (with answers and difficulty) **grounded in the notes**, returned as JSON.

## Workflows

| File | Purpose |
|------|---------|
| [`gdrive-pdf-to-supabase-vector-store.json`](gdrive-pdf-to-supabase-vector-store.json) | Ingest a PDF from Google Drive into the Supabase `documents` table, and serve quiz requests |
| [`quiz-generation-workflow.json`](quiz-generation-workflow.json) | Standalone quiz-generation path that queries the vector store and returns a JSON quiz |

## Architecture

**Ingestion path**
```
Webhook  →  Google Drive (download pdf notes)  →  Default Data Loader
                                                       │
                                          Embeddings (Hugging Face Inference)
                                                       │
                                                       ▼
                                          Supabase Vector Store (insert → "documents")
```

**Quiz path**
```
Webhook  →  AI Agent (quiz generator)  →  Respond to Webhook
                 │                 │
      OpenAI Chat Model    Supabase Vector Store (retrieve-as-tool)
                                   │
                        Embeddings (Hugging Face Inference)
```

- **AI Agent** runs on `{{ $json.body.questoion }}` (the requested topic) and pulls context
  from the vector store before writing questions.
- The agent is prompted to produce **only** questions grounded in the retrieved study context,
  with a mix of easy/medium/hard difficulty.

## Output Schema

```json
{
  "topic": "",
  "questions": [
    { "question": "", "answer": "", "difficulty": "easy | medium | hard" }
  ]
}
```

## Tech Stack

- n8n
- LangChain AI Agent node
- OpenAI chat model
- Hugging Face Inference embeddings
- Supabase vector store
- Google Drive, Webhook, Respond to Webhook

## How to Run

1. Import both JSON files into n8n.
2. Create a Supabase project with a vector table named `documents` and add the credential.
3. Add credentials: OpenAI (chat), Hugging Face (embeddings), Google Drive (PDF source).
4. Run the ingestion webhook once to load your notes PDF into Supabase.
5. `POST` a topic to the quiz webhook to receive a JSON quiz.

## Sample Input

```json
{ "questoion": "distributed systems" }
```

## Sample Output

```json
{
  "topic": "Distributed Systems",
  "questions": [
    { "question": "What does the CAP theorem state during a network partition?", "answer": "A system must choose between consistency and availability.", "difficulty": "medium" },
    { "question": "Name two consensus algorithms used in distributed systems.", "answer": "Raft and Paxos.", "difficulty": "easy" }
  ]
}
```

## Known Quirk

The webhook body field is spelled `questoion` in the current workflow — send that key, or
rename it in the Webhook and Agent nodes.

## Future Improvements

- Add a flashcard-generation branch alongside quiz generation.
- Store per-chunk metadata (file, page) and cite sources in the quiz.
- Add JSON validation on the agent output before responding.
