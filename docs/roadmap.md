# Roadmap

There are 11 working days, from 31 December to 10 January. That is too short for weekly steps alone, so there are **two weekly milestones and one small demo each day**.

I can work up to 15 hours a day. This plan uses about 10. The spare time is for things that go wrong, and for sleep, because tired work creates bugs.

## Week 1: ask a question and trust the answer (31 December to 3 January)

**Weekly demo:** in the browser on my laptop, ask a question, see a cited answer, see an "I don't know", and show the first measured scores.

| Day | Work | Demo at the end of the day |
|---|---|---|
| Thu 31 Dec | Project setup, Docker Compose, CI checks, database tables, login, load documents. Check free limits, then test Gemini, Langfuse and the two local search models. | Log in through the API; show 11,309 documents in the database |
| Fri 1 Jan | Split, label and embed documents. Hand-check 100 labels. Role-filtered search. | The same search gives different results for HR and engineering |
| Sat 2 Jan | LangGraph answer flow, citations, refusal, tracing | Ask through the API and see a cited answer and a refusal |
| Sun 3 Jan | Test runner, first scores, simple Streamlit page | The weekly demo |

## Week 2: safe, live and explained (4 to 10 January)

**Weekly demo:** the full story at a public address, with final scores.

| Day | Work | Demo at the end of the day |
|---|---|---|
| Mon 4 Jan | AWS server, HTTPS, deployment, rollback, start and stop scripts | Open the app on my phone; roll back a release |
| Tue 5 Jan | Ticket draft, approval pause, MCP tool | Approve a ticket after restarting the server mid-approval |
| Wed 6 Jan | Access and injection tests, audit log, usage limits, merge check | A deliberately bad pull request is blocked. **Must-haves done; no new features after today.** |
| Thu 7 Jan | Fix the worst failures, within 3 test runs a day. Bonus: reranker comparison. | A table of measured results |
| Fri 8 Jan | Final 90-question run, restore a backup, tidy errors | Restore the database from a backup; show final scores |
| Sat 9 Jan | README with real results, short demo video, interview practice | Play the video and explain each decision aloud |
| Sun 10 Jan | Spare day for fixes, then back up and stop the server | Start the app from "off" and answer a question |

Deployment is on day five, not at the end, because it is new to me and the most likely source of surprises.

## Checkpoints

| When | If this is not true | Then |
|---|---|---|
| Sat 2 Jan, night | The API gives a cited answer | Cut items 1 to 3 |
| Mon 4 Jan, night | The app is live over HTTPS | Cut items 1 to 4 and deploy by hand |
| Wed 6 Jan, night | All must-haves work | Use Thursday and Friday to finish them, and cut every bonus |

## Cut list, in this order

1. The with-and-without reranker comparison
2. Editing a ticket draft before approving it
3. Step-by-step progress on the page (show a simple spinner)
4. The deployment workflow in GitHub (run the deploy script from the laptop)
5. Langfuse (use plain logs)
6. Injection tests, from 15 down to 5

**Never cut:** role-filtered search, the reranker, access tests, citations, "I don't know", ticket approval through MCP, the merge check and the live address. These are the project.

## After 10 January

1. Use feedback from interviews to fix weak spots
2. Phase 2: machine and repair manuals. First check the licence and ability to read PDFs, then decide whether to build it.
3. Later ideas: follow-up questions, single sign-on, more data sources

## Biggest risks

| Risk | What we do about it |
|---|---|
| AWS takes longer than planned | Deploy on day five; manual deployment is an acceptable fallback |
| Automatic labels are poor | Check 100 by hand on 1 January; tighten the rules and relabel |
| First scores are low | Look at search results before changing prompts; report the real score either way |
| Free limits are lower than reported, or change | Check them on day one; run fewer tests; save finished answers so a stopped run can continue |
| The app won't start before an interview | Start it an hour early; keep the video and a laptop copy ready |
| Reranking is slow on the server | Rerank 20 chunks instead of 30, or switch to the faster model in decision 13 |
| Library changes | Pin versions; use the current official docs, not old tutorials |
| Exhaustion | Plan 10 hours, not 15, and keep 10 January as a spare day |
