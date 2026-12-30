# 2. Use Postgres with pgvector for search

**Status:** Accepted, 30 December 2026

**Decision:** keep vectors, documents, users, tickets, the audit log and paused LangGraph runs in one Postgres database.

**Why:** the role check and the search happen in the same query. There is one system to run, back up and secure. About 55,000 chunks is small for Postgres.

**Rejected:**
- *Qdrant:* strong vector search and filtering, but a second database to keep in step with the first.
- *OpenSearch:* excellent keyword and vector search, but too heavy for one small server.

**Downside:** we tune search ourselves, and Postgres keyword ranking is simpler than a dedicated search engine's. We would look again at millions of chunks, or if measured search was too slow.

**In an interview:** "The database never returns a document the user can't see, so the model can't leak it."
