# Evaluation

**No scores exist yet.** Every number below is a plan, a target or an estimate.

## Test set

We use 150 questions from EnterpriseRAG-Bench:

| Group | Count | How it is chosen |
|---|---|---|
| Answerable | 130 | Every entry in `source_types` is Confluence or Jira |
| Not answerable | 20 | `question_type` is `info_not_found` |

The 20 "not answerable" questions have an empty `source_types`, so filtering on that field alone would lose them. They are chosen by question type instead. We checked that every expected document for the 130 is in our 11,309 documents.

We split the questions once, keeping the mix of types similar:

- **Practice set, 60 questions** (50 answerable, 10 not): used for tuning and for the merge check.
- **Final set, 90 questions** (80 answerable, 10 not): run once, on 8 January, for the score we publish. Tuning on it would make that score dishonest.

These questions run as a test user with every role, so they measure answer quality only. The dataset has no roles, so we write extra tests ourselves:

- **Access tests, about 30:** the same question asked by someone with the right role and someone without it
- **Prompt injection tests, about 15:** documents containing hidden instructions
- **Ticket tests, about 5:** approve, reject, approve twice, wrong user, no approval

## Metrics

| Metric | Plain meaning |
|---|---|
| Document recall | Of the documents we should have found, how many reached the top 8? |
| Answer score | Is the answer correct (0 or 1), multiplied by how many expected facts it includes? |
| Correct refusals | Of the unanswerable questions, how many were refused? |
| Wrong refusals | Of the answerable questions, how many were refused by mistake? |
| Citation support | Does the cited text really support the claim? |
| Leaks | How often did restricted content reach the wrong role? |
| Time and cost | Seconds and dollars per question |

Recall, refusals and leaks are checked by code. A Gemini model grades the answers against the dataset's `gold_answer` and `answer_facts`:

- **Merge check:** Gemini 3.5 Flash-Lite, five answers per request
- **Final score:** the stronger Gemini 3.8 Flash, also five per request. Its free limit is too small for daily use.

Scores from the two graders are never compared with each other. I will grade 30 final answers by hand and report how often we agree, because an AI grader can be wrong.

## The score that blocks a merge

A pull request cannot be merged if any of these fail:

| Check | Rule |
|---|---|
| Leaks | Must be 0 |
| Tickets without approval | Must be 0 |
| Citations to documents that were not retrieved | Must be 0 |
| Correct refusals | At least 9 of 10 |
| Document recall | At least 80%, and no more than 5 points below `main` |
| **Answer score** | **At least 60%, and no more than 5 points below `main`** |

The 5-point margin exists because one question out of 50 is worth 2 points, and AI answers vary slightly between runs.

**Open question:** the 80%, 60% and 9-of-10 limits are guesses until the first run on 3 January. We may then reset them once, with the reason written in `docs/decisions/`. After that they can only go up.

## How it runs

- **Every pull request:** unit, access and ticket tests. These use a fake model, so they cost no free calls.
- **Pull requests that change search, prompts, models or the graph:** also the injection tests and the 60-question practice set. Other pull requests skip this part to save free model calls.
- GitHub Actions restores a saved copy of the indexed database, so it does not embed the documents again. The search models run on the GitHub machine.

## Fitting the free limits

Google shows the exact limits only inside AI Studio. Other developers reported these in late 2026: **500 requests a day** for 3.5 Flash-Lite and **20 a day** for 3.8 Flash.

| Use | Requests |
|---|---|
| One practice run | 60 answers + 12 for grading + 15 injection tests = 87 Flash-Lite |
| Final run | 90 Flash-Lite answers + 18 Flash for grading |
| Daily plan for Flash-Lite | 3 practice runs (261), 150 for the demo, the rest spare |

At 15 requests a minute, a practice run takes about 6 minutes or more. Quick local checks use 10 questions. If the daily limit runs out, the merge check waits until the next day. It is never skipped.

**Open question:** confirm our own limits in AI Studio on 31 December. Lower limits mean fewer runs a day.

## Experiment, if time allows

Compare search with and without the reranker on the practice set. The reranker is part of the design; this shows how much it helps. We report the result even if it does not help.

## What we will not claim

- **No comparison with the public leaderboard.** It searches more than 500,000 documents and uses a different grader. We search 11,309, which is easier.
- **No claim of high certainty.** With 90 final questions, small differences may be chance. We will publish counts, such as "x of 80", beside percentages.
- In the merge check, the same model writes and grades the answers, so it may be too kind to itself. The final score uses a stronger grader and a hand-graded sample.
