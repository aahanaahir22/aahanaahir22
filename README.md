<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile/studio/hero.png">
    <img src="./assets/profile/studio/hero.gif" width="1120" alt="Aahana Ahir · Backend engineering, systems, and applied AI · VIT Bhopal University, Class of 2027">
  </picture>
</p>

<p align="center">
  <a href="#top-5-projects"><img src="./assets/profile/studio/projects.png" width="126" alt="Explore projects"></a>
  <a href="https://aahanaahir22.github.io/"><img src="./assets/profile/studio/portfolio.png" width="126" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/aahanaahir02/"><img src="./assets/profile/studio/linkedin.png" width="126" alt="LinkedIn"></a>
</p>

## About

I’m a final-year Computer Science and Engineering student at **VIT Bhopal University**, graduating in **2027**. I build backend services that recover after failures, integrations that handle retries, and incident investigation tools that show the evidence behind their results.

**Open to graduate software engineering roles in backend and systems. Available to join before graduation.**

[Technical stack](#technical-stack) · [Open source](#open-source) · [All repositories](https://github.com/aahanaahir22?tab=repositories)

### Find the right project

| Hiring focus | Project to review | Evidence to inspect |
|---|---|---|
| Backend engineering | [IntegrateX](https://github.com/aahanaahir22/integratex) | [Durable workflow and scaling results](https://github.com/aahanaahir22/integratex/blob/main/docs/SCALING.md) |
| Systems and data engineering | [Campaign Ledger](https://github.com/aahanaahir22/campaign-ledger-public) | [Crash recovery replay](https://campaign-ledger-sepia.vercel.app/#replay) |
| Applied AI and reliability | [OpsAssist AI](https://github.com/aahanaahir22/opsassist-ai) | [Incident investigation and evaluation](https://opsassist-ai-fawn.vercel.app/engineering) |
| Full-stack and QA | [Frame Audit](https://github.com/aahanaahir22/frame-audit) | [Revision approval and release verification](https://github.com/aahanaahir22/frame-audit/blob/main/docs/final-verification.md) |
| Commercial and marketing analytics | [Zero to Pipeline](https://github.com/aahanaahir22/zero-to-pipeline), [Market Entry Command Center](https://github.com/aahanaahir22/market-entry-command-center), [The Deal Room](https://github.com/aahanaahir22/the-deal-room) | Evidence-backed case studies, scenario models and reproducible commercial analysis |

Each project distinguishes observed test results, simulations and remaining production or independent-user validation.

## Top 5 projects

<h3><a href="https://github.com/aahanaahir22/campaign-ledger-public"><img src="./assets/profile/studio/campaign-ledger.png" width="1120" alt="Campaign Ledger"></a></h3>

Built a single-node campaign analytics service with HTTP and CLI ingestion, a write-ahead log, checkpoints, and event deduplication.

**Stack** · C++20, Linux, CMake, DuckDB<br>
**Verified** · After five injected process kills, all 21 query windows matched DuckDB.

[Source](https://github.com/aahanaahir22/campaign-ledger-public) · [Recovery replay](https://campaign-ledger-sepia.vercel.app/#replay) · [HTTP benchmarks](https://github.com/aahanaahir22/campaign-ledger-public/blob/main/docs/HTTP_BENCHMARKS.md)

<h3><a href="https://github.com/aahanaahir22/integratex"><img src="./assets/profile/studio/integratex.png" width="1120" alt="IntegrateX"></a></h3>

Built a payment workflow that records a Stripe event durably, creates one order per payment, and waits for approval before updating the CRM.

**Stack** · Python, FastAPI, PostgreSQL, Redis, Celery<br>
**Verified** · A provider sandbox run confirmed one order, one HubSpot update, and one Slack notification after webhook redelivery.

[Source](https://github.com/aahanaahir22/integratex) · [Interactive simulator](https://aahanaahir22.github.io/integratex/) · [Provider verification](https://github.com/aahanaahir22/integratex/blob/main/docs/STAGING_VERIFICATION.md#provider-receipt)

<h3><a href="https://github.com/aahanaahir22/opsassist-ai"><img src="./assets/profile/studio/opsassist-ai.png" width="1120" alt="OpsAssist AI"></a></h3>

Built an incident investigation tool that ranks possible causes, links findings to logs, and abstains when evidence is weak.

**Stack** · Python, FastAPI, React, PostgreSQL<br>
**Evaluated** · Diagnosed five of ten held-out synthetic incidents correctly and abstained on the other five.

[Source](https://github.com/aahanaahir22/opsassist-ai) · [Investigation sandbox](https://opsassist-ai-fawn.vercel.app/sandbox) · [Raw evaluation results](https://github.com/aahanaahir22/opsassist-ai/blob/main/docs/release/evidence/diagnosis-test.json)

<h3><a href="https://github.com/aahanaahir22/frame-audit"><img src="./assets/profile/studio/frame-audit.png" width="1120" alt="Frame Audit"></a></h3>

Built a creative QA tool that checks ad placement crops, suggests repairs, and ties approval to a specific revision.

**Stack** · TypeScript, Next.js, PostgreSQL, Playwright<br>
**Verified** · The audit engine matched all 72 labeled synthetic placement verdicts.

[Source](https://github.com/aahanaahir22/frame-audit) · [Interactive demo](https://frame-audit.vercel.app/) · [Verification report](https://github.com/aahanaahir22/frame-audit/blob/main/docs/final-verification.md)

<h3><a href="https://freezoneb2b.vercel.app/"><img src="./assets/profile/studio/freezone-b2b.png" width="1120" alt="FreeZone B2B"></a></h3>

Built a B2B sourcing prototype that takes buyers from supplier discovery through quote requests, supplier offers, and orders.

**Stack** · TypeScript, Next.js, PostgreSQL, Drizzle ORM, Clerk

[Marketplace demo](https://freezoneb2b.vercel.app/) · [Case study](https://aahanaahir22.github.io/projects/freezoneb2b/)

## Technical stack

- **Languages** · Python, C++20, TypeScript, SQL
- **Backend and data** · FastAPI, PostgreSQL, Redis, Celery, DuckDB
- **Frontend** · React, Next.js
- **Testing and delivery** · pytest, Playwright, Linux, Docker, GitHub Actions

## Open source

**Merged contributions**

- Added regression coverage for event forwarding in the outbox metrics decorator. [Oncebox #64](https://github.com/dmitriy-iliyov/oncebox/pull/64)
- Updated issue digests to select the newest eligible issue per project. [Open Source Radar #531](https://github.com/TanbirRamim/open-source-radar/pull/531)
- Clarified how to switch between saved Hub tokens in the CLI. [Hugging Face Hub #5482](https://github.com/huggingface/huggingface_hub/pull/5482)

**In review**

- Added a regression test and fixed Airflow CLI output so values stay under the correct column headings. [Apache Airflow #77639](https://github.com/apache/airflow/pull/77639)
