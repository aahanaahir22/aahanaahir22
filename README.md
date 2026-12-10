<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile/banner.png">
    <img src="./assets/profile/banner.gif" width="960" alt="Aahana Ahir · Backend engineering, systems, and applied AI">
  </picture>
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#top-5-projects">Projects</a> ·
  <a href="#technical-stack">Technical stack</a> ·
  <a href="#open-source">Open source</a>
</p>

## About

I’m a final-year Computer Science and Engineering student at **VIT Bhopal University**, graduating in **2027**. I build backend services that recover after failures, integrations that handle retries, and incident investigation tools that show the evidence behind their results.

**Open to graduate software engineering roles in backend and systems. Available to join before graduation.**

[Portfolio](https://aahanaahir22.github.io/) · [LinkedIn](https://www.linkedin.com/in/aahanaahir02/) · [All repositories](https://github.com/aahanaahir22?tab=repositories)

## Top 5 projects

### 1. Campaign Ledger
Built a single-node campaign analytics service with HTTP and CLI ingestion, a write-ahead log, checkpoints, and event deduplication.

**Stack** · C++20, Linux, CMake, DuckDB<br>
**Verified** · After five injected process kills, all 21 query windows matched DuckDB.

[Source](https://github.com/aahanaahir22/campaign-ledger-public) · [Recovery replay](https://campaign-ledger-sepia.vercel.app/#replay) · [HTTP benchmarks](https://github.com/aahanaahir22/campaign-ledger-public/blob/main/docs/HTTP_BENCHMARKS.md)

### 2. IntegrateX
Built a payment workflow that records a Stripe event durably, creates one order per payment, and waits for approval before updating the CRM.

**Stack** · Python, FastAPI, PostgreSQL, Redis, Celery<br>
**Verified** · A provider sandbox run confirmed one order, one HubSpot update, and one Slack notification after webhook redelivery.

[Source](https://github.com/aahanaahir22/integratex) · [Interactive simulator](https://aahanaahir22.github.io/integratex/) · [Provider verification](https://github.com/aahanaahir22/integratex/blob/main/docs/STAGING_VERIFICATION.md#provider-receipt)

### 3. OpsAssist AI
Built an incident investigation tool that ranks possible causes, links findings to logs, and abstains when evidence is weak.

**Stack** · Python, FastAPI, React, PostgreSQL<br>
**Evaluated** · Diagnosed five of ten held-out synthetic incidents correctly and abstained on the other five.

[Source](https://github.com/aahanaahir22/opsassist-ai) · [Investigation sandbox](https://opsassist-ai-fawn.vercel.app/sandbox) · [Raw evaluation results](https://github.com/aahanaahir22/opsassist-ai/blob/main/docs/release/evidence/diagnosis-test.json)

### 4. Frame Audit
Built a creative QA tool that checks ad placement crops, suggests repairs, and ties approval to a specific revision.

**Stack** · TypeScript, Next.js, PostgreSQL, Playwright<br>
**Verified** · The audit engine matched all 72 labeled synthetic placement verdicts.

[Source](https://github.com/aahanaahir22/frame-audit) · [Interactive demo](https://frame-audit.vercel.app/) · [Verification report](https://github.com/aahanaahir22/frame-audit/blob/main/docs/final-verification.md)

### 5. FreeZone B2B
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
