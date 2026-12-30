# Architecture

## Components

| Part | Job |
|---|---|
| Caddy | Provides HTTPS and forwards traffic |
| Streamlit | The web page. It only calls the API and has no special access. |
| FastAPI | Login, roles, limits and all endpoints |
| LangGraph | Runs the steps for answers and tickets, and pauses for approval |
| Postgres + pgvector | Documents, vectors, users, tickets, audit log and paused LangGraph runs |
| MCP server | Offers one tool, `create_ticket` |
| Local search models | `bge-small-en-v1.5` embeddings and `ms-marco-MiniLM-L-6-v2` reranker, running on the CPU inside the FastAPI container |
| Gemini API | `gemini-3.5-flash-lite` writes answers and drafts tickets, on the free tier |
| Langfuse Cloud | Records each step, with its time and cost |

LangChain provides the model connections and the retriever interface. LangGraph controls the order of steps.

## LangGraph flow

```mermaid
flowchart TD
    Start([Request]) --> R{request type}
    R -->|question| S[retrieve: role-filtered search]
    S --> K[rerank: keep best 8]
    K --> E{enough evidence?}
    E -->|no| N[refuse: I don't know]
    E -->|yes| W[write answer with citations]
    W --> C{check citations}
    C -->|valid| Done([Answer])
    C -->|not valid| N
    N --> Done2([Offer to draft a ticket])
    R -->|ticket request| D[draft ticket]
    D --> H[[approval: interrupt and wait]]
    H -->|approved| T[create ticket through MCP]
    H -->|rejected| X([Stop])
    T --> Y([Ticket number])
```

This is a fixed workflow, not a free-running agent. The steps are known, so code should decide the order. That makes it cheaper, easier to test and easier to explain.

Five details matter:

- **One model call per question:** the user picks "Ask" or "Create ticket" on the page, so no model call is spent guessing. Free calls are limited each day.
- **Search:** meaning search and keyword search each return a list. We merge them by rank, then rerank the top 30. Reranking takes a few seconds of CPU, so it runs outside the main request loop, one question at a time.
- **Refusing:** a low reranker score, an "I can't answer" flag from the model, or a citation we never retrieved all lead to "I don't know".
- **Progress, not half-answers:** the page shows steps such as "Searching". It shows the answer only after its citations are checked.
- **Approval:** LangGraph reruns the whole paused step when it resumes. So the approval step only waits, and a separate step creates the ticket.

## Data model

| Table | Main fields |
|---|---|
| `users` | id, username, password hash, active |
| `user_roles` | user id, role |
| `documents` | id, source, title, content, `access_label`, how the label was set |
| `chunks` | id, document id, position, text, embedding (384 numbers), keyword index |
| `threads` | id, owner, type, status |
| `approvals` | id, thread id, draft, decision, decided by, time |
| `tickets` | id, approval id (unique), title, body, created by |
| `audit_log` | id, time, user, action, target, details |

LangGraph adds its own checkpoint tables. `access_label` is `everyone`, `engineering`, `finance` or `hr`, and lives only on `documents`, so there is one place to get it right.

We start with exact vector search and no vector index. With about 69,000 chunks this may be fast enough, and it avoids a known problem where an approximate index returns too few results after a role filter. We add an index only if measured speed requires it.

## API endpoints

| Endpoint | Purpose |
|---|---|
| `POST /auth/login` | Get a login token |
| `GET /me` | Show the user and their roles |
| `POST /chat` | Ask a question or request a ticket (the request says which); streams progress, then the result |
| `GET /threads/{id}` | Get the result or the waiting draft (owner only) |
| `POST /threads/{id}/approval` | Approve or reject a draft (owner only) |
| `GET /documents/{id}` | Open a source, with the same role check as search |
| `GET /tickets` | List my tickets |
| `GET /health` | Used by deployment checks |

## Folder structure

```text
app/
  api/          FastAPI routes
  auth/         login and roles
  retrieval/    search, merging, reranking
  graph/        LangGraph steps and prompts
  db/           tables and migrations
  mcp_server/   create_ticket tool
ui/             Streamlit page
ingest/         load, split, label and embed documents
evals/          questions, scoring, access tests
tests/          unit and integration tests
deploy/         Compose files, Caddy, scripts
docs/
```

## Open questions

- **Open question:** `langchain.mcp` is still in beta, so its API may change. We pin the version. The fallback is to call the tool with the standard MCP client.
- **Open question:** chunk size. We start at 1,500 characters with 200 overlapping, because the search models read at most 512 tokens. We then test it.
- **Open question:** Gemini 3.5 Flash-Lite with LangChain structured output needs a quick test on day one.
