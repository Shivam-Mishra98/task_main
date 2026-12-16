# Developer Problems and Code0 Product Opportunities

## Context and method

This is a qualitative opportunity assessment from exploring [fastapi/fastapi](https://github.com/fastapi/fastapi), a mature Python framework with multiple packages, integrations, tests, and documentation examples. The problems below reflect recurring engineering tasks and friction observed during this exploration; they are hypotheses for customer research, not quantified survey findings.

Scores use a 1–5 scale:

- **Impact:** How much the opportunity could reduce developer effort, risk, or time to understanding.
- **Feasibility:** How achievable a useful first release seems, considering data and workflow dependencies.
- **Priority score:** Impact × feasibility, maximum 25. Scores help order discovery; they are not user research results.

## Opportunity list

| # | Developer problem | Product opportunity | Impact | Feasibility | Score |
|---|---|---|---:|---:|---:|
| 1 | New contributors do not know which files define the application's main concepts or where to begin reading. | **Guided Codebase Map:** interactive map of entry points, core modules, and important relationships, with evidence links and role/task-oriented paths. | 5 | 4 | 20 |
| 2 | A change in one module can affect callers, tests, generated schemas, or consumers elsewhere; manually finding the blast radius takes time. | **Change Impact & Blast-Radius Analysis:** explain affected symbols, call sites, tests, docs, and downstream components for a proposed diff. | 5 | 3 | 15 |
| 3 | Onboarding notes and architectural explanations become stale or are difficult to verify against current code. | **Evidence-Linked Onboarding Playbooks:** task-based learning guides with source links, checked examples, and freshness signals. | 4 | 4 | 16 |
| 4 | Developers cannot tell whether a repository is connected, cloned, indexed, or ready for code search. | **Repository Readiness and Recovery:** a status panel with direct connect/index/retry actions and an explicit local-worktree fallback. | 5 | 5 | 25 |
| 5 | The same concept may be implemented across multiple packages or repositories, and a single-repository search misses the broader flow. | **Cross-Repository Flow Explorer:** trace verified calls and dependencies across repositories and show uncertain/inferred edges distinctly. | 4 | 2 | 8 |
| 6 | A route, command, event, or public API can be hard to locate when names and registration patterns differ. | **Entry-Point and Surface Catalog:** detect and group API routes, CLI commands, event handlers, jobs, and public exports. | 4 | 4 | 16 |
| 7 | Tests are numerous, and new contributors struggle to find the most relevant test for a behavior or change. | **Behavior-to-Test Navigator:** map implementation symbols and features to tests, fixtures, and examples with confidence and file links. | 4 | 4 | 16 |
| 8 | Explaining a flow often requires manually collecting definitions, callers, and file context into a coherent sequence. | **Evidence-Backed Trace:** generate a step-by-step flow with cited file/line evidence, branches, and a way to inspect each claim. | 5 | 4 | 20 |
| 9 | Generated docs and examples may lag implementation changes, while authors do not know which artifacts need updates. | **Documentation Drift Detector:** highlight related docs/examples and likely stale claims when code changes. | 4 | 3 | 12 |
| 10 | AI explanations can be persuasive but wrong, especially when they omit edge cases or infer behavior from names. | **Claim Provenance and Confidence:** attach source citations, distinguish direct evidence from inference, and surface unresolved uncertainty. | 5 | 4 | 20 |
| 11 | A developer has to reconstruct project conventions, validation commands, and contribution steps before making a safe first change. | **Task-Ready Contributor Brief:** discover project instructions, test commands, code owners, and nearby examples in a concise, source-linked brief. | 4 | 4 | 16 |
| 12 | Large repositories create too much context for a single question, but a user may not know which scope to narrow. | **Progressive Context Scoping:** let developers start broad and interactively narrow by package, feature, route, or symbol. | 4 | 3 | 12 |

## Prioritisation

### Highest-priority opportunities

1. **Repository Readiness and Recovery — 25/25.** This is the most immediate friction observed: the selected checkout was available locally but absent from the Code0 index. A visible status plus recovery actions could prevent dead-end exploration. It is relatively feasible because connection/index state already exists in product workflows; the key is presenting it clearly.
2. **Guided Codebase Map — 20/25.** This helps new users orient themselves before asking detailed questions. A useful initial version can reuse repository overview, entry-point detection, and symbol relationships already present in code intelligence, while linking every item to source.
3. **Evidence-Backed Trace — 20/25.** It directly serves common “how does this work?” questions. Each step should cite code locations, distinguish observed from inferred links, and let users inspect the evidence.
4. **Claim Provenance and Confidence — 20/25.** Trust is essential for AI-assisted code exploration. Evidence labels and explicit unknowns can improve verification without pretending that confidence is correctness.
5. **Evidence-Linked Onboarding Playbooks — 16/25.** This transforms initial exploration into repeatable, maintainable learning paths for common developer tasks.

The top three proposals selected for the accompanying feature document are **Guided Codebase Map**, **Change Impact & Blast-Radius Analysis**, and **Evidence-Linked Onboarding Playbooks**. Repository readiness is scored highest because it is a foundational product gap exposed in this single exploration; it should be addressed as an enabling product improvement alongside the feature proposals.

## Problem details and example context

Exploring FastAPI involved moving between:

- `fastapi/applications.py` for application setup
- `fastapi/routing.py` for route definition and request execution
- `fastapi/dependencies/models.py` and `fastapi/dependencies/utils.py` for dependency graph construction and execution
- `fastapi/openapi/utils.py` for schema generation
- `tests/` and `docs_src/` for behavior and examples

This illustrates several opportunity areas: quickly identifying a reading path (#1), locating corresponding tests (#7), tracing a request flow (#8), and checking generated/documentation surfaces (#9). During the exploration, however, `fastapi/fastapi` was not indexed for Code0, so these tasks had to be verified against local files; that exposed the repository-readiness issue (#4). This case is an example, not evidence that every user or repository has the same issue.

## Validation questions for future discovery

- How often do users reach an unindexed or partially indexed repository, and which recovery action do they expect?
- For onboarding, do developers prefer a static architecture map, a task-based path, or a conversational guide?
- Which evidence format makes AI-generated traces easiest to verify: citations per step, inline source previews, or a graph with clickable edges?
- How should Code0 explain uncertain call relationships without making inferred edges look definitive?
- Which tasks and repository languages should the first version support?
- Do teams want onboarding paths authored centrally, generated automatically, or both?

## References and evidence boundary

- Public repository explored: [https://github.com/fastapi/fastapi](https://github.com/fastapi/fastapi)
- Local examples checked: `fastapi/applications.py`, `fastapi/routing.py`, `fastapi/dependencies/models.py`, `fastapi/dependencies/utils.py`, `fastapi/openapi/utils.py`, `tests/`, and `docs_src/`
- Scores are prioritisation judgments for this assignment, not measured market data.
