# Product Requirements Document: Guided Codebase Map

**Status:** Proposal  
**Product:** Code0  
**Flagship opportunity:** Help developers orient themselves in an unfamiliar repository using an interactive, evidence-linked map.  
**Repository used for exploration:** [fastapi/fastapi](https://github.com/fastapi/fastapi)

## 1. Problem statement

When developers enter an unfamiliar codebase, they must determine how the project is organized, where important behavior lives, and what to read for a specific task. Today this commonly requires opening several directories and files, searching for symbols, and manually reconstructing how modules connect. AI-generated explanations can speed this up, but users still need to verify claims and understand whether the answer is based on the current checkout or an indexed snapshot.

The exploration that motivated this proposal involved FastAPI modules including `fastapi/applications.py`, `fastapi/routing.py`, `fastapi/dependencies/utils.py`, and `fastapi/openapi/utils.py`, plus relevant tests under `tests/`. The repository was present in the local checkout but unavailable in Code0's index during the exploration. This exposed two related needs: an understandable map and an honest, actionable repository-readiness state.

## 2. Objectives

1. Reduce time for a developer to identify the relevant starting files for a project or task.
2. Make relationships between important code areas inspectable through source evidence.
3. Clearly show what repository data is available, how fresh it is, and what limitations apply.
4. Provide a guided fallback when graph/index features are unavailable, without presenting fallback results as indexed results.
5. Create a reusable foundation for future change-impact and onboarding features.

### Non-goals for the first release

- Replace an IDE, debugger, full-text search, or code review workflow.
- Promise complete call graphs for dynamic languages or runtime-generated behavior.
- Automatically change code or run tests.
- Generate and publish team onboarding documentation without maintainer review.
- Claim that inferred edges are guaranteed execution paths.

## 3. Target users and personas

### New contributor — Maya

Maya has joined a project and needs to make a small feature change. She knows the language but does not yet know the repository conventions, high-level architecture, or relevant tests. She needs a short, trustworthy route into the code.

### Cross-functional engineer — Leo

Leo works in a different subsystem and has been assigned a bug outside his normal area. He wants to find the runtime path and nearby tests quickly, with enough evidence to validate an AI explanation.

### Maintainer — Priya

Priya supports contributors and repeatedly explains where core behavior lives. She wants a consistent map that can be shared, while retaining control over team-specific notes and avoiding stale claims.

## 4. User stories

- As a new contributor, I want to see the major packages and entry points so that I know where to start reading.
- As an engineer with a task, I want to describe my goal and receive a relevant source-linked path through the project.
- As a skeptical developer, I want every relationship to show its evidence and whether it is direct or inferred so that I can verify it.
- As a user, I want to know whether results come from an indexed revision or my local checkout so that I can judge freshness and scope.
- As a user of an unindexed repository, I want a clear next action or local fallback instead of a dead end.
- As a maintainer, I want to share a map or path with teammates without implying that generated relationships are authoritative.

## 5. Scope and product principles

### MVP scope

- Repository readiness state and coverage explanation
- Project-level overview with detected languages, top-level packages, and likely entry points
- Search/filter for paths and symbols included in available project data
- Interactive relationship view with a keyboard-accessible tree/list alternative
- Source preview links with path and line range where available
- User-goal presets: “Understand project structure,” “Trace a flow,” and “Find code for a task”
- Evidence labels and revision/source provenance on every result
- Local-worktree fallback when available and permitted
- Explicit empty, loading, stale, partial, permission-denied, and error states

### Principles

1. **Evidence before explanation:** Every important node or edge links to source or is explicitly labeled as an inference.
2. **Readiness before results:** Tell users what data is available before showing a map.
3. **Progressive detail:** Start at package/project scale; reveal symbol-level detail on demand.
4. **No false completeness:** Show indexing limitations and unresolved relationships.
5. **User-controlled scope:** Do not silently upload local code, change files, or run commands.

## 6. Functional requirements

### FR-1: Repository readiness

- Show repository identity and source (connected repository, local workspace, or both).
- Show an understandable state: Ready, Indexing, Stale, Partial, Not connected, Unavailable, or Error.
- Show indexed revision or local-worktree status when available.
- Provide a direct, state-appropriate next step, such as connect, index, refresh, retry, or use local mode.
- Never represent a local fallback as indexed data.

### FR-2: Project overview

- Display detected languages and high-level project structure.
- Group relevant files into packages/modules and identify likely entry points where supported.
- Each item must link to the relevant file or directory.
- If an entry point is heuristic, mark it as suggested rather than definitive.

### FR-3: Guided exploration

- Let the user select a predefined goal or enter a short natural-language goal.
- Return a concise ordered path through relevant modules, symbols, tests, and docs where available.
- Each step must have a reason and a source link.
- Let the user remove or pin steps and open a Code0 question scoped to selected evidence.
- The MVP may use predefined goals and generated suggestions; it must not claim universal task understanding.

### FR-4: Map navigation

- Allow users to expand/collapse modules and inspect relationships.
- Support search by symbol, path, or displayed module.
- Provide a list/tree mode with the same information as the visual graph.
- Preserve selection and map position when opening and closing source evidence.

### FR-5: Evidence and provenance

- Show evidence for each displayed relationship: source reference, import/reference, route registration, dependency relationship, or labeled inference.
- When source location exists, show repository-relative file path and line range.
- Show the data revision and source (index or local workspace).
- If an edge cannot be supported, omit it or label its uncertainty; do not silently render it as a verified call.

### FR-6: Local fallback

- If indexing is unavailable but a local workspace exists, offer an explicit local exploration mode.
- State what local tools can and cannot provide.
- Do not transmit local file contents to remote services without user authorization and applicable product consent.
- If local mode cannot operate, explain the blocker and provide the available recovery action.

### FR-7: Share and resume

- Let users copy a link or export a lightweight map/path where permissions permit.
- Shared views must retain repository/revision provenance and respect repository access controls.
- The MVP may defer persistent team editing; sharing must not expose private source to unauthorized users.

## 7. Non-functional requirements

- **Performance:** For a repository with an available overview index, show readiness and a first project-level view within 3 seconds at p95, excluding network/indexing delays. Show progressive loading for larger graph expansions.
- **Responsiveness:** Search and expand/collapse actions should feel interactive; set initial p95 target of 500 ms for cached local/indexed data.
- **Accessibility:** All core actions usable by keyboard; screen-reader labels for graph nodes/edges; accessible tree/list alternative; color is not the sole carrier of provenance.
- **Reliability:** A failed graph request must not hide repository status or prevent fallback actions.
- **Security/privacy:** Honor repository permissions; isolate tenant data; avoid exposing private repo names or code in unauthorized links/logs; explain local/remote data use.
- **Correctness:** Do not claim completeness for unsupported language features. Display the source revision and evidence type.
- **Observability:** Track anonymized product events only under applicable policy and consent; avoid logging source text or secrets.
- **Maintainability:** Relationship providers and map rendering should support incremental language/repository capability expansion.

## 8. User journey

```mermaid
journey
    title Explore a repository with Guided Codebase Map
    section Open project
      Open repository in Code0: 5: Developer
      Check repository readiness and revision: 5: Developer, Code0
    section Orient
      Inspect project overview and packages: 5: Developer, Code0
      Choose a goal such as trace a flow: 4: Developer
      Review suggested source-linked path: 4: Developer, Code0
    section Verify
      Open evidence for a node or relationship: 5: Developer
      Follow relevant source and tests: 5: Developer
      Ask a focused question or share the path: 4: Developer, Code0
```

### Recovery journey: repository is not indexed

```mermaid
flowchart TD
    A[Open repository] --> B{Repository data available?}
    B -->|Indexed and fresh| C[Show indexed map and revision]
    B -->|Indexing or stale| D[Show status and progress]
    D --> E{Local workspace available?}
    B -->|Not indexed| E
    E -->|Yes| F[Offer explicit local exploration]
    E -->|No| G[Offer connect, index, or retry action]
    F --> H[Label local-only evidence and limitations]
    C --> I[Explore map and inspect citations]
    H --> I
    G --> J[Explain what is unavailable]
```

## 9. Wireframes (conceptual, not screenshots)

### Main map view

```text
+--------------------------------------------------------------------------------+
| Code0   Repository: fastapi/fastapi                     [Indexed: abc123] [⋯] |
+-----------------------+--------------------------------------------------------+
| Explore by goal       | Guided Codebase Map                                    |
| [ Understand structure]| Evidence source: indexed revision abc123               |
| [ Trace a flow       ]|                                                        |
| [ Find task files    ]|  FastAPI application                                   |
|                       |       |                                                |
| Search [____________]|       +--> Routing and endpoints                        |
|                       |       |       |                                        |
| Packages              |       |       +--> Dependency resolution                |
| > fastapi             |       |       +--> Request/response handling             |
| > tests               |       +--> OpenAPI generation                           |
| > docs_src            |                                                        |
|                       | Click a node to inspect its evidence and related tests.|
+-----------------------+--------------------------------------------------------+
| Selected: Dependency resolution       Evidence: direct source references        |
| fastapi/dependencies/utils.py:338, 690  [Open file] [Show tests] [Ask Code0]    |
+--------------------------------------------------------------------------------+
```

### Not indexed / fallback state

```text
+----------------------------------------------------------------------------+
| Repository readiness                                                     |
| fastapi/fastapi                                                           |
|                                                                            |
| Index status: Not available                                                |
| The repository is present in your local workspace, but Code0 has no        |
| indexed snapshot to use for repository-wide relationships.                 |
|                                                                            |
| [Explore local files]   [Connect / index repository]   [Why this matters]  |
|                                                                            |
| Local mode uses the current workspace and may not provide indexed graph     |
| relationships. Each result will be labeled “Local workspace”.              |
+----------------------------------------------------------------------------+
```

The wireframes illustrate proposed UI only. They are not screenshots of the current Code0 extension.

## 10. MVP user flow

1. User opens a repository from the Code0 view.
2. Code0 shows repository readiness and provenance before map content.
3. User chooses a goal or searches a package/symbol.
4. Code0 shows a project-level map and an ordered path.
5. User selects a node or edge to inspect evidence and source.
6. User opens the relevant file/test or asks a question using selected context.
7. User can copy/share the map path if permitted.

## 11. Implementation milestones

### Milestone 0 — Discovery and measurement (1–2 weeks)

- Interview developers who have recently joined or changed repositories.
- Validate repository-readiness state vocabulary and first user goals.
- Establish baseline time-to-first-relevant-file and current index failure/abandonment rates.

### Milestone 1 — Evidence and status foundation (2–3 weeks)

- Define provenance schema for indexed revision, local workspace, source file/line, and relation type.
- Build repository readiness UI states and error/recovery actions.
- Add telemetry events consistent with privacy policy.

### Milestone 2 — Project overview and navigation (2–4 weeks)

- Build package overview, search, map/tree views, and source preview.
- Ensure keyboard and screen-reader access.
- Pilot with a small set of indexed repositories and supported languages.

### Milestone 3 — Goal-oriented paths and local fallback (2–4 weeks)

- Add starter goals and evidence-linked suggested paths.
- Implement local mode only where existing permissions and architecture support it.
- Label coverage and provenance consistently.

### Milestone 4 — Controlled rollout and iteration (2 weeks)

- Run usability testing and staged rollout.
- Compare success metrics with baseline.
- Fix misleading/unsupported relationships before expanding language coverage.

Milestone estimates are planning assumptions and require engineering/design sizing.

## 12. Success metrics

### North-star metric

**Successful repository orientation rate:** percentage of new-repository exploration sessions where a user opens at least one source item from the map and completes an orientation action (e.g. opens a relevant test, saves a path, or asks a focused follow-up) within 10 minutes.

### Supporting metrics

- Median time from opening repository to first relevant source file
- Map-to-source click-through and source evidence inspection rate
- Percentage of sessions that resolve an index limitation through an available next step
- User-rated usefulness and evidence trust after an exploration
- Error rate and abandonment by readiness state
- Keyboard-only task completion and accessibility defects found

### Guardrails

- No increase in unauthorized access or private source exposure
- No increase in user reports that inferred edges were presented as verified
- No unexplained rise in map load failures or latency

Targets should be set after baseline measurement; the initial p95 latency targets are product requirements, not measured current performance.

## 13. Acceptance criteria

1. Given an indexed repository, the user sees the repository identity and indexed revision before relying on map results.
2. Given a supported project overview, the user can navigate major modules and open the referenced source.
3. Each displayed relationship exposes its evidence type and source location where available.
4. Inferred/heuristic suggestions are visibly distinguished from direct references.
5. Given an unindexed repository with a local workspace, the UI offers a clearly labeled local mode or an explicit explanation of why it is unavailable.
6. Given a missing local workspace and no index, the UI shows recovery options and does not fabricate a map.
7. A user can perform all essential navigation using a keyboard and an accessible tree/list view.
8. Opening a node's evidence preserves map context when returning.
9. A stale or partial index state is visible and accompanied by the relevant limitations.
10. Sharing does not bypass repository access permissions and preserves revision provenance.
11. The interface does not automatically modify code or run commands.
12. Product analytics omit source contents and conform to privacy controls.

## 14. Risks and mitigations

| Risk | Mitigation |
|---|---|
| An inferred edge is mistaken for a guaranteed execution path. | Label relation provenance, show evidence, and omit unsupported claims. |
| Large graphs overwhelm users or degrade performance. | Start with package-level summaries; load details progressively; provide search and filters. |
| Repository index is stale or incomplete. | Display revision/coverage state, warnings, and refresh/recovery paths. |
| Local fallback appears equivalent to indexed analysis. | Use visible source badges and explain capability differences at entry and result levels. |
| Sharing exposes private code or repository metadata. | Re-check authorization on every shared view; default to private, revocable links. |
| Map becomes outdated after code changes. | Tie evidence to revision and invalidate or mark stale when source/index changes. |
| Visual graph is inaccessible. | Provide a full tree/list alternative and keyboard operation parity. |
| Product telemetry captures sensitive source context. | Collect interaction metadata only; never log source text; follow consent and retention rules. |

## 15. Dependencies and open questions

### Dependencies

- Repository connection and index status/freshness data
- Project structure and symbol/reference data
- Source preview/deep-link support
- Permission checks for repositories and shared links
- Existing Code0 interface surface for repository exploration
- Accessibility review and privacy/security review before rollout

### Open questions

- Which start goals are most useful to users in their first session?
- What relationship types and languages have adequate accuracy for MVP?
- Should local fallback be powered entirely on-device, or require an explicit remote-processing choice?
- What is the preferred share format: a link, exported Markdown, or both?
- Which audience should pilot first: open-source contributors, internal engineering teams, or both?

## 16. Rollout and evaluation

Begin with an opt-in pilot for a limited set of repositories with reliable indexing. Add local fallback only after its data boundaries and capability limits are clear. Instrument readiness-state outcomes and evidence interactions under applicable privacy policy. Conduct usability sessions with new contributors and experienced engineers, then expand coverage only when evidence quality and accessibility criteria are met.

Compare pilot metrics against the baseline from Milestone 0. Treat low trust ratings, confusion between inferred and direct relationships, or any privacy/access-control incident as a rollout stop condition.
