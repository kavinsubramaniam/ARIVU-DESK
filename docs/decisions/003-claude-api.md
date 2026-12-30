# 3. Use the Claude API, starting with Haiku 5.5

**Status:** Replaced by [decision 12](012-zero-budget-gemini.md), 30 December 2026. Kept as a record.

**Decision:** use Claude Haiku 5.5 for the app and Claude Sonnet 5.6 to grade test answers. Keep total project spending within $50 a month.

**Why:** Haiku costs $0.10 per million input tokens and $0.50 per million output tokens. Sonnet costs $2 and $10. We start cheap and pay more only if our own tests show a clear gain.

**Rejected:**
- *Claude on Amazon Bedrock:* uses AWS permissions instead of an API key, but takes longer to set up. Its prices and our account limits were not confirmed.
- *OpenAI:* widely used and well supported, but its current chat prices were not confirmed, and it offered no clear advantage here.

**Downside:** one more key to protect, and we depend on one provider. LangChain keeps a later switch small, but prompts would need testing again.

**Open question:** is Haiku accurate enough? The practice set will tell us.

**In an interview:** "I started with the cheapest model and let test results justify paying more."
