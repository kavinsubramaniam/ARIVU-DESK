# Requirements

## Users

| User | What they need |
|---|---|
| Staff member | Quick, trustworthy answers with sources |
| HR, finance or engineering staff | The same, plus their own team's restricted documents |
| Developer (me) | To see why an answer was wrong, and to know if a change made things better or worse |
| Interviewer | A live demo, clear code, and honest results |

## Must-haves

Each one is done only when its check passes.

| # | Requirement | How we know it works |
|---|---|---|
| 1 | Load and index all 11,309 Confluence and Jira documents | Database counts match the dataset |
| 2 | Answer questions with links to the source documents | Every citation points to a document that was retrieved for that question |
| 3 | Say "I don't know" when the documents don't have the answer | "Not found" test questions are refused |
| 4 | Log in as a user with one or more roles | A request without a valid login is rejected |
| 5 | Enforce roles during the search | Access tests find zero leaks |
| 6 | Create a ticket only after human approval, through an MCP tool | No approval means no ticket; approving twice creates only one |
| 7 | Block a merge when answers get worse | A deliberately bad change fails the check |
| 8 | Run at a public HTTPS address on AWS when switched on | From "off", the demo works on another device within 15 minutes |
| 9 | Record important actions in an audit log | Login, question, approval and ticket events appear |

## Bonus, only if the must-haves are finished

- Compare search with and without the reranker
- Edit a ticket draft before approving it

## Out of scope for 10 January

- **All Phase 2 work** (machine and repair manuals, PDFs, tables, diagrams)
- The other seven data sources in the dataset, such as Slack and Gmail
- Connecting to real Confluence or Jira. Tickets are stored in our own database.
- Sign-up, password reset and company single sign-on. We use ready-made demo users.
- Follow-up questions that rely on earlier messages. Each question stands alone.
- Uploading or editing documents in the app
- A staging environment, automatic scaling or more than one server
- Several AI agents working together

## Success measures

The numbers are **targets, not results**. Nothing has been measured yet. [Evaluation](evaluation.md) explains how each score is worked out.

| Measure | Target |
|---|---|
| Restricted documents shown to the wrong role | 0 |
| Tickets created without approval | 0 |
| Expected documents found by the search | 80% or more |
| Answer score (correct and complete) | 60% or more |
| "Not found" questions refused | 90% or more |
| Time to a full answer, for 95% of questions | 10 seconds or less |
| Money spent | $0, using free plans and AWS credit |

## Assumptions

- I can work up to 15 hours a day. The roadmap plans 10 and keeps the rest as a safety margin.
- The AWS account is new and has $100 of credit.
- The Claude Pro plan does not include API credits, so the app uses Gemini's free tier.
- No payment card is added to any AI service. The embedding and reranking models run on our own machine.
- Demo traffic is small: a few people at a time, and at most about 150 questions a day.

## Open questions

- **Open question:** are the 80%, 60% and 10-second targets realistic? They are starting guesses, to be reviewed after the first measured run on 3 January.
- **Open question:** who approves a ticket? The plan assumes the person who asked for it approves their own draft. A manager approval step would be a later feature.
