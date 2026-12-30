# ArivuDesk

ArivuDesk answers staff questions from a company's internal documents. It shows its sources, and it says "I don't know" when the documents don't have the answer.

**Status: planning.** No application code exists yet. The target for the first live version is 10 January 2027. See the [roadmap](docs/roadmap.md).

## The problem

Company knowledge is spread across wikis and tickets. Staff waste time searching, and a general chatbot makes things worse in two ways: it can invent an answer, and it can show people documents they should not see.

ArivuDesk is built around those two risks:

- **It must not guess.** Every answer cites documents that were really found. If the evidence is weak, it refuses.
- **It must not leak.** Role checks happen in the database search, before the AI model sees any text.

## Features planned for the first version

- Ask a question and get an answer with links to the source documents
- A clear "I don't know" when the documents don't cover it
- Roles (HR, finance, engineering) that limit which documents are searched
- Ticket drafts that are created only after a person approves them
- An automatic test that blocks code changes which make answers worse

## Architecture

```mermaid
flowchart LR
    U[Staff member] --> C[Caddy: HTTPS]
    C --> S[Streamlit: web page]
    S --> A[FastAPI: login, rules, API]
    A --> G[LangGraph: answer and ticket steps]
    G --> P[(Postgres + pgvector)]
    G --> V[Local models: embeddings and reranker]
    G --> L[Gemini API: writes the answer]
    G --> M[MCP server: create_ticket]
    M --> P
    A -.traces.-> F[Langfuse Cloud]
```

Streamlit, FastAPI, the MCP server, Postgres and Caddy run as Docker containers on one AWS server. The two small search models run inside the FastAPI container. The project is designed to cost $0, using free plans and AWS credit. The server runs only for testing and demos, so a demo video will be added here for when it is off.

## Data

The first version uses the 5,189 Confluence and 6,120 Jira documents from [EnterpriseRAG-Bench](https://huggingface.co/datasets/onyx-dot-app/EnterpriseRAG-Bench) (MIT licence). They describe a made-up company, so no real company's data is used.

## Planning documents

| Document | What it covers |
|---|---|
| [Requirements](docs/requirements.md) | Users, must-haves, what is out of scope, success measures |
| [Architecture](docs/architecture.md) | Components, LangGraph flow, data model, API, folders |
| [Evaluation](docs/evaluation.md) | Test set, metrics, the score that blocks a merge |
| [Security](docs/security.md) | Login, roles, prompt injection, secrets, audit log |
| [Deployment](docs/deployment.md) | Environments, CI/CD, rollback, cost limits |
| [Roadmap](docs/roadmap.md) | Daily plan to 10 January, and what to cut if late |
| [Decisions](docs/decisions/) | Why each major choice was made, and what was rejected |

## Results

None yet. Scores will be added only after they have been measured.

## Licence

[MIT](LICENSE)
