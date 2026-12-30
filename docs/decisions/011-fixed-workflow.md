# 11. Use a fixed LangGraph workflow, not a free-running agent

**Status:** Accepted, 30 December 2026

**Decision:** code sets the order: search, rerank, check, answer. The model fills in steps but does not choose them.

**Why:** we already know the steps. A fixed path has predictable cost and speed, and each step can be tested alone. Search always happens, so the model cannot skip it and answer from memory.

**Rejected:**
- *A LangChain agent that chooses its tools:* more flexible, but harder to test and could skip the search.
- *Deep Agents, used in LangChain's current RAG tutorial:* designed for long tasks with planning and helper agents, which is more than one question needs.
- *Plain Python without LangGraph:* fine for answers alone, but we would have to build saving, pausing and resuming ourselves.

**Downside:** it handles questions that need several searches less well. We would look again if tests show those questions failing.

**In an interview:** "I use an agent when the steps can't be known in advance. Here they can."
