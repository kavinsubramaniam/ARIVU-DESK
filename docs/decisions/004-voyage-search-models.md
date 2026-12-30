# 4. Use Voyage for embeddings and reranking

**Status:** Replaced by [decision 13](013-local-search-models.md) on 30 December 2026, because Voyage needs a payment card. Kept as a record.

**Decision:** `voyage-4-lite` turns text into vectors. `rerank-3-lite` puts the best 30 matches in a better order.

**Why:** each has 200 million free tokens, and indexing everything needs roughly 25 million. It also keeps heavy work off our small server.

**Rejected:**
- *Local models:* free and private. In a quick test on two laptop CPU threads, reranking 20 chunks took about 2.7 seconds and memory peaked at about 1.5 GB, too much beside everything else on a 4 GB server.
- *OpenAI embeddings without a reranker:* simple and cheap, but gives us no second look at the order of results.

**Cost:** $0 within the free tokens, but Voyage asks for a payment card before it gives normal limits. Our indexing script stops itself well before the free tokens run out.

**Downside:** another outside service receives our text. Changing the embedding model usually means embedding every document again.

**Open question:** does the reranker help? We test with and without it, and remove it if it doesn't.

**Correction:** the 1.5 GB above was wrong. It included loading the dataset. Measured properly, both local models use about 470 MB.

**In an interview:** "Search finds likely matches cheaply, then the reranker orders the best 30 carefully."
