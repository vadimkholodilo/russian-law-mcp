# Russian Law MCP Constitution

## Core Principles

### I. Official Sources Only (NON-NEGOTIABLE)

- Legal texts and act metadata MUST come from official Russian state sources: the Official
  Internet Portal of Legal Information (`pravo.gov.ru` and its subdomains), and later, official
  court websites.
- КонсультантПлюс, Гарант and any other licensed commercial database MUST NOT be used, scraped
  or proxied. This is a legal restriction, not a preference.
- Pre-built third-party datasets and snapshots (Hugging Face, RusLawOD, GitHub mirrors) MUST NOT
  be used as a source of legal text. They go stale and aren't authoritative.
- If a non-official source is ever added, for example for case law, it MUST be a separate,
  opt-in component, and every result it produces MUST be labelled as non-official.

**Rationale:** the end user is a practising lawyer. A citation is only worth something if it can
be traced back to the official text.

### II. Grounded Output, Zero Fabrication (NON-NEGOTIABLE)

- Every piece of legal text the server returns MUST be verbatim from the official source. It
  MUST NOT be paraphrased, summarised or "repaired".
- Every response containing legal text MUST carry provenance: act identity (type, date, number,
  title), the edition date the text belongs to, the edition status, a link to the official
  source, and the retrieval time.
- Identifiers that the agent passes back to the server MUST be ones the server issued, or
  documented well-known aliases. The server MUST NOT guess.
- When the requested act or article does not exist, the server MUST say so explicitly, with a
  machine-readable "not found" result. Where possible it MUST show what *does* exist (e.g. the
  real list of articles) so the agent can correct itself. It MUST NOT return the nearest match
  silently in place of the requested item.

**Rationale:** the main purpose of this project is to stop the model from inventing acts and
articles that don't exist.

### III. Live Data, Immutable Cache

- The server MUST fetch on demand from the official source. It MUST NOT bulk-download or mirror
  the corpus.
- Content belonging to a specific published edition MAY be cached indefinitely, because an
  edition never changes once published.
- Mutable facts, such as *which* edition is current or an act's status, MUST be re-checked
  against the source within a bounded time (the default is set per feature, and no more than
  24 hours).
- Requests to official sources MUST be sequential and polite, with timeouts and retry with
  backoff. Parallel bursts are forbidden; the portal is known to time out under them.
- When the source is unreachable, the server MUST report that clearly. It MAY serve cached
  edition content only if it labels it with the edition date and states that currency could
  not be re-verified.

### IV. Integration-Test First

- Integration tests that call the **real official APIs** are the primary test suite. Every MCP
  tool MUST have integration tests covering its success path and its not-found path, against
  well-known stable acts (e.g. УК РФ art. 105, ГК РФ part 1).
- Integration tests MUST assert on stable facts, such as existence, structure and known
  headings. They MUST NOT assert on text that could change with the next amendment.
- Unit tests are for pure logic only: parsing, alias resolution, input normalisation, and
  formatting responses. They MAY use small recorded fixtures.
- Mocking the official API in place of an integration test is not allowed. Unit tests can mock
  it, but they don't count as coverage of a tool.
- Integration tests MUST be runnable with a single command and MUST be clearly marked, so they
  can be skipped when the network is unavailable.

### V. Minimal Code, Reuse First

- The best code is code that doesn't need to be written. Before building something, check
  whether an existing library, official API or maintained project already does it.
- Each feature MUST ship the smallest set of MCP tools that delivers its user value. New tools
  are added in later features, not speculatively.
- Dependencies MUST be few and justified. The official MCP Python SDK and an HTTP client are
  expected; anything else needs a one-line justification in the plan.
- No speculative abstraction layers. Add a "provider" or "adapter" abstraction only once a
  second source actually exists.

### VI. Maintainable Code

- Code MUST be easy to read and change: small modules with one responsibility each, clear names,
  no dead code, no copy-paste duplication.
- Separate concerns: MCP tool layer → domain logic (normalisation, parsing, aliases) → source
  client (HTTP). Domain logic MUST be pure and testable without the network.
- Public functions MUST be type-annotated. Code MUST pass the linter, formatter and type checker
  configured in the repo (e.g. `ruff` and a type checker) with zero warnings. CI enforces this.
- Configuration MUST NOT be hard-coded (see Technical Constraints → Configuration).
- Errors MUST be explicit and typed (stable error codes). Exceptions MUST NOT be swallowed
  silently.

## Technical Constraints

- **Language:** Python. The server MUST run on the Python shipped in the Hermes agent container
  (3.14 at ratification) and SHOULD support 3.11+.
- **Dependency management:** `uv` (`pyproject.toml` + `uv.lock`). No requirements.txt, poetry
  or pipenv.
- **Transport:** MCP over stdio (stdin/stdout) only. Logs go to stderr. Nothing other than
  protocol messages may be written to stdout.
- **Packaging:** no Docker. The server must be installable and runnable with `uv` / `uvx`, or
  as a plain Python package.
- **Configuration:** every external URL (base URLs, endpoint paths, official-link templates), along
  with timeouts, retry policy and cache settings, MUST live in configuration, never in code.
  There's one default config file in the repo, and the user can override any value (config file
  path and/or environment variables). A grep for `http://` / `https://` in the source code
  (excluding tests and the config file) MUST find nothing; CI checks this.
- **Proxy:** the server MUST accept an optional HTTP(S) proxy setting that applies to all
  outbound requests. Without it, requests go direct. Proxy credentials MUST NOT appear in logs or
  in tool output.
- **Language of content:** legal text and act titles are returned in Russian, exactly as the
  source publishes them. Tool descriptions, field names and error messages are in English.
  Tool inputs MUST accept Russian act names and numbers.
- **License:** MIT. Official legal texts are not subject to copyright (Art. 1259 §6 of the Civil
  Code of the RF), but provenance MUST be preserved as the portal's terms require.

## Development Workflow

- Use the spec-kit flow: `/speckit-specify` → owner review → `/speckit-plan` → `/speckit-tasks`
  → `/speckit-implement`. Implementation does not start until the owner has reviewed the spec.
- Each feature is one numbered spec under `specs/`, small enough to review in a single sitting.
- **All changes reach `main` through pull requests.** Direct pushes to `main` are blocked by
  branch protection, and that applies to admins too. A PR can be merged only when **all required
  status checks pass**: lint/format, type check, the "no hard-coded URLs" check, unit tests, and
  integration tests. Each new check is registered as required as soon as it exists in CI.
- CI runs on GitHub Actions and uses `uv` (`uv sync --locked`).
- A change is done when both the unit and integration suites pass locally and the server has
  been exercised end to end over stdio by a real MCP client (MCP Inspector or Hermes).
- Undocumented endpoints of official sources MUST be covered by a smoke-test integration test,
  so that changes to the source are detected quickly.

## Governance

- This constitution overrides conflicting guidance in specs, plans and tasks. Plans MUST include
  a "Constitution Check" that confirms compliance with or justifies any deviation from each
  principle.
- Amendments are made through `/speckit-constitution`, with a Sync Impact Report, and need the
  repository owner's approval.
- Versioning follows SemVer. MAJOR: a principle is removed or redefined. MINOR: a principle or
  section is added or materially expanded. PATCH: wording only.
- Reviews of each feature MUST check principles I and II explicitly. Any tool output that
  contains legal text without provenance is a blocking defect.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
