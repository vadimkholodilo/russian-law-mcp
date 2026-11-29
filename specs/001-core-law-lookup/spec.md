# Feature Specification: Core Law Lookup (find act → read article)

**Feature Branch**: `001-core-law-lookup`

**Created**: 2026-11-29

**Status**: Draft (awaiting owner review)

**Input**: User description: "MCP server for a Hermes agent used by a lawyer (UAE-based) who works
with Russian law. It must stop the model from citing acts and articles that don't exist. Official
government sources only (no КонсультантПлюс, no Hugging Face snapshots, because law changes
quickly). Fast and useful for the agent. Very minimal first feature: the smallest set of MCP tools,
to be expanded later. Stdio transport, Python, uv, no Docker. Integration tests preferred over unit
tests."

## Scope of this feature

**In scope:** federal acts of the Russian Federation (Constitution, codes, federal constitutional
and federal laws, and other act types the official consolidated-text service exposes) **in their
current edition**. Three MCP tools: **find an act**, **inspect an act** (identity, status, current
edition, list of articles), and **read one article verbatim**.

**Out of scope, deferred to later features** (listed in priority order for the owner's review):

1. Validating a free-form citation string, e.g. `"п. 3 ст. 7 115-ФЗ"`
2. Text as of a past date (point-in-time editions) and the list of an act's editions
3. Full-text search ("which article talks about X")
4. Recently published / amending acts ("what changed this week")
5. Constitutional Court rulings
6. Supreme Court Plenum resolutions and other case law (official sites are unreachable from the
   hosting boxes, see Appendix A.4)
7. Regional (subject-of-RF) law, international treaties, official PDFs

## User Scenarios & Testing *(mandatory)*

The "user" is the Hermes agent acting for the lawyer. The value of every story is measured by the
lawyer receiving **only real, verbatim, dated** legal text.

### User Story 1 - Read an article of a well-known act (Priority: P1)

The lawyer asks "what does Article 105 of the Criminal Code say?". The agent asks the server for
article 105 of УК РФ and gets the exact official text of the current edition. The response says
which act and edition the text comes from, the edition's date and status, and links to the
official source. The agent quotes it without changing a word.

**Why this priority**: this is the core anti-hallucination loop and covers the most common
request. Together with the well-known act aliases, it's a usable MVP on its own.

**Independent Test**: start the server over stdio, call the article tool with `УК РФ` + `105`, and
check that the text begins with the heading "Статья 105. Убийство", that provenance fields are
present, and that the official link resolves.

**Acceptance Scenarios**:

1. **Given** the server is running, **When** the agent requests article `105` of `УК РФ`,
   **Then** it gets the verbatim text of that article only (heading + body up to the next
   article), plus the act's identity, the edition date, the edition status ("current"), an
   official URL and the retrieval time.
2. **Given** the server is running, **When** the agent requests article `999` of `УК РФ`,
   **Then** it gets an explicit "article not found" result containing no legal text, and the
   real neighbouring article numbers so the agent can correct itself.
3. **Given** the server is running, **When** the agent requests article `19.1` (a dotted,
   inserted article), **Then** that exact article is returned, not article 19 or article 191.
4. **Given** an article that the official text marks as repealed ("утратила силу"), **When** it
   is requested, **Then** the server returns it as it appears in the official text (heading +
   repeal note), and flags it as repealed.
5. **Given** the article was fetched before and the official source is now unreachable, **When**
   it is requested, **Then** the server returns the cached text labelled as **from cache**. The
   label gives the edition date, when it was last verified against the source, and the reason
   re-verification failed (e.g. "connect timeout"). The server also logs the failure.
6. **Given** the article was never fetched and the official source is unreachable, **When** it
   is requested, **Then** the server returns a `SOURCE_UNAVAILABLE` error with the failure reason
   and no legal text.
7. **Given** the cached "current edition" fact is older than its freshness window and the source
   is reachable, **When** the article is requested, **Then** the server re-verifies the current
   edition during the request. If the current edition has changed, the response comes from the
   new edition.

---

### User Story 2 - Find an act the agent doesn't have an ID for (Priority: P2)

The lawyer mentions "the law on personal data", "Federal Law No. 152-FZ" or "the 2006 law on
information". The agent searches by any combination of title words, number and signing date, and
gets a short list of **real** acts with their exact official names, numbers, dates and status, each
with an identifier the agent can use in the other tools.

**Why this priority**: aliases only cover well-known codes. For everything else the agent needs a
reliable way to get from a vague mention to a real act. Without this it would have to guess
numbers.

**Independent Test**: search by number `152-ФЗ` and check that exactly one act, "О персональных
данных" dated 27.07.2006, is in the results with an identifier. Search for a non-existent
number/date combination and check that the result is empty and explicit.

**Acceptance Scenarios**:

1. **Given** the server is running, **When** the agent searches by number `152-ФЗ`, **Then** the
   result contains the act "О персональных данных" from 27.07.2006, with type, number, date,
   status and an identifier.
2. **Given** the agent searches with title words (`гражданский кодекс`), **When** results come
   back, **Then** they include all four parts of the Civil Code as separate acts, each with its
   exact official title, and amending laws are clearly distinguishable by their titles.
3. **Given** a search that matches nothing, **When** results come back, **Then** the result is an
   explicit empty list with the query echoed back. Nothing is invented and no "closest guess" is
   offered.
4. **Given** a search that matches many acts, **When** results come back, **Then** the number of
   results is limited (default 10, maximum 50), the response states the total match count, and
   the agent can request the next page.

---

### User Story 3 - Inspect an act before quoting it (Priority: P3)

Before relying on an act, the agent checks it: is it in force, which edition is current, and what
articles it contains (table of contents with article numbers and headings, grouped under
parts/sections/chapters).

**Why this priority**: it prevents two common hallucinations: citing a repealed act as valid, and
citing an article number that's outside the act's real range. It also gives the agent a reliable
map for navigating long codes.

**Independent Test**: inspect `ГК РФ ч.1`. Check that the status is "in force (with amendments)",
the current edition date is present, and the table of contents contains article 1 "Основные
начала гражданского законодательства" under its chapter.

**Acceptance Scenarios**:

1. **Given** an act identifier or alias, **When** the agent inspects it, **Then** it gets the act
   type, number, signing date, official title, legal status, current edition date, the number of
   articles, and the table of contents (structural headings plus article number + heading).
2. **Given** an act that is no longer in force, **When** it is inspected, **Then** its status
   says so clearly.
3. **Given** an unknown identifier or alias, **When** it is inspected, **Then** an explicit "act
   not found" result is returned. For an unknown alias, the result lists the supported aliases.

---

### Edge Cases

- **Act has a future edition** ("не вступившая в силу"): the tools MUST return the edition that
  is **in force today**. The response SHOULD say that a future edition exists, with its date, but
  MUST NOT return its text in this feature.
- **Codes split into parts** (ГК РФ ч.1–4, НК РФ ч.1–2): each part is a separate act. An alias
  without a part, e.g. `ГК РФ`, is ambiguous. The server MUST respond with "ambiguous, choose
  one of …" rather than picking one.
- **Article numbering variants**: `105`, `ст. 105`, `статья 105`, `19.1`, `19¹`, `7.30` must
  normalise to the same canonical form, and nothing that looks like a different article (e.g.
  `191`) may match.
- **The same number exists in several acts or years** (e.g. `63-ФЗ`): a search by number alone
  returns all of them. The article tool MUST require an unambiguous act reference.
- **Very large acts** (full codes are several MB): article retrieval MUST still be fast after the
  first fetch, and a single response MUST contain only the requested article, not the whole act.
- **An article that spans tables, notes ("Примечание") or amendment annotations** ("(В редакции
  Федерального закона от …)"): these belong to the article and MUST be included verbatim.
- **The source returns malformed or unexpected content**, e.g. after a change on the portal: the
  server returns an explicit error and never partial or garbled text presented as an article.
- **Concurrent requests from the agent**: the server must not send parallel bursts to the source
  (Constitution III). Requests are queued.

## Requirements *(mandatory)*

### Functional Requirements

**Tool set (exactly three tools in this feature)**

- **FR-001**: The server MUST expose exactly three MCP tools in this feature: *search acts*,
  *get act*, and *get article*.
- **FR-002**: The server MUST communicate over stdio only. Nothing except protocol messages may
  appear on stdout; diagnostics go to stderr.
- **FR-003**: Each tool description MUST tell the agent how to use it: search for an act or use an
  alias, inspect it if needed, then fetch the article; quote returned text verbatim; never cite
  text the server didn't return.

**Act references**

- **FR-004**: Wherever an act is required, the tools MUST accept either an identifier previously
  returned by the server, or a supported alias.
- **FR-005**: The server MUST support aliases for at least: Конституция РФ, ГК РФ ч.1–4, НК РФ
  ч.1–2, УК РФ, УПК РФ, ГПК РФ, АПК РФ, КоАП РФ, КАС РФ, ТК РФ, ЖК РФ, СК РФ, ЗК РФ, БК РФ,
  ВК РФ, ЛК РФ, ГрК РФ, УИК РФ, ВзК РФ, КТМ РФ, КВВТ РФ. Matching MUST tolerate case,
  extra whitespace and the presence or absence of "РФ".
- **FR-006**: Each alias MUST resolve to exactly one act, identified by type, number and signing
  date. An integration test MUST verify every alias against the official source.

**Search acts**

- **FR-007**: Search MUST accept any combination of: title words, act number (exact), signing date
  (exact or range), and act type. At least one criterion is required.
- **FR-008**: Each result MUST include: identifier, act type, number, signing date, official title
  (verbatim), and legal status.
- **FR-009**: Results MUST be paginated: 10 by default, at most 50 per page, with the total match
  count stated.
- **FR-010**: An empty result MUST be explicit and MUST NOT contain suggested or guessed acts.

**Get act**

- **FR-011**: The tool MUST return: act identity (type, number, signing date, official title),
  legal status, the date and status of the edition in force today, whether a not-yet-in-force
  edition exists (and its date), the official source URL, and the table of contents.
- **FR-012**: The table of contents MUST list every article (canonical number + verbatim heading)
  in document order, grouped under its structural headings (part / section / chapter /
  paragraph), and MUST mark repealed articles.
- **FR-013**: Unknown identifiers or aliases MUST produce an explicit "act not found" result.
  Ambiguous aliases MUST produce an "ambiguous" result listing the candidates.

**Get article**

- **FR-014**: The tool MUST take an act reference and an article number, and return the verbatim
  text of exactly that article in the edition in force today, from its heading up to (but not
  including) the next article or structural heading.
- **FR-015**: Article numbers MUST be normalised (see Edge Cases), and matching MUST be exact on
  the canonical number.
- **FR-016**: If the article doesn't exist, the tool MUST return an explicit "article not found"
  result with no legal text, plus the nearest existing article numbers before and after.
- **FR-017**: The text MUST be returned as plain readable text with paragraph breaks preserved.
  Official amendment annotations and notes MUST be kept. Markup and styling MUST be removed.
- **FR-018**: The article MAY optionally be limited to a single part/paragraph (e.g. "part 2").
  *(Deferred: not required in this feature, but the response format must not prevent it later.)*

**Provenance, freshness and behaviour**

- **FR-019**: Every response containing legal text or act metadata MUST include provenance: act
  identity, edition date, edition status, official source URL, and retrieval timestamp
  (Constitution II).
- **FR-020**: Freshness MUST be lazy (stale-while-revalidate). Which edition is current, and an
  act's status, are re-verified **during a request** whenever the cached fact is older than the
  freshness window (default 6 hours, configurable). The text of a given edition is cached
  indefinitely (Constitution III). No background worker or separate process is required.
- **FR-021**: Requests to the official source MUST be sequential, with a timeout, and retried with
  backoff on timeouts or transient errors before failing. The total time the agent waits during
  re-verification MUST be bounded (configurable). When the bound is exceeded, the server falls
  back to the cache as described in FR-025.
- **FR-022**: All failures MUST be returned as structured, machine-readable errors with a stable
  error code and a human-readable message. At minimum: `ACT_NOT_FOUND`, `ARTICLE_NOT_FOUND`,
  `AMBIGUOUS_ACT`, `INVALID_INPUT`, `SOURCE_UNAVAILABLE`, `SOURCE_FORMAT_CHANGED`.
- **FR-023**: Only official sources may be used (Constitution I). The current-edition text MUST
  come from the official consolidated-text service of the Official Internet Portal of Legal
  Information (see Appendix A).

**Cache**

- **FR-024**: The cache MUST be stored on disk at a configurable location. It MUST survive
  restarts of the server process, MUST be safe when more than one server process uses it at
  the same time, and MUST be safe to delete (the only effect is slower responses).
- **FR-025**: Every response MUST include a **freshness** block: `served_from` (`source` or
  `cache`), `cached_at`, and `verified_at` (when the fact was last confirmed against the
  source). When it was served from cache because re-verification failed, the block MUST also
  include a `stale_reason` (failure class + short message). The tool description MUST tell the
  agent to pass this on to the lawyer.
- **FR-026**: Search results MAY be cached for a short window (configurable). A search that fails
  against the source with no cached result MUST return `SOURCE_UNAVAILABLE`. It must never
  return an empty list, because "no such act" and "couldn't check" have to stay
  distinguishable.

**Diagnostics**

- **FR-027**: Every failure involving the source MUST be logged as one structured JSON line with:
  the tool/operation, the endpoint's config name and path, the failure class (`dns`, `connect`,
  `timeout`, `http_status`, `malformed_response`), the HTTP status if any, the attempt count, the
  duration, and whether a cached response was served. Proxy credentials MUST be redacted.
- **FR-028**: Logs MUST go to stderr by default, and optionally also to a log file set in
  configuration, because the MCP host may discard a stdio child's stderr. The log level MUST be
  configurable.
- **FR-029**: The server MUST provide a non-MCP **self-check command** that runs one known lookup
  per source endpoint against the configured live source. It prints a pass/fail summary in which
  every failure is classified as `unreachable` or `contract_changed`, and it exits non-zero on
  failure. It's for operators and cron on the production host.

**Configuration and network**

- **FR-030**: All source URLs (base URLs, endpoint paths, and official-link templates) MUST come
  from configuration. The code MUST contain no hard-coded URLs, and an automated CI check MUST
  enforce this.
- **FR-031**: The repository MUST ship a default configuration that works out of the box. The
  user MUST be able to override any value without editing the code (via a config file path
  and/or environment variables), including the source URLs, the timeouts and retry policy, the
  cache location, the edition-recheck interval (FR-020), the proxy, and the log level and file.
  All configuration MUST be validated as a whole at startup, and every invalid value MUST be
  reported with its name and the reason.
- **FR-032**: The server MUST accept an optional HTTP(S) proxy, set through configuration or an
  environment variable. When it's set, all outbound requests MUST go through it; when it isn't,
  requests go direct. Proxy credentials MUST NOT appear in logs, errors or tool output. An
  integration test MUST verify that requests actually go through a configured proxy (e.g. a local
  test proxy).
- **FR-033**: An invalid configuration (malformed URL, unreachable proxy) MUST cause a clear error
  at startup or on first use. The server MUST NOT fail silently.

**External API isolation** (Constitution VI: applies to every external API; this feature has
one, the consolidated-text service)

- **FR-034**: All communication with an external API MUST go through that API's own isolated
  client. In this feature, that's the client for the consolidated-text service. Its interface
  MUST be designed around the needs of this server: find acts, get an act with its editions and
  status, and get an edition's structured content (structural units and articles, verbatim). It
  MUST NOT be a method-for-method mirror of the remote endpoints. It returns the project's own
  models, never raw payloads.
- **FR-035**: API-specific details (endpoints, query formats, identifier formats, date formats,
  markup, paging, quirks) MUST NOT appear outside the client. An upstream API change MUST
  require edits only inside that client and its recorded fixtures.
- **FR-036**: Clients MUST report failures only as the shared typed errors (unreachable with a
  failure class, not found, contract changed), and MUST share the configuration, proxy,
  retry and logging rules (FR-021, FR-027, FR-030–FR-033). Each client MUST have one test suite
  that runs against both its recorded fake and the live API.
- **FR-037**: Each client MUST validate every external response it relies on against an
  explicitly declared contract that lists exactly the fields and types it uses, and ignores the
  rest. A contract violation MUST produce a `SOURCE_FORMAT_CHANGED` error for the agent and a
  log entry that names the offending field, what was expected and what was received
  (Constitution VI: Pydantic).

**Engineering workflow**

- **FR-038**: The repository MUST include CI that runs on every pull request: lint and format
  check, type check, the no-hard-coded-URLs check (FR-030), unit tests, and the hermetic
  integration tests. Every one of these checks MUST be required for merging into `main`. The
  live contract suite (FR-042) MUST NOT be a required check.

**Testing** (Constitution IV: no network in merge-gating tests)

- **FR-039**: The **integration suite** is the primary suite. It MUST start the real server as a
  subprocess and drive it over stdio as an MCP client would, with the server's configuration
  pointing at a **local fake source** that serves **recorded real responses**. For each tool it
  MUST cover: success, not found, invalid input, and source failures (timeout, connection
  refused, HTTP 5xx, malformed body). It MUST also cover serving from cache with the
  "from cache" label, the case of no cache combined with an unavailable source, lazy
  re-verification picking up a new edition, and routing through a configured proxy.
- **FR-040**: The merge-gating suites (unit + integration) MUST block all outbound network
  access, and MUST fail if any test tries to reach a real host.
- **FR-041**: Unit tests MUST cover article-number normalisation, alias resolution, splitting acts
  into articles, building the table of contents, and freshness decisions (fresh / stale /
  fallback).
- **FR-042**: A **live contract suite** MUST exist, as an opt-in marker that's off by default,
  checking stable facts against the real official API: every alias resolves, УК РФ art. 105
  exists with its known heading, and response shapes are as expected. It runs on a schedule on
  the production host, using the self-check command or the suite itself. It MAY also run in CI
  as a scheduled, non-blocking job.
- **FR-043**: The repository MUST include a command that re-records the fixtures from the live
  source. Fixtures MUST be real captures, trimmed only by cutting whole articles out of large
  acts, never by editing text.

### Key Entities

- **Act**: an official legal act. Identity = type + number + signing date + official title.
  It has a legal status (in force / in force with amendments / no longer in force) and one
  or more editions. Referenced by a server-issued identifier or an alias.
- **Edition**: one consolidated version of an act, valid from a given date. Its status is current,
  historical, or not yet in force. Its content never changes once published.
- **Structural unit**: part, section, subsection, chapter or paragraph heading. Used to group
  articles in the table of contents.
- **Article**: canonical number (e.g. `105`, `19.1`), verbatim heading, verbatim body, and a
  repealed flag. It belongs to exactly one edition.
- **Alias**: a well-known short name (e.g. `УК РФ`) mapped to exactly one act.
- **Provenance**: act identity + edition date + edition status + official URL + retrieval time.
  Attached to every response.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of article texts returned match the official source word for word. This is
  verified by integration tests against recorded official responses (at least 10 articles across
  5 codes) and by the live contract suite.
- **SC-002**: In 100% of tested requests for non-existent acts or articles, the server returns an
  explicit not-found result and no legal text. At least 20 negative cases are tested.
- **SC-003**: The agent gets from an alias + article number to the verbatim text in **one** tool
  call, and from a vague act mention to the text in at most **three** calls.
- **SC-004**: An article from an act the server has already fetched in the current edition is
  returned in under 0.5 seconds. The first article from a not-yet-fetched code is returned in
  under 5 seconds.
- **SC-005**: An amendment that comes into force on the official portal is reflected in responses
  within 6 hours, with no manual action.
- **SC-006**: 100% of responses containing legal text include complete provenance (all five
  fields).
- **SC-007**: The merge-gating suites pass with the network fully disconnected. The live contract
  suite passes from both hosting environments (the Hermes box and the Russian box).
- **SC-008**: With the official source unreachable, 100% of requests for previously fetched
  articles still return text, each labelled "from cache" with a reason. 100% of requests for
  never-fetched articles return `SOURCE_UNAVAILABLE`.
- **SC-009**: For every simulated source failure, an operator can tell from a single log line
  which endpoint failed, how it failed, and whether the cache was used.
- **SC-010**: Pointing the server at a different source host, or routing it through a proxy, takes
  only a configuration change. No code edits are needed, as verified by a test.
- **SC-011**: No change reaches `main` without a pull request in which every required check
  passed.

## Assumptions

- Hermes keeps a stdio MCP server running for its whole session: it connects once, respawns the
  server if it dies, and stops it on shutdown. It doesn't spawn the server per request (checked
  in Hermes' MCP lifecycle code, 2026-11-29). Because the server can still be restarted at any
  time, the cache lives on disk and freshness is checked lazily, per request.
- The server runs next to the Hermes agent (same host or container) and is launched by Hermes as a
  stdio subprocess. Network access to `pravo.gov.ru` hosts is available. This was verified from
  both boxes on 2026-11-29.
- "Current edition" means the edition in force on the server's current date, in Moscow time.
- The consolidated-text service's coverage, about 278,000 federal acts from 1990 onwards, is
  enough for this feature. Act types the service hides by default will be investigated during
  planning.
- The official text is returned in Russian. The agent does any translation for the lawyer and
  must label it as a translation.
- A single user (the lawyer's agent) with low request volume: tens of requests per hour, not
  thousands.
- Proxy support is for future use, e.g. routing through a Russian exit node for court sites.
  This feature only needs it to work. No proxy is configured by default.
- A local cache on disk is acceptable. Its location is configurable and it can be deleted at any
  time without losing anything except speed.

---

## Appendix A: Verified source reference (input for `/speckit-plan`)

This appendix keeps the research findings of 2026-11-29 so that planning doesn't have to
rediscover them. It describes the environment and constraints, not the design.

### A.1 Official consolidated-text service: primary source for this feature

The service is `actual.pravo.gov.ru` ("Тексты правовых актов с внесенными изменениями"). It has
an **undocumented JSON API** behind its web frontend. The base URL comes from the site's
`config.js`: `http://actual.pravo.gov.ru:8000/api/ebpi/` (plain HTTP, port 8000, no key). The
endpoints come from `js/list.js` and `js/common.js`, and were verified live:

| Endpoint | Purpose | Verified |
|---|---|---|
| `GET bpainfo?bpa=ebpi` | Database info | `278300 актов с 16.01.1990 по 27.11.2026`, 0.13–0.6 s |
| `GET attrsearch/?bpa=ebpi&q=<url-encoded JSON>` | Search by type/date/number/name/status | `63-ФЗ` + `19960613` → exactly УК РФ |
| `GET card/?bpa=ebpi&t={"hash":"<dochash>"}` | Act card: title, adoption, publications, status | ✅ |
| `GET cardfull/?bpa=ebpi&t=<dochash>` | Extended card | not exercised |
| `GET redactions/?bpa=ebpi&t={"hash":"<dochash>","ttl":4}` | All editions: `redid`, `reddate`, `redstatus` (`актуальная`/`недействующая`/`не вступившая`), `actual`, `redofficial` | УК РФ: 65 editions, 09.07.2022 → 01.03.2027 (future) |
| `GET redtext?bpa=ebpi&t=<redid>&ttl=0` | Full HTML of one edition, `{"redtext": "<html>", "error": null}` | whole УК РФ: 2.4 MB in 0.6 s |
| `GET glossary/?bpa=ebpi&t=<attrId>&f=1` | Dictionaries (types, statuses) | params not yet right (returned an error) |

Search query format (from `buildSearchString()` in `list.js`). It's a JSON array of filters:

```text
{"AttrId":6,  "AttrMode":0, "Words":["63-ФЗ"]}                         number (mode 8 = prefix; "42..57" range; comma = list)
{"AttrId":5,  "AttrMode":0, "DateFrom":"19960613","DateTo":"19960613"} signing date (YYYYMMDD)
{"AttrId":7,  "AttrMode":9, "Words":["+гражданский","+кодекс"]}       title words (mode 1 for quoted phrase)
{"AttrId":4,  "AttrMode":1, "IDParams":[{"Id":<kind>,"Param":0}]}     act type
{"AttrId":14, "AttrMode":1, "IDParams":[{"Id":<state>,"Param":0}]}    status
{"AttrId":999,"AttrMode":<page>, "Words":[<limit>,"-date","20220701",0,1]}  sort/paging (required)
```

A search result item contains `docid`, `dochash` (a stable act key), `docnames`, `docpassing`
(e.g. "Кодекс Российской Федерации от 13.06.1996 № 63-ФЗ"), `docstate`, `publications`,
`docpass0date`, `docpass0number`. Title-word search took about 4 s, and number+date search was
fast.

How the edition HTML is structured:
- Structural headings and article headings are `<p class="H">` (e.g. `ГЛАВА 16. …`,
  `Статья 105. Убийство`). The top-level part/section are `<p class="T">`.
- Every paragraph has a stable `id="pNNN"`. Amendment annotations appear inline, e.g.
  "(В редакции Федерального закона от 27.12.2009 № 377-ФЗ)".
- The HTML starts with Word-export boilerplate (`<xml><w:WordDocument>…`), which must be
  ignored.

Known limitations: the API is undocumented and may change (needs a smoke test); there's no TLS;
edition history only starts at 01.07.2022 (`ACTUAL_START_DATE`); the frontend sets
`RESTRICT_VID=1`, so some act types are hidden by default (to investigate); it has no full-text
search inside acts; the `ebpi` base covers federal law only; and `cardfull`/`glossary` parameters
haven't been verified yet.

### A.2 Official publication API (`publication.pravo.gov.ru`): for later features

This API is documented at `/help`. Base: `http://publication.pravo.gov.ru/api/`. It has
`GET /api/Documents` (filters: `Name`, `DocumentText` full-text search, `Number`,
`SignatoryAuthorityId`, `Block`, `PublishDateFrom/To`, `DocumentDateFrom/To`; `PageSize` ∈
{10, 30, 100, 200}), plus `/api/PublicBlocks`, `/api/SignatoryAuthorities` and
`/api/DocumentTypes`. The PDF is at `/file/pdf?eoNumber=<eoNumber>` and the HTML card at
`/document/<eoNumber>`.

Gotchas:
- The act-type filter is `DocumentTypes`, not `DocumentTypeId` as the docs say.
- Dates must be `ДД.ММ.ГГГГ`; ISO dates are silently ignored.
- Name search is literal, with no morphology.
- It times out under parallel bursts (9 of 12 parallel requests failed), so requests must be
  sequential.

The block `court` holds **Constitutional Court rulings** (898 documents, latest 25.11.2026
№ 68-П; `SignatoryAuthorityId=72b9c96e-9091-4b4e-b5eb-113a8432d2cd`). The Supreme Court has only 11
documents there, and no Plenum resolutions. The portal's open-data CSVs are only a register of
issuing bodies, not texts, so they're not useful.

### A.3 Prior art (checked 2026-11-29)

| Project | Relevance |
|---|---|
| `ChronoVault/pravo-mcp` (MIT, Python) | Live MCP for the **publication** API only (PDF links, no consolidated text). Reference code for A.2 |
| `@ansvar/russian-law-mcp` (`shodenis/Russian-Law-MCP`, Apache-2.0) | **Interface model** (`get_provision`, `validate_citation`, `check_currency`). Data is a stale snapshot (ingested 2026-02-25, partly RusLawOD), so it's unusable as a source |
| `Totopolis/laws` (BSD-2) | Offline semantic search over a snapshot (12.10.2026). Idea only |
| `lexifina/russia-law` | Derived git history of editions, updated daily. Possible non-official fallback for pre-2022 point-in-time texts |
| `vadimpokrov396-ship-it/ruslaw-public` (MIT) | Another client of the A.1 API. Confirms the API is in use elsewhere |
| `novev9/pravida-mcp` (hosted, OAuth) | Third-party MCP with Plenum resolutions and case law. Candidate opt-in, non-official source for the case-law feature |
| CourtListener MCP, Lex UK, legal-text-mcp-de, eurlex-mcp-server | Design pattern: search → stable ID → exact text → verify, with provenance on every response |

### A.4 Reachability (2026-11-29)

| Source | Hermes box (DE) | `bsdbrg2in` (RU) |
|---|---|---|
| A.1 consolidated-text API | ✅ 0.36 s | ✅ 0.17 s |
| A.2 publication API | ✅ 0.27 s | ✅ 0.04 s |
| `pravo.gov.ru/proxy/ips` (old IPS) | ❌ timeout | ❌ timeout |
| `ksrf.ru`, `sozd.duma.gov.ru`, `api.duma.gov.ru` | ❌ | ❌ TCP connect fails |
| `vsrf.ru` | ❌ | ⚠️ about 20% of connections succeed |
| `bsr.sudrf.ru` (ГАС «Правосудие») / `sudrf.ru` | ❌ / 403 | ❌ / 403 |
| `kad.arbitr.ru`, `sudact.ru` | ✅ | ✅ (internal APIs not probed) |

The 95.173.x.x government network (ksrf, vsrf, sozd, kremlin.ru, government.ru) drops
connections from both boxes, including the Russian one. It appears to filter hosting IP ranges
rather than countries. The case-law feature will need either another provider or a non-official
source.
