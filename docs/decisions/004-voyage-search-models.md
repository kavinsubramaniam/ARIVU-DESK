# 4. Use Voyage for embeddings and reranking

**Status:** Accepted, 30 December 2026

**Decision:** `voyage-4-lite` turns text into vectors. `rerank-3-lite` puts the best 30 matches in a better order.

**Why:** each has 200 million free tokens, and indexing everything needs roughly 25 million. It also keeps heavy work off our small server.

**Rejected:**
- *Local models:* free and private. In a quick test on two laptop CPU threads, reranking 20 chunks took about 2.7 seconds and memory peaked at about 1.5 GB, which is tight on a 4 GB server.
- *OpenAI embeddings without a reranker:* simple and cheap, but gives us no second look at the order of results.

**Downside:** another outside service receives our text. Changing the embedding model usually means embedding every document again.

**Open question:** does the reranker help? We test with and without it, and remove it if it doesn't.

**In an interview:** "Search finds likely matches cheaply, then the reranker orders the best 30 carefully."
