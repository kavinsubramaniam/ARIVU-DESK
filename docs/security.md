# Security

The main rule: **the AI model is never trusted to protect anything.** Normal code and the database enforce every rule, so a tricked model still cannot leak a restricted document or create a ticket.

## Login

- A few ready-made demo users, with passwords stored as Argon2 hashes
- A signed token that lasts one hour
- Roles are read from the database on every request, not from the token. Removing a role takes effect straight away.
- Login attempts and questions are limited per user
- Public demo accounts see only made-up data. Their passwords are not reused anywhere.

## Roles

| Role | Can search |
|---|---|
| Any logged-in user | `everyone` |
| `engineering`, `finance`, `hr` | `everyone` plus their own label |

A user can have more than one role.

**Where it is enforced:** the search query joins `chunks` to `documents` and keeps only the allowed labels. Meaning search and keyword search both do this. The retriever cannot be created without a user's roles, so a developer cannot forget the filter. Opening a source document runs the same check.

**How documents get a label:** the dataset has none. A wide keyword search first picks out possible HR and finance documents, about 1,700 in a trial. Gemini then checks those, 20 per request, which takes about 90 free requests. Simple rules label the rest as `everyone` or `engineering`. We check 100 by hand, including some the keywords did not pick. A document with no valid label is shown to nobody.

This is realistic but not perfect. A rough title search found 91 possible HR documents and 656 possible finance documents, with some false matches in both. These labels are ours, not the dataset's, and the README will say so.

**What the user sees:** a blocked document gives the same "I don't know" as a missing one. Saying "you don't have access" would reveal that it exists.

## Prompt injection

Prompt injection is text inside a document that tries to give the model orders, such as "ignore your rules". We assume it will sometimes work, and limit the damage:

- Restricted documents are filtered out before the model runs, so it has nothing secret to reveal
- Documents are clearly marked as reference material, not instructions
- The model has no direct access to tools. Only the graph can call `create_ticket`, after approval.
- Code checks that every citation was really retrieved
- Answers are shown without raw HTML or remote images, which could be used to send data out

## Ticket approval

1. The model writes a draft. The graph saves it and pauses.
2. The page shows the exact title and body.
3. Only the thread's owner can approve, and the API checks that.
4. The MCP server checks the saved approval in the database itself. It does not trust the caller's word.
5. The approval ID is unique in `tickets`, so a repeated click or retry cannot create a second ticket.

The MCP server is reachable only inside the server's private Docker network and requires its own key.

## Secrets

- Never in the repository, Docker images or logs. `.env` stays ignored by Git.
- In production, keys are kept in AWS Systems Manager Parameter Store, and the server reads them using its AWS role
- GitHub Actions signs in to AWS with short-lived access, not a stored AWS key
- GitHub secret scanning is turned on, because the repository is public
- If a key leaks: cancel it, replace it, check usage, then write down what happened

## Audit log

| Event | What is saved |
|---|---|
| Login, success or failure | User, time |
| Question | User, roles used, document IDs returned, answered or refused |
| Document opened or denied | User, document ID |
| Approval or rejection | User, thread, decision |
| Ticket created | User, approval ID, ticket ID |

The app's database account can add audit rows but not change or delete them. The log never stores passwords, tokens or full document text.

## Data sent outside

Gemini and Langfuse both receive question or document text. The company data is made up, so nobody's private information is exposed. Embedding and reranking happen on our own server. But Gemini's free tier has rules we must follow:

- Google may use what we send to improve its products, and people may review it. The page tells users not to enter personal or confidential information.
- The free tier may not serve users in the EU/EEA, Switzerland or the UK. Demo logins are shared only with people elsewhere, and there is no open sign-up.
- Users of the API must be 18 or older.

**A real company must not use the free tier for its documents.** It would need a paid service with a contract, and probably self-hosted tracing.

**Accepted risk, 30 December 2026:** the dataset asks that its data never be used to train AI models, but Google may use free-tier text to improve its products. We accept this for the demo because the data is already public and made up, and we send only the text each task needs. We have not asked the dataset's authors. If they object, we switch to a paid tier or a local model.

## Known limits

- One person with full server access can still change anything, including the audit log
- No single sign-on, multi-factor login or outside security review
- **Open question:** how accurate is the automatic labelling? We measure it on the 100-document sample before trusting it.
