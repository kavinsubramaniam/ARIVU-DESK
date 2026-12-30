# 13. Run small embedding and reranking models ourselves

**Status:** Accepted, 30 December 2026. Replaces [decision 4](004-voyage-search-models.md).

**Decision:** `bge-small-en-v1.5` turns text into vectors, and `ms-marco-MiniLM-L-6-v2` reranks the best 30 matches. Both run on the CPU inside the FastAPI container, using the FastEmbed library.

**Why:** there is no payment card, API key or usage limit, and search text stays on our server. Both models have open licences (MIT and Apache 2.0).

**What we measured** on the laptop, with two CPU threads unless noted:

| Check | Result |
|---|---|
| Memory for both models while answering | about 470 MB |
| Turning one question into a vector | about 0.02 seconds |
| Reranking 30 chunks | about 2 seconds alone, up to 3.5 on a busy laptop |
| Embedding documents, 8 threads | about 75 chunks a second, so roughly 15 minutes for everything |

These are speed checks, not quality scores.

**What changes:** the models read at most 512 tokens (pieces of words) at once and ignore the rest. A third of our 2,000-character sample chunks were longer than that. We now use 1,500 characters with 200 overlapping, which cuts it to about 3%. That makes about 69,000 chunks.

**Rejected:**
- *Voyage:* no CPU work for our server, but its normal limits need a payment card.
- *`jina-reranker-v1-tiny-en`:* slightly faster in our test. It is the fallback if reranking is too slow on the server.
- *`bge-reranker-base` or larger:* the download is over 10 times bigger, so it would be slower on two CPUs.

**Downside:** small models may find fewer of the right documents than large ones. Reranking adds a few seconds to each question, and simultaneous questions wait in turn. Changing the embedding model means embedding everything again.

**Open question:** speed on the AWS server. Test on 4 January. If reranking is slow, rerank 20 chunks instead of 30.

**In an interview:** "Search finds likely matches cheaply, then the reranker reads each one beside the question. I measured both on a CPU before choosing them, and found my chunks were too long for the model."
