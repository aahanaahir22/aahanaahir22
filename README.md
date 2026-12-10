<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile/banner.png">
    <img src="./assets/profile/banner.gif" width="960" alt="Aahana Ahir · Backend engineering, systems, and applied AI">
  </picture>
</p>

I’m a final-year Computer Science student at VIT Bhopal University, graduating in 2027. I build backend systems, integration workflows, and applied AI tools, with a focus on recovery, retries, and verifiable results.

**Open to graduate software engineering roles · Available to join before graduation**

[Portfolio](https://aahanaahir22.github.io/) · [LinkedIn](https://www.linkedin.com/in/aahanaahir02/) · [All repositories](https://github.com/aahanaahir22?tab=repositories)

## Top 5 projects

### 1. Campaign Ledger
C++20 analytics service with a write-ahead log, checkpoints, and event deduplication. After five injected process kills, all 21 query windows matched DuckDB.

[Source](https://github.com/aahanaahir22/campaign-ledger-public) · [Recovery replay](https://campaign-ledger-sepia.vercel.app/#replay) · [HTTP benchmarks](https://github.com/aahanaahir22/campaign-ledger-public/blob/main/docs/HTTP_BENCHMARKS.md)

### 2. IntegrateX
Stripe-to-CRM workflow with a PostgreSQL outbox, idempotent order creation, and human approval. A provider sandbox run confirmed one order, one HubSpot update, and one Slack notification after webhook redelivery.

[Source](https://github.com/aahanaahir22/integratex) · [Interactive simulator](https://aahanaahir22.github.io/integratex/) · [Provider verification](https://github.com/aahanaahir22/integratex/blob/main/docs/STAGING_VERIFICATION.md#provider-receipt)

### 3. OpsAssist AI
Incident investigation tool that ranks likely causes, links them to log evidence, and abstains when evidence is weak. In a 10-case held-out synthetic evaluation, it diagnosed five cases correctly and abstained on five.

[Source](https://github.com/aahanaahir22/opsassist-ai) · [Investigation sandbox](https://opsassist-ai-fawn.vercel.app/sandbox) · [Raw evaluation results](https://github.com/aahanaahir22/opsassist-ai/blob/main/docs/release/evidence/diagnosis-test.json)

### 4. Frame Audit
TypeScript tool that checks ad placement crops, suggests repairs, and ties approval to a specific revision. It matched 72 of 72 labeled synthetic placement verdicts.

[Source](https://github.com/aahanaahir22/frame-audit) · [Interactive demo](https://frame-audit.vercel.app/) · [Verification report](https://github.com/aahanaahir22/frame-audit/blob/main/docs/final-verification.md)

### 5. FreeZone B2B
Full-stack B2B sourcing prototype with supplier discovery and database-backed workflows for quote requests, quotations, and orders.

[Marketplace demo](https://freezoneb2b.vercel.app/) · [Case study](https://aahanaahir22.github.io/projects/freezoneb2b)

## Technical skills

- **Languages** · Python, C++20, TypeScript, SQL
- **Backend and data** · FastAPI, PostgreSQL, Redis, Celery, DuckDB
- **Frontend and delivery** · React, Next.js, Docker, GitHub Actions, Playwright

## Open source

- Added regression coverage for event forwarding in the outbox metrics decorator. [Oncebox #64](https://github.com/dmitriy-iliyov/oncebox/pull/64)
- Updated issue digests to select the newest eligible issue per project. [Open Source Radar #531](https://github.com/TanbirRamim/open-source-radar/pull/531)
- Clarified how to switch between saved Hub tokens in the CLI. [Hugging Face Hub #5482](https://github.com/huggingface/huggingface_hub/pull/5482)
