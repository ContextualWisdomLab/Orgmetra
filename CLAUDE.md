# CLAUDE.md

Orgmetra is an evidence-centered HRIS/HCM system of record. Its primary responsibility is employment truth: people, employment, organizations, jobs, positions, assignments, candidate-worker linkage, performance criteria, compensation, and validated decisions.

Do not treat Orgmetra as a resume parser, ATS-only system, psychometric engine, or AI hiring bot. Those are specialist capabilities behind explicit boundaries.

## Core boundaries

- Orgmetra owns HRIS facts and employment lifecycle state.
- Keyverse owns identity and credentials.
- Psychometrics Commons owns assessment operations and immutable assessment result snapshots.
- fast-mlsirm owns psychometric numerical kernels.
- TEPP owns temporal/event/multilevel analysis artifacts.
- Semantic Data Portal owns occupation/skill/ability ontology and semantic catalog.
- Naruon owns mail/calendar/file control-plane integrations.
- Contextual Orchestrator owns bounded LLM orchestration traces.

## Writing guidance

Customer-facing copy must help the next action: approve, review, correct, request evidence, compare, export, or escalate. Avoid vague AI claims. Every high-stakes recommendation must show evidence, uncertainty, and a human decision path.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
