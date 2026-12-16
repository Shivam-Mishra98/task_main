# Three Code0 Feature Proposals

These proposals are based on the FastAPI repository exploration and the qualitative opportunities in `../02_Research_And_Problems/product-opportunities.md`. They are product hypotheses; user interviews and usage data should validate priority and workflow assumptions.

## Proposal 1 — Guided Codebase Map

### Problem statement

Developers entering a large repository often cannot tell where execution begins, which modules own important responsibilities, or what code to read for a specific task. They must piece together READMEs, directory trees, imports, and source references themselves. If the repository is not indexed, they may not know whether Code0 can help or how to recover.

### Target users

- Developers joining an unfamiliar codebase
- Engineers assigned a bug or feature outside their usual area
- Tech leads preparing a shared onboarding path
- AI coding agents that need bounded, source-grounded context

### Proposed solution

Provide an interactive map with:

- Detected project entry points, major packages, and domain areas
- Common flows (e.g. request lifecycle) as ordered, source-linked nodes
- Search/filter by symbol, path, feature, or task
- A “start here” path based on a user's goal, such as “add an endpoint” or “run tests”
- Clear repository readiness state: connected, cloned, indexed, stale, or unavailable
- Evidence provenance for each edge: directly observed, generated from static metadata, or inferred
- A local-worktree fallback when index features are unavailable, clearly labeled as such

For FastAPI, a starter map might link `fastapi/applications.py` to `fastapi/routing.py`, then to `fastapi/dependencies/utils.py` and `fastapi/openapi/utils.py`, with tests in `tests/` and tutorial examples in `docs_src/`.

### User workflow

```text
Open repository
      ↓
See readiness state and detected project shape
      ↓
Choose a goal or inspect the map
      ↓
Open a flow/module and inspect cited source
      ↓
Save/share a path or continue with a focused Code0 question
```

### Expected benefits

- Shorter time from opening a repository to making a useful first change
- Less repeated manual directory browsing and context gathering
- Better trust through inspectable evidence and visible coverage state
- Reusable onboarding knowledge for teams
- More useful entry points for follow-up Code0 questions

### Technical considerations and dependencies

- Requires repository status/index freshness metadata and a structured overview.
- Reuse symbol definitions, references, dependency/call relationships, language detection, and route/entrypoint detectors where available.
- Avoid presenting inferred edges as confirmed. Each node/edge needs source provenance and, when possible, file/line links.
- For large repositories, use progressive loading, search, and package-level summaries rather than rendering every symbol.
- Provide accessible keyboard navigation and a list/tree alternative to the graph visualization.
- Do not upload or persist local-only code without existing user consent and product policy.
- Local mode must clearly distinguish unsaved workspace content from indexed committed snapshots.

### Success indicators

- Lower median time to the first source file opened from a new repository session
- Increased completion of onboarding tasks (e.g. locating an entry point or relevant tests)
- Higher rate of users following source links from map nodes
- Reduced abandonment after an index-not-ready state

## Proposal 2 — Change Impact & Blast-Radius Analysis

### Problem statement

Before changing a function or module, developers need to identify callers, tests, interfaces, documentation, generated schemas, and potentially downstream consumers. Manual searches miss indirect effects, particularly in a mature project or when the change crosses package boundaries.

### Target users

- Contributors making changes in an unfamiliar subsystem
- Reviewers evaluating risk and test sufficiency
- Maintainers changing public APIs or shared abstractions
- Teams adopting AI-generated code who need a concrete impact check

### Proposed solution

Given a selected diff, file, or symbol, generate an impact report:

- Changed symbols and direct/indirect references
- Related tests, fixtures, and tutorial examples
- Public API/schema surfaces that may change
- Potentially affected sibling modules or repositories
- Suggested tests to run, grouped by confidence and cost
- A “why included?” explanation and source link for every item
- Explicit coverage gaps and uncertain links

Example for a change in `fastapi/dependencies/utils.py`: show direct call sites, relevant `tests/test_dependencies*.py` files, dependent route handling in `fastapi/routing.py`, and any tutorial example affected by changed behavior.

### User workflow

```text
Select diff, file, or symbol
      ↓
Code0 collects references, dependencies, and test associations
      ↓
Review impact items with evidence and confidence
      ↓
Choose relevant test/docs suggestions
      ↓
Use report in implementation or PR review
```

### Expected benefits

- Fewer missed tests and dependent call sites
- Faster, more confident change planning and code review
- Better explanation of why a file or test is relevant
- Reduced reliance on broad, slow test runs for every small change

### Technical considerations and dependencies

- Needs language-aware symbol/reference indexes and diff parsing.
- Distinguish direct references from heuristics (similar names, co-change history, or embeddings).
- Build test relevance from static references first; treat semantic recommendations as suggestions, not guarantees.
- Handle dynamic dispatch, reflection, generated code, plugin registration, and conditional imports as coverage limitations.
- Support working-tree diffs, staged changes, and committed revisions without mixing their provenance.
- Integrate with repository test commands only after confirming commands from project configuration; do not run tests automatically without user approval.
- Preserve access controls for private repositories and avoid cross-tenant exposure in cross-repository relationships.

### Success indicators

- Share of impact suggestions opened or marked useful
- Reduction in post-change test gaps or review comments about missed callers/tests
- Time spent on change-impact discovery
- User trust rating for evidence quality and uncertainty disclosure

## Proposal 3 — Evidence-Linked Onboarding Playbooks

### Problem statement

Teams often explain the same workflows repeatedly, while documentation can be spread across READMEs, code comments, tests, and chat history. Static guides can become stale, and a new contributor may not know which parts still match the code.

### Target users

- New engineers and open-source contributors
- Maintainers who repeatedly answer onboarding questions
- Team leads responsible for consistent practices
- Developers returning to a subsystem after time away

### Proposed solution

Offer guided, task-based playbooks such as:

- “Add a new route”
- “Change request validation”
- “Add or update a test”
- “Update the OpenAPI behavior”
- “Trace a request from ASGI entry to response”

Each step includes:

- Short plain-language instructions
- Source links and relevant tests/examples
- Optional questions or checkpoints to confirm understanding
- A freshness indicator based on changed source references
- A maintainer-editable note area for team-specific conventions

For FastAPI, a route playbook could guide a newcomer from `fastapi/applications.py` route registration to `fastapi/routing.py:APIRoute`, dependency extraction in `fastapi/dependencies/utils.py`, and tests under `tests/`.

### User workflow

```text
Choose repository and task
      ↓
Select a playbook or generate a draft from verified source
      ↓
Follow one step at a time; open cited code/tests
      ↓
Answer checkpoints or mark a step unclear
      ↓
Save team notes and review stale-link alerts later
```

### Expected benefits

- Faster and more consistent contributor onboarding
- Fewer repeated maintainer explanations
- Documentation grounded in source rather than free-floating prose
- Improved discovery of tests and local conventions
- A feedback loop for identifying confusing or outdated code paths

### Technical considerations and dependencies

- Needs source links that remain stable across revisions and branches.
- Store playbooks as versioned project artifacts or team content with explicit permissions and provenance.
- Detect staleness by tracking referenced files/symbols and checking changed paths; do not claim semantic correctness from link freshness alone.
- Generated playbooks should be drafts until a maintainer reviews them.
- Support Markdown export and avoid locking team knowledge into a proprietary format.
- Respect repository privacy, branch access, and retention policies.
- Keep onboarding progress personal by default; make team-level analytics opt-in.

### Success indicators

- Time to complete a first-change onboarding task
- New contributors' self-reported confidence
- Playbook step completion and source-link engagement
- Rate of maintainers adopting, editing, and refreshing playbooks

## Comparative recommendation

| Proposal | Main user value | Feasibility | Key dependency | Recommendation |
|---|---|---|---|---|
| Guided Codebase Map | Orientation and trustworthy starting points | Medium-high | Repository overview and relationship data | **Strongest first flagship:** creates shared navigation for many other workflows |
| Change Impact & Blast-Radius Analysis | Safer, faster changes and reviews | Medium | Accurate reference/test indexing and diff context | Build after evidence provenance is established |
| Evidence-Linked Onboarding Playbooks | Repeatable learning and retained team knowledge | Medium-high | Source links, staleness signals, authoring/storage model | Pilot with one repository and maintainer-reviewed guides |

The companion PRD selects **Guided Codebase Map**. Repository readiness and recovery remains a foundational cross-cutting improvement, because an excellent map is only useful when users know what data it is based on and how to proceed when coverage is missing.
