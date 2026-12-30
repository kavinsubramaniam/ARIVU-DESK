# 10. Require approval, then create tickets through MCP

**Status:** Accepted, 30 December 2026

**Decision:** LangGraph pauses with `interrupt()` after drafting a ticket. After approval, a separate step calls the `create_ticket` MCP tool.

**Why:** creating a ticket changes something, so a person should decide. LangGraph saves the paused run in Postgres, so it survives a restart. MCP is a standard way to offer tools, so other AI apps could use the same one.

**Rejected:**
- *Letting the model create tickets directly:* a mistake or hidden instruction could create unwanted ones.
- *A plain function call instead of MCP:* simpler, and enough for this app alone, but it would not show a reusable tool with its own checks.

**Downside:** one more container, and LangChain's MCP module is still in beta.

**Watch out:** LangGraph reruns the whole paused step when it resumes. The approval step must therefore do nothing except wait. A unique approval ID stops retries from creating a second ticket.

**In an interview:** "The tool checks the approval in the database itself. It doesn't trust the AI, or even my own graph."
