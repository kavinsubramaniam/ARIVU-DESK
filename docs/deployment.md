# Deployment

## Environments

| Environment | Where | Purpose |
|---|---|---|
| Local | Laptop, Docker Compose | Daily development |
| CI | GitHub Actions | Tests and the merge check, on a fresh database each time |
| Production | One AWS EC2 server, Docker Compose | The live demo, running only when needed |

There is no staging environment, which is a fair trade for a small demo. All three use the same containers.

## Production server

A `c7i-flex.large` (2 virtual CPUs, 4 GB memory) runs Caddy, Streamlit, FastAPI (with the two search models), the MCP server and Postgres. Only the web ports are open. There is no public SSH; access goes through AWS Session Manager.

Documents are split and embedded once on the laptop. The finished database is then copied to the server, so the server only embeds questions and reranks results. The model files are built into the Docker image, so starting up needs no download. The server uses the same processor type as the laptop, so the same Docker images run on both.

## CI/CD stages

| Stage | When | What happens |
|---|---|---|
| 1. Check | Every pull request | Formatting, types, unit tests, secret scan |
| 2. Safety | Every pull request | Access and ticket tests, with a fake model |
| 3. Quality | When search, prompts, models or the graph change | Injection tests and the 60-question practice set |
| 4. Build | After merge to `main` | Build images and tag them with the commit ID |
| 5. Deploy | Started by hand, with the server on | Back up the database, update it, start the new images |
| 6. Smoke test | After deploy | Health check, login, one real question, one refused question |

GitHub blocks a merge to `main` until stages 1 to 3 pass. Nobody pushes to `main` directly.

GitHub starts the deployment through AWS Systems Manager. No SSH key or permanent AWS key is stored in GitHub.

## Rollback

- **Bad release:** if the smoke test fails, the script restarts the previous commit's images. The same script can be run by hand.
- **Database changes:** we only add tables or columns before 10 January, never remove or rename them. The previous version therefore still works.
- **Lost data or server:** a database backup goes to S3 before each deployment and before each planned stop. A copy also goes to the laptop, because closing the AWS account would also remove S3. We practise restoring it on 8 January, because an untested backup is only a hope.

## Staying at $0

Real money spent should be $0. The server uses AWS credit; everything else uses free plans. **The server is switched off unless we are testing or in an interview.**

| Item | Uses | Estimate |
|---|---|---|
| Server and IP address, switched on | AWS credit | about $0.09 an hour |
| Server and IP address, switched off | AWS credit | $0 |
| 30 GB disk, always | AWS credit | $2.40 a month |
| S3 backups, always | AWS credit | under $1 a month |
| Gemini, Langfuse, GitHub | Free plans | $0 |

Even running non-stop from 4 to 10 January would use only about $15. An 8-hour interview day uses about $0.72. Prices are for US East, partly from third-party lists.

### Interview day

1. Start the server at least an hour early. The script starts the containers, points the web address at the server's new IP address, then runs the smoke test.
2. Open the app on another device and ask the practice questions.
3. Afterwards, back up and **stop** the server. Never choose "terminate", which can delete it and its disk.

The server also stops itself after 10 hours, in case we forget. When it is off, the link does not work, so the README will have a demo video.

### What stops a surprise bill

- **AWS free plan:** it ends after six months or when the credit runs out. AWS then closes the account instead of charging. Our server type is allowed on this plan.
- **AWS alerts:** at $25, $50 and $75 of credit used.
- **Gemini:** the key belongs to a project with no billing account, so it cannot be charged.
- **Search models:** they run on our own server, so there is no bill to run up.
- **App:** a daily limit per user and for the whole app. When it is reached, the page says so and makes no more model calls.

**Before the free plan ends,** six months after the account was created even if credit remains: save the database to the laptop, then either shut down or choose to pay. After the account closes, AWS deletes the data within about 90 days.

## Watching the live app

- The start script checks `/health` and asks one test question
- Langfuse shows slow, costly or failed answers
- Container logs are limited in size so they cannot fill the disk

## If real users arrived

Move the containers to Amazon ECS and the database to Amazon RDS, and add a staging environment. We estimated about $70 a month for the smallest useful version, which would use up the credit in weeks.

## Open questions

- **Open question:** which domain name? HTTPS needs one. A free subdomain, such as one from DuckDNS, keeps the cost at $0.
- **Open question:** which AWS region? Confirm its prices in the AWS Pricing Calculator.
- **Open question:** is 4 GB of memory enough, and is reranking fast enough on two virtual CPUs? The search models used about 470 MB on the laptop. Test both on 4 January.
- **Open question:** is the account on AWS's *free plan* or its *paid plan*? Check in the AWS billing page before creating anything. Only the free plan prevents real charges.
