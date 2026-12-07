<<<<<<< HEAD
﻿# E-2-E Testing Project: Candidate Tracker LMS

End-to-end QA project for https://candidatetracker.runasp.net/ using Playwright (TypeScript).

## Setup
1. `npm install`
2. `npx playwright install chromium`
3. Copy `.env.example` to `.env` and fill in values (never commit `.env`).

## Structure
- `docs/`: requirements, test plan, scenarios, cases, defects, evidence index
- `tests/specs/`: automated specs, named by requirement ID
- `tests/pages/`: page objects
- `test-data/`: synthetic data only

## Rules
- Synthetic data only: no real learner data, secrets or password hashes in evidence.
- Every result is recorded with its build identifier and environment.
=======
A risk-based test cycle for a role-based learning tracker: from requirements review and test planning through manual testing to Playwright automation, with every requirement traced to evidence.

Project context
The application tracks candidates through a programme, with role-based access for candidates, mentors and administrators.
>>>>>>> bc682423fa4fcb551f779290f20ed8b2aa87a5e6
