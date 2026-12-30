# 5. Host on one EC2 server with Docker Compose

**Status:** Accepted, 30 December 2026

**Decision:** run all containers on one `t4g.medium` server, at about $31 a month.

**Why:** it matches the laptop setup, is quick to learn and leaves money for Claude.

**Rejected:**
- *Smaller EC2 server with RDS:* about $32, with managed backups, but more networking and two small machines.
- *ECS Express Mode with RDS:* closest to how companies run apps, but about $70 a month.
- *AWS App Runner:* closed to new customers.

**Downside:** if the server fails, the app is down. We also handle updates and backups ourselves.

**In an interview:** "One server fits a demo's traffic and budget. For real users I'd move the same containers to ECS and the database to RDS."
