# AI CV Screening for ELAD HR

An agentic recruiting system built for ELAD HR, an Israeli recruitment agency. A recruiter pastes a free-text job description and gets a ranked, explained shortlist from a pool of more than 100,000 real CVs.

> The production code is private because it belongs to a client project. This repo is a public overview of the architecture and the engineering decisions. It contains no client data, code or CVs.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

---

## The problem

Recruiters were screening CVs by hand against long job descriptions with many hard requirements: years of experience in a specific role, type of employer, certifications, and how far the candidate lives from the job. Keyword search alone misses good candidates whose CVs use different wording, and surfaces ones that only mention the right words.

## How a search works

```mermaid
flowchart LR
    JD[Job description] --> REQ[Requirements agent<br/>structured requirements]
    REQ --> TRAVEL[Travel filter<br/>real drive times]
    TRAVEL --> PRE[SQL prefilter<br/>tags + keyword score]
    PRE --> SCREEN[Screening agent<br/>verdict per requirement]
    SCREEN --> RULES[Job-level checks<br/>in code]
    RULES --> REVIEW[Reviewer agent<br/>deep review of shortlist]
    REVIEW --> SCORE[Deterministic<br/>match % in code]
    SCORE --> UI[Ranked, explained results]
```

1. **Requirements agent.** Turns the free-text job description into structured requirements: mandatory vs. optional, seniority, location and travel limits.
2. **Travel filter.** Drive times between every pair of localities in Israel are precomputed with a self-hosted OSRM routing engine and stored in Postgres. Candidates outside the commute limit are dropped before any AI call. A missing pair falls back to a marked straight-line estimate that never rejects anyone.
3. **SQL prefilter.** Narrows the pool by role-family tags, with a keyword score as a safety net when tags miss.
4. **Screening agent.** A fast, cheap model gives a verdict on each requirement for each candidate, in parallel.
5. **Reviewer agent.** A stronger model reviews the shortlist: how relevant the employers are, what the candidate actually did in the role, and a final check of the mandatory requirements.
6. **Scoring.** The match % is computed deterministically in code from the verdicts, so the same search always gives the same ranking.

Every result is labeled as a fit, needs verification, unfinished check, or out, with the reason shown next to each requirement.

## CV ingestion

```mermaid
flowchart LR
    FILES[CV files<br/>PDF, DOCX, scans] --> EXTRACT[Text extraction]
    EXTRACT --> REDACT[PII redaction]
    REDACT --> PROFILE[Profile agent<br/>structured CV profile]
    PROFILE --> TAGS[Taxonomy tags<br/>domain, role family, facets]
    TAGS --> DEDUPE[Duplicate detection]
    DEDUPE --> DB[(Postgres + pgvector)]
    DEDUPE -.unclear match.-> HUMAN[Human review queue]
```

- **PII redaction** runs before any AI call. Real CVs are messy (reversed phone digits, spaced ID labels, cut-off emails), so redaction is checked against the whole pool after every change.
- **Taxonomy tagging** follows the agency's own domain map: domain, then role family, then specialty facets.
- **Duplicate detection** merges candidates automatically when phone or email match, or when names match and they share a real employer. Unclear cases go to a human-in-the-loop review queue. Every merge keeps all contacts, CVs and history.

## Other features

- **Company research agent** with web search, so the reviewer knows what each employer actually does.
- **Pool segmentation:** slice the pool by tags and run a job search inside that slice.
- **Saved searches** that continue in batches ("check more") without paying twice for work already done.
- **Excel export** of results with the verdict behind every requirement.
- Login required on every route; CV files stored in private blob storage.

## Engineering decisions

| Decision | Why |
| --- | --- |
| The AI never produces the score | LLM scores drift between runs. Verdicts are categorical and the % is computed in code, so rankings are repeatable and explainable. |
| "First verdict wins" cache | Verdicts and reviews are cached by CV content hash, requirements hash and prompt version. A repeated search costs nothing and returns the same answer. |
| Multi-model routing | A fast model handles the high-volume per-requirement screening; a stronger model only reviews the shortlist; research uses web search. This keeps a full-pool search affordable. |
| A global concurrency gate | Every AI call goes through one gate with separate limits per call type, and rate-limit retries sleep outside the gate. This keeps hundreds of parallel calls under the account's limits. |
| Structured outputs validated in code | Schema enums are not always respected by the model, so every field is checked in code and invalid values are dropped. |
| Incomplete means unverified | Missing verdicts are retried in the same run. A candidate whose check did not finish can never be shown as a verified fit. |
| Optional criteria rank, never reject | Only mandatory requirements can disqualify a candidate. |

## Evaluation

- **Accuracy check against recruiters' own filing:** the agency's folder structure is used as ground truth (never as AI input) and the tags are scored against it in an HTML report.
- **Recruitment regression suite** that runs against the live pool without changing it.
- **Playwright end-to-end tests**, with every test cleaning up the data it creates.

## Stack

- **App:** Next.js (App Router) + TypeScript, plain CSS, right-to-left Hebrew UI
- **Data:** PostgreSQL 16 with pgvector and pg_trgm
- **Routing:** OSRM (self-hosted, Israel car routing) for the drive-time matrix
- **AI:** LLM API with structured outputs, web search, multi-model routing
- **Infra:** Vercel, Neon Postgres, private blob storage, Docker for local development
- **Testing:** Playwright

---

Built by [Or Barak](https://github.com/OrBarak3).
