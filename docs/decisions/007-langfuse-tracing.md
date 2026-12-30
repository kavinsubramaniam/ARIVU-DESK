# 7. Use Langfuse Cloud for tracing

**Status:** Accepted, 30 December 2026

**Decision:** record every answer's steps, time and cost in Langfuse Cloud's free plan.

**Why:** it is open source and includes 50,000 units a month with 30 days of history. At roughly 10 units per question, that covers about 5,000 questions.

**Rejected:**
- *LangSmith:* the smoothest fit with LangGraph, with 5,000 traces a month. Its pricing page described free building for new users "through 12/31" without saying what follows.
- *Langfuse on our own server:* keeps data with us, but needs ClickHouse, Redis, file storage and two more containers.

**Downside:** question and document text leaves our server. That is fine for made-up data, but not automatically for a real company.

**In an interview:** "When an answer is wrong, the trace shows whether search missed the document or the model misread it."
