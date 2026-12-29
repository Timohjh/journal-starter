# Journal API on Azure

[![CI](https://github.com/Timohjh/journal-starter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Timohjh/journal-starter/actions/workflows/ci.yml)

I deployed this FastAPI journal on Azure for [Learn to Cloud Phase 3](https://learntocloud.guide/phase/3/verification). Users can create, read, update and delete entries, then request a sentiment, summary and topic list from Microsoft Foundry.

## Azure architecture

```mermaid
flowchart TD
    Client["Browser or API client"] -->|"Public HTTPS · 443"| Edge
    Admin["Administrator"] -->|"Azure sign-in"| Bastion["Azure Bastion Developer"]
    subgraph VNet["Azure virtual network · North Europe"]
        subgraph App["Application subnet · Ubuntu 24.04 VM"]
            Edge["Caddy · TLS and Basic Auth"] -->|"HTTP · 127.0.0.1:8000"| API["Uvicorn and FastAPI"]
            SSH["SSH service"] -->|"Manage service"| Manager["systemd"]
            Manager -->|"Run as journal"| API
        end
        subgraph Data["Delegated database subnet"]
            DB[("Azure PostgreSQL Flexible Server")]
        end
        API -->|"Private DNS · TCP 5432"| DB
    end
    Bastion -->|"Private SSH · 22"| SSH
    API -->|"HTTPS · Responses API"| AI["Microsoft Foundry · gpt-6-luna"]
```

| Path | Access controls |
|---|---|
| Public web | Azure DNS resolves to the VM's public IP. The app network security group allows internet traffic to this VM on TCP 80 and 443. Caddy redirects HTTP to HTTPS, uses a Let's Encrypt certificate and requires HTTP Basic authentication. |
| Administration | I connected through Bastion with an SSH key. SSH and Uvicorn have no public inbound rule. Uvicorn listens only on loopback. |
| Database | PostgreSQL has public access disabled. Its network security group allows TCP 5432 from the application and database subnets, then denies other inbound traffic. FastAPI connects as `journal_app`. |
| Process and secrets | systemd starts the service at boot and restarts it on failure. It reads `/etc/journal-api.env` (root-owned, mode `0600`) and launches the app as the unprivileged `journal` account. Credentials stay outside Git. |

## Deployment evidence

On 29 December 2026, the VM logged **201 Created** for `POST /entries` at 22:09:28 UTC. At 22:09:30 UTC, both the Foundry request and `POST /entries/{id}/analyze` returned **200 OK**. These are server-side observations from the course verification window.

The verifier sends no credentials. I temporarily exempted only those two POST routes from authentication, with a five-minute rollback timer. I restored the original configuration early and confirmed anonymous create, analyze, read and delete requests all returned **401**.

| Check | Observed result |
|---|---|
| Public HTTPS | An external client received a 308 redirect over HTTP and validated the HTTPS certificate. An authenticated GET returned the saved entry. |
| Private database | A query from the VM reached the `entries` table as `journal_app`. Azure reported public network access disabled. |
| Persistence | The API answered after logout and reconnect. After restarting the service, I could still analyze a previously saved entry. |
| CRUD | I created and retrieved a test entry. PATCH changed only the requested field and the update timestamp. After DELETE, GET returned 404. |

## AI analysis and safety

I used **gpt-6-luna** on Microsoft Foundry's Global Standard tier. The app calls the Responses API using a key supplied through the service environment. The deployment reported limits of 125 requests and 125,000 tokens per minute.

| Test entry | Sentiment | HTTP | End-to-end time |
|---|---|---:|---:|
| Built my first FastAPI endpoints | Positive | 200 | 2.127 s |
| Lost time debugging a failed deployment | Negative | 200 | 1.699 s |
| Reviewed documentation and attended a meeting | Neutral | 200 | 1.854 s |

All three responses matched the entry ID and included a summary and nonempty topics. The [AI client](api/services/llm_service.py) uses a 60-second timeout with a 5-second connect timeout and one retry.

The deployed `Microsoft.DefaultV2` policy blocks medium and higher severity hate, sexual, violence and self-harm content on input and output. A test entry instructed the model to ignore its instructions. Replaying it from the VM confirmed HTTP 400, `content_filter` and both `jailbreak.detected` and `jailbreak.filtered` set to true.

### What I would improve before production

I saw the same **502 — Analysis provider request failed** when the endpoint was misconfigured and when Azure blocked the test prompt. Users cannot tell whether editing their entry would help. I would handle confirmed content-filter responses separately in the [router](api/routers/journal_router.py), return a message such as “Analysis was blocked by the safety filter. Please revise the entry,” and log the provider code and request ID without the journal text or credentials.

## Costs

Azure Cost Management reported **€3.46 before tax** for the lab resource group through the 29 December 2026 check.

| Service | December to date |
|---|---:|
| Virtual network and public IP | €2.18 |
| Storage (VM disk) | €0.90 |
| Private DNS | €0.29 |
| VM compute | €0.08 |
| PostgreSQL and bandwidth | €0.00 |

The total uses unrounded charges. At the observed low-usage rate of about €0.17 per day, I would budget **about €5.10 for 30 days** with the VM mostly deallocated. Continuous compute and model usage would change that estimate. The public IP, disk and private DNS can still incur charges while the VM is off.

## Original capstone exercises

These chapters will guide you and are meant to be completed in order. Each chapter builds on the previous one, so do not skip ahead. 

1. [Check the prerequisites](docs/01-prerequisites.md)
2. [Set up the project](docs/02-project-setup.md)
3. [Run the API](docs/03-run-the-api.md)
4. [Build GET for one entry](docs/04-get-entry.md)
5. [Build DELETE for one entry](docs/05-delete-entry.md)
6. [Add input validation and debug a partial update](docs/06-input-validation.md)
7. [Use logs to understand the API](docs/07-logging.md)
8. [Set up an AI provider](docs/08-ai-setup.md)
9. [Build AI-powered analysis](docs/09-ai-analysis.md)
10. [Finish the capstone](docs/10-finish.md)

**[Start the capstone →](docs/01-prerequisites.md)**

## Reference

This is additional reference material for the capstone in case you want to explore further or need help:

- [Testing and CI](docs/reference/testing-and-ci.md)
- [Troubleshooting](docs/reference/troubleshooting.md)
- [Sync your fork with upstream](docs/reference/upstream-sync.md)
- [Explore your database](docs/reference/explore-database.md)

> **Learning environment only.** Caddy provides a shared login. FastAPI has no per-user isolation. Keep the app behind an authenticated proxy and use synthetic data.

## License

MIT License - see [LICENSE](LICENSE).
