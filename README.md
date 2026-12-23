# Ali Jbareen

Backend engineer based in Tel Aviv, Israel. I build distributed systems for cybersecurity products, mostly in **Go and Java**.

At **Check Point**, I work on cloud data loss prevention. Previously, I built endpoint management services at **Cybereason** and worked in production operations. That experience still shapes how I design services. I want to know what happens when a dependency slows down and how the engineer on call will find the cause.

## Selected engineering work

- **Keeping scans fast.** I built Go services that let customers see why a security alert fired. A queue separates evidence storage from scanning so a slow write doesn't delay a scan.
- **Catching performance regressions.** I rewrote PostgreSQL queries and added a composite index to bring dashboard queries from 30-second timeouts to about five seconds. I then added latency checks to CI so reviewers could catch regressions before merging.
- **Building multi-tenant services.** At Cybereason, I led a migration from a single-tenant monolith to microservices on Kubernetes and GCP, cutting annual infrastructure costs by $1M.
- **Helping engineers investigate incidents.** I built a Python MCP server that connects AI assistants to GitLab, Jira, Postman and log search.

Most of this work lives in private company repositories.

[Connect on LinkedIn](https://www.linkedin.com/in/ali-jbareen/)
