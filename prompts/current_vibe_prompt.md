# Current Vibe-Coding Prompt

    ## Task
    데이터 전처리

    ## Repository
    C:\Users\EL061\Documents\MS AI 엔지니어 과정의 모든 것\MS_AI_project_wiki\_vibe_workspaces\test

    ## Git Status
    ```text
    ## main...origin/main [gone]
    ```

    ## Shared Context
    ## docs/wiki/00_project_context.md

# Project Context

## Repository
- URL: https://github.com/AIjunja/test.git
- Local path: C:\Users\EL061\Documents\MS AI 엔지니어 과정의 모든 것\MS_AI_project_wiki\_vibe_workspaces\test
- Wiki initialized: 2026-06-17 22:52:51 대한민국 표준시

## One-Line Goal
Write the current product goal here before coding.

## Existing Repository Signal

No README found yet. Fill this section from the repository and team discussion.

## Shared LLM Rules
- Read `docs/wiki` before making product, data, model, or architecture changes.
- Update `docs/wiki/04_decisions.md` when a meaningful decision changes.
- End each work session with a daily update in `docs/wiki/daily`.
- Do not treat chat memory as stronger than this wiki.

## MS AI Project Seed
If this is the MS AI energy MVP, start with: Mapo-gu one-person household electricity usage/bill prediction, Seoul Eco Mileage as primary usage data, public building metadata only when responsibly matched, and simple kWh/bill/risk/advice UX.

## docs/wiki/01_current_scope.md

# Current Scope

## MVP
- Start today's data preprocessing work from a shared, auditable context.
- Identify the source data location, schema, cleaning rules, output format, and reproducible run command before model work begins.

## In Scope
- Shared context management through GitHub docs.
- Daily updates and decision tracking.
- Data file/API discovery.
- Schema inspection.
- Cleaning and outlier handling rules.
- A repeatable preprocessing pipeline once source data is available.

## Out of Scope
- Unverified data claims.
- Large wiki systems that distract from the coding project.
- Model training before source data and preprocessing rules are verified.
- Claims about features that are not present in the actual dataset.

## Open Questions
- Where is the raw source data or API for preprocessing?
- Which branch owns this work?
- What data/API assumptions still need proof?
- What should the cleaned output file format and directory be?

## docs/wiki/02_data_sources.md

# Data Sources

## Verified Sources
- No raw source data is present in this repository yet.
- No preprocessing schema has been verified yet.

## Candidate Sources
- Public APIs or datasets that still need validation.
- Team-provided CSV/XLSX files.
- Project-specific public datasets or APIs, once the exact source is confirmed.

## Missing Columns or Features
Track features that people want but the data does not currently prove.
- Confirm actual columns before using any feature in code, reports, or model explanations.

## Cleaning Rules
- Record zero handling, outlier handling, date ranges, and filters.
- Do not drop rows or impute values without documenting the rule and reason here.

## Secrets
Store API keys outside this repository. Document only environment variable names.

## docs/wiki/03_architecture.md

# Architecture

## Components
- Frontend:
- Backend/API:
- Data pipeline:
- Model/notebooks:
- Reports/presentation:

## Data Flow
Describe how raw inputs become user-facing output.

## Local Run Commands
Add commands after they are verified.

## docs/wiki/04_decisions.md

# Decisions

| Date | Owner | Decision | Reason | Impact | Revisit Trigger |
| --- | --- | --- | --- | --- | --- |
| 2026-06-17 | team | Initialize shared project wiki | Prevent LLM context drift across teammates | Everyone starts from the same docs | When workflow becomes too heavy |
| 2026-06-17 | team | Start with data preprocessing context | Today's requested task is data preprocessing, but the target repository is currently empty | First action is to confirm raw data/schema before writing preprocessing logic | When source data is added or linked |

## docs/wiki/05_handoff.md

# Handoff

## Latest Status
Initialized shared wiki context and start prompt for data preprocessing.

## Updated
2026-06-17 22:54:46 대한민국 표준시 by Codex

## Current Branch
`main`

## Blockers
- Raw source data location and schema have not been provided yet.

## Next Recommended Action
- Add or link the raw dataset/API details, then inspect schema and define preprocessing rules.

    ## Instructions
    - Use the shared context above before changing code.
    - Keep scope aligned with `docs/wiki/01_current_scope.md`.
    - Record new decisions in `docs/wiki/04_decisions.md`.
    - Before finishing, update `docs/wiki/daily/2026-06-17.md` and `docs/wiki/05_handoff.md`.
