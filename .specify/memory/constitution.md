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
- Freshness is **lazy** (stale-while-revalidate). The source is re-checked on a request when a
  cached fact is older than its freshness window. There's no separate worker or daemon. The
  cache MUST live on disk, survive restarts of the server process, and be safe if two server
  processes share it.
- When the source can't be reached (or fails) and cached content exists, the server MUST serve
  the cached content **labelled as coming from cache**: when it was cached, when it was last
  verified against the source, and why re-verification failed. When nothing is cached, the
  server MUST return an explicit "source unavailable" error and no legal text.

### IV. Hermetic Tests, Integration First

- **Merge-gating tests MUST NOT touch the network.** The official site being unreachable from a
  CI runner MUST NOT be able to make a required check fail. The test runner MUST block outbound
  sockets so that this rule is enforced rather than just hoped for.
- **Integration tests are the primary suite.** They run the real server end to end (over stdio,
  with the real HTTP client, cache and config loading) against a **local fake source** that
  serves **recorded real responses** from the official API. The fake source is selected purely
  through configuration (URLs are config, see Technical Constraints). Every MCP tool MUST have
  integration tests for its success, not-found, invalid-input and source-failure paths
  (timeout, connection refused, HTTP 5xx, malformed body), including serving from cache.
- Recorded fixtures MUST be real captures, never hand-written. They come with a script that
  re-records them from the live source, so a diff shows exactly what changed upstream.
- **Unit tests** are for pure logic: parsing, alias resolution, normalisation, freshness
  decisions, and formatting responses.
- **Live contract tests** (against the real official API) are a separate suite. They're opt-in,
  and they are **never** a required merge check. They run on a schedule from the production host
  (the box where the server actually runs), and are optionally run in CI as a non-blocking
  signal. A failure MUST be classified as either "source unreachable" (a network problem, not
  actionable in code) or "contract changed" (the response shape changed, so the code must
  change).

### V. Minimal Code, Reuse First

- The best code is code that doesn't need to be written. Before building something, check
  whether an existing library, official API or maintained project already does it.
- Each feature MUST ship the smallest set of MCP tools that delivers its user value. New tools
  are added in later features, not speculatively.
- Dependencies MUST be few and justified. The official MCP Python SDK and an HTTP client are
  expected; anything else needs a one-line justification in the plan.
- No speculative abstraction layers. Every external API gets its own client boundary (VI), and
  that is required. A generic multi-provider plugin system or a shared "base client" framework is
  not: add one only once real duplication across clients justifies it.

### VI. Maintainable Code

- Code MUST be easy to read and change: small modules with one responsibility each, clear names,
  no dead code, no copy-paste duplication.
- Separate concerns: MCP tool layer → domain/service layer (aliases, article-number
  normalisation, caching and freshness, formatting responses) → **external API clients**. The
  domain layer MUST be pure and testable without the network.
- **One isolated client per external API.** This applies to *every* external or public API the
  project talks to: the official legal portal today, and later court sites, the publication
  API, or anything else. Each API gets its own dedicated client package. Nothing outside a client
  may know that API's URLs or paths, request or query formats, wire field names, what its
  identifiers mean internally, its date formats, its markup, its pagination, or its quirks.
- **Each client exposes a clean, domain-shaped interface. It does not mirror the remote API
  method by method.** It offers operations in the project's own terms (for the legal portal,
  e.g.: "find acts matching these criteria", "get an act with its editions", "get the
  structured content of an edition") and returns the project's own typed models, already
  parsed. How a client fulfils a call behind the scenes is its own business: which endpoints it
  uses, in what order, how it pages, parses or works around quirks.
- Every client raises only a common set of typed errors: unreachable (with failure class), not
  found, and contract changed. Callers never see raw HTTP errors or parser exceptions. Every
  client follows the shared rules for configuration (URLs in config), the proxy setting,
  timeouts and retries, and structured failure logging (VII).
- **Explicit contracts with Pydantic.** Every external API response the client relies on MUST be
  validated against an explicit Pydantic model (the *wire contract*), which stays private to
  that client. The contract declares exactly the fields and types the client uses. Fields it
  doesn't use are ignored, so a harmless addition upstream doesn't break anything. A missing or
  mistyped field fails validation and becomes a `contract changed` error, and its Pydantic
  error details (field path, expected vs. actual) go to the log.
- The project's own models (the clients' return types, MCP tool inputs and outputs, and
  configuration) are also Pydantic models. Wire contracts and domain models are separate
  classes. A client maps one to the other, so wire field names never leak out.
- When an external API changes, the fix MUST be confined to that API's client package (plus its
  recorded fixtures). If a change leaks outside it, that's a design defect.
- Each client MUST have one test suite that runs against both its recorded fake (merge-gating)
  and the live API (the contract suite), so the interface is what's being tested, not the
  endpoints.
- Public functions MUST be type-annotated. Code MUST pass the linter, formatter and type checker
  configured in the repo (e.g. `ruff` and a type checker) with zero warnings. CI enforces this.
- Configuration MUST NOT be hard-coded (see Technical Constraints → Configuration).
- Errors MUST be explicit and typed (stable error codes). Exceptions MUST NOT be swallowed
  silently.

### VII. Diagnosable Failures

- Every failure involving the source MUST be logged with: the operation (which tool or step),
  the endpoint by its config name and path (no secrets), the failure class (DNS, connect,
  timeout, HTTP status, malformed response), the number of attempts, the duration, and whether a
  cached response was served instead.
- Logs are structured (one JSON object per line). They go to stderr by default and optionally to
  a log file set in config, because the MCP client may discard a stdio child's stderr.
- Tool errors returned to the agent carry a stable error code and a short human-readable reason.
  They never include stack traces or credentials.

## Technical Constraints

- **Language:** Python. The server MUST run on the Python shipped in the Hermes agent container
  (3.14 at ratification) and SHOULD support 3.11+.
- **Dependency management:** `uv` (`pyproject.toml` + `uv.lock`). No requirements.txt, poetry
  or pipenv.
- **Data contracts:** Pydantic v2, on the **latest release** (2.14.4 at ratification; declare
  `pydantic>=2.14,<3`, with the exact version pinned in `uv.lock`). Keep it up to date with
  routine lock refreshes. The MCP Python SDK already depends on Pydantic, so this adds no new
  dependency.
- **Configuration loading and validation:** `pydantic-settings` (latest, 2.16.3 at
  ratification; declare `pydantic-settings>=2.16,<3`). Configuration is one typed settings
  model, validated at startup. Sources are layered, highest priority first: environment
  variables (one project prefix, nested via a delimiter), then an optional user TOML file given
  by path, then the default TOML file shipped in the repo. A validation error MUST stop startup
  with pydantic's field-level message. Secrets (such as proxy credentials) use secret types, so
  they never appear in logs or reprs.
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
  the hermetic integration tests. Each new check is registered as required as soon as it exists
  in CI. Live contract tests are never a required check.
- CI runs on GitHub Actions and uses `uv` (`uv sync --locked`).
- A change is done when both the unit and integration suites pass locally and the server has
  been exercised end to end over stdio by a real MCP client (MCP Inspector or Hermes).
- Undocumented endpoints of official sources MUST be covered by the live contract suite, which
  runs on a schedule from the production host, so that changes to the source are detected
  quickly.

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
