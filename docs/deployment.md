# Deployment

## Environments

| Environment | Where | Purpose |
|---|---|---|
| Local | Laptop, Docker Compose | Daily development |
| CI | GitHub Actions | Tests and the merge check, on a fresh database each time |
| Production | One AWS EC2 server, Docker Compose | The live demo |

There is no staging environment. All three use the same containers, and a failed release goes back to the previous version. For a small demo, that is a fair trade.

## Production server

A `t4g.medium` (2 virtual CPUs, 4 GB memory, ARM) runs Caddy, Streamlit, FastAPI, the MCP server and Postgres. Only the web ports are open. There is no public SSH; access goes through AWS Session Manager.

Documents are split and embedded once on the laptop. The finished database is then copied to the server, so the small server never does that heavy work.

## CI/CD stages

| Stage | When | What happens |
|---|---|---|
| 1. Check | Every pull request | Formatting, types, unit tests, secret scan |
| 2. Safety | Every pull request | Access, injection and ticket tests |
| 3. Quality | When search, prompts, models or the graph change | 60-question practice set |
| 4. Build | After merge to `main` | Build ARM images and tag them with the commit ID |
| 5. Deploy | After build | Back up the database, update it, start the new images |
| 6. Smoke test | After deploy | Health check, login, one real question, one refused question |

GitHub blocks a merge to `main` until stages 1 to 3 pass. Nobody pushes to `main` directly.

GitHub starts the deployment through AWS Systems Manager. No SSH key or permanent AWS key is stored in GitHub.

## Rollback

- **Bad release:** if the smoke test fails, the script restarts the previous commit's images. The same script can be run by hand.
- **Database changes:** we only add tables or columns before 10 January, never remove or rename them. The previous version therefore still works.
- **Lost data or server:** a database backup goes to S3 every night and before each deployment. We practise restoring it on 8 January, because an untested backup is only a hope.

A release causes a short interruption, since there is only one server.

## Cost limits

Estimated for a full month, using US East prices checked on 30 December 2026. Some come from third-party price lists.

| Item | Estimate |
|---|---|
| EC2 `t4g.medium` | $24.50 |
| Public IP address | $3.65 |
| 30 GB disk | $2.40 |
| S3 backups | under $1 |
| Voyage | $0 within the free allowance |
| Langfuse | $0 on the free plan |
| Claude API | up to $18 |
| **Total** | **about $50** |

An alert does not stop spending, so we use both alerts and hard stops:

- **AWS:** budget alerts at $25 and $35. AWS has no simple "stop at this amount" switch, so an alert means I act.
- **Claude:** prepaid credit with automatic top-up turned off. When it runs out, calls stop.
- **App:** a daily limit per user and for the whole app. When reached, it shows a clear message and makes no more model calls.
- **CI:** at most 15 full quality runs in January.

If the budget is close, stop the server outside demo times. The disk and IP address still cost money while it is stopped.

## Watching the live app

- `/health` is checked every few minutes by a free outside monitor
- Langfuse shows slow, costly or failed answers
- Container logs are limited in size so they cannot fill the disk

## If real users arrived

Move the containers to Amazon ECS and the database to Amazon RDS, and add a staging environment. We estimated about $70 a month for the smallest useful version, which is over budget today.

## Open questions

- **Open question:** which domain name? HTTPS needs one, and its cost is not included above.
- **Open question:** which AWS region? Prices above are for US East.
- **Open question:** confirm all prices in the AWS Pricing Calculator before creating anything.
- **Open question:** is 4 GB of memory enough? Check on 4 January. A larger server would break the budget unless it is stopped when idle.
