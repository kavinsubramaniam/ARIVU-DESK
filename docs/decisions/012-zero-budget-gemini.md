# 12. Spend nothing, and use Gemini's free tier

**Status:** Accepted, 30 December 2026. Replaces [decision 3](003-claude-api.md).

**Decision:** use `gemini-3.5-flash-lite` to write and check answers, and `gemini-3.8-flash` to grade the final test. Both are free within daily limits.

**Why:** the budget is now $0. Claude Pro covers the Claude app, not API calls from our own program. Both Gemini models are listed as free, and LangChain supports Gemini.

**What changed to fit the limits:**
- The user chooses "Ask" or "Create ticket", which saves one model call per request
- Five answers are graded in each request
- Keywords pick likely HR and finance documents first, so the model checks about 1,700 instead of 11,309

**Rejected:**
- *Claude API:* very cheap with Haiku 5.5, but not free, and the smallest top-up is $5. It is the first thing to try if answers are too weak.
- *Writing answers with a model on our own server:* free and private, but 4 GB of memory is too little for a good one. The much smaller search models do fit ([decision 13](013-local-search-models.md)).
- *Extra Google projects to gain more free calls:* this dodges the limits and could get the account blocked.

**Downside:**
- Google may use what we send to improve its products, and people may review it
- The dataset asks not to be used for AI training, so this is a risk we [chose to accept](../security.md#data-sent-outside)
- The free tier may not serve users in the EU/EEA, Switzerland or the UK
- Limits can change without notice, and heavy testing can use up the demo's calls for the day

**Open question:** the exact daily limits. Google shows them only inside AI Studio. Other developers reported 500 a day for Flash-Lite and 20 for Flash.

**In an interview:** "A zero budget made me count every model call. I replaced one call with a button, and I know exactly why I'd pay for a private service before using real company data."
