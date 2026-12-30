# 5. Host on one EC2 server with Docker Compose

**Status:** Accepted, 30 December 2026. Server size and running hours changed the same day for the $0 budget.

**Decision:** run all containers on one `c7i-flex.large` server with 4 GB of memory. Switch it on only for testing and interviews.

**Why:** it matches the laptop setup, is quick to learn, and is allowed on AWS's free plan. It uses about $0.09 of credit an hour when on. When off, only the disk and backups use credit, about $3 a month.

**Rejected:**
- *`t4g.medium`, our first choice:* 4 GB of memory, but not on the free plan's list of servers.
- *`t3.small`, always on:* about $22 of credit a month, but only 2 GB of memory, which might not be enough.
- *The same server, always on:* about $68 a month, so the credit would last about six weeks.
- *Smaller EC2 server with RDS:* managed backups, but more networking and two small machines.
- *ECS Express Mode with RDS:* closest to how companies run apps, but about $70 a month.
- *AWS App Runner:* closed to new customers.

**Downside:** the public link works only while the server is on, so the README needs a demo video. If the server fails, the app is down. We also handle updates and backups ourselves.

**In an interview:** "One server fits a demo, and I switch it off when nobody is using it. For real users I'd move the same containers to ECS and the database to RDS."
