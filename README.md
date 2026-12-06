Task: produce an evidence-grounded API brief for <FEATURE/SERVICE/MODULE> covering surface, data layer, consumer contract, external provider contracts, architectural patterns, and runtime-verified behavior across dev, staging, and production.

Scope: this deliverable is a document. It does not include code changes, patches, or refactors.

PROVENANCE HEADER (required, first block of output)
- Repository URL(s) and commit SHA(s) inspected; branch names.
- Date and time of inspection, with timezone.
- Tool versions used to inspect (language runtime, package manager, schema tooling, log CLI).
- Environments identified and the deployed artifact/version in each (dev, staging, production), with how each version was determined (CI metadata, deploy manifest, image tag, version endpoint).
- Architecture documentation present in the repository (ADRs, RFCs, diagrams) and its currency relative to the inspected commit.
- Any source you were unable to access, named explicitly.

SOURCING RULES
- Primary sources: source-of-truth repository files and official vendor documentation.
- Use exact identifiers, field names, enum values, and error strings as they appear in the source. Mark any term you introduce as `[COINED]`.
- Every concrete claim carries a citation: `path:line` for repository files, `URL@version-or-access-date` for documentation.
- Separate the following claim types and label each: `OBSERVED` (read directly in source or docs), `OBSERVED-RUNTIME` (seen in logs, traces, or responses), `INFERRED` (derived; state the basis), `UNKNOWN` (state the file, doc, or query that would resolve it).
- When sources conflict, apply this precedence and state the conflict: deployed code at the cited commit > generated artifacts produced by that code > official first-party documentation > third-party vendor documentation > observed runtime behavior > comments, ADRs, RFCs, changelogs > inference. Report both sides rather than silently picking one.
- Absence is a finding: when a defining file, migration, log line, provider contract, or enforcement mechanism does not exist, record the absence, the search performed, and the path pattern or query used.

1. INTENT
One paragraph: what this API provides to upstream consumers, stated in the vernacular of the defining sources. Non-goals, cited. The consumer population named as it appears in source or docs.

2. API SURFACE
The file(s) that define the surface: routes/controllers, OpenAPI or protobuf definitions, exported types and functions, event/topic schemas, CLI command definitions, GraphQL schemas, generated clients.
For each element: exact name, signature or shape, required/optional status, defaults, nullability, and `path:line`.
If no single defining file exists, emit a representation labeled `SYNTHESIZED`, state the format chosen (OpenAPI, TypeScript interfaces, protobuf), and list every source file and line used to build it. Synthesized output is never presented as official.
Include the generated artifacts in the repository, if any, and note whether they are current with the source they are generated from.

3. DATA-LAYER TRACE
Per operation, trace the full path: API entrypoint -> middleware -> handler -> service -> validation -> model or table -> query -> transaction boundary -> side effects (events emitted, jobs enqueued, caches written, webhooks dispatched).
Cite each hop with `path:line`. Include schemas, column types, constraints, indexes, and migrations that define them.
State transaction isolation where declared, retry and idempotency mechanisms where implemented, and the failure path: which errors roll back, which are swallowed, which surface to the caller.

4. CONSUMER CONTRACT
Inputs (types, ranges, required fields, encoding), outputs (shapes, pagination, ordering guarantees), error taxonomy with status codes and error codes as written in source, authentication and authorization model, idempotency keys, rate limits and quotas as enforced, versioning scheme and deprecation policy, backward-compatibility guarantees stated in docs or tests.
Cite the test files, fixtures, or contract tests that assert each guarantee, where they exist.

5. THIRD-PARTY PROVIDER CONTRACTS
For every external dependency this API calls or receives calls from: provider name, the exact API version or endpoint version in use, the pinned client/SDK version from the lockfile or manifest (`path:line`), authentication scheme, request and response shapes as this codebase uses them, error and retry semantics, rate limits, timeout and circuit-breaker configuration, webhook or callback contracts, and the provider's stated deprecation or sunset schedule.
Cite the vendor's official documentation URL with version or access date, and cite the integration point in this repository. Where vendor documentation and local usage diverge, report the divergence and both citations.
Record whether the integration is exercised by tests, and in which environment.
Where a provider's contract is not documented, write `UNKNOWN` and name the request to make or the endpoint to inspect.

6. DESIGN PATTERNS AND ARCHITECTURAL CONSTRAINTS
Scope: layering and dependency direction; module and service boundaries; ports and adapters; request/handler/middleware pipeline; domain model organization; persistence access strategy; error and exception propagation; concurrency and async execution; caching; eventing and messaging; configuration and feature-flag resolution; authentication and authorization; versioning and compatibility strategy.

Pattern basis — every pattern claim carries exactly one of these labels:
- `NAMED-IN-SOURCE`: a repository file, README, ADR, RFC, or official document names the pattern. Cite `path:line` or URL.
- `STRUCTURAL-MATCH`: no source names the pattern. Describe the structure in the codebase's own vernacular, and, where a catalog name is attached, cite the catalog definition used (official documentation or catalog entry, with version or access date) alongside the instantiating files and lines.
- `NO PATTERN ASSERTED`: neither applies. Describe the structure plainly with citations, using the codebase's vernacular and no taxonomy label.

Every pattern name that appears anywhere in this brief resolves to an entry in this section.

For each pattern entry: name or structural label; basis label; definition cited (where a catalog name is used); instantiating citations; the layer boundaries it establishes and the dependency direction it requires; the mechanisms that enforce it; the modules it covers and the modules it does not.

Enforcement and constraint evidence: linters, import and dependency rules, architecture tests, CI checks, codegen or type-level constraints, module manifests, build-time boundary checks. Cite `path:line`. Where a constraint is unenforced, record the absence and the search performed.

Conformance and divergence: modules that conform; modules that deviate, with citations; patterns applied inconsistently across the codebase; historical patterns visible in git history where a migration occurred, with the commits cited.

Local variants: where the implementation diverges from the cited definition of a named pattern, state the divergence and both citations.

Runtime manifestation, where present: patterns observable in traces, logs, or metrics — retry and backoff behavior, circuit-breaker state, queue depth, cache hit ratios, connection pool saturation, concurrency limits. Cross-reference section 7 with environment and query string.

Present this section with a table: Pattern | Basis | Definition cited | Instantiating citations | Enforcement citations | Divergences | Runtime-visible.

7. ENVIRONMENT-VERIFIED BEHAVIOR
For each environment (dev, staging, production), record what is observable and how it was observed. For each log or trace citation, include: environment, exact query or filter string, time window with timezone, correlation or request identifier, log source (service, stream, index), and the artifact/version serving that environment.
Distinguish what the code implies from what the environment shows. Where observed runtime behavior contradicts the code trace, report both with citations and state which environments the observation covers.
Note sampling, retention windows, redaction, and access limits that constrain what the logs can prove. Where production is not observable, state that and cite the most authoritative environment that is.
Include available runtime evidence beyond logs where present: metrics and dashboards, distributed traces, error-tracking entries, deploy manifests and rollout history, feature-flag state per environment, configuration and secret-name inventories (names only), and schema state per environment.
Flag per-environment divergence explicitly: configuration differences, flag states, schema drift, provider sandbox versus live endpoints, and version skew.

8. SUPPORTING GROUNDING ARTIFACTS
List the additional artifacts consulted and cite them: ADRs and RFCs, changelogs and release tags, migration history, git history for provenance of the defining files, lockfiles, CI configuration and build artifacts, contract and integration tests, fixtures, seed data, generated clients, schema dumps, architecture diagrams and their last-modified dates, and issue or incident references where they are the only record of a behavior.
Mark each artifact's weight: authoritative, corroborating, or historical.

9. CONFLICTS, AMBIGUITIES, AND UNKNOWNS
Ambiguous terms with each candidate meaning and its source. Conflicting sources with the precedence applied and both citations. Missing evidence with the specific file, doc, query, or request that would resolve it.
Blocking questions at the end, limited to those whose answers would change the brief.

10. EVIDENCE TABLE
Claim | Claim type (OBSERVED / OBSERVED-RUNTIME / INFERRED / UNKNOWN) | Citation | Environment (if runtime) | Confidence (high / medium / low with reason).
Pattern claims additionally carry their basis label and resolve to a section 6 entry.

OUTPUT RULES
Ordered sections as above, skimmable, with citations inline rather than collected at the end. Length follows the evidence available; do not pad sections where evidence is absent — a section with no findings states the absence and the search performed.