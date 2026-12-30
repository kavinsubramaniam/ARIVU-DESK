# 9. Enforce roles in the search, not the prompt

**Status:** Accepted, 30 December 2026

**Decision:** the database query returns only documents the user's roles allow. Every document has one label, and an unlabelled document is hidden from everyone.

**Why:** a prompt is a request, and a model can be tricked or make mistakes. A database filter is a rule. Text the model never receives cannot be leaked.

**Rejected:**
- *Telling the model what not to reveal:* unreliable, and the secret text has already been sent to it.
- *Filtering after the search:* can leave too few results, and one forgotten check causes a leak.
- *A separate index for each role:* strong separation, but shared documents would be copied and could fall out of step.

**Downside:** protection is only as good as the labels, which we create ourselves. We check a sample and test both allowed and blocked users.

**In an interview:** "I assume the model can be fooled, so I never give it anything the user shouldn't see."
