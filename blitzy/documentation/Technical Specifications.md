# Technical Specification

# 1. Introduction

## 1.1 Executive Summary


Simple_JS_2 is a single-file Node.js HTTP service. The entire program is `helloworld.js`: one 142-byte CommonJS line that creates an HTTP server, binds TCP port 3000 on all interfaces, and answers every request it receives with the constant 14-byte body `Hello, World!` followed by a newline. The repository contains no manifest, no dependency, no test suite, no configuration file and no build step — the only module loaded is Node's built-in `http`, so there is nothing to install and nothing to compile.

**Core business problem.** The system solves the smallest problem a networked program can be asked to solve: prove that a runtime, a port and a network path work, deterministically and without side effects. Because the handler never reads the request — not the method, the URL, the headers or the body — it cannot fail on malformed input, cannot vary its answer, and cannot leak data it does not hold. Every probe of the service proves reachability and nothing else, which is precisely what a smoke test, a readiness gate or an interpolated deployment template needs.

**Verified behaviour at a glance.**

| Property | Observed value | Evidence |
|---|---|---|
| Response | `HTTP/1.1 200 OK`, `Content-Length: 14` | Every path and method exercised |
| Body | `Hello, World!` plus one newline (14 bytes) | Byte-level inspection of the response |
| Listener | TCP port 3000, all interfaces, hardcoded literal | Kernel socket table, non-loopback request |
| Startup | One 41-byte stdout line, no stderr, no files written | Run of `node helloworld.js` |
| Shutdown | `SIGTERM` exit 143, `SIGINT` exit 130, port released | Lifecycle probe |
| Dependencies | Zero third-party; Node built-in `http` only | Repository tree |

**Key stakeholders and users.**

| Stakeholder | Interest in the system |
|---|---|
| Repository owner / maintainer | Sole decision-maker on scope; owns the port, the response text and publication of the documentation set |
| Developers onboarding | Read `README.md` (project name, "Install: none", `node helloworld.js`) and the handler comment; run the service in one command |
| HTTP clients, browsers, health probes | Consume the static greeting; expect `200` on any path and method |
| Host operator / supervisor | Binds port 3000, supervises a single process per host, retains stdout as the only operational output |
| Documentation readers | Rely on `README.md` and the JSDoc summary line being true of the bytes |

**Value proposition.** The deliverable's value is exactness rather than capability. A reader can learn the whole system from one file and five README lines; an operator can start it with one command that needs no configuration; a client receives the same 14 bytes every time, identically across restarts. The repository's own project documentation states the intended value in the same terms: "a repository that explains itself in the five lines a reader will read," delivered as a documentation-only change that left the executable statement byte-for-byte identical to its pre-change form.

**Expected business impact.** Low and deliberately bounded. The service is production-ready for its stated purpose — a deterministic, dependency-free greeting endpoint that boots without configuration, answers every request identically and shuts down cleanly — and is explicitly not ready for multi-instance hosting, path-based health monitoring, clients that require a declared `Content-Type`, or any context that needs automated regression protection. Each of those gaps is a property of the program as committed, not of the documentation work, and each remedy would change the program, which the recorded scope forbids.


## 1.2 System Overview


The system has no internal structure to survey: one source file, one runtime module, one socket, one constant response. What follows therefore describes the context the program sits in, the components its single statement composes, and the criteria by which its delivery was judged.

### 1.2.1 Project Context

**Business context and market positioning.** Simple_JS_2 is a reference-grade service rather than a product with a market. Its commit history states the intent plainly — "Add a simple HTTP server that responds with 'Hello, World!'" — and the code realises it with no abstraction between the request and the reply. The project's positioning follows from that shape: it is the smallest runnable Node.js HTTP service that a repository can hold, and therefore the natural fixture for smoke tests, readiness gates, runtime-version probes, port-binding checks and deployment templates that must prove a network path without depending on application logic.

The property that makes it fit that role is the strictness of the handler. `helloworld.js:1` passes an anonymous inline arrow to `http.createServer` that calls `res.end('Hello, World!\n')` without touching `req` at all. Method, URL, query string, headers and body are never read, so no input can change the outcome, and no data can be disclosed because none is held. This was confirmed across eight paths (`/`, `/a`, `/a/b/c`, `/q?x=1`, `//double`, `/trailing/`, `/favicon.ico`, `/does/not/exist/deeply`) and seven methods (GET, POST, PUT, DELETE, OPTIONS, PATCH, HEAD), every one returning status 200 with the same 14 bytes — HEAD returning none, as HTTP itself requires.

**Current system limitations.** No predecessor system is being replaced or upgraded. The repository's history begins at the commit that introduced the server, and every later commit on every branch is documentation: a handler comment, a `README.md`, and project documentation. There is no legacy schema, no migration, no deprecation path and no coexistence requirement. The limitations that do exist are intrinsic to the program as written, and the project's own documentation records them as accepted rather than pending:

| Limitation | Observable consequence |
|---|---|
| No `Content-Type` header is sent | Clients that require a declared type receive none; browsers infer `text/plain` and fall back to windows-1252 |
| Port 3000 is a literal in the source | One instance per host; a second start exits 1 with an unhandled `EADDRINUSE` trace; `PORT` is ignored |
| The startup banner is the only output | No request trail and no error log; a failure after boot leaves no trace in the program's own output |
| No routing, authentication or TLS | Every path answers 200, so path-based health monitoring carries no signal; any client that reaches the port reads the greeting |

**Integration with the enterprise landscape.** The program integrates with nothing inside the repository and reads no configuration: a probe with `PORT=4000` set still bound port 3000 and left 4000 refusing connections, which confirms no environment variable reaches the listener. There is no database, broker, cache, queue, external API, credential or secret anywhere in the tree. The single integration surface is the wire protocol — plain HTTP over TCP port 3000 — and the single observability surface is the one-line banner on stdout. Any integration that exists is the consumer's: a client, a browser, a supervisor or a host-level proxy sitting in front of the port.

### 1.2.2 High-Level Description

**Primary system capabilities.**

| Capability | What the program does |
|---|---|
| Accept connections | Binds TCP port 3000 on all interfaces when started with `node helloworld.js` |
| Answer any request | Replies 200 with `Hello, World!` plus a newline to every path, method, query string and body |
| Announce readiness | Prints exactly one line to stdout, `Server running at http://127.0.0.1:3000/`, after the port is bound |
| Run without setup | Loads only the Node built-in `http` module; no install, manifest, compile or configure step |
| Shut down cleanly | Terminates on `SIGTERM` with exit 143 and on `SIGINT` with exit 130, releasing the port |

**Major system components.**

| Component | Location | Role |
|---|---|---|
| Program file | `helloworld.js` (142 bytes, one line) | The whole application: one CommonJS expression statement, no exports, pure side effect |
| Request listener | Inline anonymous arrow inside `createServer` | The sole request handler; writes the constant body and ignores the request |
| Startup callback | Inline anonymous arrow passed to `listen` | Fires once on successful bind; prints the readiness banner |
| Built-in module | Node `http` (no package version applies) | Provides `createServer` and the server's `listen`; the only dependency |
| Entry documents | `README.md`; JSDoc summary line at `helloworld.js:1` | Present on the documentation branches, absent from the default branch `main` |

**Core technical approach.** The program is a single expression evaluated for its side effect. `require('http')` loads the built-in module synchronously, `createServer` attaches the inline listener, and `listen(3000, callback)` binds the port without a host argument, so Node's default wildcard binding applies. Nothing is assigned to `module.exports`, no variable, constant, class or type is declared, and no route, middleware, logger or error handler exists. Once the port is bound the process is purely event-loop driven: each accepted connection runs the same arrow function and ends with the same `res.end` call. The response carries Node's default headers — `Date`, `Connection`, `Keep-Alive`, `Content-Length: 14` — and no `Content-Type`.

```mermaid
flowchart TD
    Client["HTTP client, browser or probe"]
    Port["TCP port 3000 on all interfaces"]
    subgraph Program["Node.js process running helloworld.js"]
        Entry["Single expression statement<br/>require http, createServer, listen 3000"]
        Listener["Anonymous inline request listener<br/>res.end of the constant greeting"]
        Banner["Startup callback<br/>console.log readiness banner"]
        BindCheck{"Port 3000 already bound?"}
        Serving["Listening; every request answered identically"]
        Crash["Unhandled EADDRINUSE trace, exit 1"]
        Entry --> Listener
        Entry --> Banner
        Entry --> BindCheck
        BindCheck -->|"no"| Serving
        BindCheck -->|"yes"| Crash
    end
    Client -->|"any method, any path, any body"| Port
    Port --> Entry
    Listener -->|"200 OK, Content-Length 14, body Hello, World! plus LF"| Client
```

**Data flow.** There is no data flow in the application sense — no store, no transformation, no state between requests. The only payload is the string literal inside the `res.end` call, written identically on every invocation, which is why restart identity and cross-request identity hold by construction rather than by test. Ten concurrent requests were served with the same 14 bytes each, and the port was reachable on a non-loopback host address as well as loopback, consistent with the wildcard bind recorded in the kernel's socket table.

### 1.2.3 Success Criteria

**Measurable objectives.** Each criterion below was verified against a running instance in Node v22.23.5 and is re-runnable with standard tooling.

| Objective | Target | Observed |
|---|---|---|
| Correct status on every request | 200 for every path and method | 200 across 8 paths and 7 methods |
| Invariant response body | 14 bytes, `Hello, World!` plus LF | Byte-identical on every request, path, method and restart |
| Start with one documented command | `node helloworld.js` binds and prints the banner | One 41-byte stdout line; 2 seconds to serving; no stderr, no files written |
| Zero dependency footprint | No manifest, lockfile or `node_modules` | Only Node built-in `http`; `node --check` is the whole build |
| Clean lifecycle | Signal exit releases the port | `SIGTERM` 143, `SIGINT` 130, port free immediately after |
| Documentation conformance | Entry documents match the code they describe | Five-line, 117-byte `README.md`; one-line handler comment; program byte-identical to its pre-documentation form |

**Critical success factors.** Three conditions decide whether the system meets its purpose:

1. **Determinism of the reply.** The body is a string literal in the handler; nothing in the request or the environment can reach it. Any change that makes the response input-dependent would invalidate the service's one strong property.
2. **Absence of configuration.** No environment variable, flag or file is read, so behaviour is identical on every host that provides Node and a free port 3000. Adding a configuration surface would trade that predictability for flexibility the system does not need.
3. **Truthfulness of the documentation.** `README.md` and the handler comment are the only explanations of the system a reader meets, and both were verified to be true of the bytes they describe. The one recorded imprecision is that the comment says "plain-text body" while the response declares no `Content-Type` — a gap the project documentation accepts as cosmetic, since the body is a constant.

**Key performance indicators.** The program emits no metrics, counters or request logs — the banner is its only output — so every KPI below is measured externally, by probe, and every one is a binary property rather than a rate:

| KPI | Measurement method | Passing value |
|---|---|---|
| Reply correctness | Status and body size for an arbitrary path | `status=200 bytes=14` |
| Startup success | First line on stdout within a bounded wait | `Server running at http://127.0.0.1:3000/` |
| Response-time stability under concurrency | Ten parallel requests | Ten identical 200/14-byte responses |
| Shutdown correctness | Signal-induced exit code and port re-probe | 143 on `SIGTERM`; port refuses connections afterwards |
| Dependency and scope drift | Count of tracked paths and declared dependencies | One code file; zero dependencies; no manifest, test, CI or config file |

Throughput, latency percentiles and error rates are deliberately absent: the program has no instrumentation, no request logging and no failure mode that would produce an error response, so no such indicator can be observed from it. The project's own production-readiness statement draws the same boundary — the service is ready as a deterministic, dependency-free greeting endpoint and is not ready for multi-instance hosting, path-based health monitoring, clients requiring a declared content type, or contexts needing automated regression protection.


## 1.3 Scope


The scope of this system is unusually easy to state exactly, because the program is one line and the recorded specification fixed both the file contents and the set of artefacts the repository may contain. Two boundaries matter: what the running program does, and what the repository is permitted to hold.

### 1.3.1 In-Scope

#### 1.3.1.1 Core Features and Functionalities

| Must-have capability | Established by |
|---|---|
| Bind TCP port 3000 on all interfaces at startup, with no host argument | `helloworld.js:1`, `listen(3000, ...)` |
| Answer every request with status 200 and the 14-byte constant body | Inline listener calling `res.end('Hello, World!\n')` |
| Ignore method, path, query string, headers and body | The listener never references `req` |
| Emit one readiness line to stdout after a successful bind | `console.log('Server running at http://127.0.0.1:3000/')` |
| Run with no install, manifest, build or configuration step | Only the Node built-in `http` module is loaded |
| Shut down on signal with the port released | Default Node signal handling: exit 143 on `SIGTERM`, 130 on `SIGINT` |
| Document the project in five README lines and one handler comment | `README.md`; JSDoc line above the handler on the documentation branches |

**Primary user workflows.** Four workflows exhaust the system's usable surface:

1. **Start and verify.** Run `node helloworld.js`, wait for the banner, then issue any HTTP request to port 3000 and read `Hello, World!`. This is the workflow the README documents and the only start path the project's validation used.
2. **Consume the greeting.** A client, browser or probe requests any path with any method and treats a 200 with a 14-byte body as proof that the process is listening and the network path is open.
3. **Stop and release.** The operator signals the process by its own pid; the process exits and the port becomes free again, confirmed by a refused connection.
4. **Read the entry documents.** A reader learns the project name, the absence of an install step and the run command from `README.md`, and reads one sentence about the handler at `helloworld.js:1`.

**Essential integrations.** Exactly one integration exists and it is at the wire level: plain HTTP over TCP port 3000. There is no database, message broker, cache, queue, identity provider, object store or third-party API — not as an unused dependency, but as an absence of any manifest or import that could name one. Nothing is called outbound; the only outbound artefact is the banner string, which names `127.0.0.1` as text rather than probing it.

**Key technical requirements.**

| Requirement | Detail |
|---|---|
| Runtime | A Node.js runtime on `PATH`; verified on v22.23.5. No version is pinned in the tree and none is stated in `README.md` |
| Module system | CommonJS, with a single synchronous `require('http')` and no project-internal imports or exports |
| Network | TCP port 3000 free on the host; the port is a literal, so one instance per host is the practical limit |
| Host state | No writable directory, no data directory, no environment variable and no secret is required |
| Static gate | `node --check helloworld.js` passes; it is the repository's only automated check |

#### 1.3.1.2 Implementation Boundaries

**System boundary.** The system is one OS process and one listening socket. Inside the boundary: the single expression statement in `helloworld.js`, its two inline callbacks, and the Node built-in `http` module. Outside: everything else, including the HTTP clients, the host's network stack, any supervisor, and any proxy that may front the port. The stdout banner is the only channel from the process to its operator, and the HTTP response is the only channel to its consumers. The program writes no file, opens no second socket, and starts no child process.

**User groups covered.** Covered: developers running the service locally, operators hosting a single instance, and automated consumers — health probes, smoke-test fixtures, deployment templates — that need a deterministic 200. Covered only as readers: documentation consumers who meet the five README lines and the handler comment. Not covered as user groups: end users with identities, tenants, roles or preferences, since the program has no notion of a caller and no state to attribute.

**Geographic and market coverage.** No geographic behaviour exists. The service is ASCII, unlocalised and identical on every host, with no locale, timezone, currency or regional branch in the code. Its market coverage is the reachability of port 3000: loopback and any interface a host exposes, verified here on both loopback and a non-loopback host address. IPv6 loopback (`[::1]`) was not exercised in the validation environment, though the listener is recorded against the IPv6 wildcard address in the kernel socket table, consistent with Node's default dual-stack bind.

**Data domains included.** None. The only payload is the string literal inside the handler, and the program persists nothing, caches nothing, reads nothing from disk and holds no personal, financial, health or credential data. For a data-governance review the system is empty by construction: there is no store to classify, no retention rule to set and no data flow to map.

### 1.3.2 Out-of-Scope

The repository's recorded scope forbids introducing a manifest, lockfile, dependency, test, configuration or CI file, and forbids changing the program. The exclusions below are therefore both absent from the code and outside the work that was authorised.

**Explicitly excluded features and capabilities.**

| Excluded capability | Consequence today |
|---|---|
| Package manifest, lockfile, `node_modules`, dependency management | `npm start` fails because no `package.json` exists; `node helloworld.js` is the only documented start path |
| Routing, static file serving, 404 handling, `favicon.ico` handling | Every path returns the greeting at 200, including `/does/not/exist/deeply` |
| `Content-Type` declaration and content negotiation | Responses carry `Date`, `Connection`, `Keep-Alive` and `Content-Length` only |
| Configuration of port or host via environment, flag or file | `PORT=4000` is ignored; the listener stays on 3000 |
| TLS, authentication, authorisation, rate limiting, CORS | The port is plaintext HTTP, bound on all interfaces, open to any client that can reach it |
| Request logging, metrics, tracing, error logging | The banner is the only line ever written; nothing records a request and no log of any kind exists |
| Request parsing, input validation, middleware | `req` is never read; POST bodies are discarded |
| Error handling for a taken port | A second instance exits 1 with an unhandled `EADDRINUSE` trace instead of a readable message |
| Automated tests, test runner, linting, CI pipeline | `node --check` is the only gate; nothing guards a future edit |
| User interface, HTML, CSS or client-side assets | The response is raw text, rendered by browsers as preformatted plain text |
| Localisation, timeouts, retries, back-pressure policy | No locale handling, no configurable timeout, no retry or queueing behaviour |

**Future phase considerations.** The project's own documentation records the candidate follow-on work, in the priority it assigned:

| Candidate phase | Priority | Nature |
|---|---|---|
| Merge the documentation set to the default branch and confirm the five-line README renders on the landing view | Medium | Publishing — the only work the recorded scope left outstanding |
| Add a smoke-test gate running the syntax check plus the documented start-and-request assertions | Medium | Regression protection; would add test files today absent from the tree |
| Make the handler comment precise — declare a content type and quote the body's exact bytes | Low | Requires touching the program, which the recorded scope forbids |
| Make the listen port configurable and replace the unhandled startup error | Low | Requires touching the program; also opens multi-instance hosting |
| State the required Node runtime in the README | Low | Documentation-only, but outside the fixed five-line README text |

**Integration points not covered.** No outbound HTTP, DNS or webhook call is made. No database, broker, cache, queue or object store is contacted. No identity provider, SSO or secret manager participates. No log, metric or trace collector is fed, beyond whatever captures the process's stdout. No TLS-terminating proxy is shipped with the project, so any HTTPS front door belongs to the hosting environment rather than to the system. IPv6 loopback was not verified, and no external system was exercised at all, because the program has none to drive.

**Unsupported use cases.** The following are outside the system's competence and would fail or mislead if attempted:

| Unsupported use case | Why it fails |
|---|---|
| Serving dynamic, per-request or per-user content | The response is a compile-time constant; the handler ignores the request entirely |
| Multi-instance or multi-replica hosting on one host | Port 3000 is a literal; a second instance exits 1 with `EADDRINUSE` |
| Path-based health or readiness semantics | Every path returns 200 with the same body, so a path probe distinguishes nothing |
| Clients that require a declared content type, or strict UTF-8 decoding | No `Content-Type` is sent; browsers fall back to windows-1252 |
| Authenticated, multi-tenant or audited operation | No identity, no session, no access log and no retention surface exists |
| Sustained load or capacity planning | There is no instrumentation and no load profile; the only measured evidence is ten concurrent requests answered identically |


## 1.4 References


- `helloworld.js` - the entire application: one 142-byte CommonJS statement that creates the HTTP server, binds port 3000, ends every response with `Hello, World!` plus a newline, and logs the readiness banner. Source of the component list, technical approach, and every behavioural claim in this section.
- `README.md` - five lines and 117 bytes on the documentation branches (`origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, `origin/jr_br-16nov_1`): project name `Simple_JS_2`, the statement that nothing needs installing, and the run command `node helloworld.js`. Source of the documented start path and the no-install/no-manifest claim.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` - in-repository project documentation on the same branches: recorded scope and forbidden artefacts, the accepted gaps (no `Content-Type`, hardcoded port, banner-only logging, no regression protection), the risk register, the candidate follow-on phases, and the verified Node version v22.23.5.
- `helloworld.js` (documented variant on the documentation branches) - the 242-byte form whose only difference from the default branch's 142-byte script is the one-line JSDoc handler comment; establishes the documentation deliverable and the byte-for-byte preservation of the program.
- `` (repository root folder) - flat tree holding exactly one file, `helloworld.js`, with no manifest, lockfile, dependency, test, configuration, CI or asset directory.
- `.git/` - branch, ref and commit record establishing the history: `7cfcaae` (original server), `c1ce18e` (handler comment), `29dfc01` (`README.md`), `5937dc2` (project documentation), `eccc3a9` (merge), and the branches `main`, `jr_br_22dec`, `jr_br-16nov_1`, `blitzy-380feb27-8694-4752-8839-b884419c6960`.


# 2. Product Requirements

## 2.1 Feature Catalog

The catalog below decomposes the system into six discrete capabilities. Every entry is a property of the code in `helloworld.js` (142 bytes, one CommonJS statement) or of the entry documents that accompany it (`README.md`, and the JSDoc line in the 242-byte documented variant of the same program); nothing is proposed that the repository does not already implement or record as outstanding work. The program is one expression statement, so the six features are facets of a single statement rather than separable modules — the split is analytical, made so each capability can be assigned its own testable requirements.

### 2.1.1 Feature Inventory and Conventions

| Feature ID | Feature Name | Category | Priority | Status |
|---|---|---|---|---|
| F-001 | HTTP Listener on TCP Port 3000 | Networking / Server Runtime | Critical | Completed |
| F-002 | Invariant Static Greeting Response | HTTP Response Handling | Critical | Completed |
| F-003 | Startup Readiness Announcement | Observability / Operations | High | Completed |
| F-004 | Zero-Dependency Single-File Operation | Packaging and Deployment | High | Completed |
| F-005 | Signal-Driven Shutdown and Port Release | Process Lifecycle | Medium | Completed |
| F-006 | Self-Documenting Entry Documents | Documentation | Low | Completed |

**Identifier conventions.** Feature identifiers use `F-` plus three digits. Requirement identifiers extend the feature identifier: `F-001-RQ-001`. Requirement priorities use MoSCoW values (Must-Have, Should-Have, Could-Have); feature priorities use the four-level scale in the table above. Status reflects the state of the code at commit `7cfcaae` on `main` and of the documentation commits `c1ce18e` and `29dfc01` on the two documentation refs; all six capabilities are present and verified, and the single outstanding item is the merge of F-006's documents to the default branch, traced in section 2.5.

**Priority rationale.** F-001 and F-002 are Critical because the program has no behaviour without them: without the listener nothing connects, and without the response the listener returns nothing. F-003 and F-004 are High because they are the two properties the documented start path depends on — one banner to wait for, and one command with nothing to install. F-005 is Medium because clean shutdown is inherited from Node's own signal handling rather than written in the program, and F-006 is Low because the documentation explains the service without altering it.

### 2.1.2 F-001 — HTTP Listener on TCP Port 3000

| Attribute | Value |
|---|---|
| Feature ID | F-001 |
| Feature Name | HTTP Listener on TCP Port 3000 |
| Category | Networking / Server Runtime |
| Priority / Status | Critical / Completed |
| Primary evidence | `helloworld.js:1` — `...createServer(...).listen(3000, ...)` |

**Overview.** Executing `node helloworld.js` evaluates a single expression: `require('http')` loads Node's built-in HTTP module, `createServer` attaches the inline request listener, and `listen(3000, callback)` binds TCP port 3000. No host argument is supplied, so Node's default wildcard binding applies; the kernel socket table shows the listener on the IPv6 wildcard `::`:3000, which serves IPv4 clients through dual-stack. The process then becomes purely event-loop driven, accepting every incoming connection on that one port.

**Business value.** The listener is the system's entire market position: it is the smallest runnable Node.js HTTP service a repository can hold, and therefore the natural fixture for smoke tests, readiness gates, runtime-version probes, port-binding checks and deployment templates that must prove a network path without application logic. The one-port, one-instance contract is what makes that role predictable.

**User benefits.** A developer starts the service with one command and no arguments. A client, browser or health probe needs only `http://127.0.0.1:3000/` — no path, header or credential — and reaches a listener that cannot refuse it. An operator knows the port in advance because it is fixed.

**Technical context.** The bind is verified on the loopback address and on a non-loopback host address (`100.64.48.58:3000` answered `200` with 14 bytes), and the kernel reports a single listening socket for the process. Because the port is a literal, a second instance on the same host exits `1` with an unhandled `EADDRINUSE` trace while the first keeps serving; `PORT=4000` set in the environment is ignored and the listener stays on 3000.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-004 (the program must load and run with no install step) |
| System dependencies | Node.js runtime on `PATH` (verified v22.23.5); built-in `http` module; TCP port 3000 free on the host |
| External dependencies | None — no package, service, credential or configuration file participates |
| Integration requirements | The host or a fronting proxy must be able to route clients to TCP 3000; no TLS terminator ships with the project |

### 2.1.3 F-002 — Invariant Static Greeting Response

| Attribute | Value |
|---|---|
| Feature ID | F-002 |
| Feature Name | Invariant Static Greeting Response |
| Category | HTTP Response Handling |
| Priority / Status | Critical / Completed |
| Primary evidence | `helloworld.js:1` — `(req,res)=>res.end('Hello, World!\n')` |

**Overview.** Every request that reaches the listener runs the same anonymous arrow function, which calls `res.end('Hello, World!\n')` without reading `req` in any way. Method, URL, path, query string, headers and body are never inspected, so the outcome is a constant: `HTTP/1.1 200 OK` with a 14-byte body consisting of `Hello,` + space + `World!` + one LF. The response carries Node's default headers — `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` — and no `Content-Type`.

**Business value.** Determinism is the deliverable. Because the handler cannot vary with input, it cannot fail on malformed input, cannot disclose data it does not hold, and cannot drift between restarts. That property is what allows the service to serve as an assertion target: a probe that fails against it has proven a network or process fault rather than an application fault.

**User benefits.** A consumer always receives the same 14 bytes, md5 `bea8252ff4e80f41719ea13cdf007273`, on any path and any method, identically after a restart. Browser rendering requires no client code: the body displays as one line of plain text at any viewport width.

**Technical context.** Verified across eight paths (`/`, `/a`, `/a/b/c`, `/q?x=1`, `//double`, `/trailing/`, `/favicon.ico`, `/does/not/exist/deeply`) and seven methods (GET, POST, PUT, DELETE, OPTIONS, PATCH, HEAD). All answered `200` with 14 bytes except HEAD, which answered `200` with zero bytes because HTTP itself suppresses the body; the POST that carried `x=1&y=2` was answered identically, confirming the request body is discarded. Ten and fifty concurrent requests produced identical 200/14-byte responses.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-001 (an accepted connection is required before a response can be written) |
| System dependencies | Node's `http` server-response object and its default header generation; no other module or service |
| External dependencies | None; the body is a compile-time string literal inside the handler |
| Integration requirements | Clients must accept an untyped, ASCII, constant body; consumers that require a declared content type receive none |

### 2.1.4 F-003 — Startup Readiness Announcement

| Attribute | Value |
|---|---|
| Feature ID | F-003 |
| Feature Name | Startup Readiness Announcement |
| Category | Observability / Operations |
| Priority / Status | High / Completed |
| Primary evidence | `helloworld.js:1` — `listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'))` |

**Overview.** The second inline arrow function is the callback Node invokes once the port is successfully bound. It writes exactly one line to standard output — `Server running at http://127.0.0.1:3000/`, 41 bytes including the newline — and returns. Nothing else in the program writes to stdout or stderr: there is no request log, no error log, no metric and no trace, so this banner is both the readiness signal and the complete observability surface.

**Business value.** The banner converts "the process started" into "the listener is up", which is what a supervisor, a script or a human operator needs before issuing the first request. It is also the only operational artefact the service produces, so retention of the process's stdout outside the program is how any later diagnosis is possible.

**User benefits.** A developer waits for one known line instead of sleeping. An operator or orchestration wrapper can gate on the same string. A reader of the repository learns the URL the service listens on from the banner text itself.

**Technical context.** Startup to first successful request was measured at 28–46 ms over five runs, so the banner appears almost immediately. On a bind failure the banner never appears: a second instance printed 0 bytes to stdout and a 26-line `EADDRINUSE` trace to stderr before exiting `1`. The banner names `127.0.0.1` as text only — the listener itself is bound to all interfaces — and nothing in the program probes that address.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-001 (the callback fires only after a successful bind) |
| System dependencies | Node's `console.log` and the process's stdout stream; whatever captures stdout on the host |
| External dependencies | None; the host's supervisor or log retention, if any, is external to the system |
| Integration requirements | A supervisor must retain stdout if the banner is to survive the process |

### 2.1.5 F-004 — Zero-Dependency Single-File Operation

| Attribute | Value |
|---|---|
| Feature ID | F-004 |
| Feature Name | Zero-Dependency Single-File Operation |
| Category | Packaging and Deployment |
| Priority / Status | High / Completed |
| Primary evidence | Repository tree (one tracked code file); `require('http')`; `README.md` "Install: none" |

**Overview.** The repository contains one code file and no manifest, lockfile, `node_modules`, build script, test runner or CI configuration. The only module loaded is Node's built-in `http`, resolved synchronously by `require('http')`. There is consequently nothing to install, nothing to compile and nothing to configure: `node helloworld.js` is the whole start path, `node --check helloworld.js` is the whole build gate, and the program reads no environment variable and no file.

**Business value.** The absence of a supply chain is the feature. There is no dependency to audit, patch, license-review or vendor, no install step to fail, and no version resolution to drift — which is exactly what makes the service usable as a portable fixture inside any environment that has a Node runtime.

**User benefits.** A developer clones and runs in one command; onboarding costs one file read plus the five README lines. An operator needs no writable directory, data directory, secret or configuration mount. A reviewer can audit the entire codebase in one screen.

**Technical context.** `npm start` fails with `ENOENT … package.json` by design; the documentation states the no-manifest fact explicitly rather than leaving the failure to be discovered. No runtime version is pinned anywhere in the tree and none is stated in `README.md` — v22.23.5 is the version recorded as verified. The single-file property is a constraint on every future change: the project's recorded scope forbids adding a manifest, lockfile, dependency, test or configuration file.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | None — this feature is the precondition for every other feature |
| System dependencies | A Node.js runtime on `PATH`; CommonJS module resolution; the built-in `http` module |
| External dependencies | None declared anywhere in the tree |
| Integration requirements | The consuming environment must supply Node and must not require a package-manager entry point |

### 2.1.6 F-005 — Signal-Driven Shutdown and Port Release

| Attribute | Value |
|---|---|
| Feature ID | F-005 |
| Feature Name | Signal-Driven Shutdown and Port Release |
| Category | Process Lifecycle |
| Priority / Status | Medium / Completed |
| Primary evidence | Runtime behaviour of `helloworld.js`; no signal handler exists in the source |

**Overview.** The program installs no signal handler and no shutdown hook, so Node's default handling applies: `SIGTERM` terminates the process with exit status `143` and `SIGINT` with exit status `130`. In both cases the listening socket is closed by the runtime and the port becomes free, so a subsequent start succeeds and an in-flight request to the closed port fails to connect.

**Business value.** The lifecycle contract a host actually depends on — signal in, process out, port reclaimed — holds without any code, which keeps the program at one line and lets any supervisor manage it with its default stop semantics. Restartability is preserved because the port is released deterministically rather than lingering.

**User benefits.** `kill -TERM <pid>` then `wait <pid>` is a complete, documented stop procedure with a predictable exit status. No orphan process and no half-open socket survives a normal stop, so a restart loop needs no workaround.

**Technical context.** Verified: `SIGTERM` produced exit `143` and an immediate connection refusal on port 3000; `SIGINT` produced exit `130`. Because there is no drain phase, a request in flight at the moment of the signal is terminated with the process rather than completed — acceptable here, since no request has side effects. There is no graceful-shutdown message and no shutdown log line; the banner remains the last output the process ever writes.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-001 (there is a socket to release only if the listener bound successfully) |
| System dependencies | Node's default signal handling and the OS process/socket layer; a supervisor to deliver the signal |
| External dependencies | None |
| Integration requirements | The host must stop the process by its own pid, since stopping by name would affect unrelated Node processes |

### 2.1.7 F-006 — Self-Documenting Entry Documents

| Attribute | Value |
|---|---|
| Feature ID | F-006 |
| Feature Name | Self-Documenting Entry Documents |
| Category | Documentation |
| Priority / Status | Low / Completed |
| Primary evidence | `README.md` (117 bytes) and the JSDoc line in the documented `helloworld.js` variant (242 bytes) |

**Overview.** Two documents explain the system to a reader who meets it cold. `README.md` states the project name `Simple_JS_2`, the fact that nothing needs installing because there is no dependency and no manifest, and the run command `node helloworld.js`. A single tag-free JSDoc line above the request handler — `/** HTTP request handler that replies to every request with the plain-text body 'Hello, World!'. */` — states what the handler does. In the documented variant the executable statement below the comment is byte-for-byte identical to the 142-byte original, so the documentation changes nothing observable.

**Business value.** The recorded objective of the delivery was "a repository that explains itself in the five lines a reader will read". A reader reaches a working service without reading source, asking a maintainer or consulting external documentation, which is the entire onboarding cost of the project.

**User benefits.** A new developer learns the name, the no-install fact, the run command and the handler's behaviour from two files. A reviewer can compare the documented claims against the bytes and find them true.

**Technical context.** The documents live on the two documentation refs (`origin/jr_br-16nov_1` at `eccc3a9`, `origin/blitzy-380feb27-8694-4752-8839-b884419c6960` at `5937dc2`); the default branch `main` at `7cfcaae` still holds only the 142-byte program, so publishing the documents — merging them and confirming the README renders — is the one requirement of this delivery that remains open. Two accepted imprecisions are recorded against the comment: it says "plain-text body" while no `Content-Type` is sent, and it quotes `'Hello, World!'` while the handler writes 14 bytes ending in a newline. Because the JSDoc block sits above an expression statement whose handler is an inline anonymous arrow, JSDoc tooling attaches it to no declarable symbol; it documents the handler for readers only.

**Dependencies.**

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-002 and F-004 (the documents describe the handler's behaviour and the no-install property) |
| System dependencies | A Markdown host to render `README.md`; none ships with the repository, so its rendering has not been exercised |
| External dependencies | None; no link, badge, image or diagram is referenced |
| Integration requirements | A git host that renders the default branch's `README.md` on the landing view |


## 2.2 Functional Requirements

Each capability from section 2.1 is decomposed into individually verifiable requirements below. Every requirement states an observable outcome that a reviewer can reproduce with `node helloworld.js`, `curl` and standard POSIX tools; none depends on internal state, since the program has none. Observed values quoted in acceptance criteria were measured against a running instance on Node v22.23.5.

### 2.2.1 Requirement Conventions

| Convention | Definition |
|---|---|
| Identifier | `F-XXX-RQ-YYY`, where `F-XXX` is the parent feature and `YYY` is sequential within that feature |
| Priority | Must-Have (the feature is meaningless without it), Should-Have (documented and verified, but a named degraded behaviour exists without it), Could-Have (present and preserved, not load-bearing) |
| Complexity | Low (single statement or runtime default), Medium (requires coordinating two or more observable behaviours), High (would require new code, which no requirement here does) |
| Verification | Every requirement is verified by an external probe — request/response inspection, process exit status, stdout capture, `git ls-tree`, or `node --check` — never by reading internal state |

### 2.2.2 F-001 — HTTP Listener on TCP Port 3000

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-001-RQ-001 | Starting the program binds TCP port 3000 before it is treated as ready | `node helloworld.js` yields a listening socket on port 3000 (`/proc/net/tcp6` entry `…:0BB8` in state `0A`) and `curl http://127.0.0.1:3000/` returns `200` | Must-Have / Low |
| F-001-RQ-002 | The listener binds all interfaces because no host argument is passed | A request to the host's non-loopback address (`100.64.48.58:3000` in validation) returns `200` with 14 bytes | Must-Have / Low |
| F-001-RQ-003 | A second instance on the same host fails fast without disturbing the first | Second start exits `1`, writes 0 bytes to stdout and an `EADDRINUSE: address already in use :::3000` trace to stderr; the first instance keeps answering `200` | Should-Have / Low |
| F-001-RQ-004 | The listener serves HTTP/1.1 and HTTP/1.0 clients, holding connections alive where the client permits | HTTP/1.1 request returns `Connection: keep-alive` and `Keep-Alive: timeout=5`; HTTP/1.0 request returns `Connection: close` | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-001-RQ-001 | None; the port `3000` is a literal in the source, and no host, flag or environment variable is read | A bound listening socket on TCP 3000; process enters the event loop and blocks | Listener ready within 50 ms of process start (measured 28–46 ms over five runs); no data written to disk |
| F-001-RQ-002 | A connecting client from any interface the host exposes | One HTTP response per connection, as specified by F-002 | Reachable on loopback and on every host interface; IPv6 loopback was not exercised in the validating environment |
| F-001-RQ-003 | A start attempt while port 3000 is already bound | Exit status `1`; no HTTP response is ever produced by the failed instance | Failure detected at bind time, before any request is served; no retry and no delay |
| F-001-RQ-004 | An HTTP request line and headers, version 1.0 or 1.1 | A response with Node's default connection headers for that version | No per-request state retained between connections |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | Exactly one instance per host, because the port is not configurable | Responsible hosting practice; a second instance fails at bind |
| Data validation | The listener validates no input, since `req` is never read | By construction — no parsing code exists |
| Security requirement | The port is plaintext HTTP with no authentication and no TLS, exposed on all interfaces | Accepted risk; the body is a constant with no data behind it. Network restriction belongs to the host or a fronting proxy |
| Compliance requirement | No credential, secret, personal or regulated data is read, held or transmitted | By construction — the only payload is a string literal |

### 2.2.3 F-002 — Invariant Static Greeting Response

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-002-RQ-001 | Every request returns status `200` regardless of path, query string or method | Eight paths (`/`, `/a`, `/a/b/c`, `/q?x=1`, `//double`, `/trailing/`, `/favicon.ico`, `/does/not/exist/deeply`) each return `200`; no `404`, `405` or `500` is reachable | Must-Have / Low |
| F-002-RQ-002 | The body is the exact 14-byte constant `Hello, World!` plus one LF | Response body is 14 bytes with hexdump `H e l l o , <sp> W o r l d ! \n`; md5 `bea8252ff4e80f41719ea13cdf007273`; `Content-Length: 14` | Must-Have / Low |
| F-002-RQ-003 | The request is never inspected, so its content cannot change the response | `POST` with body `x=1&y=2`, `PUT`, `DELETE`, `OPTIONS`, `PATCH` and arbitrary headers each return the identical 14 bytes | Must-Have / Low |
| F-002-RQ-004 | A `HEAD` request returns `200` with the body suppressed | `curl -I` returns `200 OK` and 0 body bytes; headers are `Date`, `Connection`, `Keep-Alive` only | Must-Have / Low |
| F-002-RQ-005 | The response is identical across restarts and across concurrent clients | Ten and fifty parallel requests return fifty `200`/14-byte responses; bodies are byte-identical across restarts | Must-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-002-RQ-001 | Any request target the client sends | `HTTP/1.1 200 OK` | No branching on input; cost independent of path length or query size |
| F-002-RQ-002 | None — the body is a string literal `'Hello, World!\n'` in the handler | `Content-Length: 14`; body `Hello, World!` + LF | Single `res.end()` call per request; single request completed in 397 µs total, first byte at 369 µs |
| F-002-RQ-003 | Method, URL, headers and body, all ignored | The same 14 bytes, never an error | Request body is not read, so a large body is discarded rather than buffered |
| F-002-RQ-004 | `HEAD` request line | `200 OK`, headers only, no body | 0 body bytes transferred; delimited by connection semantics |
| F-002-RQ-005 | N concurrent connections | N identical `200`/14-byte responses | 50 concurrent requests completed in 21 ms; response is a constant, so there is no cache, store or shared state to contend |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | The greeting text is fixed; any change to it invalidates consumer assertions | Source review — the literal exists once, inside the handler |
| Data validation | No input is validated, and no input can influence output | By construction — `req` is unreferenced |
| Security requirement | No data disclosure is possible because no data is held; no injection sink exists (no `eval`, `exec`, template or filesystem write) | By construction — the handler has one statement and no parameters are consumed |
| Compliance requirement | The body is ASCII, unlocalised and identical for every caller, so no locale, retention or consent obligation attaches | By construction; no `Content-Type` is declared, so consumers must treat the body as plain ASCII |

### 2.2.4 F-003 — Startup Readiness Announcement

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-003-RQ-001 | A successful bind writes exactly one readiness line to stdout | stdout is 41 bytes: `Server running at http://127.0.0.1:3000/` plus LF; no second line appears for the life of the process | Must-Have / Low |
| F-003-RQ-002 | Startup writes nothing to stderr and no file | stderr is 0 bytes and `git status` in the checkout remains clean after starting, serving and stopping | Must-Have / Low |
| F-003-RQ-003 | The banner follows a successful bind and never precedes a failed one | Banner observed within 28–46 ms of start; a second instance writes 0 bytes to stdout and exits `1` | Must-Have / Low |
| F-003-RQ-004 | The banner is the only operational output; no request or error logging exists | Serving any number of requests adds no line to stdout or stderr | Could-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-003-RQ-001 | Successful completion of the port bind | One `console.log` call producing a 41-byte line on stdout | Emitted once, in the `listen` callback, with no polling or delay |
| F-003-RQ-002 | The same successful bind | Empty stderr; no file handle opened for writing anywhere in the program | No writable directory, log file or data directory is required |
| F-003-RQ-003 | The outcome of the bind | Banner on success; unhandled `EADDRINUSE` trace on stderr and exit `1` on failure | Readiness observable by reading one line, so a supervisor needs no probe of its own |
| F-003-RQ-004 | Any served request | No output | stdout volume is constant, independent of traffic |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | The banner text is the documented readiness signal; a reader or script matches the exact string | Source review — the string is a literal in the `listen` callback |
| Data validation | The banner contains no request data, timestamped log record or caller information | By construction; no `Date` or request value is interpolated |
| Security requirement | The banner discloses only a loopback URL and the fixed port — no host name, path, credential or environment value | By construction; the string is fixed at compile time |
| Compliance requirement | stdout carries no personal or regulated data, so retaining or discarding it carries no data obligation | By construction |

### 2.2.5 F-004 — Zero-Dependency Single-File Operation

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-004-RQ-001 | The program loads only Node's built-in `http` module and declares no third-party dependency | `require('http')` is the only load; no manifest, lockfile, `node_modules` or import of another file exists in the tree | Must-Have / Low |
| F-004-RQ-002 | The program runs directly from source with no install, build or configuration step | `node helloworld.js` starts the service; `npm start` fails with `ENOENT … package.json`, which the README states as expected | Must-Have / Low |
| F-004-RQ-003 | The repository passes its static gate | `node --check helloworld.js` exits `0` with no output | Should-Have / Low |
| F-004-RQ-004 | The program reads no environment variable, flag, file or secret | `PORT=4000 node helloworld.js` still binds 3000 while 4000 refuses connections; no other variable influences behaviour | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-004-RQ-001 | None | One loaded module: the built-in `http` binding | Zero install time and zero dependency-resolution time; no network access at startup |
| F-004-RQ-002 | A shell with `node` on `PATH` | A running service, started by one command | Whole codebase is 142 bytes; `node --check` is the only build step |
| F-004-RQ-003 | The program file | Exit `0`, no output | Syntax gate completes in the time to parse one line |
| F-004-RQ-004 | An environment, whatever it contains | Behaviour unchanged by the environment | No configuration surface to validate, and therefore no misconfiguration failure mode |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | The repository must remain free of a manifest, lockfile, dependency, test, configuration or CI file | Recorded project scope; re-verifiable with `git ls-tree -r main` |
| Data validation | No configuration input exists to validate | By construction |
| Security requirement | No third-party code is executed and no secret is referenced, so there is no supply-chain surface | By construction; the only load is a Node built-in |
| Compliance requirement | No licence obligation, attribution duty or dependency-audit artefact is incurred | By construction — no bundled code |

### 2.2.6 F-005 — Signal-Driven Shutdown and Port Release

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-005-RQ-001 | `SIGTERM` terminates the process with status `143` and releases port 3000 | `kill -TERM <pid>; wait <pid>` reports `143`; a subsequent request to 3000 fails to connect | Must-Have / Low |
| F-005-RQ-002 | `SIGINT` terminates the process with status `130` | Foreground Ctrl-C or `kill -INT <pid>` reports `130` | Should-Have / Low |
| F-005-RQ-003 | The port is reusable immediately after shutdown, so a restart succeeds | A fresh `node helloworld.js` binds 3000 and serves `200`/14 bytes straight after the previous instance exits | Must-Have / Low |
| F-005-RQ-004 | No process, socket or file outlives the program | No child process is spawned, no file is open for writing and no socket remains listening after exit | Should-Have / Low |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-005-RQ-001 | A `SIGTERM` delivered to the process id | Exit status `143`; listening socket closed by the runtime; no shutdown message | Termination completes without a drain phase, so it is immediate |
| F-005-RQ-002 | A `SIGINT` delivered to the process id | Exit status `130` | Same immediate path as `SIGTERM` |
| F-005-RQ-003 | A start attempt after the previous process exited | Bound socket and a normal readiness banner | Port released by the OS on process exit; no lock file or pid file to clean |
| F-005-RQ-004 | Process exit | No residual process, socket or file | Process footprint before exit: RSS ~50 MB idle, ~58 MB after load; no persisted state at any point |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | The process is stopped by its own pid, never by name, since other Node processes may share the host | Documented procedure; the program uses no process name of its own |
| Data validation | No shutdown input is parsed; signal semantics come from the runtime | By construction — no signal handler exists |
| Security requirement | No privileged operation and no credential is required to stop the process; ownership of the pid is the only gate | Operating-system process permissions |
| Compliance requirement | Clean termination leaves no partial record, since nothing is written | By construction |

### 2.2.7 F-006 — Self-Documenting Entry Documents

**Requirements.**

| Requirement ID | Description | Acceptance Criteria | Priority / Complexity |
|---|---|---|---|
| F-006-RQ-001 | `README.md` states the project name, the absence of an install step and the run command | File is 117 bytes over five lines: `# Simple_JS_2`, the `Install: none` statement and `` Run: `node helloworld.js` `` | Should-Have / Low |
| F-006-RQ-002 | One JSDoc summary line documents the request handler without changing the program | The comment is the only difference between the 242-byte documented variant and the 142-byte original; `cmp` on the statement reports no difference | Should-Have / Low |
| F-006-RQ-003 | Every documented claim is true of the code it describes | Name, no-manifest, run command and handler behaviour each trace to a file or a proven absence; no placeholder, TODO or change-narration marker exists in either file | Must-Have / Low |
| F-006-RQ-004 | The entry documents are published on the default branch and the README renders there | `git ls-tree -r main` lists `README.md`, and the host's landing view renders the five lines | Should-Have / Medium |

**Technical specifications.**

| Requirement ID | Input Parameters | Output / Response | Performance and Data Requirements |
|---|---|---|---|
| F-006-RQ-001 | A reader opening the repository root | Five lines giving the name, the no-install fact and the start command | 117 bytes; no link, image, badge, diagram or code fence to resolve |
| F-006-RQ-002 | A reader opening `helloworld.js` | One comment line above an unchanged executable statement | Comment is 100 bytes; handler extracted into no symbol, so no generated API documentation accrues |
| F-006-RQ-003 | The two documents and the code | Claims that hold on inspection | Documentation-only change set: two files, six insertions, zero deletions |
| F-006-RQ-004 | A merge of the documentation refs to `main` | `README.md` present on `main` and rendered by the host | Publishing action only; the program stays byte-identical |

**Validation rules.**

| Aspect | Rule | Enforcement |
|---|---|---|
| Business rule | Documentation must not imply a capability the program lacks, and must not require a program change to become precise | Two accepted imprecisions are recorded rather than fixed: "plain-text body" while no `Content-Type` is sent, and `'Hello, World!'` while the body ends in a newline |
| Data validation | No example in the documents may contain a value the service does not produce | Review against the handler's literal and the measured banner |
| Security requirement | Documents contain no credential, token, internal host name or environment value | Review; the only URL present is the loopback banner text |
| Compliance requirement | The documents add no licence, notice or attribution obligation, since no third-party code is involved | By construction |

### 2.2.8 Consolidated Security and Compliance Rules

These rules span the features and are stated once here rather than repeated for each; each is a property of the committed program and was confirmed by inspection and probe.

| Rule | Scope | Statement and Evidence |
|---|---|---|
| No input surface is exposed | F-002, F-004 | The handler never reads `req`, so no parsing, deserialisation or path handling exists to exploit; verified by identical responses to body-bearing and malformed requests |
| No output sink beyond the response and the banner | F-002, F-003 | The program performs no filesystem write, no `eval`, no child process and no outbound call; the only strings emitted are the 14-byte body and the 41-byte banner |
| No secret, credential or personal data | All features | No configuration, environment variable or file is read; no store exists to classify, and no retention rule applies |
| Plaintext, unauthenticated exposure on all interfaces | F-001 | Transport is HTTP with no TLS, and any client reaching TCP 3000 reads the greeting; accepted because the payload is a constant |
| Determinism as a compliance control | F-002, F-005 | Identical bytes across requests, paths, methods, clients and restarts make the response a reliable assertion target for audit and health checks |
| Documentation accuracy as a quality gate | F-006 | Every documented claim is traceable to the file that implements it; the two known imprecisions are recorded rather than concealed |


## 2.3 Feature Relationships

The six features are facets of one expression statement in `helloworld.js`, so their relationships are ordering and shared-literal relationships rather than module imports. Every relationship below is visible in the source or in observed runtime behaviour; no coupling is inferred that the code does not show.

### 2.3.1 Feature Dependency Map

F-004 is the root precondition for the whole set: without a runtime that can load a single file with no install step, nothing executes. F-001 depends on F-004 and produces the socket on which F-002 and F-005 operate; F-003 depends on the outcome of F-001's bind; F-006 depends on the behaviours of F-002 and F-004 because it documents them. No feature is cyclic, and no feature can exist independently of F-001 and F-002.

```mermaid
flowchart TD
    F004["F-004 Zero-Dependency Single-File Operation<br/>already true before execution"]
    F001["F-001 HTTP Listener on TCP Port 3000"]
    F002["F-002 Invariant Static Greeting Response"]
    F003["F-003 Startup Readiness Announcement"]
    F005["F-005 Signal-Driven Shutdown and Port Release"]
    F006["F-006 Self-Documenting Entry Documents"]
    BindCheck{"Port 3000 free?"}
    Bound["Listening socket on :: :3000"]
    Failed["Exit 1 with EADDRINUSE trace<br/>no banner, no response"]

    F004 -->|"supplies the runtime and start path"| F001
    F001 --> BindCheck
    BindCheck -->|"yes"| Bound
    BindCheck -->|"no"| Failed
    Bound -->|"enables"| F002
    Bound -->|"triggers callback"| F003
    Bound -->|"owns the socket that closes"| F005
    F002 -->|"documents its behaviour"| F006
    F004 -->|"documents the no-install fact"| F006
```

| Relationship | Prerequisite → Dependent | Evidence |
|---|---|---|
| Runtime to all | F-004 → F-001, F-002, F-003, F-005 | Nothing runs unless `node helloworld.js` can execute a dependency-free file |
| Listener to response | F-001 → F-002 | The handler is passed to `http.createServer`, which `listen` binds; no connection, no `res.end` |
| Listener to readiness | F-001 → F-003 | The banner is the second argument of `listen`, so it fires only after a successful bind |
| Listener to lifecycle | F-001 → F-005 | The listening socket is the resource Node closes on signal-induced exit |
| Response to documentation | F-002 → F-006 | The JSDoc line describes the handler's `res.end` behaviour |

### 2.3.2 Integration Points

| Integration point | Direction | Contract | Evidence |
|---|---|---|---|
| TCP 3000 over plain HTTP | Inbound, external clients | Any method, path, query, header or body → `200` with 14 bytes | Eight paths and seven methods probed identically; kernel socket on `::` :3000 |
| stdout banner | Outbound, operator or supervisor | One 41-byte line, once, after a successful bind | Banner captured; stderr 0 bytes on success |
| Process signals (`SIGTERM`, `SIGINT`) | Inbound, operator or supervisor | Exit `143` / `130` with the port released | Signal probes; port refused immediately afterwards |
| stderr diagnostics | Outbound, operator (failure path only) | Unhandled `EADDRINUSE` trace, 26 lines, exit `1` | Second-instance probe |
| Git host landing view | Outbound, documentation readers | Renders `README.md` from the default branch | Open: `main` at `7cfcaae` holds no `README.md` |

No other integration point exists. The program makes no outbound network call, opens no database, broker, cache, queue or object-store connection, contacts no identity provider or secret manager, and feeds no metrics or trace collector beyond whatever captures its stdout.

### 2.3.3 Shared Components and Common Services

| Shared element | Features served | Why it is shared |
|---|---|---|
| The single expression statement at `helloworld.js:1` | F-001, F-002, F-003, F-005 | One statement creates the server, attaches the listener, binds the port and registers the banner callback; any edit touches several features at once |
| The literal `3000` | F-001, F-003, F-006 | Bound by `listen`, named in the banner text, and documented in the README run command, so the port appears in three places that must stay consistent |
| The literal `'Hello, World!\n'` | F-002, F-006 | The response body and the greeting the documentation quotes; the 14-byte form differs from the comment's quoted text by one newline |
| Node's built-in `http` module | F-001, F-002, F-003 | Provides `createServer`, the response object whose `end` writes the body, and the default header set (`Date`, `Connection`, `Keep-Alive`, `Content-Length`) |
| Node's default signal handling | F-005 | Supplies the exit statuses and the socket teardown the lifecycle feature relies on, without any code in the program |
| Node's `console.log` and stdout stream | F-003 | The only logging mechanism; also the surface on which operators depend for readiness |
| The `README.md` no-install statement | F-004, F-006 | Documents the dependency-free property that F-004 provides |

**Common services consumed from the runtime.** HTTP server machinery (request parsing sufficient to route a connection to the listener, default response headers, keep-alive and `HEAD` body suppression), process signal handling, and standard output. All three are Node built-ins; the program supplies no service of its own to any other component, exports nothing, and defines no callable API for other modules.


## 2.4 Implementation Considerations

The considerations below are properties of the committed program and of the host it runs on. The program exposes no configuration, so none of them can be tuned without editing `helloworld.js` — a fact that shapes every entry: each limitation is either accepted or remedied by changing the program, which the project's recorded scope forbids.

### 2.4.1 F-001 — HTTP Listener on TCP Port 3000

| Dimension | Consideration |
|---|---|
| Technical constraints | Port `3000` is a literal and no host argument is passed, so the port cannot be changed without a source edit and the bind is wildcard-only. One instance per host is the practical ceiling. IPv6 loopback was not exercised in the validating environment, though the listener registers on the IPv6 wildcard |
| Performance requirements | Listener available within 50 ms of process start (measured 28–46 ms). Connection setup measured at 66 µs and first byte at 369 µs on loopback. No timeout, backlog or keep-alive value is configured; Node's defaults apply (`Keep-Alive: timeout=5`) |
| Scalability considerations | Vertical only, and comfortably so: 50 concurrent requests completed in 21 ms. Horizontal scaling is blocked by the fixed port, so replicas require distinct hosts or external port mapping. No shared state exists to partition |
| Security implications | Plaintext HTTP, no TLS, no authentication, no authorisation, no rate limiting and no CORS headers, bound on all interfaces. Anyone who can reach TCP 3000 reads the greeting. Exposure control belongs to the host firewall or a fronting proxy |
| Maintenance requirements | No configuration to review and no certificate to renew. Any change to the port is a three-site change: the `listen` argument, the banner text, and the README run command |

### 2.4.2 F-002 — Invariant Static Greeting Response

| Dimension | Consideration |
|---|---|
| Technical constraints | No `Content-Type` is sent and no content negotiation exists, so consumers receive an untyped ASCII body. `Content-Length` is emitted for HTTP/1.1 but not for `HEAD` or HTTP/1.0 responses, where the body is delimited by connection semantics instead |
| Performance requirements | One `res.end` call per request. Measured: 397 µs total per request on loopback, ~5 ms per request for 500 sequential `curl` invocations (dominated by client process start), 50 concurrent requests in 21 ms |
| Scalability considerations | The response is a compile-time constant, so there is no store, cache or computation to scale. Request bodies are never read, so a large body is discarded rather than buffered — the handler's memory cost does not grow with request size |
| Security implications | The strongest property in the system: no input is read, so there is no parsing surface, no injection sink and no data to disclose. The trade-off is that no request can be refused, filtered or audited |
| Maintenance requirements | The greeting exists once, as a literal. Changing it changes what every consumer assertion sees, so it must be treated as a contract. No test guards it; the syntax check is the only automated gate |

### 2.4.3 F-003 — Startup Readiness Announcement

| Dimension | Consideration |
|---|---|
| Technical constraints | The banner is the only output channel and is written once, in the `listen` callback. There is no log level, no timestamp, no request trail and no error log, so a failure after boot leaves no trace in the program's own output |
| Performance requirements | Zero measurable cost: one 41-byte write at bind time. stdout volume is constant regardless of traffic, so logging cannot become a bottleneck |
| Scalability considerations | Multiplied by instance count only, one line per start. Aggregating readiness across replicas therefore means reading one line per process, not a shared log stream |
| Security implications | Discloses a loopback URL and the fixed port; no host name, path, token or environment value is interpolated. Because stderr on the failure path carries a full Node trace, a bind failure reveals filesystem paths from the host's Node installation |
| Maintenance requirements | The banner string duplicates the port literal in `helloworld.js`, so it must move with any port change. Supervisors and scripts that gate on the exact text must be updated if the wording changes |

### 2.4.4 F-004 — Zero-Dependency Single-File Operation

| Dimension | Consideration |
|---|---|
| Technical constraints | No manifest, lockfile, dependency, test runner, linter or CI configuration exists, so `npm start` fails by design and `node helloworld.js` is the only start path. No Node version is pinned in the tree or stated in `README.md`; v22.23.5 is the version recorded as verified |
| Performance requirements | No install, resolution or compile step, so startup cost is the runtime's own boot time plus the bind (28–46 ms measured). `node --check helloworld.js` is the whole build gate |
| Scalability considerations | Trivially distributable: the artefact is one 142-byte file, so any host with a Node runtime can run it without preparation. Scaling is limited by the fixed port rather than by the artefact |
| Security implications | No third-party code executes, so there is no supply-chain, transitive-licence or vulnerability surface to track — a genuine advantage for a fixture that may run in hardened environments |
| Maintenance requirements | The one-file constraint is a governance rule, not an accident: the recorded scope forbids adding a manifest, dependency, test or configuration file. Adding any of them is a scope decision, not a routine change |

### 2.4.5 F-005 — Signal-Driven Shutdown and Port Release

| Dimension | Consideration |
|---|---|
| Technical constraints | No signal handler exists, so exit statuses (`143`, `130`) and socket teardown are Node defaults. There is no drain phase, no shutdown hook and no shutdown message: a request in flight at signal time is terminated with the process |
| Performance requirements | Termination is immediate — no configured grace period and no waiting on connections. Restart is gated only by the OS releasing the port, which was observed to happen before the next probe |
| Scalability considerations | Restart loops scale because the port is always reclaimed; there is no stale pid file or lock to clear. Cluster managers that send `SIGTERM` and expect a configurable grace window will find none |
| Security implications | Stopping requires only ownership of the pid; no privileged operation or credential is involved. Nothing is written on exit, so no partial record can persist |
| Maintenance requirements | The contract is inherited from the runtime and would change silently if a signal handler were added. Documentation states the exit statuses as the expected behaviour, so any change must update it |

### 2.4.6 F-006 — Self-Documenting Entry Documents

| Dimension | Consideration |
|---|---|
| Technical constraints | The documents live on the two documentation refs, not on `main` at `7cfcaae`, so publishing them is outstanding. The repository contains no Markdown renderer, so the README's rendered layout has never been exercised. The JSDoc block sits above an expression statement whose handler is an anonymous inline arrow and therefore attaches to no declarable symbol |
| Performance requirements | Not applicable — the documents are inert text and are not read by the program at runtime |
| Scalability considerations | Not applicable; the documents describe a single-file, single-port service, and their accuracy is bounded by the program's size |
| Security implications | The documents contain no credential, token or internal host name; the only URL present is the loopback banner text. Publishing to a git host exposes nothing the code does not already state |
| Maintenance requirements | Two accepted imprecisions must be carried forward or closed deliberately: "plain-text body" while no `Content-Type` is sent, and `'Hello, World!'` while the body ends in a newline. Closing either by making the documents precise in the strong sense would require a program change the recorded scope forbids |

### 2.4.7 Cross-Feature Operational Baseline

| Measure | Observed value | Bearing on all features |
|---|---|---|
| Process footprint | RSS ~49.8 MB idle, ~57.5 MB after load (VSZ 882 MB / 1.01 GB) | Memory is dominated by the Node runtime, not by the program; capacity planning is per-runtime, not per-request |
| Sequential throughput | 500 requests in 2915 ms (~5 ms per request including client process start) | Bounded by client-side cost at this scale, which is why no in-process throughput rate is claimed |
| Concurrency | 50 parallel requests, 50 × `200`, 21 ms wall time | No contention because there is no shared state |
| Latency | connect 66 µs, first byte 369 µs, total 397 µs | Network and runtime overhead account for essentially all of it |
| Restart identity | Body md5 `bea8252ff4e80f41719ea13cdf007273` identical across restarts | Restarts are indistinguishable to consumers, which is what makes the service usable as an assertion target |
| Operational surface | One banner line, one failure trace, no metrics, no tracing | Observability must be supplied by the host: retain stdout and probe the port |
| Regression protection | None — `node --check` is the only automated gate | Any edit to `helloworld.js` ships unverified unless the host adds a smoke test that asserts `200` and 14 bytes |


## 2.5 Requirements Traceability Matrix

Every requirement in section 2.2 traces to a line of code, a documented artefact, or a proven absence, and to a probe that a reviewer can re-run.

### 2.5.1 Requirement Traceability Matrix

| Requirement ID | Feature | Implementation evidence | Verification and status |
|---|---|---|---|
| F-001-RQ-001 | F-001 | `helloworld.js:1` `listen(3000, …)` | Kernel socket `…:0BB8` state `0A`; `curl` 200 — Passing |
| F-001-RQ-002 | F-001 | No host argument on `listen` | Request to 100.64.48.58:3000 returned 200/14 — Passing |
| F-001-RQ-003 | F-001 | No `error` handler on the server | Second instance exit 1, `EADDRINUSE :::3000`, first served on — Passing |
| F-001-RQ-004 | F-001 | Node's built-in HTTP server | HTTP/1.1 → `keep-alive`; HTTP/1.0 → `Connection: close` — Passing |
| F-002-RQ-001 | F-002 | Listener has no path or method branch | 8 paths × 7 methods all 200 — Passing |
| F-002-RQ-002 | F-002 | Literal `'Hello, World!\n'` in `res.end` | 14 bytes, `Content-Length: 14`, md5 `bea8252f…` — Passing |
| F-002-RQ-003 | F-002 | `req` never referenced in the handler | POST body, PUT, DELETE, OPTIONS, PATCH → identical 14 bytes — Passing |
| F-002-RQ-004 | F-002 | Node suppresses `HEAD` bodies | `curl -I` → 200, 0 body bytes — Passing |
| F-002-RQ-005 | F-002 | Body is a compile-time constant | 10 and 50 parallel all 200/14; identical across restarts — Passing |
| F-003-RQ-001 | F-003 | `console.log('Server running at http://127.0.0.1:3000/')` | stdout 41 bytes, one line, no second line — Passing |
| F-003-RQ-002 | F-003 | No stderr write, no file write in the program | stderr 0 bytes; `git status` clean after run — Passing |
| F-003-RQ-003 | F-003 | Banner is the `listen` callback | Ready in 28–46 ms; failed bind wrote 0 stdout bytes — Passing |
| F-003-RQ-004 | F-003 | No request or error logging code | Serving added no output line — Passing |
| F-004-RQ-001 | F-004 | `require('http')` is the only load | `git ls-tree` shows one code file; no manifest or lockfile — Passing |
| F-004-RQ-002 | F-004 | Direct execution of the file | `node helloworld.js` serves; `npm start` fails with `ENOENT … package.json` — Passing |
| F-004-RQ-003 | F-004 | Single parseable statement | `node --check helloworld.js` exits 0 — Passing |
| F-004-RQ-004 | F-004 | No `process.env` reference anywhere | `PORT=4000` ignored; 3000 served, 4000 refused — Passing |
| F-005-RQ-001 | F-005 | No signal handler; Node default | `SIGTERM` → exit 143; port refused immediately — Passing |
| F-005-RQ-002 | F-005 | No signal handler; Node default | `SIGINT` → exit 130 — Passing |
| F-005-RQ-003 | F-005 | OS releases the socket on exit | Fresh start bound 3000 and served 200/14 — Passing |
| F-005-RQ-004 | F-005 | No `child_process`, no open write handle | No surviving process, socket or file after exit — Passing |
| F-006-RQ-001 | F-006 | `README.md` (documentation refs) | 117 bytes, five lines, name + no-install + run command — Passing |
| F-006-RQ-002 | F-006 | JSDoc line in the 242-byte variant | `cmp` on the statement: no difference from the 142-byte original — Passing |
| F-006-RQ-003 | F-006 | Both documents against the code | Five claims traced to a file or proven absence; no placeholder or TODO — Passing |
| F-006-RQ-004 | F-006 | Not yet implemented on `main` | `git ls-tree -r main` lists only `helloworld.js` — **Open** |

**Feature summary.**

| Feature | Requirements | Passing | Open |
|---|---|---|---|
| F-001 HTTP Listener on TCP Port 3000 | 4 | 4 | 0 |
| F-002 Invariant Static Greeting Response | 5 | 5 | 0 |
| F-003 Startup Readiness Announcement | 4 | 4 | 0 |
| F-004 Zero-Dependency Single-File Operation | 4 | 4 | 0 |
| F-005 Signal-Driven Shutdown and Port Release | 4 | 4 | 0 |
| F-006 Self-Documenting Entry Documents | 4 | 3 | 1 (F-006-RQ-004) |
| **Total** | **25** | **24** | **1** |

**Coverage by testing layer.** No requirement has automated regression protection: the repository holds no test suite, runner configuration or CI pipeline, so each row above is demonstrated by manual probe. `node --check helloworld.js` is the only automated gate and it covers F-004-RQ-003 alone. The single open requirement, F-006-RQ-004, is a publishing action (merge the documentation refs to `main`) rather than engineering work.

### 2.5.2 Requirement Version History

Requirements are versioned against the repository state they were established from, so a reader can tell which requirement set a given commit implements.

| Version | Baseline | Scope of the version | Status |
|---|---|---|---|
| 1.0 | `7cfcaae` (`main`, `jr_br_22dec`) | F-001 to F-005 established from the 142-byte program; all verified against Node v22.23.5 | Current for the code |
| 1.1 | `c1ce18e`, `29dfc01` (documentation refs), merged at `eccc3a9` | F-006-RQ-001 to F-006-RQ-003 established from the 242-byte documented variant and the 117-byte README; the program is byte-identical to 1.0 | Current on the documentation refs |
| 1.2 (proposed) | Pending merge of the documentation refs to `main` | F-006-RQ-004 would move from Open to Passing once `README.md` appears on the default branch and renders there | Open |

No requirement has been withdrawn, superseded or re-prioritised since it was established; the priority values in section 2.1 and section 2.2 apply to the current baseline.


## 2.6 Assumptions and Constraints

The requirements above hold only under the assumptions below, and the constraints below bound what any future requirement can ask for without changing the program.

### 2.6.1 Assumptions

| Assumption | Basis | Impact if it fails |
|---|---|---|
| A Node.js runtime is available on `PATH`; v22.23.5 was verified and no version is pinned or stated | `require('http')` on the first line; no manifest carries an `engines` field | The program cannot start, and no supported-version statement exists to fall back on |
| TCP port 3000 is free on the host at start time | Port literal in `listen(3000, …)` | The process exits 1 with an unhandled `EADDRINUSE` trace; no readable error message is produced |
| One instance runs per host | Fixed port; no configuration surface | A second instance fails at bind rather than sharing load |
| Consumers accept an untyped ASCII body | No `Content-Type` is sent | A client that requires a declared type receives none and may decode the body as windows-1252 |
| Consumers treat the greeting as a contract, not a variable | Body is a single string literal | Any change to the literal breaks every assertion built on the 14-byte response |
| The host or a fronting proxy controls network exposure | Listener binds all interfaces with no TLS or authentication | The greeting is readable by any client that can reach TCP 3000 |
| The operator retains the process's stdout | The banner is the only output | No record of startup or of a post-boot failure survives the process |
| The entry documents are read from the documentation refs until `main` carries them | `main` at `7cfcaae` holds only `helloworld.js` | A reader of the default branch sees no README and no handler comment |
| The recorded project scope remains in force | No manifest, dependency, test, configuration or CI file may be added; the program may not change | Any requirement that needs new code or a new file falls outside the agreed scope |

### 2.6.2 Constraints

| Constraint | Statement | Consequence for requirements |
|---|---|---|
| Single file, single statement | The whole program is one 142-byte CommonJS expression statement with no exports, variables, types or classes | Requirements can only assert behaviour, never a callable interface; there is no module API to test in isolation |
| Zero dependencies | Only the Node built-in `http` is loaded; no manifest, lockfile or `node_modules` exists or may be added | No requirement may presuppose a test framework, client library or middleware |
| No configuration | No environment variable, flag or file is read; `PORT=4000` is ignored | Behaviour is identical on every host, and no requirement may depend on tunable parameters |
| Fixed port 3000 | The port is a literal appearing in the source, the banner and the README | Multi-instance hosting and port-based isolation are out of reach without a program change |
| No persistence | The program writes no file and holds no state between requests | No requirement may concern stored data, retention or recovery |
| No instrumentation | The banner is the only output; there is no request log, metric or trace | Performance and error rates must be measured externally, by probe |
| No regression protection | No test suite, runner, linter or CI exists; `node --check` is the only automated gate | Requirements are verified by manual probe, and any edit ships unverified |
| Plaintext, open transport | HTTP without TLS, authentication, authorisation, rate limiting or CORS, bound on all interfaces | Security requirements are limited to non-disclosure by construction |
| ASCII, unlocalised output | The body and banner are fixed ASCII strings | No locale, timezone or translation requirement is admissible |

### 2.6.3 Requirements Deliberately Not Raised

The following capabilities are absent by design rather than by omission, and are recorded here so this section is not read as proposing them: routing or path-based responses, `404` handling, a declared content type or content negotiation, configurable host or port, TLS, authentication, request logging or metrics, request parsing and validation, graceful drain on shutdown, a package manifest or script entry point, and an automated test suite. Their absence is documented in section 1.3.2, and each would require either a program change or a new repository artefact that the recorded scope excludes.


## 2.7 References

Every fact in this section rests on the following repository artefacts. No external source was consulted: the behaviour described is observable from the single program file, and the requirements baseline comes from the repository's own entry documents.

- `helloworld.js` — the entire application on the default branch: one 142-byte CommonJS statement that creates the HTTP server, binds TCP port 3000 on all interfaces, answers every request with the 14-byte body `Hello, World!` plus one LF, and prints the 41-byte readiness banner. Source of features F-001 to F-005 and of every behavioural claim, acceptance criterion and measured value in sections 2.2, 2.3 and 2.4.
- `helloworld.js` (documented variant, 242 bytes, refs `origin/jr_br-16nov_1`, `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`) — the same statement with one JSDoc line above the handler; establishes F-006-RQ-002 and the byte-for-byte preservation of the program.
- `README.md` — five lines, 117 bytes on the same two documentation refs: project name `Simple_JS_2`, the statement that nothing needs installing because there is no dependency or manifest, and the run command `node helloworld.js`. Establishes F-006-RQ-001 and corroborates F-004.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — in-repository project record, 390 lines: the documentation-only delivery, the thirteen completed requirements, the 1.0-hour publish step that remains, the accepted gaps (no regression protection, no `Content-Type`, hardcoded port, banner-only logging), the risk register with severities, the recorded prerequisites (Node v22.23.5, free port 3000, no environment variable read) and the port and version appendices. Source of the priorities and accepted constraints in sections 2.1, 2.2 and 2.6.
- `` (repository root folder) — flat tree holding one code file on `main` with no manifest, lockfile, dependency, test, configuration, CI or asset directory; establishes F-004 and the single-file constraint.
- `.git/` — ref and commit record: `7cfcaae` (original server, baseline v1.0), `c1ce18e` (handler comment), `29dfc01` (README), `5937dc2` (project guide), `eccc3a9` (merge); branches `main`, `jr_br_22dec`, `jr_br-16nov_1`, `blitzy-380feb27-8694-4752-8839-b884419c6960`. Establishes the version history in section 2.5.2 and the open state of F-006-RQ-004.
- Related sections of this specification: section 1.1 (Executive Summary) for the value proposition, section 1.2 (System Overview) for the startup flowchart and success criteria referenced in section 2.3.1, section 1.3 (Scope) for the out-of-scope inventory referenced in section 2.6.3, and section 1.4 (References) for the documentation baseline.


# 3. Technology Stack

## 3.1 Programming Languages

The system is written in one language on one platform: JavaScript executing on the Node.js runtime. The repository contains no other source language, no compiled artefact and no language-to-language boundary. The single source file `helloworld.js` is both the program and the deployable unit, and the two documentation refs add a Markdown README alongside it.

### 3.1.1 Languages by Platform and Component

| Language | Platform / component | Version | Evidence |
|---|---|---|---|
| JavaScript (CommonJS, ES2015 syntax floor) | The entire runtime component — `helloworld.js`, which creates the HTTP server, binds the port and prints the banner | Unversioned and unpinned: no `package.json` with an `engines` field, no `.nvmrc`, no `.node-version` anywhere in history. Verified on Node.js v22.23.5 | `helloworld.js:1` (142 bytes at `main`/`jr_br_22dec`; 242 bytes on the two documentation refs) |
| Markdown | Documentation only — `README.md` on `jr_br-16nov_1` and `blitzy-380feb27-8694-4752-8839-b884419c6960`, and the project guide under `blitzy/documentation/` | No version applies; plain CommonMark-style text, 5 lines / 117 bytes for the README, UTF-8 encoded (the em dash is `E2 80 94`) | `README.md`, `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` |

No other language appears anywhere in the tree or in the repository's history. A history-wide path enumeration (`git rev-list --all --objects`) returns exactly three paths — `helloworld.js`, `README.md` and the project guide — so there is no Python, TypeScript, Swift, Kotlin, Objective-C, HTML, CSS or shell source. A grep of every commit for `require(` and `import ` returns the one statement in `helloworld.js` and nothing else.

**Module system.** CommonJS, established by the presence of `require` in the source and confirmed at runtime: the program loads `http` synchronously and starts. With no manifest in the tree there is no `"type": "module"` field, so Node continues to treat `.js` as CommonJS — the repository could not switch to ES modules without introducing the manifest its scope forbids.

**Syntactic surface actually used.** The sole post-ES5 construct is the arrow function, used twice (the request listener and the `listen` callback). There is no `const` or `let` binding, no class, no template literal, no `async`/`await`, no spread, no destructuring and no generator. Node.js 4.0.0 (released 2015-09-08 with V8 4.5) is therefore the first release that parses the file without a flag, and every supported Node line since parses it unchanged. This is a floor inherited from the syntax, not a tested compatibility claim: the only version recorded as exercised is v22.23.5.

**Source encoding and structure.** The file is 142 bytes of pure ASCII on a single line terminated by LF (`od -c` shows no byte above `0x7F`). There is no BOM, no CRLF and no line continuation, so the file is byte-stable across platforms and can be compared with `cmp` as part of the project's static conformance checks.

### 3.1.2 Selection Criteria and Justification

| Criterion | How JavaScript on Node.js satisfies it |
|---|---|
| One language, no interface boundary | The program has no components to bridge: the runtime language is also the language of the only source file, so there is no foreign-function boundary, serialisation layer or generated binding to own |
| No build step | The source file is executed directly by the runtime. Selecting a language that requires compilation or transpilation would have introduced a build system, an output directory and an artefact the repository is not permitted to hold |
| Zero dependency footprint | Node's built-in `http` module covers the entire requirement — a listening socket and a constant response — so the language choice does not pull a package ecosystem in behind it |
| Deterministic behaviour | The language's string literal in `res.end` is evaluated identically on every platform and request; there is no locale, timezone, float formatting or hash-order dependency that could vary the 14-byte body |
| Fits the authorised scope | The project's recorded scope forbids adding a manifest, dependency, test or configuration file (§1.3.2). A single-language, single-file programme is the only shape that satisfies that constraint while still delivering an HTTP endpoint |
| Fastest achievable start | Loading one built-in module and binding a socket measured 28–46 ms to a listening state (`§2.4.4`), which is the runtime's own boot time; any framework or transpiler would add to it |

The language was not chosen against alternatives because none were evaluated in the repository: there is no comment, configuration or documentation weighing another language. The choice is instead a consequence of the runtime the delivery targets — a Node process is the smallest way to hold an HTTP listener with no install step, and JavaScript is that runtime's language.

### 3.1.3 Constraints and Dependencies

| Constraint | Detail | Consequence |
|---|---|---|
| No runtime version is pinned or stated | No `engines` field, no `.nvmrc`, no `.node-version`, and the README states only "Install: none" and the run command. v22.23.5 is the version recorded as verified; Node 22 has been in Maintenance LTS since 2025-10-21 with end-of-life on 2027-04-30 | Behaviour is whatever the host's Node provides. The operator, not the repository, owns the runtime decision — and the verified line is already in maintenance rather than active LTS |
| CommonJS cannot be replaced | ES modules would require a manifest to declare `"type": "module"` or an `.mjs` rename; both are out of the recorded scope | The file stays `require`-based and is not importable as a module |
| The file exports nothing | No `module.exports` assignment, no named function, no class | The program cannot be loaded by another script or unit-tested by import; it can only be started as a process |
| No type system | No `tsconfig.json`, no `.ts` file, no JSDoc `@param`/`@returns` tags (the single comment is one tag-free summary line) | Type errors are not caught statically; `node --check` validates syntax only, and there is no type-aware editor contract |
| No language-level configuration | The program reads no environment variable and parses no argument (a `PORT=4000` probe left the listener on 3000) | Language features cannot be toggled at run time; every behavioural property is fixed in the source |
| Documentation language is not rendered in-repo | `README.md` is Markdown but no renderer exists in the repository | The rendered layout of the README is a property of the git host, not of the project; the guide records it as unexercised |


## 3.2 Frameworks & Libraries

The system uses no application framework and no library. The framework role — accepting connections, parsing HTTP, emitting headers, managing keep-alive — is filled entirely by the Node.js built-in `http` module, which is the only module the program loads.

### 3.2.1 Core Runtime and Framework Surface

| Component | Version | Role in this system | Evidence |
|---|---|---|---|
| Node.js runtime | v22.23.5 (verified in this environment); not pinned in the tree | Hosts the event loop, executes the file, supplies the built-in modules | `node --version`; absence of `engines`, `.nvmrc`, `.node-version` |
| `http` (Node built-in) | No package version applies — shipped with the runtime | The HTTP/1.1 server: connection acceptance, request parsing, response headers, keep-alive | `require('http')` in `helloworld.js:1`; `http` listed in `require('module').builtinModules` |
| `console` (Node global) | No package version applies — ships with the runtime | Writes the single readiness banner to stdout | `console.log('Server running at http://127.0.0.1:3000/')` |
| Application framework (Express, Koa, Fastify, Hapi, NestJS) | None | Absent: no manifest, no lockfile, no `node_modules` in any commit | History-wide path enumeration returns three files only |
| Test, assertion or mocking library | None | Absent; `node --check` is the only automated gate | `§2.4.7`, `§1.3.2` |

### 3.2.2 Supporting Libraries and API Surface

The complete API surface the program touches is four calls, with no supporting library behind any of them:

```javascript
require('http').createServer((req,res)=>res.end('Hello, World!\n'))
  .listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'));
```

| Call | Arguments used | What it provides |
|---|---|---|
| `require('http')` | Module name only | Resolves the built-in; synchronous, no registry or filesystem package lookup |
| `http.createServer(listener)` | One inline arrow, `(req,res)` | Registers the sole request listener; `req` is never dereferenced |
| `server.listen(port, callback)` | Literal `3000`; callback with no arguments | Binds the port with no host argument, so the runtime's wildcard binding applies; the callback signals success |
| `res.end(string)` | `'Hello, World!\n'` | Completes the response with a 14-byte body; status defaults to 200 and no `Content-Type` is set |
| `console.log(string)` | Banner string | One stdout write after the bind succeeds |

No middleware, router, template engine, validation library, logger, configuration loader, HTTP client or crypto library is imported. Nothing is assigned to `module.exports`, so the file has no importable surface.

### 3.2.3 Compatibility Requirements

Because the framework is the runtime itself, compatibility is defined by the runtime's HTTP behaviour rather than by a package's semantic version. The following were observed on v22.23.5 and are the properties a consumer programs against:

| Requirement | Observed behaviour | Consequence for integrators |
|---|---|---|
| HTTP version on the wire | `HTTP/1.1 200 OK` | HTTP/1.1 clients and browsers interoperate; no HTTP/2 or TLS negotiation exists |
| Default response headers | `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` | No `Content-Type` is emitted, so clients infer the type; bodies are 14 bytes on every request |
| Body delimiting | `Content-Length` is present on `GET` and absent on `HEAD`, where the body is suppressed | A `HEAD` consumer must not expect the length header |
| Method and path handling | Every method and path returns 200 with the same body; `OPTIONS` is not special-cased and no `Allow` header is sent | No routing or CORS semantics exist to rely on |
| Binding | `listen(3000)` with no host argument, so all interfaces are bound; port is a literal | One instance per host; `EADDRINUSE` on a second start |
| Request body handling | `req` is never read, so posted bodies are discarded rather than buffered | Large uploads do not grow handler memory, and no body is ever parsed |
| Language floor | ES2015 arrow functions plus CommonJS `require` | Node.js 4.0.0 is the first release that parses the file; every supported line since runs it unchanged |

There is no peer-dependency graph, no transitive version range and no lockfile to reconcile: the only version that matters is the host's Node.js release, and the repository does not constrain it.

### 3.2.4 Justification

| Consideration | Assessment |
|---|---|
| The framework's features have nothing to operate on | Routing, middleware, templating, input validation and content negotiation all presuppose that the request is read. The listener never references `req`, so every one of those capabilities would be dead code |
| A framework would violate the governance rule | The recorded scope forbids adding a manifest or dependency (`§1.3.2`); a framework cannot be installed without both |
| The built-in already satisfies the whole requirement | Node's `http` module provides exactly what the system needs — a listening socket, HTTP/1.1 parsing and header emission — with no installation step |
| Dependency cost against functional gain | A framework would add an install step, a lockfile, a transitive tree to audit and a version to track, in exchange for zero change in observable behaviour: the same 200 and the same 14 bytes |
| Startup and footprint | The built-in adds nothing to boot; the measured 28–46 ms to listening (`§2.4.4`) and the ~49.8 MB idle RSS (`§2.4.7`) are the runtime's own cost, not a framework's |
| Support horizon | The built-in's lifetime is the runtime's lifetime, so there is no separate package to upgrade, deprecate or patch for a vulnerability |


## 3.3 Open Source Dependencies

The system has zero third-party or open-source dependencies. Nothing is installed to run it, and nothing is fetched at build, start or request time. The only open-source code in the system is the Node.js runtime that the host supplies, which the project neither vendors nor pins.

### 3.3.1 Dependency Inventory

| Category | Declared dependencies | Versions | Evidence |
|---|---|---|---|
| Runtime packages (npm) | None | None | No `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` or `npm-shrinkwrap.json` in any commit |
| Installed packages | None | None | No `node_modules` directory in any commit |
| Node built-in modules used | One — `http` | Versioned with the runtime; no package version applies | `require('http')` in `helloworld.js:1`; `http` present in `require('module').builtinModules` |
| Native addons / compiled modules | None | None | No binding, build script or prebuild reference exists in the tree |
| Dev dependencies (test, lint, format, bundle) | None | None | No test runner, linter, formatter or bundler configuration in any commit; `node --check` is the only gate |

The complete inventory of code the process executes is therefore: the Node.js runtime, the runtime's `http` implementation, and 142 bytes of project source.

### 3.3.2 Absence Verification

The absence is not inferred from the current working tree alone; it holds across every commit and every branch:

| Probe | Result |
|---|---|
| `git rev-list --all --objects` — every path ever committed | Three paths only: `helloworld.js`, `README.md`, `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` |
| Grep of every commit for `require(` or `import ` | A single hit — `require('http')` in `helloworld.js` |
| Manifest, lockfile, `.npmrc`, `.nvmrc`, `.node-version`, `tsconfig.json`, `Dockerfile`, `Makefile`, bundler/test/lint configs | All absent from history |
| Git-tracked file count on the checked-out branch | 1 (`helloworld.js`) |
| `npm start` on the checked-out branch | Fails with `ENOENT` — "Could not read package.json" |

No commit adds or removes a dependency, so there is no dependency history to review, no upgrade path to plan and no transitive tree to reconcile.

### 3.3.3 Registry and Package Management Posture

| Aspect | State |
|---|---|
| Package registry contacted by the project | None. The npm registry and any other feed are never addressed: there is no manifest to resolve and no install step in any documented run path |
| Package manager required to run | None. npm 11.21.3 exists on the verification host as part of the Node distribution, but the project never invokes it; the documented start path is `node helloworld.js` |
| Lockfile / reproducible install | Not applicable — there is nothing to lock. Reproducibility instead comes from the source file being byte-identical and the runtime being the only external variable |
| Version pinning mechanism | None available. `engines`, `.nvmrc`, `.node-version` and `.npmrc` are all absent, so the runtime version is entirely a host decision |
| Dependency update process | None; there is no dependency to update. Changing the runtime version is an operator action with no repository record |
| Publication to a registry | None; the project is not a published package and declares no `name`, `version` or `main` |

### 3.3.4 Supply-Chain and Security Implications

| Implication | Detail |
|---|---|
| Supply-chain surface reduced to one component | With no installed packages, there is no transitive dependency, no typosquatting exposure, no malicious post-install script and no lockfile-integrity question. The only supply-chain decision is which Node.js release the host installs |
| No transitive licence obligations | The project introduces no third-party licence terms of its own. The Node.js runtime is distributed under the MIT licence, which is permissive and requires no redistribution notice from a project that does not redistribute the runtime |
| No vulnerability tracking burden | No package advisory feed applies. Runtime advisories are the host's concern, and because no version is pinned the repository cannot state which advisories affect a deployment |
| Untracked runtime version is the residual risk | The single unpinned component is also the one that matters: an operator cannot read the repository to learn which Node.js release was validated (v22.23.5) or which lines are supported. Node 22 has been in Maintenance LTS since 2025-10-21, with end-of-life on 2027-04-30 |
| No dependency-mediated attack path | The program reads no request input, so no library could be driven with attacker-controlled data even if one existed. The absence of dependencies and the absence of input handling compound into the strongest security property in the system |
| Offline-capable | Because nothing is fetched, the program runs on any host with a Node runtime and no network access beyond the port it binds — a property of practical value for hardened or air-gapped environments |


## 3.4 Third-Party Services

The system integrates with no third-party service. It makes no outbound network call, holds no credential, sends no telemetry and contacts no vendor endpoint. Every category below is absent not as an unused configuration but as an absence of any code, manifest or configuration that could name a service.

### 3.4.1 Service Inventory

| Service category | Service in use | Evidence of absence |
|---|---|---|
| External / partner APIs | None | No HTTP client is imported (the only `require` is `http`, used to create a *server*); no URL other than the loopback banner string appears in any commit |
| Authentication / identity provider (e.g. Auth0, OAuth, OIDC, SAML) | None | No client ID, issuer, callback route, token handling or auth middleware; `req` is never read, so no header or cookie could be inspected |
| Authorisation / policy service | None | No role, scope or policy reference anywhere in the tree |
| Monitoring, APM, error tracking, metrics or tracing | None | No SDK, agent, exporter or collector configuration; the only output is one `console.log` banner. Measured output volume is constant regardless of traffic (`§2.4.3`) |
| Cloud platform services (compute, storage, queue, managed database) | None | No cloud SDK, no infrastructure definition, no credential chain, no region or account identifier in any commit |
| Secrets management / KMS | None | No secret, token or key is referenced anywhere in history; the only URL present is `http://127.0.0.1:3000/` as text |
| Messaging, cache or event broker | None | No broker client, connection string or topic name exists |
| Email, SMS or notification provider | None | No such integration exists |
| Analytics or CDN | None | No script tag, beacon, or origin configuration; responses contain no HTML or client-side code |
| Log aggregation | None from the program's side | The program writes one line to stdout; collection is entirely the host's concern |

### 3.4.2 Integration Surface

The single integration the system participates in is the HTTP exchange itself, and it is inbound only:

| Direction | Channel | Contract |
|---|---|---|
| Inbound | TCP port 3000 on all interfaces (plaintext HTTP) | Any method, any path, any body → `200 OK`, `Content-Length: 14`, body `Hello, World!` plus LF; no `Content-Type`, no `Allow`, no CORS headers |
| Outbound | None | The process opens no client socket; the only outbound write is the 41-byte readiness banner to stdout |
| Readiness | stdout | One line after the bind: `Server running at http://127.0.0.1:3000/` |
| Failure | stderr | Only on a failed bind, where the runtime prints its default `EADDRINUSE` trace and the process exits 1 |

The banner names `127.0.0.1` as text; it does not probe that address, and the listener binds all interfaces rather than loopback alone. Consumers supply anything the service lacks — TLS termination, authentication, rate limiting, request logging, uptime probing — at the host or proxy layer, because none of it exists inside the process.

### 3.4.3 Security Implications

| Implication | Detail |
|---|---|
| No credential to leak or rotate | The repository contains no secret, token, key or account identifier in any commit, so there is no rotation schedule, no vault dependency and no secret-scanning finding to triage |
| No data egress | Nothing leaves the host: no analytics ping, no error report, no update check. The response is a constant and carries no data from the environment |
| No vendor outage coupling | The service has no third-party availability dependency, so its failure modes are only the host's: a missing runtime or a taken port |
| No authentication or transport security | The port is plaintext HTTP with no TLS, no authentication, no authorisation and no rate limiting, open to any client that can reach it. Exposure control belongs to the host firewall or a fronting proxy (`§2.4.1`) |
| No visibility without the host | Observability must be supplied externally: retain stdout and stderr, and probe the port with an assertion on the 14-byte body rather than a status alone, since every path returns 200 |
| Information disclosure is minimal but real | A failed bind prints a Node trace containing host filesystem paths, and the banner discloses the fixed port; no host name, token or environment value is interpolated |


## 3.5 Databases & Storage

The system has no database, no cache and no storage of any kind. It holds no state between requests, writes no file, reads nothing from disk and requires no writable directory. The only payload in the system is a string literal compiled into the source file.

### 3.5.1 Storage Inventory

| Storage category | In use | Evidence |
|---|---|---|
| Primary database (relational or document) | None | No driver import, no connection string, no schema or migration, no `MONGODB_URI`-style configuration; the only `require` is `http` |
| Secondary / replica / read store | None | No second data source of any kind exists |
| Caching layer (Redis, Memcached, in-process cache) | None | No cache client and no cache variable; the response is recomputed nowhere because it is a literal |
| Object / blob storage | None | No SDK, no bucket, no path |
| Filesystem persistence | None | The program performs no `fs` call and writes no file; the verification recorded no file created at start, serve or shutdown |
| Message queue or event log | None | No producer, consumer or offset state |
| In-memory application state | None | No variable, constant, class or module-level binding is declared; the file is one expression statement evaluated for its side effect |
| Session or cookie store | None | No `Set-Cookie` header, no session identifier, no per-client state |

### 3.5.2 Persistence Strategy

There is no persistence strategy because there is nothing to persist. The response body is the literal `'Hello, World!\n'` inside `res.end`, so it is identical on every request, on every path, for every method, and after every restart. The project's validation confirmed this directly: the body's MD5 (`bea8252ff4e80f41719ea13cdf007273`) was identical across restarts and against the pre-change statement (`§2.4.7`).

| Property | Consequence |
|---|---|
| No durable state | Durability, backup, restore, point-in-time recovery and disaster recovery are not applicable — there is no data to lose |
| No schema or migration | No DDL, no versioned migration, no backward/forward compatibility question, and no data-model review to conduct |
| No retention or deletion policy | No record is created, so no retention window, erasure request or archive tier applies |
| No transaction or consistency model | Requests do not interact; there is no shared state to serialise, which is why 50 concurrent requests completed in 21 ms without contention (`§2.4.7`) |
| No writable host state | The process needs only a Node runtime and a free port; any host that can run the file can run the service, and a restart is indistinguishable to consumers |
| Data-governance review is empty | No personal, financial, health or credential data exists to classify — the system holds nothing and discloses nothing |

### 3.5.3 Caching

No caching solution is present, and none is needed: a compile-time constant cannot benefit from a cache. The absence is worth stating because it removes a class of failure modes — there is no cache to warm, invalidate, size, evict or keep coherent with a source of truth, and no stale-read window a consumer must reason about. The runtime's HTTP keep-alive (`Keep-Alive: timeout=5`) is a connection-level optimisation supplied by Node, not an application cache, and it does not alter the response.

### 3.5.4 Storage Services

No storage service, managed or self-hosted, is used: no object store, block volume, shared filesystem, key-value service or backup target is configured or referenced anywhere in the tree. Because the deployable artefact is the 142-byte source file itself, distribution is a plain file copy or a git checkout — no volume mount, no persistent claim and no snapshot policy is required by the application.


## 3.6 Development & Deployment

Development and deployment are both degenerate cases for this system: there is no build, no container, no pipeline and no configuration. The deployable unit is the source file itself, and the only tool any of it requires is a Node.js runtime.

### 3.6.1 Development Tools

| Tool category | Configured in repository | Notes |
|---|---|---|
| Runtime | Node.js — required, not pinned | The only prerequisite; v22.23.5 is the verified release |
| Static analysis gate | `node --check` | The repository's only automated check. Whole-tree form: `for f in $(git ls-files '*.js'); do node --check "$f"; done` → exit 0 |
| Linter / formatter | None | No ESLint, Prettier, EditorConfig or equivalent config in any commit |
| Test runner or framework | None | No Jest, Mocha, Vitest, `node:test` file or assertion helper exists; nothing guards a future edit |
| Editor / debugger configuration | None | No `.vscode`, `.idea`, `.editorconfig`, launch configuration or task definition |
| Ignore / attribute files | None | No `.gitignore`, `.gitattributes` or `.npmignore` |
| Git hooks | None | `.git/hooks` holds only sample scripts and `core.hooksPath` is unset, so no pre-commit or pre-push gate runs |
| Version control | git | Remote `origin` = `https://github.com/rjhonsi-blitzy/Simple_JS_2.git`; branches `main`, `jr_br-16nov_1`, `jr_br_22dec`, `blitzy-380feb27-8694-4752-8839-b884419c6960`; no tags |

The tools used to *validate* the delivery — `git`, `curl` 8.x, POSIX `diff`/`cmp`/`od`/`grep`, a headless Chrome client and the shell — are recorded in the project guide as the verification harness. None of them is configured in the repository, and none is required to run, test or operate the service; they belong to whoever performs the checks.

### 3.6.2 Build System and Artefact

| Aspect | State |
|---|---|
| Build system | None. No npm/yarn/pnpm script, no `Makefile`, no bundler, no transpiler, no minifier, no task runner |
| Build step | None. The source is executed as written; the only pass the file undergoes is `node --check`, a syntax parse that produces no output |
| Build output | None. No `dist/`, `build/` or compiled directory exists, and no artefact is generated |
| Deployable artefact | The source file itself — 142 bytes on `main` and `jr_br_22dec`; 242 bytes on the two documentation refs, where a one-line JSDoc comment precedes the identical statement |
| Artefact identity | Byte-stable: ASCII, LF-terminated, single line on `main`. Verification compares files with `cmp`/`diff`, which is only possible because the file is not generated |
| Reproducibility | Comes from the file's byte identity, not from a lockfile or reproducible-build configuration; the runtime version is the one uncontrolled variable |

### 3.6.3 Containerization and Infrastructure as Code

No container or infrastructure definition exists: there is no `Dockerfile`, `.dockerignore`, Compose file, Kubernetes manifest, Helm chart, or Terraform, CloudFormation, Pulumi or Ansible definition in any commit. The infrastructure surface the application itself demands is a Node.js runtime and a free TCP port 3000 — the program requires no writable volume, no environment variable, no secret and no network egress.

Any container image, virtual machine image or orchestration descriptor would therefore be supplied by the consuming environment and would live outside this repository. Two of its constraints follow from the code and must be honoured by whatever packaging is used: the port is a literal, so a per-host port mapping is required for more than one instance; and there is no signal handler, so the runtime's default termination applies (`SIGTERM` → exit 143) with no drain period.

### 3.6.4 CI/CD and Release Process

| Aspect | State |
|---|---|
| CI platform | None. No `.github/workflows`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci` or `azure-pipelines` file exists in any commit, and no git hook runs on push |
| Automated gates | None in the pipeline, because there is no pipeline. The only gates that exist are the ones a human or external system runs: `node --check`, then the documented `curl` assertion (`status=200 bytes=14`) |
| CD / deployment automation | None. Deployment is a checkout plus `node helloworld.js` |
| Release versioning | None. No tag, no `version` field, no changelog; the only identifiers are commits, the earliest of which (`7cfcaae`) introduced the server |
| Environments (dev/stage/prod) | None defined; the service behaves identically wherever Node and a free port exist |
| Branching state | The documentation set lives on `jr_br-16nov_1` (merge commit `eccc3a9`, "Merge pull request #1") and `blitzy-380feb27-8694-4752-8839-b884419c6960`; `main` still holds only the original `helloworld.js` |
| Outstanding release step | Merging the documentation set to the default branch and confirming the five-line README renders — the single deployment-pending item the project records (`§2.2` of the project guide) |
| Regression protection | None. `node --check` is the only automated guard, so any edit to `helloworld.js` ships unverified unless the host adds a smoke test |

### 3.6.5 Deployment Topology

The runtime stack has three layers, only the middle of which is supplied by the repository:

```mermaid
flowchart TD
    Consumer["HTTP client, browser or health probe"]
    HostNet["Host network interface<br/>TCP 3000, wildcard bind, no TLS"]
    Operator["Operator or host supervisor"]

    subgraph RuntimeLayer["Host-supplied runtime"]
        NodeRuntime["Node.js runtime<br/>v22.23.5 verified, unpinned"]
        HttpCore["Built-in http module"]
        NodeRuntime --> HttpCore
    end

    subgraph ArtefactLayer["Repository artefact - the entire deployment unit"]
        SourceFile["helloworld.js<br/>142 bytes, one line"]
        Readiness["console.log readiness banner"]
        SourceFile --> Readiness
    end

    Consumer -->|"any method, any path"| HostNet
    HostNet --> NodeRuntime
    HttpCore -->|"loads the single statement"| SourceFile
    SourceFile -->|"200 OK, Content-Length 14<br/>Hello, World! plus LF"| Consumer
    Readiness -->|"one 41-byte line on stdout"| Operator
    Operator -.->|"SIGTERM exit 143 / SIGINT exit 130"| NodeRuntime
```

Component integration requirements — the values that must move together in any change:

| Contract point | Value | Where it appears |
|---|---|---|
| Listening port | `3000` | `listen(3000, …)` and the banner text, plus the README run instructions |
| Response status and body | `200` and 14 bytes (`Hello, World!` + LF) | The `res.end` literal; the assertion any consumer writes |
| Readiness signal | `Server running at http://127.0.0.1:3000/` (41 bytes, stdout) | The `listen` callback; the string a supervisor may gate on |
| Bind address | All interfaces, because no host argument is passed | The `listen` call; the host firewall or proxy must control exposure |
| Shutdown contract | `SIGTERM` → 143, `SIGINT` → 130, port released | The runtime's default handling; no handler in the program |

### 3.6.6 Runtime Prerequisites and Lifecycle

| Prerequisite / phase | Requirement |
|---|---|
| Runtime | A Node.js release on `PATH` that parses ES2015 arrow functions (4.0.0 or later; verified on v22.23.5). No version is pinned or stated in the repository |
| Network | TCP port 3000 free on the host; one instance per host, since a second start exits 1 with an unhandled `EADDRINUSE` trace |
| Host state | No writable directory, data directory, environment variable, secret or certificate required; `PORT` is ignored |
| Start | `node helloworld.js`; the process blocks the terminal and prints the banner once after the bind (28–46 ms measured to listening) |
| Background start | `node helloworld.js > server.log 2>&1 &` and retain `$!` for shutdown |
| Readiness check | The banner line on stdout, or the `status=200 bytes=14` assertion on any path — both documented in the project guide |
| Stop | `kill -TERM <pid>` → exit 143 with the port released; `SIGINT` → exit 130. No drain phase, no shutdown hook, no shutdown message |
| Upgrade / rollback | Replace the file and restart; there is no installed state, schema or cache to migrate or invalidate |
| Capacity | Vertical only, bounded by the fixed port rather than the workload: ~49.8 MB idle RSS, 397 µs per request, 50 concurrent requests in 21 ms (`§2.4.7`) |


## 3.7 Stack Template Conformance

The repository was assessed against the default technology stack supplied for this specification. Two entries are realised, in modified form; every other entry has no counterpart in the code, no counterpart in the documentation refs and no path in the repository's history. Recording the mapping explicitly prevents a reader from assuming a cloud, database or frontend tier that does not exist.

| Default stack entry | Tier | Status | Evidence in this repository |
|---|---|---|---|
| Python | Backend language | Absent | No `.py` file in any commit; the only source file is `helloworld.js` |
| Flask | Backend framework | Absent | No framework import; the only `require` is the built-in `http` |
| Langchain | AI framework | Absent | No AI, model or prompt code; the program has no external call of any kind |
| Auth0 | Authentication | Absent | No identity provider, client ID, callback route or token handling |
| MongoDB | Database | Absent | No driver, connection string, schema or data model; the system stores nothing |
| AWS | Cloud platform | Absent | No SDK, no infrastructure definition, no credential or region reference |
| Docker | Containerization | Absent | No `Dockerfile`, `.dockerignore` or Compose file in any commit |
| Terraform | Infrastructure as Code | Absent | No `.tf` file or IaC definition of any kind |
| GitHub Actions | CI/CD | Absent as automation. GitHub is used only to host the git remote (`https://github.com/rjhonsi-blitzy/Simple_JS_2.git`) and to merge pull request #1 | No `.github/workflows` directory in any commit; no hook, no pipeline, no automated gate |
| React with TypeScript | Web frontend | Absent | No `.tsx`/`.ts` file, no bundler, no client-side asset; the response is raw text with no HTML, CSS or script |
| TailwindCSS | CSS framework | Absent | No stylesheet, class attribute or build step for CSS |
| React-Native with TypeScript | Mobile / cross-platform | Absent | No mobile project, dependency or build target |
| Swift | iOS | Absent | No `.swift` file, no Xcode project |
| Kotlin | Android | Absent | No `.kt`/`.kts` file, no Gradle build |
| Objective-C | macOS | Absent | No `.m`/`.h` file |
| ElectronJS | Desktop | Absent | No Electron dependency, main/renderer process or packaging config |
| **JavaScript (CommonJS) on the Node.js runtime** | **Backend language and runtime — realised substitute** | **Present** | `helloworld.js:1`; Node.js v22.23.5 verified; no framework above the built-in `http` module (§3.1, §3.2) |
| **git with a GitHub remote** | **Version control and hosting** | **Present** | `.git` with `origin` at `rjhonsi-blitzy/Simple_JS_2`; four branches, no tags |
| **Markdown** | **Documentation format** | **Present on documentation refs only** | `README.md` (5 lines, 117 bytes) and the project guide under `blitzy/documentation/` |

**Why the substitutions and absences are the correct stack for this system.** The functional requirement is a single endpoint returning a constant 14-byte body — a workload with no persistence, no identity, no client-side interface and no asynchronous integration. Each absent tier exists to solve a problem this system does not have:

- A framework (Express, Flask) supplies routing, middleware and templating for requests that are never read; Node's built-in `http` already serves the one endpoint.
- A database (MongoDB) and a cache would store state the program does not hold; the response is a compile-time literal (§3.5).
- An identity provider (Auth0) would authenticate a caller the program cannot distinguish, since no header, cookie or session is inspected (§3.4).
- A web or mobile frontend would need a consumer; the response is plain text with no HTML, stylesheet or script, and the README documents `curl` and a browser as the only clients.
- Containers, Terraform and a CI pipeline would package and gate a 142-byte file that runs on any host with Node and a free port; the recorded scope also forbids adding the manifest, test and configuration files such a pipeline requires (§1.3.2).
- Python with Flask, Swift, Kotlin, Objective-C and Electron are alternative runtime and client platforms with no artefact in this repository; adopting any would replace the single file rather than extend it.

Adopting any backend entry from the default stack would therefore be a re-platforming of the service, not an addition to it: it would introduce the manifest, dependency tree and install step the project's scope prohibits, and it would change nothing a consumer can observe — the status, the 14-byte body and the port would remain the contract.


## 3.8 References

- `helloworld.js` — the entire program: one CommonJS expression statement (`require('http').createServer(...).listen(3000, ...)`); 142 bytes on `main` and `jr_br_22dec`; establishes the language, module system, API surface, port literal, response body and banner text
- `helloworld.js` on `jr_br-16nov_1` and `blitzy-380feb27-8694-4752-8839-b884419c6960` — the 242-byte variant with the one-line JSDoc comment above the identical statement
- `README.md` — 5 lines / 117 bytes, UTF-8, on the two documentation refs: project name, the "Install: none — the project has no dependencies and no package manifest" statement, and the `node helloworld.js` run command
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — recorded runtime version (v22.23.5), the technology-versions, port and command-reference tables, the `/proc/net/tcp6` listener check, the validation harness (git, curl 8.x, POSIX `diff`/`cmp`/`od`/`grep`, headless Chrome), the measured runtime figures and the outstanding publish step
- `blitzy/` — documentation-only directory present on the documentation refs; contains no code, configuration or build file
- `blitzy/documentation/` — holds the project guide; the sole non-source directory in the repository's history
- [web] Node.js 4.0.0 release announcement (nodejs.org, 2015-09-08) — establishes that Node.js 4.0.0 with V8 4.5 is the first release parsing ES2015 arrow functions by default, which fixes the file's syntactic floor
- [web] Node.js release schedule (Release Working Group `schedule.json`) — establishes Node.js 22 entering Maintenance LTS on 2025-10-21 with end-of-life 2027-04-30, and Node.js 24 becoming Active LTS on 2025-10-28
- [web] Node.js README and LICENSE (nodejs/node) — establishes that Node.js is distributed under the MIT licence, relevant to the dependency and licence posture in §3.3
- [web] Node.js "Modules: CommonJS" and "node:module" documentation — establishes that built-in modules such as `http` are compiled into the binary, require no installation, and are enumerated by `module.builtinModules`


# 4. Process Flowchart

## 4.1 System Workflows

The entire program is the statement at `helloworld.js:1` — `require('http').createServer((req,res)=>res.end('Hello, World!\n')).listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'));` — so its workflow surface is four executable workflows and one failure edge. None of them is shaped by application logic: the file contains no conditional, loop, route table, middleware, error handler or signal handler, so every decision diamond appearing in this section is made by the Node.js runtime (port bind, HTTP parsing, connection management, signal delivery) or by the caller (which path and method to send, when to disconnect). This section documents those workflows as observed on Node v22.23.5; the five diagrams that render them are in section 4.4.

### 4.1.1 Workflow Inventory

| ID | Workflow | Trigger | Actor → boundary | Terminal state | Requirement |
|---|---|---|---|---|---|
| W-01 | Process start, module load and port bind | Operator runs `node helloworld.js` | Operator → Node runtime → repository artefact | `SERVER_LISTENING` after the 41-byte banner, or `EXITED_FAILED` with exit 1 | F-001, F-003, F-004, F-005 |
| W-02 | Request–response: the core business process | A TCP connection carrying a syntactically valid HTTP request | Client → TCP 3000 → inline listener | One `200 OK` response whose body ends the exchange | F-002 |
| W-03 | Connection persistence and reuse | HTTP/1.1 request that does not ask for `close` | Client ↔ runtime connection state | Connection reused, then closed after 5 s idle | F-001 (keep-alive headers), F-002 |
| W-04 | Signal-driven shutdown and port release | `SIGTERM` or `SIGINT` to the process id | Operator → OS → Node runtime | `EXITED_TERMINATED`, exit 143 or 130, port released | F-005 |
| W-05 | Start failure on a bound port | Start while TCP 3000 is already bound | Second process → runtime bind | `EXITED_FAILED`, exit 1, unhandled `EADDRINUSE` trace, no banner | F-001 (second-instance rule) |
| W-06 | Malformed-input rejection | Request line the HTTP parser cannot accept, or header block over the parser's limit | Client → runtime HTTP parser (listener never invoked) | Runtime-generated `400 Bad Request` or `431 Request Header Fields Too Large`, then connection close | F-001 |

W-02 is the only workflow with a business payload, and that payload is the string literal `'Hello, World!\n'`. W-03 and W-06 are runtime behaviours that the program neither configures nor observes. W-01 and W-04 bracket every other workflow, and W-05 is the failure edge of W-01.

**Workflow classes that do not exist.** There is no batch processing, scheduled job, queue consumer, message or event subscriber, outbound API call, data pipeline, authentication or session flow, multi-step user journey, approval gate or retry loop anywhere in the repository. `git ls-tree -r` on every branch lists one code file and documentation only; there is no manifest, no `node_modules`, no configuration file, no database client, no timer registration in the source and no filesystem write. Any such workflow in a consumer's deployment belongs to the consumer, not to this artefact — the Project Guide records the same boundary ("the program has no database, broker, cache, queue or third-party service to drive").

### 4.1.2 Core Business Processes

**End-to-end user journey.** The journey is a single hop, and every step below was confirmed against a running instance.

1. **Actor initiates.** A client, browser, probe or supervisor opens a TCP connection to any host interface on port 3000. No TLS handshake, no authentication challenge, no redirect and no `/favicon.ico` pre-flight special case exists; `listen(3000, callback)` passes no host argument, so the bind is the wildcard address and a non-loopback request also returns `200`.
2. **Runtime accepts.** Node's HTTP server accepts the socket and the parser reads the request line and header block. The program takes no part in this step and cannot observe it.
3. **Runtime dispatches.** The parser emits `request` and invokes the inline listener with `(req, res)`. The parameter `req` is never referenced in the handler body, so no path, method, query string, header or body value reaches the program.
4. **Program responds.** The single statement in the handler calls `res.end('Hello, World!\n')`. This is the program's only action in the workflow, and it is identical for every caller.
5. **Runtime writes the response.** Node emits `HTTP/1.1 200 OK` followed by `Date`, `Connection`, `Keep-Alive` and `Content-Length: 14`, then the 14-byte body `Hello, World!` plus a newline. No `Content-Type` is declared — the header set observed on the wire is exactly those four headers, and the absence of a declared type is recorded in the Project Guide as an accepted caveat.
6. **Runtime applies method and version semantics.** A `HEAD` request returns `200 OK` with `Date`, `Connection` and `Keep-Alive` only and no body; an HTTP/1.0 request returns `Connection: close`; an HTTP/1.1 request returns `Connection: keep-alive` with `Keep-Alive: timeout=5`.
7. **Actor receives.** The client sees status 200 and the constant body. There is no acknowledgement, no cookie, no session token, no correlation id and no side effect to confirm.
8. **Exchange ends or the connection is reused.** The connection returns to idle and is reused for the next request (verified with two sequential requests on one connection) until the client closes it or the 5-second idle timer expires.

**System interactions.** Every interaction is between the runtime and the program, and all but one is initiated by the runtime:

| Interaction | Initiator | Program code involved | Effect observed |
|---|---|---|---|
| `require('http')` | Program, at load | The `require` call | Built-in module resolved synchronously; no network, no install, no manifest read |
| `createServer(listener)` | Program, at load | The inline arrow passed as the listener | Listener registered on the server object; no socket created yet |
| `listen(3000, callback)` | Program, at load | Port literal `3000` and the inline callback | Bind attempt on the wildcard address; callback fires on success only |
| `'listening'` → callback | Runtime | The inline `console.log` callback | One 41-byte line on stdout, once, 28–46 ms after start |
| `'request'` → listener | Runtime | The inline handler | `res.end` writes the constant body; nothing is read |
| `'error'` on the server | Runtime | None — no listener is registered | Unhandled `error` event throws; process exits 1 with a `node:events` trace |
| Signal delivery | OS | None — no signal listener | Default termination; socket closed by the runtime |
| Idle keep-alive expiry | Runtime | None | Connection closed after 5 s; process unaffected |

**Decision points.** The program contributes no decision of its own; the branch points that shape its behaviour are these:

| ID | Decision | Owner | True path | False path | Evidence |
|---|---|---|---|---|---|
| D-1 | Is TCP port 3000 free at bind time? | OS / runtime bind | `SERVER_LISTENING`, banner printed, event loop entered | W-05: exit 1 with `EADDRINUSE`, 0 bytes on stdout | Second-instance probe: exit code 1, `Error: listen EADDRINUSE: address already in use :::3000` |
| D-2 | Is the request line syntactically acceptable to the parser? | Runtime HTTP parser | Listener invoked (D-3 onward) | W-06: `400 Bad Request` with `Connection: close`, listener never called | Raw-socket probe with `GARBAGE\r\n\r\n` returned `HTTP/1.1 400 Bad Request` |
| D-3 | Does the header block exceed the parser's size limit? | Runtime HTTP parser | Continue to D-4 | `431 Request Header Fields Too Large`, connection closed | Probe with a 20,000-byte header value returned `HTTP/1.1 431` |
| D-4 | Is the method `HEAD`? | Runtime response writer | Headers only, body suppressed | Body written | `curl -I` returned `200 OK` with no `Content-Length` and no body |
| D-5 | Does the client's version or `Connection` header permit persistence? | Runtime connection manager | `Connection: keep-alive`, `Keep-Alive: timeout=5`, socket reused | `Connection: close`, socket closed after the response | HTTP/1.0 probe returned `Connection: close`; HTTP/1.1 probe reused the socket |
| D-6 | Has the connection been idle longer than 5 s? | Runtime idle timer | Socket closed | Socket held for reuse | `Keep-Alive: timeout=5` on every HTTP/1.1 response |
| D-7 | Has `SIGTERM` or `SIGINT` been delivered? | OS → runtime | Default termination, exit 143 / 130, port released | Process keeps serving | `kill -TERM` → 143; a restart bound 3000 immediately and served `200`/14 bytes |

Because D-2 through D-6 sit inside the runtime, the application cannot make the greeting conditional, cannot return `404` or `405`, cannot log a request, and cannot vary the reply by caller — properties recorded as Must-Have requirements F-002-RQ-001 and F-002-RQ-003 in section 2.2.

**Error-handling paths in the core process.** Four failure shapes are reachable, and only the first is attributable to the program's own lifecycle:

| Path | Trigger | Observable result | Recovery |
|---|---|---|---|
| EP-1 Start failure | Port 3000 already bound (D-1 false) | Exit status 1, 26-line unhandled `EADDRINUSE` trace on stderr, no banner, no response ever produced by the failed process | Reuse the running instance or stop the process that owns the port, then start again (Project Guide §9.8) |
| EP-2 Parser rejection | Malformed request line or oversized headers (D-2 / D-3 false) | Runtime-generated `400` or `431` with `Connection: close`; the listener is never invoked | None required — the listener keeps serving; a subsequent request returned `200`/14 bytes |
| EP-3 Caller abandons the exchange | Connection destroyed before a complete request arrives | No response is produced; the connection is held until the client closes or the parser times out | None required — the listener keeps serving |
| EP-4 Port unreachable | Server not running, or already stopped | The client's own connection error (`curl` exit 7, `Failed to connect`) | Start the service and wait for the banner before requesting (Project Guide §9.8) |

No path exists that produces an HTTP `5xx`, because the handler performs no operation that can fail on the application side: it does not read the request, open a resource, call an external service or serialise data. If a client disconnects before the response is flushed, the write targets a closed socket and the runtime discards it; the program installs no socket-error handling, so no application code runs either way.

### 4.1.3 Integration Workflows

**Data flow between systems.** The system boundary is one TCP port, and the flows across it are three, all trivial:

| Flow | Direction | Content | Transformation |
|---|---|---|---|
| Inbound request | Client → port 3000 | Request line, headers, optional body | Consumed by the runtime parser only; no field is read by the program, so the entire content is discarded after parsing |
| Outbound response | Port 3000 → client | Status line, four headers, 14-byte constant body | None — the body is a string literal; the headers are runtime defaults |
| Outbound readiness banner | Process stdout → operator or supervisor | `Server running at http://127.0.0.1:3000/` plus LF (41 bytes), once | None — a fixed string |
| Outbound diagnostic | Process stderr → operator, failure path only | Unhandled `EADDRINUSE` trace | None — Node's default trace |

There is no store on either side of the boundary: no database, broker, cache, queue, object store, file system write or third-party service is contacted, and the program reads no environment variable, flag or file. `PORT=4000` was set during a probe and the listener stayed on 3000, which confirms the configuration surface is empty.

**API interactions.** The service exposes no API in the contractual sense: no resource paths, no verb semantics, no request or response schema, no content negotiation, no versioning header, no pagination and no error envelope. The contract a consumer can rely on is exactly two assertions — the status is `200` and the body is 14 bytes — which is why the Project Guide's verification step is `curl -s -o /dev/null -w 'status=%{http_code} bytes=%{size_download}\n'` against any path. Integrations therefore take the form of a liveness or readiness assertion through a host-level proxy or smoke test, never a data exchange. Path-based health signalling carries no information, since a nonexistent deep path answers `200` exactly like `/`.

**Event processing flows.** Processing is event-driven exclusively at the runtime level; the program registers two inline callbacks and nothing else.

| Event | Emitter | Registered by the program | Flow on emission |
|---|---|---|---|
| Module load | CommonJS loader | Not a listener — the file body itself | The single expression evaluates top to bottom: `require`, `createServer`, `listen` |
| `listening` | HTTP server | Yes — the second argument of `listen` | `console.log` of the 41-byte banner, then silence for the life of the process |
| `request` | HTTP server | Yes — the first argument of `createServer` | Handler runs once per request; `res.end` closes the exchange; no downstream event, queue or callback |
| `error` | HTTP server | **No** | Unhandled event throws in the runtime; the process exits 1 with a trace on stderr |
| `SIGTERM` / `SIGINT` | OS | **No** | Runtime default termination; exit 143 / 130; socket closed |
| Socket `close` / keep-alive expiry | Runtime net layer | **No** | Internal cleanup only; the process keeps serving |

The absence of an `error` listener is what makes W-05 observable as an unhandled-event trace rather than a handled failure, and it is the one place where the program's silence inside an event flow is load-bearing: adding a listener would change the exit behaviour recorded in F-001-RQ-003.

**Batch processing sequences.** None exist. There is no scheduler invocation, no `setInterval` or `setTimeout` in the source, no queue drain, no checkpoint, no cursor and no job state. The only timer in play is the runtime's 5-second keep-alive idle timer on each idle connection, which is not program logic and carries no work. Introducing any batch sequence would require code that the repository does not contain.


## 4.2 Flowchart Requirements

The diagrams in section 4.4 are drawn to the conventions stated here: every box is a step the system actually performs, every diamond is a decision the running system actually makes (all of them inside the runtime, per section 4.1.2), and every terminal state is one that was reached during validation. Where a conventional flowchart would show a validation gate, an authorization check or an SLA, this system has none, and the corresponding sub-section records that absence rather than inventing a box for it.

### 4.2.1 Start and End Points

| Workflow | Start point (flowchart terminator) | End point(s) | Reachable | Evidence |
|---|---|---|---|---|
| W-01 Startup | Operator command `node helloworld.js` — the only documented start path, from `README.md` (`Run: node helloworld.js`) | `SERVER_LISTENING` (steady state reached through the 41-byte banner); `EXITED_FAILED` (exit 1) | Both observed | Five starts produced the banner in 21.0–27.6 ms; a second instance produced exit 1 |
| W-02 Request–response | Client connection to TCP 3000 with a valid request | `RESPONSE_SENT` — one `200` with `Content-Length: 14`; the flow then enters the connection state of W-03 | Observed on every probe | `curl` returned `200`, body `Hello, World!` |
| W-03 Connection persistence | `RESPONSE_SENT` with the socket still open | `CONNECTION_CLOSED_BY_CLIENT`; `CONNECTION_CLOSED_IDLE` after 5 s | Reuse observed; idle close declared by `Keep-Alive: timeout=5` | Two sequential requests on one connection; `Connection: close` on HTTP/1.0 |
| W-04 Shutdown | `SIGTERM` or `SIGINT` from the operator | `EXITED_TERMINATED` with exit 143 (`SIGTERM`) or 130 (`SIGINT`); port released | Both statuses observed | `kill -TERM` → 143, `kill -INT` → 130, restart bound 3000 immediately |
| W-05 Start failure | The same operator command, issued while port 3000 is bound | `EXITED_FAILED` with exit 1, trace on stderr, no banner | Observed | `Error: listen EADDRINUSE: address already in use :::3000`, 0 bytes on stdout |
| W-06 Malformed input | Client connection whose bytes the parser rejects | `RUNTIME_REJECTED` with `400` or `431` and `Connection: close` | Observed | Raw-socket probes returned `HTTP/1.1 400 Bad Request` and `HTTP/1.1 431 Request Header Fields Too Large` |

Two conventions follow from this table. First, `SERVER_LISTENING` is the only non-terminal resting state: it is drawn as a connector that any client-initiated flow may enter, because the process stays in it until a signal arrives. Second, no workflow has an end point determined by application logic — W-01, W-04 and W-05 end at process exit, and W-02, W-03 and W-06 end at a connection outcome decided by the runtime or the client.

### 4.2.2 Process Steps and Decision Diamonds

Each workflow's step sequence is fixed; the diagrams in 4.4 render exactly these steps, with the step identifiers below used as node labels where space allows.

| Workflow | Steps | Diamonds traversed | Diagram |
|---|---|---|---|
| W-01 Startup | 1 `require('http')` resolves · 2 listener registered by `createServer` · 3 `listen(3000)` called · 4 bind attempted on the wildcard address · 5 success callback fires · 6 banner written to stdout · 7 event loop entered | D-1 (port free?) | 4.4.2 |
| W-02 Request–response | 1 connection accepted · 2 request line and headers parsed · 3 `request` event emitted · 4 listener invoked with `(req,res)` · 5 `res.end` writes the literal · 6 status line and default headers written · 7 body written (or suppressed) · 8 exchange completed | D-2, D-3, D-4 (and D-5 for the connection outcome) | 4.4.3 |
| W-03 Persistence | 1 response completed · 2 persistence evaluated from version and `Connection` · 3 socket returned to idle · 4 next request on the same socket re-enters step 2 of W-02, or idle expiry closes it | D-5, D-6 | 4.4.3, 4.4.7 |
| W-04 Shutdown | 1 signal delivered · 2 no listener registered, so the runtime applies its default · 3 listening socket closed · 4 process exits with 143 or 130 · 5 port free | D-7 | 4.4.4 |
| W-05 Start failure | 1 bind attempted · 2 bind fails with `EADDRINUSE` · 3 `error` event emitted with no listener · 4 unhandled event throws · 5 trace written to stderr · 6 exit 1, no banner | D-1 (false path only) | 4.4.2, 4.4.5 |
| W-06 Malformed input | 1 connection accepted · 2 parser reads request line or headers · 3 parser rejects · 4 runtime writes `400`/`431` with `Connection: close` · 5 socket closed; listener never invoked | D-2, D-3 (false paths) | 4.4.5 |

Decision labels are fixed strings so the diagrams can be read against the tables: `Port 3000 free?`, `Request line valid?`, `Headers within limit?`, `Method HEAD?`, `Persistence permitted?`, `Idle over 5 s?`, `SIGTERM or SIGINT?`. The program's own file contains no conditional, so a diamond in these diagrams that cannot be traced to one of those seven labels would be a documentation error.

### 4.2.3 System Boundaries and User Touchpoints

The diagrams use five lanes, and the boundary between the repository artefact and everything else falls between the inner two:

| Lane | Contains | Is in the repository? |
|---|---|---|
| Caller | Browser, `curl`, health probe, smoke test, host-level proxy | No |
| Host network | TCP port 3000 on the wildcard address, plaintext HTTP, no TLS | No — supplied by the host |
| Node.js runtime | HTTP parser, response writer, connection manager, signal handling, `console` | No — supplied by the runtime |
| Program | The single statement and its two inline callbacks in `helloworld.js` | Yes — the whole artefact |
| Operator | The person or supervisor that starts and stops the process, and reads stdout and stderr | No |

User touchpoints, with what each party can and cannot influence:

| Touchpoint | Party | What they observe | What they can change |
|---|---|---|---|
| `http://<host>:3000/<any path>` | Caller | `200 OK`, four headers, `Hello, World!` plus LF | Nothing in the reply; only whether they connect at all |
| TCP port 3000 bind | Operator, host supervisor | Success, or `EADDRINUSE` failure | Whether the port is free before start; port mapping in any host-level packaging |
| Startup banner on stdout | Operator, supervisor | One 41-byte line, once | Nothing; the line is a fixed string and is the documented readiness gate |
| `SIGTERM` / `SIGINT` | Operator, supervisor | Exit 143 / 130 and a released port | When the process stops |
| stderr trace | Operator | Unhandled `EADDRINUSE` trace on the failure path only | Nothing; the program emits no diagnostics of its own |
| Nothing else | — | No log file, no metrics endpoint, no trace export, no admin path | Not available |

### 4.2.4 Error States and Recovery Paths

| State | Entered from | Detection | Recovery action | Automation available |
|---|---|---|---|---|
| `EXITED_FAILED` | W-01 step 2, or W-05 step 2 | Exit status 1 and an unhandled `EADDRINUSE` trace on stderr | Stop the process that owns the port, or reuse it; then start again (Project Guide §9.8) | None in the program — the decision belongs to the operator or a host supervisor |
| `RUNTIME_REJECTED` | W-06 step 3 | `400 Bad Request` or `431 Request Header Fields Too Large` returned to the caller | None needed; the listener continues serving, confirmed by a `200`/14-byte response immediately afterwards | None; the caller corrects its own request |
| `REQUEST_INCOMPLETE` | A connection opened without a complete request | No response; the connection is held until the client closes it or the runtime's header timeout expires | None needed | None |
| `CLIENT_DISCONNECTED` | Mid-exchange abandonment, or keep-alive idle expiry | Connection close at the caller | None needed | None |
| `EXITED_TERMINATED` | W-04 | Exit status 143 or 130 | Start the process again; the port is immediately reusable | None; no drain phase, no shutdown hook, no shutdown message |
| `SERVICE_UNREACHABLE` | Operator or probe after shutdown | Caller-side connection failure (`curl` exit 7) | Start the service and wait for the banner (Project Guide §9.8) | None in the program; a supervisor must implement its own restart policy |

Two properties of this table drive the error flowchart in 4.4.5. There is no `5xx` state at all — the handler performs no failing operation, so the only error responses in the system are parser-generated `4xx` produced before the program is reached. And there is no in-process recovery of any kind: no error listener on the server, no `try`/`catch`, no restart loop, no health check and no self-report, so every recovery either costs nothing (the request paths) or requires an external actor (the exit paths).

### 4.2.5 Timing and SLA Considerations

| Interval | Observed or declared value | Evidence |
|---|---|---|
| Process start → banner on stdout | 21.0, 21.7, 25.6, 26.1, 27.6 ms across five starts measured for this section; earlier validation in section 2.2 records 28–46 ms | Both measurement sets are of the same single-statement bind; the difference is host load, not behaviour |
| Banner size and repetition | 41 bytes, exactly once per process | Captured stdout; no further output for the life of the process |
| Per-request client-observed time | 0.56–0.72 ms for warm requests; 4.0 ms for the first request including connection setup | Ten sequential `curl` runs (`time_total`) |
| Burst behaviour | 50 concurrent requests all returned `200` with 14 bytes; the whole burst completed in 41 ms client-side, including client start-up | `http.get` from a single client process |
| Idle keep-alive window | 5 s, stated by `Keep-Alive: timeout=5` on every HTTP/1.1 response | Response headers |
| Idle process footprint | ~50 MB RSS, with no growth attributable to traffic since no state is retained | `ps -o rss` on a serving instance; section 2.2 records ~49.8 MB idle |
| Stalled-request bound | The runtime's own header and request timeouts; the program configures none | No timeout is set in `helloworld.js`; an incomplete request produced no response within 1.2 s of probing |

There is no service-level agreement expressed anywhere in the repository: no latency target, no availability target, no throughput target, no timeout, no retry budget and no error-rate budget. The values above are properties of the code and the runtime, not commitments. A consumer's SLA is therefore its own construction — typically a readiness gate on the banner plus a `status=200 bytes=14` assertion with a probe interval, both of which the Project Guide specifies. Two constraints do bind any such SLA: the port is a literal, so one instance exists per host; and termination is immediate, so a supervisor must tolerate a connection reset for in-flight requests at shutdown.

### 4.2.6 Validation Rules

**Business rules at each step.** Every rule the running system enforces is a property of a literal in `helloworld.js:1`, so it is enforced by construction rather than by a check:

| Step | Rule | Enforcement |
|---|---|---|
| W-01 bind (step 3) | The port is exactly 3000 and is not configurable | Port literal in `listen(3000, …)`; `PORT` ignored |
| W-01 bind (step 4) | Exactly one instance per host | OS bind rejects the second listener; the program adds no retry |
| W-01 banner (step 6) | Readiness is signalled by the exact 41-byte line | Fixed string inside the callback, printed only after a successful bind |
| W-02 response (step 5) | The body is always `Hello, World!` plus LF, 14 bytes | String literal passed to `res.end`; no interpolation |
| W-02 response (step 6) | The status is always `200`; no other status is producible by the program | No branch and no status assignment anywhere in the source |
| W-02 dispatch (step 4) | The request is never inspected, so its content cannot change the outcome | `req` is unreferenced in the listener body |
| W-04 shutdown | The process is stopped by its own pid, never by name | Operating procedure (Project Guide §9.7); the program defines no process name |

**Data validation requirements.** There are none at the application level. The only validation in the request path is syntax validation by the runtime's HTTP parser — a malformed request line yields `400 Bad Request` and an over-limit header block yields `431 Request Header Fields Too Large`, both before the listener is invoked. Beyond that, no field is parsed, no schema exists, no content type is expected, no body is read and no boundary or range check appears in the source. `POST` with a body, `PUT`, `DELETE`, `OPTIONS` and `PATCH` all return the identical 14 bytes, which is the observable proof that no application validation gate exists to reject or transform them.

**Authorization checkpoints.** None. There is no authentication, no authorization, no API key, no session, no cookie, no CORS header and no TLS — the transport is plaintext HTTP bound to all interfaces. Reachability of TCP 3000 is the sole gate, so exposure control belongs entirely to the host firewall or a fronting proxy. Section 2.2 records this as an accepted risk on the grounds that the payload is a constant with no data behind it; no flowchart step can therefore be labelled as an authorization check without misrepresenting the code.

**Regulatory compliance checks.** None are performed, and none are required by the design: no credential, secret, personal or regulated data is read, held, written or transmitted; the only payload is a constant ASCII string and the only diagnostics are the fixed banner and Node's own error trace. Two compliance-relevant facts a diagram should note rather than hide: the response declares no `Content-Type`, so a consumer must treat the bytes as plain ASCII and may see a browser infer windows-1252 (Project Guide §9.8); and no retention obligation attaches to stdout or stderr, since neither carries caller data, a timestamp interpolated by the program, or any request value.


## 4.3 Technical Implementation

### 4.3.1 State Management

**Process state.** The program has one piece of state worth the name — the state of the process itself — and it is held entirely by the runtime. `helloworld.js:1` declares no variable, constant, class, closure variable or module export, so there is nothing for the program to transition. The states below are what the flowcharts in 4.4.4 to 4.4.7 render:

| State | Entered when | Held by | Exits to |
|---|---|---|---|
| `NOT_STARTED` | Before the operator issues the command | Nothing | `MODULE_LOADING` on process creation |
| `MODULE_LOADING` | `require('http')` evaluates and the listener is created | CommonJS loader and the server object | `BINDING` at the `listen` call |
| `BINDING` | `listen(3000, callback)` runs; no socket is serving yet | Runtime bind | `SERVER_LISTENING` on success; `EXITED_FAILED` on `EADDRINUSE` |
| `SERVER_LISTENING` | The `listening` event fires and the banner is printed | Runtime socket on the wildcard address, port 3000 | Stays here for the life of the process; `EXITED_TERMINATED` on a signal |
| `EXITED_FAILED` | Unhandled `error` event throws | — | Terminal, exit 1 |
| `EXITED_TERMINATED` | `SIGTERM` or `SIGINT` under default handling | — | Terminal, exit 143 or 130 |

**Connection state.** Per-connection state is real but entirely internal to Node: the socket moves through accepted → headers parsed → handler invoked → response written → idle (keep-alive) → closed, with a 5-second idle window declared by `Keep-Alive: timeout=5`. Because the handler never reads `req` and never awaits, a request's connection state cannot be observed, influenced or interrupted by application code; the program cannot even count requests, since it holds no counter and logs nothing.

**Data persistence points.** There are none. The program opens no file for writing, holds no database or broker client, writes no log, creates no pid file, lock file, cache directory or temporary artefact, and reads no configuration file. Its entire output is two streams: the 41-byte banner on stdout on the success path, and Node's unhandled-error trace on stderr on the failure path. `git status` in the checkout stays clean after starting, serving and stopping the process, which is the observable proof that nothing is persisted. Consequence for the diagrams: no step may be drawn as a write, a commit, a flush or a checkpoint.

**Caching requirements.** None, and none are possible or needed. The response is a string literal evaluated at the moment of the write, so there is no lookup, no computation and no external read that a cache could accelerate. Equally, the response carries no `Cache-Control`, `ETag`, `Last-Modified`, `Expires` or `Vary` header — the observed header set is `Date`, `Connection`, `Keep-Alive` and `Content-Length` — so a caller cannot use a validator to revalidate it and no shared cache has an instruction to follow. Any client-side caching is entirely the caller's inference from a constant body.

**Transaction boundaries.** There is no transaction anywhere: no multi-step operation, no rollback, no compensating action, no two-phase commit, no outbox and no idempotency key. The atomic unit of work is the single `res.end('Hello, World!\n')` call, which writes headers and body for one request and completes synchronously. Every request is trivially idempotent and side-effect free, so repeated requests, retried requests and concurrent requests are indistinguishable in their effect — which is why the diagrams contain no compensation path and why a client can retry freely without an idempotency contract.

**Concurrency model.** One event-loop thread executes the handler to completion for each request, and the handler contains no asynchronous call, no shared mutable data and no lock, so there is no interleaving to guard against and no race to document. Concurrency shows up only as accepted sockets: 50 simultaneous requests all returned `200` with 14 bytes, and the process set no connection limit of its own, leaving capacity to the runtime and the host.

### 4.3.2 Error Handling

**Error classification.** The four classes below are the complete set the flowcharts need to represent; each was reproduced during validation.

| Class | Cause | Scope | Handled by | Outcome |
|---|---|---|---|---|
| Startup error | Port 3000 already bound | Whole process | Nobody — no `error` listener exists | Unhandled `error` event throws; trace on stderr; exit 1; no banner; no response ever served |
| Protocol rejection | Request line the parser cannot accept, or headers over the parser's limit | One connection | Node's HTTP parser | `400 Bad Request` or `431 Request Header Fields Too Large` with `Connection: close`; listener not invoked; process keeps serving |
| Peer failure | Client disconnects mid-exchange, or stops sending | One connection | Runtime socket layer | Connection torn down; no application code runs; process keeps serving |
| Termination | `SIGTERM` or `SIGINT` | Whole process | Runtime default handling | Exit 143 / 130; listening socket closed; port immediately reusable |

There is no fifth class. An application-level error response cannot occur: the handler performs no input parsing, no resource acquisition, no serialisation and no external call, so nothing in it can fail on the program's side, and no code path assigns a `5xx` status.

**Retry mechanisms.** None exist. The bind is attempted once: a second start on a bound port does not wait, back off or retry — it fails at bind time and exits 1 (observed with an immediate exit and a 26-line trace). There is no reconnect logic for any dependency, no request retry, and no retry budget, because there is no dependency and no request the program initiates. A caller is free to retry because every request is idempotent, but that retry policy lives in the caller.

**Fallback processes.** None. There is no secondary port, no fallback handler, no default route, no static file served on failure, no degraded mode and no cached response to serve. The one behaviour that resembles a fallback is the wildcard handler itself: any unrecognised path returns the greeting instead of `404`, so a client that requests a path the service does not define still receives a successful response. That is a property of the single listener, not a fallback path.

**Error notification flows.** Notification is entirely stream- and status-based, with no application logging:

| Signal | Channel | Consumer | Content |
|---|---|---|---|
| Readiness | stdout | Operator, supervisor | `Server running at http://127.0.0.1:3000/` plus LF, 41 bytes, once |
| Startup failure | stderr | Operator, supervisor | `node:events` trace ending in `Error: listen EADDRINUSE: address already in use :::3000` |
| Startup failure status | Process exit code | Supervisor, script | `1` |
| Termination status | Process exit code | Supervisor, script | `143` (`SIGTERM`), `130` (`SIGINT`) |
| Per-request rejection | HTTP response | Caller | `400` or `431`, runtime-generated |
| Per-request success | HTTP response | Caller | `200` with the constant body |
| Request logging | — | — | Does not exist: serving any volume of traffic adds no line to stdout or stderr |

Because there is no request log, an operator cannot observe whether the service is answering from its own output; readiness evidence must come from a probe (`status=200 bytes=14`) or from the banner, both documented in the Project Guide.

**Recovery procedures.** Recovery is procedural, not programmatic, and each procedure was exercised:

| Failure | Procedure | Expected result |
|---|---|---|
| `EADDRINUSE` on start | Identify the process holding port 3000 (Project Guide §9.5 uses a `/proc/net/tcp6` probe on hosts without `lsof` or `ss`), then either stop it or reuse the instance already serving | The original instance keeps answering; a restart succeeds once the port is free |
| Service not running, or stopped | Start with `node helloworld.js`, redirecting output when backgrounding (`node helloworld.js > server.log 2>&1 &`), record `$!`, and wait for the banner before requesting | Banner within 21–46 ms; first request returns `200`/14 bytes |
| Planned stop | `kill -TERM <pid>` followed by `wait <pid>` | Exit 143, port released, no surviving process |
| Interrupt of a foreground start | `Ctrl-C` | Exit 130 |
| Restart after stop | Start again | The port is immediately reusable with no cleanup, since no lock or state exists |
| Availability loss under load | Host-level remedy only — there is no rate limit, connection cap or body-size policy in the program, so a connection flood is bounded by file descriptors and by the runtime's parser limits | Behaviour identical once the flood stops; the process holds no per-client state to corrupt |

**Unmitigated failure modes.** Two are worth naming because no diagram step can mitigate them: the process cannot restart itself after a crash, so availability depends on an external supervisor; and port 3000 is a literal, so two instances cannot coexist on one host and a port conflict is fatal rather than recoverable. Both are recorded in section 2.6 and in the Project Guide's troubleshooting table as accepted properties of the design.


## 4.4 Required Diagrams

The five diagram types required by this section are rendered below as seven diagrams: the high-level workflow, three detailed flows (startup, request handling, shutdown), the error-handling flow, the integration sequence, and the state machines for the process and for a connection. Every box corresponds to a step listed in 4.2.2, every diamond carries one of the seven decision labels fixed there, and every external system shown is a lane rather than an integration, because the repository has no integration to draw.

### 4.4.1 High-Level System Workflow

Five lanes — caller, host network, runtime, program and operator — with the repository artefact confined to the fourth. The only edges that cross the program lane are the three observations the file actually makes: it registers a listener, writes a body through the response object, and prints a banner.

```mermaid
flowchart LR
    subgraph CallerLane["Caller lane"]
        C1(["Client, browser or probe"])
        C2["Send request: any path, any method, optional body"]
        C3["Receive 200 with 14-byte body"]
        C1 --> C2 --> C3
    end
    subgraph HostLane["Host network lane"]
        N1["TCP port 3000 on all interfaces<br/>plaintext HTTP, no TLS"]
    end
    subgraph RuntimeLane["Node.js runtime lane"]
        R1["Accept socket and parse request"]
        R2{"Request acceptable to the parser?"}
        R3["Runtime writes 400 or 431 and closes"]
        R4["Emit request event and invoke listener"]
        R5["Write status line, default headers and body"]
        R6["Apply HEAD and persistence rules"]
        R7["Close socket or hold it idle for 5 s"]
        R1 --> R2
        R2 -->|"no"| R3
        R2 -->|"yes"| R4 --> R5 --> R6 --> R7
    end
    subgraph ProgramLane["Program lane - helloworld.js"]
        P1["Register inline listener and listen callback"]
        P2["res.end of the constant greeting"]
        P3["console.log the readiness banner"]
        P1 --> P2
        P1 --> P3
    end
    subgraph OperatorLane["Operator lane"]
        O1(["Operator runs node helloworld.js"])
        O2["Read banner line as the readiness gate"]
        O3["Send SIGTERM or SIGINT"]
        O4["Observe exit 143 or 130 and a free port"]
        O1 --> O2 --> O3 --> O4
    end
    C2 --> N1 --> R1
    O1 --> P1
    P1 --> R1
    R4 --> P2
    P2 --> R5
    R7 --> C3
    R3 --> C3
    P3 --> O2
```

| Element | Traces to | Requirement |
|---|---|---|
| `C2 → N1 → R1` | The only inbound integration: TCP 3000, wildcard bind | F-001 |
| `R2` and `R3` | Parser-level rejection before the program is reached; reproduced as `400` and `431` | F-001-RQ-004, F-002-RQ-001 |
| `R4 → P2 → R5` | The program's only response action, the literal `'Hello, World!\n'` | F-002-RQ-002 |
| `R6`, `R7` | HEAD suppression and keep-alive with a 5 s idle window | F-002-RQ-004, F-001-RQ-004 |
| `P1 → P3 → O2` | The 41-byte banner is the documented readiness signal | F-003-RQ-001 |
| `O3 → O4` | Default signal handling with no shutdown code | F-005-RQ-001, F-005-RQ-002 |

### 4.4.2 Detailed Process Flow — Service Startup, Bind and Readiness

The most decision-dense workflow in the system: a single diamond (`Port 3000 free?`) forks the process into a serving state or an immediate exit. Both branches were reproduced, at 21.0–27.6 ms to the banner on the success branch.

```mermaid
flowchart TD
    subgraph OpLane["Operator lane"]
        S0(["Start: node helloworld.js"])
        S9["Readiness gate satisfied: banner on stdout"]
    end
    subgraph HostLane["OS and host lane"]
        H0["Create process; inspect port 3000 ownership"]
        H1{"Port 3000 free?"}
        H2["Reserve port 3000 on the wildcard address"]
        H3["Port remains owned by the first instance"]
    end
    subgraph RtLane["Node.js runtime lane"]
        R0["Load built-in http module"]
        R1["Create server object and attach listener"]
        R2["Attempt bind on port 3000"]
        R3["Emit listening event"]
        R4["Emit error event with no listener registered"]
        R5["Throw unhandled error; write trace to stderr"]
        R6["Exit with status 1"]
        R7["Enter event loop and serve until a signal arrives"]
    end
    subgraph ProgLane["Program lane"]
        P0["require http"]
        P1["createServer with inline listener"]
        P2["listen 3000 with inline callback"]
        P3["console.log the 41-byte banner"]
    end
    S0 --> H0 --> R0 --> P0 --> P1 --> R1 --> P2 --> R2
    R2 --> H1
    H1 -->|"yes"| H2 --> R3 --> P3 --> S9 --> R7
    H1 -->|"no"| R4 --> R5 --> R6 --> H3
```

| Step | Observed behaviour | Failure branch |
|---|---|---|
| `R0 → P1` | One synchronous load of a built-in; no manifest, no install, no network | Cannot fail without a corrupt runtime |
| `P2 → R2` | `listen(3000, callback)` binds with no host argument, so the wildcard address applies and non-loopback requests also return 200 | — |
| `H1 → R3 → P3` | Banner is 41 bytes, printed once, after the bind | — |
| `H1 → R4 → R6` | Second instance writes 0 bytes to stdout and a 26-line trace to stderr, exit 1 | EP-1 |
| `S9 → R7` | No further output for the life of the process; the readiness line is the only startup evidence | — |

### 4.4.3 Detailed Process Flow — Request Handling (Feature F-002)

The core process. The handler is reached only after three parser-level checks pass, and it contains no branch of its own; the diamonds below the listener belong to the response writer, not to `helloworld.js`.

```mermaid
flowchart TD
    A0(["Request bytes arrive on TCP 3000"])
    A1["Read request line and header block"]
    A2{"Request line valid?"}
    A3["Runtime writes 400 Bad Request<br/>Connection close"]
    A4{"Headers within limit?"}
    A5["Runtime writes 431 Request Header Fields Too Large<br/>Connection close"]
    A6["Emit request event and invoke the inline listener"]
    A7["Handler body: res.end of the 14-byte literal<br/>req is never referenced"]
    A8{"Method HEAD?"}
    A9["Write 200, Date, Connection, Keep-Alive, Content-Length 14<br/>then the 14-byte body"]
    A10["Write 200 with Date, Connection, Keep-Alive only"]
    A11{"Persistence permitted?"}
    A12["Hold socket idle for 5 s, then close"]
    A13["Close socket after the response"]
    A14(["Exchange complete: 200 and Hello, World!"])
    A15(["Rejected before the program: 4xx and connection close"])
    A0 --> A1 --> A2
    A2 -->|"no"| A3 --> A15
    A2 -->|"yes"| A4
    A4 -->|"no"| A5 --> A15
    A4 -->|"yes"| A6 --> A7 --> A8
    A8 -->|"no"| A9 --> A11
    A8 -->|"yes"| A10 --> A11
    A11 -->|"yes: HTTP/1.1 without Connection close"| A12 --> A14
    A11 -->|"no: HTTP/1.0 or Connection close"| A13 --> A14
```

| Element | Evidence | Requirement |
|---|---|---|
| `A2`, `A4` false paths | `GARBAGE\r\n\r\n` produced `400`; a 20,000-byte header produced `431`; neither reached the listener | F-001-RQ-004 |
| `A6 → A7` | Listener signature `(req,res)` with `req` unreferenced; `POST` with a body, `PUT`, `DELETE`, `OPTIONS` and `PATCH` all return the identical body | F-002-RQ-001, F-002-RQ-003 |
| `A9` | Body is 14 bytes; headers are `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`; no `Content-Type` | F-002-RQ-002 |
| `A10` | `curl -I` returned `200` with three headers, no `Content-Length`, no body | F-002-RQ-004 |
| `A11 → A12` | Two sequential requests on one connection reused it; the idle window is declared as 5 s | F-001-RQ-004 |

### 4.4.4 Detailed Process Flow — Shutdown and Port Release (Feature F-005)

Shutdown has no application step at all: the diamond on `Signal handler registered?` resolves to "no", so the runtime's default termination is the whole procedure.

```mermaid
flowchart TD
    subgraph OpLane2["Operator or supervisor lane"]
        T0(["Send SIGTERM or SIGINT to the pid"])
        T5["Observe exit status and confirm the port is free"]
    end
    subgraph RtLane2["Node.js runtime lane"]
        T1{"Signal handler registered in helloworld.js?"}
        T1b["Custom drain or shutdown hook<br/>does not exist in this program"]
        T2["Apply default termination"]
        T3["Close the listening socket and any open connections"]
        T4["Exit 143 for SIGTERM, 130 for SIGINT"]
    end
    subgraph HostLane2["Host lane"]
        T6["Port 3000 immediately available again"]
        T7["Next start binds 3000 and serves 200 with 14 bytes"]
    end
    T0 --> T1
    T1 -->|"no"| T2 --> T3 --> T4 --> T5
    T1 -->|"yes"| T1b
    T4 --> T6 --> T7
    T7 -.->|"restart verified after shutdown"| T5
```

| Element | Evidence | Requirement |
|---|---|---|
| `T1` false path | `helloworld.js` registers no signal listener; `process.on` does not appear anywhere in the repository | F-005-RQ-001 |
| `T4` | `SIGTERM` produced exit 143 and `SIGINT` exit 130 | F-005-RQ-001, F-005-RQ-002 |
| `T6 → T7` | A fresh start bound 3000 immediately and answered `200` with 14 bytes; no lock or pid file needed cleaning | F-005-RQ-003 |
| `T1b` | Documented as absent so no reader assumes a drain phase; in-flight requests are cut at exit | F-005-RQ-004 |

### 4.4.5 Error Handling Flowchart

All four fault classes from 4.3.2 in one flow, each with the recovery action that was actually performed. Note that only the top branch terminates the process; the other three leave it serving.

```mermaid
flowchart TD
    E0(["Fault observed"]) --> E1{"Which failure class?"}
    E1 -->|"bind failed"| B1["Error event emitted on the server object"]
    B1 --> B2{"Does an error listener exist?"}
    B2 -->|"no listener in the program"| B3["Throw unhandled error and write the trace to stderr"]
    B3 --> B4["Exit 1: no banner, no response served"]
    B4 --> B5["Operator stops the process owning port 3000, or reuses it"]
    B5 --> B6["Start again: bind succeeds, banner printed, 200 with 14 bytes"]
    E1 -->|"request rejected"| P1["Runtime HTTP parser finds the request unacceptable"]
    P1 --> P2{"Malformed request line or oversized headers?"}
    P2 -->|"request line"| P3["400 Bad Request with Connection close"]
    P2 -->|"headers"| P4["431 Request Header Fields Too Large"]
    P3 --> P5["Close socket; listener never invoked"]
    P4 --> P5
    P5 --> P6["Process keeps serving: next request returns 200 with 14 bytes"]
    E1 -->|"peer stopped sending"| C1["No response produced"]
    C1 --> C2["Hold connection until the client closes or the runtime header timeout expires"]
    C2 --> C3["Process keeps serving"]
    E1 -->|"termination signal"| S1["Default termination, no drain phase"]
    S1 --> S2["Exit 143 or 130; listening socket closed"]
    S2 --> S3["Port free; operator restarts if the service is still required"]
    E1 -->|"caller cannot connect"| U1["Caller-side connection error, for example curl exit 7"]
    U1 --> U2["Operator starts the service and waits for the banner"]
    U2 --> U3["Probe returns status 200 and 14 bytes"]
```

| Branch | Reproduced as | Requirement |
|---|---|---|
| `B1 → B4` | Second instance: exit 1, `EADDRINUSE` trace, empty stdout | F-001-RQ-003 |
| `P3`, `P4` | `400 Bad Request` on a malformed request line; `431` on an over-limit header | F-001-RQ-004 |
| `P6` | A `200`/14-byte response immediately after the rejected traffic | F-002-RQ-005 |
| `C2` | An incomplete request produced no response within the probe window | F-001-RQ-004 |
| `S2` | `SIGTERM` → 143, `SIGINT` → 130, port reusable | F-005 |
| `U1 → U3` | Project Guide §9.8 troubleshooting entries for `curl: (7)` and readiness | F-003-RQ-001 |

### 4.4.6 Integration Sequence Diagram

One interaction diagram covers every exchange the system participates in: startup, a request, the rejection alternative, connection reuse and shutdown. There is no outbound call, no store and no other participant to add.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Proc as Node process
    participant Srv as HTTP server
    participant Prs as HTTP parser
    participant Lis as Inline listener
    participant Cli as Caller
    Op->>Proc: node helloworld.js
    Proc->>Srv: require http, createServer, listen 3000
    Srv->>Srv: bind wildcard address on port 3000
    Srv-->>Proc: listening event
    Proc->>Op: stdout banner, 41 bytes
    Cli->>Srv: TCP connect to port 3000
    Cli->>Prs: request line, headers, optional body
    Prs->>Prs: validate request line and header size
    alt request rejected by the parser
        Prs-->>Cli: 400 Bad Request or 431, Connection close
        Note over Prs,Lis: the inline listener is never invoked
    else request accepted
        Prs->>Lis: request event with req and res
        Lis->>Lis: res.end of the 14-byte constant
        Lis-->>Cli: 200 OK, Date, Connection, Keep-Alive, Content-Length 14
        Cli->>Prs: optional next request on the same socket within 5 s
        Prs->>Lis: request event for the second message
        Lis-->>Cli: identical 200 response
    end
    Op->>Proc: SIGTERM
    Proc-->>Op: exit status 143, port released
```

| Interaction | Observed evidence | Requirement |
|---|---|---|
| `Proc->>Op: banner` | One 41-byte line, 21.0–27.6 ms after start | F-003-RQ-001 |
| `Par` validation alternatives | `400` and `431` responses generated without listener involvement | F-001-RQ-004 |
| `Lis->>Lis: res.end` | Single synchronous write; no await, no callback, no downstream participant | F-002-RQ-002 |
| Second request on the same socket | Connection reuse confirmed by the client's own "re-using existing connection" trace | F-001-RQ-004 |
| Shutdown exchange | Exit 143 on `SIGTERM`; no shutdown message is sent | F-005-RQ-001 |

### 4.4.7 State Transition Diagrams

Two machines exist: the process lifecycle, which has six states and no state held in program variables, and the per-connection lifecycle, which is entirely the runtime's.

**Process lifecycle.**

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED
    NOT_STARTED --> MODULE_LOADING : operator runs node helloworld.js
    MODULE_LOADING --> BINDING : require http, createServer, listen 3000
    BINDING --> SERVER_LISTENING : port 3000 free, listening event, banner printed
    BINDING --> EXITED_FAILED : port 3000 bound, unhandled EADDRINUSE
    SERVER_LISTENING --> SERVER_LISTENING : request served, 200 and 14 bytes, no state retained
    SERVER_LISTENING --> EXITED_TERMINATED : SIGTERM, exit 143
    SERVER_LISTENING --> EXITED_TERMINATED : SIGINT, exit 130
    EXITED_FAILED --> [*] : port still owned by the other instance
    EXITED_TERMINATED --> [*] : port released, restart possible at once
```

**Connection lifecycle.**

```mermaid
stateDiagram-v2
    [*] --> CONNECTED : TCP accept on port 3000
    CONNECTED --> PARSING : bytes received
    CONNECTED --> CLOSED : peer disconnects before a request
    PARSING --> PARSING : more bytes needed to complete the message
    PARSING --> REJECTED : malformed request line or oversized headers
    PARSING --> DISPATCHED : message complete, request event emitted
    DISPATCHED --> RESPONDED : res.end writes the constant body
    RESPONDED --> IDLE : persistence permitted, HTTP/1.1 without Connection close
    RESPONDED --> CLOSED : HTTP/1.0 or Connection close, and after HEAD
    IDLE --> PARSING : next request arrives on the reused socket
    IDLE --> CLOSED : 5 s idle expiry
    REJECTED --> CLOSED : runtime writes 400 or 431, then closes
    CLOSED --> [*]
```

| State | Who owns it | Evidence | Requirement |
|---|---|---|---|
| `SERVER_LISTENING` | Runtime socket on the wildcard address | Kernel listening entry on port 3000; a request to a non-loopback address returned 200 | F-001-RQ-001, F-001-RQ-002 |
| `EXITED_FAILED` | Runtime, after an unhandled `error` event | Exit 1 with the `EADDRINUSE` trace | F-001-RQ-003 |
| `EXITED_TERMINATED` | Runtime default signal handling | Exit 143 / 130; port free afterwards | F-005 |
| `SERVER_LISTENING → SERVER_LISTENING` (self-loop) | No program state | Ten sequential and fifty concurrent requests returned byte-identical bodies | F-002-RQ-005 |
| `IDLE` | Runtime keep-alive timer | `Keep-Alive: timeout=5`; reused socket observed | F-001-RQ-004 |
| `REJECTED` | Runtime HTTP parser | `400` and `431` responses | F-001-RQ-004 |

Neither machine has a state that the program writes, persists or reads back. `NOT_STARTED` through `SERVER_LISTENING` are observable only through the banner, the listening socket and the exit status; the connection states are observable only through response headers and connection behaviour.

### 4.4.8 Integration Sequence Diagram (Render-Validated Figure)

The figure in 4.4.6 must be read with its parser participant named `Parser`: a short alias beginning `Par` is tokenised by Mermaid as the `par` parallel-block keyword and the diagram fails to render. The figure below is the same interaction sequence with the alias corrected, and it parses cleanly under Mermaid 11 syntax; it supersedes the 4.4.6 figure wherever rendering matters. The interaction table in 4.4.6 applies unchanged.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Proc as Node process
    participant Srv as HTTP server
    participant Parser as HTTP parser
    participant Lis as Inline listener
    participant Cli as Caller
    Op->>Proc: node helloworld.js
    Proc->>Srv: require http, createServer, listen 3000
    Srv->>Srv: bind wildcard address on port 3000
    Srv-->>Proc: listening event
    Proc->>Op: stdout banner, 41 bytes
    Cli->>Srv: TCP connect to port 3000
    Cli->>Parser: request line, headers, optional body
    Parser->>Parser: validate request line and header size
    alt request rejected by the parser
        Parser-->>Cli: 400 Bad Request or 431, Connection close
        Note over Parser,Lis: the inline listener is never invoked
    else request accepted
        Parser->>Lis: request event with req and res
        Lis->>Lis: res.end of the 14-byte constant
        Lis-->>Cli: 200 OK, Date, Connection, Keep-Alive, Content-Length 14
        Cli->>Parser: optional next request on the same socket within 5 s
        Parser->>Lis: request event for the second message
        Lis-->>Cli: identical 200 response
    end
    Op->>Proc: SIGTERM
    Proc-->>Op: exit status 143, port released
```

All eight diagrams in this section were parsed with Mermaid 11 before publication; the seven figures in 4.4.1 to 4.4.5 and 4.4.7, and this one, parse without error.


## 4.5 References

- `helloworld.js` — the entire program: port literal `3000`, the inline request listener ending in `res.end('Hello, World!\n')`, and the `listen` callback that prints the readiness banner. Source for every workflow (W-01 to W-06), every decision label, the response header set and the shutdown behaviour.
- `README.md` — present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, absent from `jr_br_22dec` and `main`; establishes the only start path, `node helloworld.js`, and the absence of an install step.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — present on the same two branches; supplies the background-start procedure, the readiness and verification commands, the `kill -TERM <pid>` stop procedure, the load-listener `/proc/net/tcp6` probe and the §9.8 troubleshooting table used for the recovery procedures in 4.3.2 and 4.4.5.
- `blitzy/documentation/` — the only documentation folder in the repository; contains the Project Guide above.
- Repository branches `main`, `jr_br_22dec`, `jr_br_16nov_1` and `blitzy-380feb27-8694-4752-8839-b884419c6960` — used to confirm that the tracked tree holds one code file on every branch and that all later commits are documentation only.
- Runtime environment Node v22.23.5 — the version against which every observed value in this section was measured: bind-to-banner latency, request and burst timings, response headers, `400` and `431` rejections, keep-alive reuse, `EADDRINUSE` exit 1, and exits 143 and 130.
- Mermaid 11 parser — used to validate the syntax of all eight diagram figures in 4.4 before publication; no diagram in this section relies on Mermaid 10-only or pre-10 syntax.

No external web source was consulted for any behavioural claim in this section; every statement about runtime behaviour was reproduced against a running instance, and every statement about structure traces to the files listed above.


# 5. System Architecture

## 5.1 High-Level Architecture

The system has one component that the repository owns — a single 142-byte expression in `helloworld.js` — and it delegates every other architectural duty (socket acceptance, HTTP parsing, header synthesis, connection persistence, signal handling) to the Node.js runtime it runs on. This sub-section states that style, names the components and their ownership, traces the flows between them, and closes the set of external integration points.

### 5.1.1 System Overview

**Architecture style.** Simple_JS_2 is a single-process, single-tier, event-driven request–response service, delivered as one CommonJS source file. It is a monolithic deployment in the degenerate sense: there is no service decomposition, no layered interior (no presentation, business or data layer), no separate data tier, no message broker, no router or middleware pipeline, and no build artefact. The only structure that exists is the runtime's own HTTP stack, which the program composes and then leaves alone.

The complete composition is one statement at `helloworld.js:1`:

```javascript
require('http').createServer((req,res)=>res.end('Hello, World!\n')).listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'));
```

**Why this style.** The functional surface (F-001 through F-006 in §2.1–§2.2) resolves to one observable behaviour: every HTTP request, on any path and by any method, receives `200 OK` with a 14-byte constant body, after a startup banner announces readiness. Node's built-in `http` module already supplies the entire chain that behaviour needs — listening socket, HTTP/1.1 parser, header synthesis, keep-alive management, default signal semantics — so every additional architectural element would add cost without adding behaviour:

| Architectural option | What it would contribute here | Effect on the observed contract |
|---|---|---|
| Framework (Express, Fastify, Koa) | Routing, middleware, content negotiation, error envelopes | Nothing: the listener never reads `req`, so all four would be dead code; adds a manifest, a lockfile and an install step that the recorded scope forbids (§1.3) |
| Layered interior (controllers/services/repositories) | Separation of request handling from business logic | Nothing: there is no business logic beyond one `res.end` call and no data access to separate |
| Data tier (database, cache, queue) | State across requests | Nothing: no request is input-dependent and no state is retained (§3.5) |
| Configuration layer (env vars, files, flags) | Per-environment port/host tuning | Negative: it would replace deterministic behaviour with a runtime variable; `PORT` was probed and is ignored (§1.2.1) |
| API gateway or reverse proxy *inside* the repository | TLS, authn, rate limiting | Not possible in-process without dependencies the scope forbids; delegated to the host (ADR-005, §5.3.6) |

**Architectural principles.** Seven principles are visible in the code itself rather than asserted in documentation:

1. **Runtime as framework.** The built-in `http` module fills the server/adapter role; `require('module').builtinModules` confirms `http` ships with the runtime, so no third-party code executes (§3.2.1).
2. **Input-independent determinism.** The request object is passed to the listener but never dereferenced; the response body is a string literal, so no caller and no environment value can change the reply (§2.4.2).
3. **Zero ceremony.** No manifest, lockfile, `node_modules`, build step, test runner, linter or CI configuration exists in any commit; the source file is the deployment unit, and `node --check` is the only automated gate (§3.6.1–§3.6.2).
4. **Statelessness.** Nothing is stored: no file is written, no environment variable is read, no session, cookie, correlation id or in-memory counter exists (keyword scan of the tracked tree: `fs` 0, `process.env` 0, `cache` 0).
5. **Fail fast at the composition root.** No `error` listener is registered on the server object, so an unavailable port terminates the process with exit 1 and an unhandled `EADDRINUSE` trace before anything is served (§5.4.3).
6. **Inherit defaults rather than configure.** Binding uses `listen(3000)` with no host argument (wildcard, dual-stack); response headers, the 5-second keep-alive window and signal exit codes are all runtime defaults.
7. **Perimeter-owned security.** No TLS, authentication, authorisation, rate limiting or CORS handling exists in-process; exposure control belongs to the host firewall, proxy or orchestrator (§5.4.4).

**System boundaries and major interfaces.** The process boundary is narrow and entirely protocol- and OS-shaped:

| Boundary | Interface and contract | Direction |
|---|---|---|
| Network ingress | TCP port `3000`, wildcard bind (IPv6 `::` dual-stack per the kernel listening entry), plaintext HTTP/1.1; every request answered `200` with a 14-byte body | Inbound and response |
| Process lifecycle | OS signals `SIGTERM` (exit 143) and `SIGINT` (exit 130); exit 1 when the port is unavailable; no drain phase | Inbound signals, outbound exit status |
| Observability | One 41-byte readiness line on stdout, written once after bind; an unhandled-failure trace on stderr, failure path only | Outbound |
| Filesystem | Read-only access to `helloworld.js` at module load; no write anywhere at any point | Inbound, load-time only |
| Data / egress | None: no data store, broker, cache, external API, DNS lookup or outbound socket is contacted | Absent by construction |

**Architectural assumptions.** Documented because the architecture cannot enforce them:

- A Node.js runtime that parses ES2015 arrow functions and CommonJS is present on the host (first such release: Node 4.0.0); v22.23.5 is the verified release (§3.2.1), and no version is pinned in the repository.
- TCP port 3000 is free and the host runs a single instance; a second start exits 1 rather than negotiating another port.
- Callers speak HTTP/1.1 or HTTP/1.0; the runtime's parser is the only protocol authority, and it produces `400`/`431` for input it cannot accept.
- Consumers tolerate an untyped body: the response carries no `Content-Type` and no content negotiation.
- Consumers require no state to be retained between requests, since the process holds none.
- Network exposure, TLS termination, access control and observability aggregation are supplied outside this repository.
- The repository remains a single file: the recorded scope forbids adding a manifest, dependency, test or configuration file (§1.3.2).

**What the architecture is not.** No microservices or service mesh, no event bus or queue, no background workers or schedulers, no caching or data tier, no in-process gateway, no plugin or extension points, no exported module surface (`module.exports` never assigned), and no multi-environment topology. Every one of these absences was checked against the tracked tree rather than inferred: the tree lists exactly one file, and the keyword scan in §5.5's evidence base returns zero occurrences for each corresponding construct.

### 5.1.2 Core Components

Six components participate in the running system. Only one is repository code; the rest are instantiated by the runtime or owned by the host, which is why the component count is small and their relationships are fixed at load time.

| Component | Primary Responsibility | Key Dependencies | Integration Points & Critical Considerations |
|---|---|---|---|
| **C-1** Program file / composition root (`helloworld.js`) | Wires the server, listener and readiness notifier in one expression; the entire deployable unit | Node built-in `http`, `console` global | Loaded by the CommonJS loader; no exports, no configuration read. Any change is a whole-system change: port, banner text and body move together |
| **C-2** HTTP server object (runtime) | Accepts connections, parses requests, dispatches `request` events, frames responses, manages keep-alive | `net` socket layer, HTTP parser inside the runtime | Created by `createServer`, activated by `listen(3000)`; owns the only mutable state in the system (connection table, idle timers). No `error` listener registered by C-1 |
| **C-3** Request listener (inline arrow) | The sole application behaviour: calls `res.end('Hello, World!\n')` for every request | The `res` argument supplied by C-2 | Invoked once per parsed request; `req` never read; synchronous; no async work, no error path, cannot produce `5xx` |
| **C-4** Readiness notifier (inline `listen` callback) | Emits the one-line readiness banner exactly once after a successful bind | `console`, the `listening` event from C-2 | The only observability signal; fires on success only, so a failed start writes nothing to stdout |
| **C-5** Node.js runtime host (v22.23.5 verified; not pinned) | Event loop, TCP stack, HTTP parser, timer wheel, signal defaults, module resolution | Host OS | Supplies every capability the program does not implement; unpinned version is the one uncontrolled variable in the system |
| **C-6** Listening socket / port binding (runtime + OS) | Owns TCP port 3000 on all interfaces; the system boundary itself | Host network stack, port availability | Wildcard dual-stack bind; one owner per host; `EADDRINUSE` terminates the process with exit 1 |

Ownership split: C-1 contributes 142 bytes of source; C-3 and C-4 are the two inline arrows inside that statement; C-2 and C-6 are objects the runtime creates on the program's behalf; C-5 is the host platform. There is no component the program instantiates explicitly, and no component is shared with any other system.

### 5.1.3 Data Flow Description

Five flows exist. Only DF-3 carries a payload, and that payload is a compile-time constant; the other four are lifecycle, framing or diagnostic traffic.

| Flow | Path | Payload | Transformation |
|---|---|---|---|
| DF-1 Startup and readiness | `helloworld.js` → `listening` event → C-4 → stdout | 41-byte banner string | None; fixed text written once |
| DF-2 Request acceptance | Client → OS socket → C-2 parser → `request` event | Request line, headers, optional body | Bytes parsed into `req`/`res` objects by the runtime; every parsed field is discarded because C-3 never reads `req` |
| DF-3 Response synthesis | C-3 `res.end(string)` → C-2 response writer → socket → client | 14-byte `Hello, World!` plus LF | String serialised into an HTTP message; `Date`, `Connection`, `Keep-Alive` and `Content-Length: 14` are computed by the runtime |
| DF-4 Failure diagnostic | C-2 `error` event → runtime uncaught handler → stderr → exit 1 | Node's `EADDRINUSE` trace (26 lines observed) | None; runtime-generated text |
| DF-5 Connection persistence | C-2 ↔ client socket | No payload; the connection is held idle for 5 s | None; runtime keep-alive state |

**DF-1 — startup.** `require('http')` resolves the built-in synchronously from the runtime's module registry (no filesystem package lookup, no network). `createServer` allocates the server object and stores the listener. `listen(3000, callback)` asks the OS for the port on the wildcard address; on success the runtime emits `listening`, the callback runs, and `console.log` writes the banner. Observed startup cost is 28–46 ms to that line (§2.4.4), all of it runtime boot and bind.

**DF-2 — request acceptance.** A client connects to any host interface on port 3000. The runtime's net layer accepts the socket, the HTTP parser reads the request line and header block, and on success the runtime emits `request` and calls C-3 with `(req, res)`. This is the only point where external data enters the system, and it terminates immediately: `req` is never dereferenced, so paths, query strings, headers, cookies and bodies are parsed and dropped. A `POST` carrying a body returns the same 14 bytes as a bare `GET /` (§4.1.2). A request the parser cannot accept never reaches C-3 at all: the runtime answers `400 Bad Request` for a malformed request line and `431 Request Header Fields Too Large` for an oversized header block, then closes the connection.

**DF-3 — response synthesis.** The handler performs one call, `res.end('Hello, World!\n')`. The runtime then frames the message: a `200 OK` status line (the default), `Date` from the system clock, `Connection: keep-alive` with `Keep-Alive: timeout=5` for HTTP/1.1 that does not ask to close, `Content-Length: 14` from the byte length of the string, and the body itself. No `Content-Type` is emitted, so the reply is syntactically untyped. `HEAD` requests receive the headers without the body and without `Content-Length`; a request carrying `Connection: close`, and any HTTP/1.0 request, receives `Connection: close`. This is the sole transformation point in the system, and it is entirely HTTP framing performed by C-2 — no serialisation format, no schema mapping, no enrichment, no filtering.

**DF-4 — failure.** If the port is bound, the runtime emits `error` on the server object. No listener exists, so the event throws: the process writes a Node stack trace to stderr and exits 1 with no banner and no request served. This is the only failure flow in which the program's own lifecycle produces output.

**DF-5 — persistence of the connection.** After a response, an HTTP/1.1 connection returns to idle and is reused for the next request until the client closes it or the 5-second idle window expires. This state lives entirely in C-2; the program observes none of it.

**Data stores and caches.** None persist anything. Two runtime-resident artefacts play a cache-like role and neither is a cache tier: the CommonJS module cache holds `http` for the life of the process (loaded once), and the string literal in the code segment is the effective response "cache" — precomputed once, served byte-identically forever (md5 `bea8252ff4e80f41719ea13cdf007273` across requests and restarts, §2.4.7). Socket buffers and the connection table are the runtime's transient memory, not storage. No flow writes to disk, and no flow reads configuration.

### 5.1.4 External Integration Points

The integration surface is closed and small: one inbound protocol, one platform dependency, and two operator-facing channels. Nothing in the repository calls out, and no party outside the host is integrated by contract.

| System Name | Integration Type | Data Exchange Pattern | Protocol/Format & SLA Requirements |
|---|---|---|---|
| HTTP clients, browsers, probes, smoke tests | Inbound synchronous request–response over the network boundary | Client sends one request; server returns `200` with a 14-byte body; the socket may be reused for further requests within 5 s | HTTP/1.1 (and HTTP/1.0) over plaintext TCP port 3000, wildcard bind. No SLA is defined in the repository; availability equals process uptime, and observed loopback latency is 397 µs per request (§2.4.7) |
| Node.js runtime (C-5) | Host platform dependency, in-process API calls | Synchronous `require('http')`; `createServer`; `listen(3000, cb)`; `res.end(string)`; `console.log` | CommonJS module interface and Node's default HTTP behaviour. No version pinned in the repository; v22.23.5 verified. No registry, lockfile or package resolution involved |
| Host OS network stack (C-6) | Resource allocation and packet transport | Socket bind, accept, read/write, close; `error` event on bind failure | BSD sockets via the runtime's `net` layer; IPv6 wildcard listener serving IPv4-mapped clients. Port ownership is exclusive per host |
| Operator, process supervisor or orchestrator | Operational control and log collection | Signals in (`SIGTERM`, `SIGINT`); exit status and stdout/stderr lines out | POSIX signals; exit 143 / 130 for signals, 1 for bind failure; plain-text banner (41 bytes) and Node trace on stderr. No health endpoint, no metrics port, no structured log format |
| Upstream proxy, firewall, load balancer (consumer-supplied) | Perimeter control for TLS, access control, rate limiting | Terminates TLS and forwards plaintext HTTP to port 3000; its access log is the only request audit trail | Not defined in or by this repository; the program neither reads forwarded headers nor emits CORS, `Allow`, security or caching headers |
| Data stores, brokers, caches, third-party APIs, package registries | None | — | None exist: the history-wide path list is exactly `helloworld.js`, `README.md` and one project-guide document, and the keyword scan finds no client library of any kind |

Two properties of that table matter architecturally. First, the only *functional* integration is the inbound HTTP contract, and it is one-directional in effect: the request is consumed by the runtime and discarded, so the integration carries no data into the system. Second, the two operational integrations (supervisor and operator) depend on text and exit codes rather than on any programmatic interface — the banner is the readiness gate, and the exit status is the shutdown contract (§3.6.5). Consumers who need more — TLS, authentication, request logs, health semantics, per-path status codes — must supply it in front of port 3000, because neither the program nor its dependency exposes an extension point where it could be added.


## 5.2 Component Details

Each component below is described against the same five dimensions the architecture requires of it: purpose, technology, interfaces, persistence and scaling. Two of the six are defined by repository code (C-1 and the two inline arrows it contains); the rest are runtime or host components whose behaviour the program depends on without configuring.

### 5.2.1 C-1 — Program File and Composition Root

`helloworld.js` is the entire application. Evaluating it is the deployment act: one expression statement composes the server, attaches the listener, binds the port and registers the readiness callback, then hands control to the event loop.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Act as the composition root: resolve the `http` module, create the server, attach C-3, request the port through C-6, register C-4. It also defines the response contract, since the greeting literal lives inside it. It exports nothing and defines no functions, variables or types |
| Technology and frameworks | JavaScript with ES2015 arrow functions, executed as CommonJS by Node.js; zero third-party libraries, no transpilation, no bundler, no build output. Total size 142 bytes, one line, no comment on `main` and `jr_br_22dec`; 242 bytes with a one-line JSDoc summary on the two documentation branches |
| Key interfaces and APIs | Node's module-loading interface (`require`) is the only inbound interface; the process entry point (`node helloworld.js`) is the only invoking method. Outbound calls: `require('http')`, `createServer(listener)`, `listen(3000, callback)`, and indirectly `res.end(string)` and `console.log(string)`. No importable surface exists for another module to call |
| Data persistence | None. The file is read once by the loader and never written; no configuration file, environment variable or argument is read (`process.env` and `PORT` do not appear in the tracked tree) |
| Scaling and change surface | Replication is by process, not by code: the artefact is byte-identical everywhere, and scale-out is limited by the port literal (one instance per host). Four values must move together on any change: the port in `listen(3000, …)`, the same port inside the banner text, the body literal, and the README run command (§3.6.5) |

### 5.2.2 C-2 — HTTP Server Object

The server object is the system's only stateful component. The program creates it and never touches it again; every connection, parse, dispatch and header it produces is runtime behaviour.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Accept TCP connections, parse HTTP/1.1 (and HTTP/1.0) messages, emit `request` events, frame and write responses, apply `HEAD` body suppression, manage keep-alive and idle timers, and emit `listening` or `error`. It performs no routing, filtering, logging, authentication or compression |
| Technology and frameworks | Node.js built-in `http` module (no package version applies) on Node v22.23.5: HTTP parser llhttp 9.4.4, event loop and I/O on libuv 1.51.0, V8 12.4.254.21. Nothing in the repository configures it — no options object is passed to `createServer`, no server timeout, backlog or header limit is set |
| Key interfaces and APIs | `createServer(listener)` and `listen(port, callback)` are the two configuration calls the program makes; `'listening'`, `'request'` and `'error'` are the three events it can emit, of which the program subscribes to two. Response-side surface actually exercised is `res.end(string)`; `writeHead`, `setHeader` and `write` are never called, so status `200` and the default header set are inherited |
| Data persistence | In-memory only: the connection table, per-connection parser state and the 5-second keep-alive timer wheel. No write reaches disk, no state outlives the process, and no state is shared with any other component |
| Scaling and capacity | Single-threaded event loop; concurrency is unbounded in configuration terms and bounded in practice by the runtime. Measured: 50 concurrent requests in 21 ms, ~49.8 MB idle RSS, 397 µs per loopback request (§2.4.7). Horizontal scale requires distinct hosts because the port is a literal |
| Failure behaviour and critical considerations | A bind failure emits `error` with no listener registered, which throws and exits 1. Parser-level rejections (`400`, `431`) are produced without the listener being invoked. Because response headers are defaults, the reply carries no `Content-Type`, and no security, caching or CORS headers can be added without source changes |

### 5.2.3 C-3 — Request Listener

The listener is the only application logic in the system: an anonymous arrow function whose whole body is one call. It is where the program's determinism is enforced, because it never reads the request it is given.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Produce the response for every request: call `res.end('Hello, World!\n')`. It deliberately performs no inspection of method, path, query string, headers, cookies or body, no access control, no content negotiation, no logging and no error handling |
| Technology and frameworks | Plain JavaScript arrow function in the same single file; synchronous, no `async`/`await`, no promise, no callback, no timer. It closes over no variable, so it retains no state between invocations |
| Key interfaces and APIs | Signature `(req, res) => void` as required by the `request` event. Only `res.end(string)` is used; the `req` parameter is never dereferenced, which is why every path and every method returns the same 14 bytes, and why no `5xx` is reachable |
| Data persistence | None — no closure state, no module-level variables, no cache, no session, no counter. Request bodies are never read, so handler memory does not grow with request size |
| Scaling and change surface | Constant work per request (one write call), constant memory, no contention because nothing is shared. The greeting is a compile-time constant, so changing it changes every consumer assertion at once and no test guards the change (§2.4.2) |

### 5.2.4 C-4 — Readiness Notifier

The second inline arrow is the system's entire observability surface: a callback passed to `listen` that writes one fixed line when, and only when, the port has been bound.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Announce readiness to the operator or supervisor exactly once per process start; its presence is the success signal and its absence the failure signal. It is not a request log, health probe, metric emitter or error handler |
| Technology and frameworks | The `console` global writing to stdout; no logger library, no log levels, no timestamps, no JSON structure, no log rotation or destination configuration |
| Key interfaces and APIs | Passed as the second argument of `listen(3000, callback)` and invoked by the runtime's `listening` event with no arguments. Output is the fixed string `Server running at http://127.0.0.1:3000/` plus a newline (41 bytes) |
| Data persistence | None; stdout is the only sink, and nothing is written to disk by the program |
| Scaling and change surface | One line per process start, so volume is independent of traffic and logging can never become a bottleneck. The banner duplicates the port literal, and any supervisor gating on the exact text must be updated if the wording changes (§2.4.3) |

### 5.2.5 C-5 — Node.js Runtime Host

The runtime is the platform component that supplies everything the program does not implement, and the one dependency the repository does not pin.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Provide the module registry that resolves `http`, the event loop that drives callbacks, the TCP stack and HTTP parser behind C-2, the timer wheel for keep-alive, default signal handling, and the stdout/stderr channels used by C-4 and by failure traces |
| Technology and frameworks | Node.js — v22.23.5 verified in the validating environment, no version stated in the repository (no `engines`, `.nvmrc` or `.node-version`). The program needs only ES2015 arrow functions and CommonJS, so Node 4.0.0 is the first release that can run it |
| Key interfaces and APIs | Built-in modules (`http`, `net`, `events` indirectly), the CommonJS `require` contract, `process` exit and signal semantics, and the `console` global. No native addon, no npm package and no registry call is involved |
| Data persistence | None; the runtime keeps its own heap (~49.8 MB RSS idle) and writes nothing on the program's behalf |
| Scaling and change surface | Vertical only within a process; concurrency is the event loop's, and memory is dominated by runtime baseline rather than by request load. The unpinned runtime version is the system's single uncontrolled variable: a major upgrade changes parser limits, default headers and HTTP behaviours that consumers may observe |

### 5.2.6 C-6 — Listening Socket and Port Binding

The bound socket is the system boundary. It is created by the runtime, on the program's request, and owned by the OS thereafter.

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Reserve TCP port 3000 exclusively, accept inbound connections on every host interface and carry request and response bytes. It is the sole ingress from the outside world and the only resource whose availability decides whether the process starts |
| Technology and frameworks | TCP sockets through the runtime's `net` layer on libuv 1.51.0; IPv6 wildcard listener serving IPv4-mapped clients. No TLS, no Unix domain socket, no file descriptor or port passed in from a manager |
| Key interfaces and APIs | `server.listen(3000, callback)` with no host argument, so the wildcard address applies. The kernel listening entry observes as `::` on port 3000 in state `0A`; the port also answers on non-loopback addresses and on `127.0.0.2`, confirming the wildcard bind |
| Data persistence | Kernel socket state only: the listening entry, the accept queue and per-connection buffers. Nothing survives process termination, and no port reservation is written to a pid file or lock |
| Scaling and change surface | One instance per host: a second bind fails with `EADDRINUSE` and exits 1, and there is no `SO_REUSEPORT` or clustering path in the source. Exposure is decided entirely outside the program — the socket is open on all interfaces and the host firewall or a fronting proxy must narrow it (§2.4.1) |

### 5.2.7 Component Interaction Diagram

The diagram shows the six components and the four channels between them: the network path, the request dispatch, the readiness write and the signal/exit channel. The repository artefact is confined to one subgraph, which makes visible how little of the runtime interaction it participates in.

```mermaid
flowchart TD
    Client(["HTTP client, browser or probe"])
    Operator(["Operator or process supervisor"])

    subgraph HostBoundary["Host boundary"]
        NetStack["OS network stack<br/>wildcard port 3000, dual-stack"]
        OutChannels["stdout and stderr channels"]
        SignalPath["Signal delivery<br/>SIGTERM, SIGINT"]
    end

    subgraph RuntimeLayer["Node.js runtime - v22.23.5 verified"]
        HttpModule["Built-in http module<br/>llhttp 9.4.4, libuv 1.51.0"]
        ServerObject["C-2 HTTP server object<br/>connections, idle timers"]
        ResponseWriter["Response writer<br/>status line and default headers"]
        HttpModule --> ServerObject
        ServerObject --> ResponseWriter
    end

    subgraph RepoArtefact["Repository artefact - helloworld.js"]
        CompositionRoot["C-1 composition root<br/>single expression statement"]
        Listener["C-3 request listener<br/>res.end of the constant"]
        Notifier["C-4 readiness notifier<br/>console.log banner"]
    end

    Client -->|"request: any path, any method"| NetStack
    NetStack --> ServerObject
    ServerObject -->|"request event"| Listener
    Listener -->|"res.end with 14-byte literal"| ResponseWriter
    ResponseWriter -->|"200, four headers, 14 bytes"| NetStack
    NetStack --> Client
    CompositionRoot -->|"createServer listener"| ServerObject
    CompositionRoot -->|"listen 3000"| NetStack
    ServerObject -->|"listening event"| Notifier
    Notifier -->|"41-byte readiness line"| OutChannels
    ServerObject -.->|"unhandled error event trace"| OutChannels
    Operator -->|"SIGTERM or SIGINT to the pid"| SignalPath
    SignalPath -.->|"default termination, exit 143 or 130"| ServerObject
    Operator -.->|"reads readiness line as the gate"| OutChannels
```

| Interaction | Mechanism | Architectural significance |
|---|---|---|
| Client → network stack → C-2 | TCP accept plus HTTP parse, both runtime-side | The program cannot observe, refuse or route a request; it only sees the `request` event |
| C-2 → C-3 → response writer | `request` event, one synchronous `res.end`, then runtime framing | One hop, no intermediaries, no middleware, no asynchronous continuation |
| C-1 → C-2 → C-4 | Composition at load, then `listening` back into the inline callback | Readiness is a push signal, not a polled endpoint; there is no health API to call |
| C-2 ⇢ stdout / OS ⇢ C-2 | Unhandled `error` trace; default signal termination | Both failure and shutdown paths bypass program code entirely, which is why they are unconfigurable (§4.4.7) |

### 5.2.8 State Transition Model

Three transitions matter architecturally: composition, bind and dispatch. The model below tracks the composed server component from load to termination; the full process-lifecycle and per-connection machines are specified in §4.4.7 and are not repeated here.

```mermaid
stateDiagram-v2
    [*] --> LOADED : CommonJS loader evaluates helloworld.js
    LOADED --> COMPOSED : require http resolves the built-in module
    COMPOSED --> CREATED : createServer stores the inline listener
    CREATED --> BINDING : listen 3000 with no host argument
    BINDING --> LISTENING : wildcard bind succeeds, listening event emitted
    BINDING --> FAILED : EADDRINUSE, error event has no listener
    LISTENING --> READY : C-4 writes the 41-byte banner
    READY --> SERVING : request event dispatched to C-3
    SERVING --> READY : res.end completes, no program state retained
    READY --> TERMINATED : SIGTERM, default termination, exit 143
    READY --> TERMINATED : SIGINT, default termination, exit 130
    SERVING --> TERMINATED : signal during an exchange, response cut
    FAILED --> [*] : exit 1, port left with the other owner
    TERMINATED --> [*] : exit 143 or 130, port released
```

| State | Owning component | Transition trigger | Observable evidence |
|---|---|---|---|
| `COMPOSED` / `CREATED` | C-1 | Evaluation of the single expression | None — no output and no socket yet; a failure here surfaces only as a syntax error under `node --check` |
| `BINDING` | C-2 and C-6 | `listen(3000, …)` | Brief; 28–46 ms from process start to the banner on success |
| `READY` | C-4 | `listening` event | The 41-byte banner on stdout; the documented readiness gate (§3.6.6) |
| `SERVING` | C-3 | `request` event | `200` with four headers and 14 bytes; no state change, so the state returns to `READY` unchanged |
| `FAILED` | C-2, because no `error` listener exists | `EADDRINUSE` | Exit status 1, empty stdout, 26-line stderr trace |
| `TERMINATED` | Runtime default signal handling | `SIGTERM` / `SIGINT` | Exit 143 / 130 with the port immediately reusable; no drain state exists |

### 5.2.9 Sequence Diagram — Cold Start and First Served Request

The key flow of the architecture is the one that takes a host from no process to a served request. The sequence separates what the program does (three calls plus one `console.log`) from what the runtime does on its behalf, and marks where request content stops.

```mermaid
sequenceDiagram
    autonumber
    participant OPS as Operator
    participant RT as Node runtime
    participant HTTP as Built-in http module
    participant SRV as Server object
    participant LIS as Inline listener
    participant RSW as Response writer
    participant CLI as Client
    OPS->>RT: node helloworld.js
    RT->>HTTP: require http, resolved from the runtime registry
    RT->>SRV: createServer with the inline listener
    RT->>SRV: listen 3000, no host argument
    SRV->>SRV: bind wildcard TCP port 3000
    SRV-->>RT: listening event
    RT->>OPS: console.log banner, 41 bytes, readiness gate
    CLI->>SRV: TCP connect and HTTP/1.1 request
    SRV->>SRV: parse request line and header block
    SRV->>LIS: request event with req and res
    LIS->>RSW: res.end with the 14-byte literal
    RSW-->>CLI: 200 OK, Date, Connection, Keep-Alive, Content-Length 14, body
    Note over SRV,LIS: req is never read, so request content stops at the parser
    CLI->>SRV: optional next request on the same socket within 5 s
    SRV->>LIS: request event for the second message
    LIS-->>CLI: byte-identical 200 response
    OPS->>RT: SIGTERM
    RT-->>OPS: exit status 143, port released
```

| Step group | What the program contributes | What the runtime contributes | Constraint it imposes on consumers |
|---|---|---|---|
| 1–7, composition and readiness | `require`, `createServer`, `listen`, the banner callback | Module registry, socket bind, `listening` event | A supervisor must read stdout (or probe the port) before sending traffic; there is no health endpoint to poll |
| 8–14, request and response | The `res.end` literal only | Parse, dispatch, header synthesis, framing | Every request gets `200` and 14 bytes, so path- or method-based assertions carry no signal |
| 15–17, reuse | Nothing | Keep-alive state and the 5-second idle timer | A client may reuse the socket; the program is unaffected either way |
| 18–19, shutdown | Nothing (no signal handler exists) | Default termination and socket teardown | No drain phase: in-flight responses are cut when the signal arrives |


## 5.3 Technical Decisions

The repository contains no architecture decision record, and a search of every tracked file finds no design document of any kind. The records below are therefore reconstructed from the code and from its observed behaviour, and each is marked with that provenance. They are ordered so that the style decision frames the six that follow it.

### 5.3.1 Decision Summary

| ID | Decision | Status | Trade-off accepted |
|---|---|---|---|
| ADR-001 | Single-file monolith on the Node.js built-in `http` module; no framework, no layering, no build | Accepted, implicit in `helloworld.js:1` and in the absence of any manifest (§3.2.4) | No routing, logging, validation or extension point can be added without editing the file, which the recorded scope discourages |
| ADR-002 | Synchronous HTTP request–response as the only communication pattern; no messaging, streaming or async work | Accepted, implicit in the single `res.end` call | No server push, no long-running work, no webhook or subscription surface |
| ADR-003 | No data storage tier: no database, file, queue or object store | Accepted, implicit in the absence of any client library and of any write | Nothing survives the process; consumers must supply any history or audit |
| ADR-004 | No caching tier; the response literal is the effective cache, and no HTTP cache directives are emitted | Accepted, implicit in the constant body and in the four-header response | No revalidation, no `304`, no CDN validators; every request costs the same trivial work |
| ADR-005 | Security delegated to the perimeter: no TLS, authentication, authorisation, rate limiting or security headers in-process | Accepted, implicit in the keyword scan (`tls`, `auth`, `crypto`, `helmet`, `cors`: 0 occurrences) and in the wildcard bind | Anyone who reaches port 3000 reads the greeting; confidentiality, integrity and audit depend entirely on the host |
| ADR-006 | Literal port 3000, wildcard bind, one bind attempt at load, and no `error` listener — a start failure exits 1 | Accepted, implicit in `listen(3000, …)` with no host argument and no error handler | One instance per host; a second start crashes with a trace; no dynamic port for container platforms |
| ADR-007 | Lifecycle delegated to runtime defaults: no signal handler, no drain phase, exit 143 or 130 | Accepted, implicit in the absence of `process.on` | In-flight requests are cut at shutdown and no shutdown message is emitted |

### 5.3.2 ADR-001 — Architecture Style: Single-File Monolith on the Built-in HTTP Module

- **Context.** The system must answer every HTTP request with one constant reply and announce readiness; the recorded scope forbids adding a manifest, dependency, test or configuration file (§1.3.2); and the deliverable was documentation around an existing 142-byte program.
- **Decision.** Compose the whole system in one CommonJS expression: built-in `http`, one inline listener, one inline readiness callback. No framework, no layered interior, no dependency injection, no exported module surface, no build step.
- **Rationale.** Node's `http` module already supplies the listening socket, HTTP/1.1 parsing, header synthesis and keep-alive. A framework's capabilities — routing, middleware, validation, content negotiation — all presuppose a request that is read, and this listener never reads one, so every such capability would be dead code. A layered design would separate responsibilities that do not exist: there is no business rule beyond one `res.end`, and no data access to isolate.
- **Rejected alternatives.** *Express/Fastify/Koa*: adds a manifest, lockfile, install step and transitive audit surface for zero behavioural change (§3.2.4). *Layered controller/service structure*: introduces files and indirection around a single call, contradicting the single-file rule. *Function-as-a-service handler*: no platform, runtime contract or deployment descriptor is defined in the repository, so the decision would have no evidence base.
- **Consequences.** Zero dependency and supply-chain surface, no install or compile step, and a 142-byte artefact that is byte-identical everywhere. In exchange the system has no extension point: adding a route, a log line, a header or a metric requires editing the one statement, and `node --check` is the only automated guard against a bad edit (§3.6.4).

### 5.3.3 ADR-002 — Communication Pattern: Synchronous Request–Response

- **Context.** A caller needs a reply and there is no downstream participant — no service, broker, queue or datastore — for the request to be delegated to.
- **Decision.** One synchronous exchange per request: the runtime parses, dispatches, the listener writes the body with a single `res.end`, and the response is framed and flushed. Persistence of the connection is the runtime's HTTP/1.1 keep-alive default with a 5-second idle window. There is no asynchronous continuation, no callback chain, no promise, no timer and no outbound call.
- **Rationale.** With no downstream dependency, an asynchronous pattern would add state and failure modes without adding throughput: the handler's work is one string write, and observed end-to-end loopback latency is 397 µs with first byte at 369 µs (§2.4.7). Keep-alive is inherited rather than implemented, so connection reuse costs no code.
- **Rejected alternatives.** *Message queue or event bus*: no producer, consumer or event schema exists. *Server-sent events or WebSocket*: no event source and no client state to push. *gRPC*: requires a dependency, a schema and HTTP/2 — all outside scope. *Fire-and-forget with `202`*: the system has no work to complete later, and `202` would break the one contract consumers rely on.
- **Consequences.** The system is simple to reason about and cannot deadlock, queue or stall behind a dependency. It also cannot stream, push, batch, retry or defer: any consumer needing progress or push semantics must build them elsewhere. Connection reuse semantics (5 s idle) are fixed by the runtime rather than tuned.

### 5.3.4 ADR-003 — Data Storage: No Persistence Tier

- **Context.** The reply does not depend on stored data, no request is recorded, and no state is carried between requests.
- **Decision.** Store nothing. No database, embedded store, file write, log file, cache, session or counter exists; the program reads only its own source file at load and reads no configuration.
- **Rationale.** Persistence buys durability across restarts, and the system has nothing whose durability matters: the response is a compile-time constant, so a restart is indistinguishable to a consumer (md5 `bea8252ff4e80f41719ea13cdf007273` before and after restart, §2.4.7). Adding a store would introduce a credential, a connection, a schema, a migration path and an availability dependency inside a program whose whole value is that it has none of those.
- **Rejected alternatives.** *Embedded database (SQLite or similar)*: adds a native or JS dependency and a schema for data that does not exist. *File-based request log*: writes on the request path, creates disk and permission dependencies, and requires rotation — deferred to the host's log collector instead. *In-memory store*: nothing is read back, so it would be written and never consulted.
- **Consequences.** Recovery point objective is effectively zero because there is no data to lose; recovery time is the process start time; there is no schema, credential or migration to manage. The cost is that the system keeps no history: request accounting, audit and trend analysis must come from the fronting proxy or the host's log pipeline (§5.4.2).

### 5.3.5 ADR-004 — Caching Strategy: Constant Response, No Cache Tier

- **Context.** The response body is the same 14 bytes for every request and every caller.
- **Decision.** Cache nothing at the architectural level. The string literal in the handler is the only "cached" artefact — precomputed at load and served byte-identically — and no `ETag`, `Last-Modified`, `Cache-Control`, `Expires` or conditional-request handling is emitted or read.
- **Rationale.** Caching exists to avoid recomputation, and there is no computation to avoid: the handler allocates a constant and writes it. A cache tier would sit behind a lookup that already costs less than the lookup itself, and HTTP cache validators would require source changes plus state (a version or timestamp) that the system deliberately does not hold.
- **Rejected alternatives.** *In-memory response cache*: a map lookup that replaces a string literal — no gain, and it introduces mutable state. *Conditional GET with `ETag`/`304`*: would emit headers and read `If-None-Match`, breaking the input-independence that makes the service deterministic, and would need a validator the program does not have. *CDN or reverse-proxy caching*: a legitimate consumer-side choice, but it lives outside the repository and must be configured there.
- **Consequences.** Every request pays the same trivial cost, so behaviour is uniform under load (50 concurrent requests in 21 ms, §2.4.7). Consumers cannot revalidate or receive `304 Not Modified`, no validator exists for a downstream cache to key on, and the only reuse optimisations in effect are the runtime's `Content-Length` framing and connection keep-alive.

### 5.3.6 ADR-005 — Security Mechanisms: Perimeter-Owned

- **Context.** The service binds all interfaces on plaintext port 3000 and exposes one public, non-sensitive constant. It has no user, credential, session or protected resource.
- **Decision.** Implement no security mechanism in-process: no TLS, no authentication, no authorisation, no session or token handling, no rate limiting, no CORS, no security headers and no request validation. Exposure control is delegated to the host firewall, a fronting proxy or the orchestrator.
- **Rationale.** The strongest available security property comes from the handler's shape rather than from controls: because `req` is never dereferenced, the request has no parsing surface inside the program, no injection sink, no upload handling and no data to disclose. Adding authentication would also defeat the service's purpose as a network-path probe, since any caller must be able to obtain the greeting. TLS cannot be added without a certificate lifecycle and a dependency the scope forbids.
- **Rejected alternatives.** *mTLS or bearer-token check in the handler*: requires credentials, comparison logic and a rejection path — the last of which the handler cannot reach, since it never inspects the request. *TLS termination in-process*: needs `https`, a key, a certificate and renewal. *Reverse proxy inside the repository*: the repository has no server configuration, container or manifest to hold one.
- **Consequences.** Confidentiality, integrity, client authentication, rate limiting and audit are all absent at the process boundary; anything that can reach TCP 3000 reads the greeting. The compensating controls are host-level and must be verified there: bind confinement by firewall or private network, TLS and authentication at the proxy, access logging at the proxy, and DoS protection in front of the port. These obligations are recorded as accepted risks in the project guide's register and are not enforceable from this repository.

### 5.3.7 ADR-006 — Configuration, Binding and Startup Failure

- **Context.** The port must be known before start; the process must be able to run on any host with Node installed and nothing else configured.
- **Decision.** Hard-code port `3000`, pass no host argument so the runtime binds the wildcard address, attempt the bind once during module evaluation, and register no `error` listener — a bind failure therefore throws and the process exits 1.
- **Rationale.** A literal port makes the artefact host-independent and keeps the banner, the README command and the code in agreement without a configuration layer. Probing showed that `PORT=4000` is ignored, which confirms the configuration surface is deliberately empty (§1.2.1). Fail-fast is the only coherent policy for a service whose readiness signal is a banner: an instance that could not bind must not appear to be running, and a silent retry loop would hide the one failure an operator must see.
- **Rejected alternatives.** *`PORT` environment variable*: rejected — no environment variable is read, and adding one contradicts the determinism the project documents. *Command-line argument*: same objection, plus it desynchronises the banner text. *Retry with backoff*: would leave a running process that answers nothing, and would suppress the `EADDRINUSE` evidence an operator needs. *Cluster or `SO_REUSEPORT`*: no such code exists, and it would require shared state the system does not have.
- **Consequences.** One instance per host, and a second start fails loudly with a 26-line trace and exit 1 — a predictable, diagnosable behaviour rather than a silent partial start (§4.1.2, EP-1). Restart on the same host requires the old process to be stopped first, and container platforms cannot rely on a dynamic port.

### 5.3.8 ADR-007 — Lifecycle and Shutdown: Runtime Defaults, No Drain

- **Context.** The process holds no state, owns one socket and serves requests that complete in microseconds.
- **Decision.** Register no signal handler, no shutdown hook and no pid file. Let the runtime's default termination close the socket: `SIGTERM` exits 143 and `SIGINT` exits 130, with the port immediately reusable.
- **Rationale.** With no state to flush, no connection to drain meaningfully and no downstream resource to release, a handler would add code whose only effect would be to delay exit. Default handling also makes the port release deterministic, which is what enables immediate restart.
- **Rejected alternatives.** *`SIGTERM` handler calling `server.close()` with a drain timeout*: would preserve in-flight requests at the cost of a configurable grace window, an exit path and state the project does not keep. *Pid file or lock*: introduces a stale-file failure mode for a process that a supervisor already tracks. *Self-termination on an idle timer*: no timer exists and none is wanted.
- **Consequences.** In-flight exchanges are cut at signal time and no shutdown message is emitted, so a supervisor must not assume a drain window. Because nothing is written on exit, no partial record can persist and restart is safe; the operator procedure is to retain the child pid at launch (`node helloworld.js > server.log 2>&1 &`) and send `kill -TERM` to it (§3.6.6).

### 5.3.9 Decision Tree

The tree records how the decisions above follow from the requirement rather than from preference: each "no" branch is the property that made the simpler option sufficient, and each rejected branch names the capability that would have required components outside the recorded scope.

```mermaid
flowchart TD
    Start{"What must the service do?"}
    Start -->|"return one fixed reply to any request"| Q1{"Does any request field change the reply?"}
    Q1 -->|"yes"| X1["Rejected: would need routing, parsing<br/>and validation code in the handler"]
    Q1 -->|"no"| Q2{"Is any state needed across requests?"}
    Q2 -->|"yes"| X2["Rejected: would need a data tier,<br/>schema, credentials and migrations"]
    Q2 -->|"no"| Q3{"Must the port or host be configurable?"}
    Q3 -->|"yes"| X3["Rejected: config layer contradicts<br/>determinism and the recorded scope"]
    Q3 -->|"no"| A1["ADR-001 single file on built-in http<br/>ADR-006 literal port, wildcard bind"]
    A1 --> Q4{"Is the reply computed from stored data?"}
    Q4 -->|"yes"| X4["Rejected: no store exists<br/>ADR-003, ADR-004"]
    Q4 -->|"no"| A2["ADR-003 no storage tier<br/>ADR-004 constant response as its own cache"]
    A2 --> Q5{"Must the service protect its own resources?"}
    Q5 -->|"yes"| X5["Rejected: no protected resource,<br/>and credentials would break probe use"]
    Q5 -->|"no"| A3["ADR-005 perimeter-owned security"]
    A3 --> Q6{"Must shutdown drain in-flight requests?"}
    Q6 -->|"yes"| X6["Rejected: needs a signal handler,<br/>grace window and drain state"]
    Q6 -->|"no"| A4["ADR-007 runtime-default lifecycle<br/>exit 143 or 130, port released"]
```

### 5.3.10 ADR Dependency Map

The style decision is the root: each later decision is either a direct consequence of it or a boundary it forces.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Single-file monolith<br/>on built-in http"]
    ADR002["ADR-002<br/>Synchronous request-response"]
    ADR003["ADR-003<br/>No data storage tier"]
    ADR004["ADR-004<br/>No caching tier"]
    ADR005["ADR-005<br/>Perimeter-owned security"]
    ADR006["ADR-006<br/>Literal port, wildcard bind,<br/>fail-fast startup"]
    ADR007["ADR-007<br/>Runtime-default lifecycle,<br/>no drain"]
    ADR001 -->|"no downstream participant"| ADR002
    ADR001 -->|"no client library permitted"| ADR003
    ADR003 -->|"nothing to recompute or revalidate"| ADR004
    ADR001 -->|"no extension point in the statement"| ADR005
    ADR005 -->|"exposure decided outside the process"| ADR006
    ADR001 -->|"no state to flush"| ADR007
    ADR006 -->|"fail-fast precedes any lifecycle hook"| ADR007
```

| Relationship | Why it holds |
|---|---|
| ADR-001 → ADR-002, ADR-003, ADR-005, ADR-007 | The single-statement composition leaves no place to host queueing, storage, security middleware or a signal handler without breaking the one-file rule |
| ADR-003 → ADR-004 | With nothing stored and nothing computed, a cache tier has no miss to avoid and no validator to key on |
| ADR-005 → ADR-006 | Because access control is perimeter-owned, the process itself binds openly and the host must narrow exposure; the literal port is what any proxy rule addresses |
| ADR-006 → ADR-007 | Fail-fast binds the start path; with no configuration and no state, shutdown needs no hook either — both ends of the process lifecycle are runtime defaults |


## 5.4 Cross-Cutting Concerns

Cross-cutting capability in this system is almost entirely absent by construction, and the absences are architectural decisions rather than gaps: with no dependencies, no state and no request inspection, there is nothing for most cross-cutting machinery to attach to. Each sub-section below states what exists, what does not, and what a consuming deployment must supply instead.

### 5.4.1 Monitoring and Observability

Observability rests on four signals, none of which is instrumentation: one banner line, the exit status, the response itself and the kernel's socket table.

| Signal | Where it is observed | What it establishes | Limitation |
|---|---|---|---|
| Readiness banner | stdout, once, 28–46 ms after start | The port is bound and the event loop is running | Written only on success; a failed start leaves stdout empty and writes only to stderr |
| Exit status | Supervisor or shell | `0` never occurs; `1` means start failure, `143`/`130` mean signal termination | Carries no reason beyond the code and the accompanying stderr trace |
| Response assertion | Any probe: `status=200 bytes=14` | The process is serving the documented contract | True for every path and method, so it proves liveness of the port, not of any behaviour |
| Listening socket | Host: `/proc/net/tcp6` entry on port 3000, state `0A` | The port is owned and accepting | Host-level only; not visible from inside the program |

Not present anywhere in the repository: metrics endpoints or counters, health or readiness routes, request tallies, latency histograms, error rates, resource gauges, structured events, and any dependency on an observability library. The keyword scan finds no such construct, and the banner is the only write the program ever performs.

Two consequences follow for monitoring design. First, **path-based health checks carry no information**: `/health`, `/ready` and a deep nonexistent path all return `200` with the same 14 bytes, so a check must assert the body length (or the byte count) rather than the status alone, and a TCP connect test is usually sufficient. Second, **the readiness gate is a stdout line, not an endpoint**: a supervisor must capture stdout and either wait for `Server running at http://127.0.0.1:3000/` or poll the port, because there is nothing to call. Alerting therefore has three meaningful conditions — banner absent within a grace window, process exit 1, port not listening — plus whatever a fronting proxy or host collector adds.

### 5.4.2 Logging and Tracing

The program logs once per process lifetime. There is no request log, no log level, no timestamp, no structured field and no correlation identifier, so the only per-request record available in any deployment is the access log of a proxy placed in front of port 3000.

| Channel | Produced by | Content | When |
|---|---|---|---|
| stdout | C-4, the `listen` callback | `Server running at http://127.0.0.1:3000/` plus LF, 41 bytes | Once, after a successful bind |
| stderr | The runtime, not the program | Unhandled `EADDRINUSE` stack trace, 26 lines observed | Failure path only, immediately before exit 1 |
| Application log file | Nothing | No file is written at any point | Never |
| Request access log | Nothing | `req` is never read, so no method, path, status, duration or client address is available to the program | Never |
| Distributed trace | Nothing | No trace id, span, context propagation or exporter exists | Never |

Three implications are architectural rather than cosmetic. **Traffic volume is invisible from inside the system**: the banner volume is constant regardless of load, so an operator cannot distinguish an idle instance from a saturated one without external measurement. **Failures after boot leave no trace**: because the handler performs no operation that can fail, there is nothing to log, and a client disconnect is discarded by the runtime silently. **Correlation is impossible**: no request identifier is generated or propagated, so a caller cannot be traced to a response except by timing at the proxy.

The practical logging strategy is therefore the inverse of the usual one: retain stdout and stderr at the supervisor (the banner's presence and the trace's content are both diagnostic), terminate at a proxy that records requests, and treat the program's own output as a start-up event stream rather than a log.

### 5.4.3 Error Handling Patterns

The system applies one pattern — fail fast at the composition root — and inherits the rest of its error semantics from the runtime. There is no `try` and no `catch` in the tracked tree, no `error` listener on the server, no retry, no circuit breaker, no fallback, no bulkhead and no error-response generator. The handler cannot raise an HTTP error because it performs no operation that can fail: it reads nothing, opens nothing, calls nothing and serialises nothing.

```mermaid
flowchart TD
    Fault(["Fault occurs in the running system"]) --> Origin{"Which boundary does it belong to?"}
    Origin -->|"start-up: port unavailable"| Bind["Runtime emits error on the server object"]
    Bind --> HasHandler{"Error listener registered by C-1?"}
    HasHandler -->|"yes"| Alt["Would be a handled branch, but no such code exists"]
    HasHandler -->|"no"| Throw["Event throws uncaught inside the runtime"]
    Throw --> ExitOne["stderr trace, exit 1, no banner, nothing served"]
    ExitOne --> FixPort["Operator frees or reuses port 3000, then restarts"]
    FixPort --> Serving(["Banner printed, 200 with 14 bytes"])
    Origin -->|"protocol: message the parser rejects"| Parse["Runtime HTTP parser rejects the request"]
    Parse --> Reject["Runtime writes 400 or 431 with Connection close"]
    Reject --> Still["Listener never invoked; the next request still returns 200"]
    Still --> Serving
    Origin -->|"network: peer abandons or stalls"| Peer["Connection incomplete or destroyed"]
    Peer --> Discard["No response produced; runtime reclaims the socket"]
    Discard --> Still
    Origin -->|"operation: signal from operator"| Sig["OS delivers SIGTERM or SIGINT"]
    Sig --> Default["Runtime default termination, no drain"]
    Default --> ExitCode["Exit 143 or 130, port released"]
    ExitCode --> Restart(["Restart binds 3000 immediately"])
    Origin -->|"liveness: nothing is listening"| Down["Caller-side connection error, for example curl exit 7"]
    Down --> Start["Operator starts the service and waits for the banner"]
    Start --> Serving
```

| Fault class | Detected and handled by | Program involvement | Resulting outcome |
|---|---|---|---|
| Start-time bind failure | Runtime, on the `error` event | None — no listener is registered | Exit 1, trace on stderr, zero bytes on stdout, port left with the other owner |
| Malformed or oversized request | Runtime HTTP parser, before dispatch | None — the listener is never called | `400 Bad Request` or `431 Request Header Fields Too Large`, then connection close; process keeps serving |
| Client disconnect or stalled request | Runtime socket and parser layers | None | No response; socket reclaimed; process keeps serving |
| Signal-driven shutdown | Runtime default handling | None — no signal handler exists | Exit 143 or 130, port released, no drain |
| Application-level fault | Cannot occur | Not applicable | No `5xx` is reachable, because the only operation is writing a constant to a response |

The one design choice with real operational weight is the missing `error` listener: it converts a recoverable condition into a loud, diagnosable termination. The rejected alternative — swallowing the error and continuing — would leave a process that appears alive while serving nothing, which for a readiness-banner service is a worse failure mode than exiting (ADR-006, §5.3.7).

### 5.4.4 Authentication and Authorization

There is no authentication and no authorization in any form, and no framework for either. The service has no user, no credential, no session, no role, no permission, no protected resource and no tenant. Every request that reaches the socket is served identically, whether it comes from a health probe, a browser or an unauthorised client.

| Control | Present in repository | Where it must be supplied for a deployment that needs it |
|---|---|---|
| Transport encryption (TLS) | No — plaintext HTTP on port 3000, no certificate, no `https` module | Terminating proxy, ingress controller or service mesh |
| Client identity and authentication | No — no token, header, cookie or mTLS check; `req` is never read | Proxy or gateway in front of the port |
| Authorization and scoping | No — no resource is protected, so no policy exists | Proxy or gateway rules on path/host |
| Session management | No — no state, no cookie, no store | Not applicable to this service |
| Rate limiting and DoS protection | No — no counter, no throttle | Proxy, WAF or network policy |
| CORS and security headers | No — the response carries no `Access-Control-*`, `HSTS`, `X-Content-Type-Options` or `Content-Security-Policy` | Proxy response transformation |
| Audit trail | No — no request is logged | Proxy access log plus the supervisor's retention of stdout/stderr |
| Input validation | Not needed — the handler reads no input, so there is no injection or traversal surface | Not applicable |

The security posture that does exist is a property of the handler's shape: because `req` is never dereferenced, the program has no parsing surface, no sink and no data to disclose, and because nothing is stored, there is no data at rest to compromise. What the program cannot do is protect availability or confidentiality: the wildcard bind exposes the port on every interface, and any client that can reach it reads the greeting. Narrowing exposure — firewall rule, private network placement or proxy-only ingress — is the required compensating control, and it must be verified outside the repository (ADR-005, §5.3.6).

### 5.4.5 Performance Requirements and SLAs

No service-level agreement, availability target, error budget or latency objective is defined anywhere in the repository; the performance values that exist are recorded observations against which a consuming deployment can set its own targets. They are measured on Node v22.23.5 on loopback (§2.4.4, §2.4.7).

| Attribute | Target defined in repository | Observed value and basis |
|---|---|---|
| Time to ready | 50 ms recorded as the criterion for the listener being available (§2.4.4) | 28–46 ms from process start to the banner across five runs; 21.0–27.6 ms in the startup flow measurements |
| Request latency | None beyond the above | 397 µs total per loopback request: 66 µs connect, 369 µs first byte. Dominated by runtime framing, not by handler work |
| Throughput and concurrency | None | 50 concurrent requests completed in 21 ms, all returning `200`; 500 sequential requests in 2915 ms, ~5 ms each including client process start |
| Memory footprint | None | ~49.8 MB RSS idle, ~57.5 MB after load; process memory is the runtime's baseline, not a function of request count |
| Payload size | None | 14 bytes outbound on every response; inbound bodies are discarded unread, so handler memory does not grow with request size |
| Availability | None — no redundancy, no replica, one instance per host | Equal to process uptime; a bound port prevents a second instance, so availability is a single point |
| Error rate | None — no `5xx` path exists | Only parser-level `400`/`431`, and only for requests the runtime cannot parse |

The bottleneck analysis is correspondingly short. The handler does no computation, no I/O, no allocation beyond a constant write and holds no lock, so capacity is decided by the runtime's connection handling and the host's kernel, not by the application. The genuine scaling limits are structural: the single-threaded event loop bounds a single process vertically, and the literal port bounds horizontal scale to one instance per host — replicas need distinct hosts or external port mapping, and they need no session affinity because the service is stateless.

Where an SLA is required, it must be expressed as an operations commitment rather than a program property: the service cannot degrade under load, it can only be up or down, so an availability target is a statement about supervision, host capacity and exposure control in front of port 3000.

### 5.4.6 Disaster Recovery

Disaster recovery is simple because there is nothing to recover: no data is persisted, so there is no restore, no point-in-time recovery, no replica to promote and no backup to verify. Recovery reduces to provisioning a host with a Node.js runtime, placing one 142-byte file on it and starting the process.

| Recovery objective | Value | Basis |
|---|---|---|
| Recovery point objective | Effectively zero data loss — there is no data at all | No store, no file write, no queue; the response is a compile-time constant |
| Recovery time objective | Seconds of process time once a host exists; host provisioning dominates | Start to ready is 28–46 ms; the artefact needs no install, no configuration and no download from a package registry |
| Backup requirement | None for data; the source file and its git history are the only artefacts worth retaining | Nothing is written by the running process |
| Failover | Manual: start the service on another host | No replication, no leader election, no health-based failover in the repository |
| Rollback | Replace the file with the previous version and restart | No schema, no cache and no installed state to migrate or invalidate |

| Failure scenario | Impact | Recovery action |
|---|---|---|
| Host loss or reboot | Total outage until the host returns or the service is started elsewhere | Provision a Node runtime, obtain `helloworld.js`, run `node helloworld.js`, confirm the banner and a `200`/14-byte probe |
| Process crash or kill | Outage until restart; no state lost | Restart; the port is immediately reusable because no pid file or lock is written |
| Port already bound by another instance | Start fails with exit 1 and no readiness banner | Stop the process owning port 3000 or reuse the running instance, then start (single instance per host) |
| Accidental source edit | Behaviour change ships unverified — `node --check` is the only gate | Revert to the previous commit and restart; add a smoke test that asserts `200` and 14 bytes |
| Runtime version drift on the host | Default headers, parser limits or signal behaviour may differ from the documented observations | Pin the runtime at the host or image level; the repository does not constrain it |
| Exposure incident (port reachable from an untrusted network) | The greeting is readable by any reachable client; no confidentiality or audit | Apply host firewall, private network placement or proxy-only ingress, and verify externally |
| Loss of the repository itself | The entire deliverable is lost — one file, no dependencies | Restore from the git remote; there is no build output or generated artefact to reconstruct |

The system's recovery posture is therefore a strength that follows from its simplicity: because the artefact is one dependency-free, configuration-free file, rebuild is trivial and restart identity is exact — the response body is byte-identical before and after restart (md5 `bea8252ff4e80f41719ea13cdf007273`, §2.4.7). The corresponding weakness is that availability rests on a single process on a single host with a fixed port, and no part of the repository compensates for that.


## 5.5 References

Every claim in this section traces to the single tracked source file, to the repository's structure and git objects, or to behaviour observed by running the program on Node v22.23.5. No web sources were consulted; the runtime facts came from local introspection (`node -p "process.versions"` returning Node 22.23.5, V8 12.4.254.21-node.57, llhttp 9.4.4, libuv 1.51.0).

**Repository files**

- `helloworld.js` — the entire application (142 bytes, one expression statement on the default branch and on `jr_br_22dec`): `require('http').createServer((req,res)=>res.end('Hello, World!\n')).listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'))`. Source of C-1, C-3 and C-4, the port literal, the response literal, the banner text and the absence of every handler, route, logger and configuration read.
- Repository root folder (path `""`) — flat structure with exactly one child and no sub-folders, establishing the absence of manifest, lockfile, `node_modules`, test, CI, configuration, asset or documentation files in the checkout.
- `README.md` (present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, absent from `main`) — five lines stating "Install: none — the project has no dependencies and no package manifest" and "Run: `node helloworld.js`"; evidence for the zero-dependency, no-build deployment model.
- `helloworld.js` documented variant on those two branches (blob `1a35961`, 242 bytes) — identical statement preceded by the JSDoc line `/** HTTP request handler that replies to every request with the plain-text body 'Hello, World!'. */`; establishes that the handler is the documented unit of behaviour and that no other code was ever added.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (on the same two branches) — recorded scope restrictions, accepted risk register, readiness and shutdown procedures, and the runtime version verification referenced in §5.3.6 and §5.4.6.

**Git objects and references**

- Branch `main` and branch `jr_br_22dec` — each holds only `helloworld.js` (blob `2886290`); commit `7cfcaae` "Add a simple HTTP server that responds with 'Hello, World!'" is the sole content commit.
- Remotes `origin/jr_br-16nov_1` (commit `eccc3a9`, merge of pull request #1) and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960` (commit `5937dc2`) — the documentation set: README, project guide and the commented source variant. History-wide path enumeration across all refs returns exactly these three files, which is the basis for every "no component exists" statement in this section.

**Runtime and protocol evidence**

- `node --version` and `node -p "process.versions"` — Node 22.23.5, V8 12.4.254.21-node.57, llhttp 9.4.4, libuv 1.51.0, as recorded for C-2 and C-5.
- `node helloworld.js` under probe — 41-byte banner on stdout after bind; `200 OK` with `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` and no `Content-Type` for every path and method tested (`/`, `/any/path?x=1`, `POST` with body, `OPTIONS`); `HEAD` returning headers only without `Content-Length`; `Connection: close` honoured for a closing client and for HTTP/1.0 requests; byte-identical 14-byte body throughout.
- Kernel socket table `/proc/net/tcp6` — listening entry for port 3000 (`0BB8`) in state `0A` on the IPv6 wildcard `::`, plus a successful request to `127.0.0.2`, establishing the wildcard dual-stack bind described for C-6.
- Second-instance start — `Error: listen EADDRINUSE: address already in use :::3000` as an unhandled `error` event with exit status 1 and empty stdout, the evidence for the fail-fast pattern in §5.4.3.
- `git grep -I -o -i -F` over every tracked file — zero occurrences of `express`, `fastify`, `koa`, `hapi`, `nest`, `package.json`, `node_modules`, `process.env`, `PORT`, `dotenv`, `database`, `sqlite`, `mongo`, `redis`, `cache`, `auth`, `token`, `tls`, `https`, `crypto`, `fs`, `try`, `catch`, `process.on`, `setTimeout`, `setInterval`, `import`, `export`, `helmet` and `cors`; the basis for the absence claims in §5.1.1, §5.3.1 and §5.4.1–§5.4.4.

**Related sections of this specification**

- §1.2 and §1.3 — system overview, project context and the recorded scope restrictions that constrain the architecture.
- §2.4 — implementation considerations and the measured operational baseline (28–46 ms readiness, 397 µs per request, 50 concurrent requests in 21 ms, ~49.8 MB idle RSS) quoted in §5.4.5.
- §3.2, §3.5 and §3.6 — framework and library surface, absent data tier, and deployment topology that the component descriptions align with.
- §4.1 and §4.4 — workflow inventory, decision points, and the process-lifecycle and per-connection state machines that §5.2.8 deliberately does not repeat.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Core Services Architecture is not applicable for this system.**

Simple_JS_2 is a single operating-system process that answers every HTTP request from one 142-byte statement in `helloworld.js`. There is no second deployable unit, no peer service, no outbound call and no distributed state, so each concern this section is asked to document — boundaries between cooperating services, discovery, balancing, circuit breaking, retry, autoscaling, replication and failover — has no subject anywhere in the repository. The determination rests on four independently verifiable facts rather than on the project's size.

| Basis for the determination | Observation | Verification |
|---|---|---|
| One artefact, no decomposition | The repository tracks exactly one file and holds exactly one file in its working tree; there is no manifest, lockfile, container definition, infrastructure descriptor, test directory or pipeline configuration in any commit | `git ls-tree -r HEAD` and a full working-tree file count both return `helloworld.js` alone; §3.6.2–§3.6.4 record the absence of all build and deployment tooling |
| One process, no peers | The running system is a single process with no child processes, no worker threads and one listening socket; JavaScript executes on one event-loop thread, supported by seven OS threads belonging to V8 and libuv | At runtime `pgrep -P <pid>` returns nothing and exactly one socket owns port 3000; keyword scan of the tracked file returns 0 occurrences of `cluster`, `child_process` and `worker` |
| No outbound path | The program opens no client socket, resolves no name, and contacts no database, broker, cache or third-party API; the listener is the only socket it ever creates | Keyword scan of the tracked file returns 0 for `fetch`, `axios`, `grpc`, `http2`, `redis`, `queue`, `kafka` and `amqp`; §5.1.4 closes the integration set at one inbound protocol and the host platform |
| Nothing to distribute | There is no state, session, credential or shared resource whose partitioning, consistency, replication or failover a services architecture would arbitrate | No write, no store, no lock and no pid file exists (§5.4.2, ADR-003 in §5.3.4); the response is a compile-time constant |

**What governs in the absence of this architecture.** The architecture that does exist is a single-process, single-tier, event-driven request–response service whose behaviour is inherited from the Node.js `http` module (§5.1.1). Its component composition, interfaces and state transitions are specified in §5.1.2 and §5.2, its interaction and lifecycle flows in §5.1.3 and §4.1, and its cross-cutting posture — observability, error handling, security, performance, recovery — in §5.4. This section does not restate those; it audits the three areas this section's scope requires against the evidence and records what stands in place of each missing mechanism.

**Why the absences are decisions, not omissions.** The recorded scope forbids introducing a manifest, lockfile, dependency, configuration or CI file, and forbids changing the program (§1.3.2). Within that constraint, the seven reconstructed decisions in §5.3.1 make the omissions deliberate: a single-file monolith on the built-in `http` module (ADR-001), synchronous request–response as the only communication pattern (ADR-002), no storage or caching tier (ADR-003, ADR-004), perimeter-owned security (ADR-005), a literal port with fail-fast startup (ADR-006), and runtime-default lifecycle with no drain (ADR-007). Every mechanism this section finds missing follows from one of those decisions.

**Conditions that would make this section apply.** A consuming organisation can host this artefact in a distributed topology, but the distribution is supplied entirely outside the repository. The section becomes applicable only if the program itself gains one of the following:

| Trigger | What would have to be added | Area it would activate |
|---|---|---|
| A second deployable unit, or a capability released or scaled independently | Repository-owned service boundary, separate artefact and its own lifecycle | §6.1.2 |
| A downstream dependency the request path must call | Outbound client, timeout and failure policy — and with it a reason for circuit breaking and retry | §6.1.2.5, §6.1.2.6 |
| More than one instance per host, or a runtime-assigned port | Configurable port read from the environment, which probing shows is ignored today | §6.1.3.1 |
| Load-driven elasticity | A metric, health or readiness endpoint that distinguishes load from liveness | §6.1.3.2 |
| Data that must survive the process | A store, its replication policy and a recovery procedure | §6.1.4.2, §6.1.4.3 |
| Automated failover | A standby, health-based ejection and promotion logic, or a platform-supplied equivalent | §6.1.4.4 |

Until at least one of those exists in the repository, resilience and scale are properties of the deployment around the process, and the following sub-sections record that boundary precisely.


### 6.1.2 Service Components

The system has exactly one service component in the deployment sense: one process, one listening socket, one responsibility set. Every mechanism this sub-section's scope enumerates — inter-service communication, discovery, load balancing, circuit breakers, retry and fallback — presupposes at least two participants or a fallible downstream call, and the repository has neither. The table states each finding once; the sub-sections that follow give the evidence and name the mechanism that occupies the gap.

| Required mechanism | Present in this system | Mechanism that exists instead | Reference |
|---|---|---|---|
| Service boundaries and responsibilities | One boundary only — the process and its socket | A single responsibility set inside the repository artefact; every other duty is runtime- or host-owned | §5.1.2, §5.2 |
| Inter-service communication patterns | None: there is no peer service | One inbound synchronous HTTP/1.1 request–response exchange per request | ADR-002, §5.3.3 |
| Service discovery mechanisms | None | Out-of-band configuration of a host and port by the caller or platform | §3.6.6 |
| Load balancing strategy | None in-process or in-repository | One instance per host network namespace; distribution and health ejection are external | ADR-006, §5.3.7 |
| Circuit breaker patterns | None | Fail-fast startup: a one-shot bind gate, not a runtime breaker | §5.4.3 |
| Retry and fallback mechanisms | None in the program | Supervisor restart, plus caller retries that are safe because every request is idempotent | §5.4.3, §5.4.6 |

#### 6.1.2.1 Service Boundaries and Responsibilities

The only boundary in the system is the process boundary, and it coincides with the socket. Inside it sits the entire repository artefact and the runtime objects it composes; outside it sits everything the program does not implement.

| Responsibility | Owner | Inside the boundary |
|---|---|---|
| Connection acceptance, HTTP parsing, header synthesis, framing | The runtime's `http` and `net` layers (C-2, C-5) | Yes, but not repository code |
| Request dispatch and the response body | The inline listener (C-3) | Yes — the only application behaviour |
| Composition, port binding request and readiness notification | The single statement and its `listen` callback (C-1, C-4) | Yes |
| Port ownership on all interfaces | The kernel on behalf of C-6 | Yes |
| Signal handling, exit status, keep-alive timers | Runtime defaults | Yes, unconfigured |
| TLS termination, authentication, rate limiting, access logging | A proxy or gateway placed in front of port 3000 | No |
| Supervision, restart policy, log retention | An operator or process supervisor | No |

The boundary is narrow but it is not isolating in the way a service boundary normally is. It does not isolate scaling, because the port is a literal and a second instance on the same host exits 1; it does not isolate failure, because parsing, dispatch, readiness and shutdown all share one process's fate; it does not isolate release, because one file moves as a unit; and it does not isolate ownership, because there is a single artefact. There is no intra-service decomposition to compensate: `module.exports` is never assigned, no function, class, constant or variable is declared at module scope, and the two callbacks are anonymous arrows passed inline (§5.2.1, §5.2.3). No unit smaller than the file has an interface, so no capability inside the process can be versioned, deployed or scaled on its own.

The boundary's contract is correspondingly single-valued: any method, any path, plaintext HTTP on TCP port 3000, answered `200 OK` with a 14-byte body, preceded by one 41-byte readiness line on stdout (§1.3.1.1, DF-3 in §5.1.3).

#### 6.1.2.2 Inter-Service Communication Patterns

No inter-service communication exists, because the system has no second service to communicate with. The single communication path is inbound and synchronous: a client's request is parsed by the runtime, dispatched as one `request` event, answered by one `res.end` call, and framed by the runtime before returning to the socket (ADR-002, §5.3.3).

| Pattern | Present | Note |
|---|---|---|
| Synchronous request–response over HTTP/1.1 | Yes — the only path | Every request receives the same 14-byte reply; the exchange completes in one hop with no intermediaries |
| Connection reuse (HTTP keep-alive) | Yes, inherited | The runtime keeps an idle HTTP/1.1 connection for 5 seconds (`Keep-Alive: timeout=5`); the program neither configures nor observes it |
| Asynchronous messaging, queues, event bus | No | Zero occurrences of `queue`, `kafka`, `amqp` or `redis` in the source; no producer, consumer or event schema exists |
| Streaming, server-sent events, WebSocket, gRPC | No | No long-lived application protocol, no push surface, no schema or HTTP/2 dependency |
| Outbound HTTP, DNS or webhook calls | No | The listener is the only socket the process creates; nothing is called outbound |
| Batch, scheduled or background work | No | No timer, scheduler, worker or deferred continuation exists in the program |

Three properties follow. There is no choreography, orchestration or conversation state to design, since a single exchange has nothing to sequence. There is no interface contract, schema or version negotiation between components, so the only contract to break is the wire contract — status `200` and a 14-byte body. And there is no correlation identifier, trace context or message envelope, so a request cannot be followed across the process even in principle (§5.4.2).

#### 6.1.2.3 Service Discovery Mechanisms

No discovery mechanism exists in the repository, and none could operate without one: a registry, mesh or orchestrator integration requires a registration record, a health endpoint or a metadata surface, and the program supplies none of the three.

| Discovery mechanism | Present | Note |
|---|---|---|
| Service registry or service mesh, with sidecar | No | No manifest, sidecar definition or mesh annotation exists in any commit (§3.6.3) |
| DNS-based discovery (`SRV`, headless service) | No | The program performs no name resolution; no hostname appears in the source apart from the loopback address inside the banner text |
| Environment- or flag-injected address and port | No | No environment variable or argument is read; `PORT=4000` was probed and ignored, the listener staying on 3000 |
| Self-registration or heartbeat to a control plane | No | Nothing is emitted except one banner line at startup; there is no periodic signal to serve as a heartbeat |
| Health or metadata endpoint for registry checks | No | `/health` returns `200` with the same 14 bytes as any other path, so a registry could not distinguish healthy from unhealthy, or this instance from that one |
| Out-of-band configuration by caller or platform | Yes — the only approach available | A caller, proxy or deployment descriptor must be told the host and port `3000`; that configuration lives entirely outside the repository |

The startup banner is not an advertisement. It names `http://127.0.0.1:3000/` while the actual bind is the wildcard address on every interface, it is plain text on stdout rather than a machine-readable record, and it is written once per process start with no accompanying version, zone, weight or capability statement (§5.2.4). A supervisor may gate on it; a discovery system cannot consume it.

Where discovery is genuinely required, it must come from the platform hosting the process — a DNS name, an orchestrator-level service abstraction, or a static upstream entry in the load balancer — and the program will remain a passive target that neither participates in nor is aware of it.

#### 6.1.2.4 Load Balancing Strategy

No load balancing exists inside the process or the repository: no `cluster` module, no `SO_REUSEPORT`, no upstream pool, no accept distribution. The program requests one port once and serves whatever arrives on it.

| Load-balancing function | Provided in-process | Arrangement required outside the repository |
|---|---|---|
| Distributing requests across instances | No | A reverse proxy, load balancer or DNS round-robin in front of the replicas |
| Detecting an unresponsive instance | No | A TCP connect check or an assertion on `status=200 bytes=14`, since no endpoint distinguishes health from liveness |
| Ejecting a failed instance and re-admitting it | No | Balancer configuration driven by the external check |
| Affinity or session stickiness | Not needed | The service is stateless and answers identically from every instance, so no stickiness rule is required |

The reason a balancing tier must sit outside the host is structural rather than stylistic. Because the port is a literal and no host argument is passed, a second process on the same host or network namespace fails to bind and exits `1` with an unhandled `EADDRINUSE` trace — verified directly, with stdout left empty and no readiness banner written (ADR-006, §5.3.7). Replicas therefore require distinct hosts, or a platform that gives each container its own network namespace and publishes a mapped host port, because the program cannot be told to listen on a different port.

The one property that makes external balancing trivial is worth stating explicitly: every instance produces a byte-identical response, so a request served by any replica is indistinguishable from one served by any other, with no warm-up, no cache priming and no replication lag.

#### 6.1.2.5 Circuit Breaker Patterns

No circuit breaker exists: no breaker library, no closed/open/half-open state machine, no failure threshold, no reset window, no fallback response bound to an open circuit. The pattern protects a caller from a failing callee, and this system has no callee.

| Breaker element | Present | Why it has no subject here |
|---|---|---|
| Monitored dependency and call wrapper | No | No outbound call exists anywhere on the request path |
| Failure threshold and window | No | The only request-path operation is writing a constant; it reads nothing, opens nothing and cannot raise |
| Open-state response (fast failure or cached fallback) | No | There is no partial or degraded body to serve, and the handler has exactly one output |
| Half-open probe and recovery transition | No | No state machine exists in the program, and no run-time mutation of behaviour is possible |
| Timeout budget and bulkhead isolation | No | No timeout is set by the program and no pool or semaphore exists to partition |

The nearest behaviour is fail-fast startup, and it is important not to conflate the two. A circuit breaker reacts to repeated runtime failures by diverting traffic; the bind gate reacts once per process life, at load, by terminating the process so it cannot appear to be serving (ADR-006, §5.4.3). It has no states to transition between, no recovery path, and no effect on an already-running instance.

Where breaker behaviour is wanted, it belongs to the consumer: a client or proxy calling this service can wrap the call in its own breaker, but such a breaker protects that caller's traffic and is not part of this system.

#### 6.1.2.6 Retry and Fallback Mechanisms

The program contains no retry, no backoff, no fallback and no error response. It has one execution path per request and performs no operation that could fail and be retried.

| Mechanism | In the program | Supplied by |
|---|---|---|
| Retrying a failed request-path operation | No | Nothing — no fallible operation exists on that path |
| Startup retry when the port is taken | No, deliberately | An operator or supervisor: the process exits `1` and leaves the diagnosis on stderr (ADR-006) |
| Restart with backoff after a crash or signal | No | The supervisor; the program imposes no delay of its own, so restart cadence is entirely the supervisor's policy |
| Fallback or degraded response | No | Nothing — no cached body, no static error page and no alternate content exist |
| Failover to an alternate instance | No | The load balancer or the operator |
| Caller-side retry safety | Yes, as a property | Every request is idempotent and side-effect free, so a caller may retry without risk of duplicate effect |

Two retry economics follow from measured behaviour. Recovery is cheap: a restarted process reaches readiness in 28–46 ms and the port is released the moment the old process exits, so the outer restart loop converges in its first attempt once the port is free (§5.4.5, §3.6.6). Recovery is also unbounded without external policy: because the program carries no backoff, a supervisor that restarts on exit `1` immediately will retry a permanently unavailable port as fast as it can, which is why a backoff rule must be configured outside the repository.

Fallback has no meaning in this design. If the process is listening, the caller always receives the full `200` with 14 bytes; if it is not, the caller receives a connection refusal and nothing else — there is no intermediate state the service can fall back into (§6.1.4.5).


### 6.1.3 Scalability Design

Scale in this system is achieved only by replicating the process. The code contains no scaling mechanism, no worker fan-out and no configuration that a platform could tune: keyword scan of the tracked file returns 0 occurrences of `cluster`, `worker`, `child_process`, `autoscal` and `replicas`. What follows records the scaling behaviour that the single process and its literal port actually permit, and the capacity planning that behaviour implies for whoever hosts it.

#### 6.1.3.1 Horizontal and Vertical Scaling Approach

| Scaling dimension | Mechanism available | Binding constraint | Evidence |
|---|---|---|---|
| Horizontal — replicate the process | The artefact is byte-identical and stateless, so any number of instances can serve interchangeably | One instance per host or network namespace: the second bind fails, and the port cannot be varied because no configuration is read | Second start exits `1` with `EADDRINUSE`; `PORT=4000` ignored, listener stays on 3000 |
| Vertical — give the process more resources | More memory raises the runtime baseline headroom; additional cores are not used by the JavaScript it runs | One event-loop thread executes all JavaScript; no worker count, thread-pool size or concurrency limit is exposed by the program | Seven OS threads observed (V8 and libuv), none of them executing application logic |
| Restart-based replacement | A stopped process releases the port immediately, so a replacement binds at once | Replacement time is the process start time, not a container-scale event | Ready in 28–46 ms; immediate restart after `SIGTERM` verified |
| Multi-instance hosting on one host | Not possible without external port remapping | The program cannot be told to listen elsewhere, so each container must publish a distinct host port to its internal 3000 | `listen(3000, …)` with no host argument; ADR-006, §5.3.7 |

Scale-out therefore adds hosts, not processes. Because the response is a compile-time constant, an added replica is immediately as correct as an existing one: no cache warm-up, no session migration and no state transfer is involved, which is the single strongest scaling property the design carries.

#### 6.1.3.2 Auto-Scaling Triggers and Rules

No auto-scaling trigger, rule, metric or policy exists in the repository. There is no metrics endpoint, no counter, no resource hint and no readiness response that varies with load.

| Candidate signal | Available from the repository | How a platform could obtain it |
|---|---|---|
| CPU utilisation | No | Container or process metrics from the host; dominated by the runtime baseline rather than by request work |
| Request rate or concurrency | No | The access log or metrics of the proxy in front of port 3000 |
| Queue depth or latency percentile | No | Measured at the proxy; the program reports nothing about its own latency |
| Readiness or liveness | No endpoint that differs by state | A TCP connect check on port 3000, or an assertion that a response is `200` with 14 bytes |

Two cautions apply to any autoscaler configured against this service. First, a path-based HTTP probe proves only that the port answers: `/health`, `/ready` and a nonexistent deep path all return `200` with the same body (verified), so the probe must assert the body length rather than the status code (§5.4.1). Second, the program's own output cannot serve as a scaling signal at all, because the banner is written once per process start, making log volume constant regardless of traffic (§5.4.2).

Scale-to-zero is safe from the program's side — the start is stateless and fast — but the readiness gate must be the banner line or the TCP socket, since nothing inside the process can report "loaded but not ready".

#### 6.1.3.3 Resource Allocation Strategy

Resource allocation is fixed and implicit: the program asks for one port and nothing else, and sets no limit, pool or timeout of its own.

| Resource | Allocation | Configurable in the repository |
|---|---|---|
| CPU | One JavaScript thread on the event loop; additional cores idle from the program's point of view | No — no worker count, cluster size or thread-pool setting exists |
| Memory | Approximately 49.8 MB RSS idle and 57.5 MB after load; request bodies are never read, so footprint does not grow with payload size | No — no heap flags or limits are set |
| Network | One exclusive wildcard TCP port, 3000, with no connection cap, no server timeout and no accept-backlog setting | No — `createServer` receives no options object |
| Disk and configuration | A read-only 142-byte file read once at load; no writable volume, environment variable, secret or certificate required | Not applicable — nothing is read or written at run time |

Because the program sets no limits, the effective concurrency ceiling is the runtime's and the kernel's: file descriptors, the accept queue and Node's default keep-alive handling. Any tightening or loosening of those limits is a host or platform concern, not a repository one.

#### 6.1.3.4 Performance Optimization Techniques

The performance techniques present are the ones the request path makes free, and their effect is measured rather than projected.

| Technique | Where it is implemented | Measured effect |
|---|---|---|
| Precomputed constant response | The handler's string literal; the effective response cache (ADR-004) | One allocation-free write per request, 14 bytes, byte-identical across requests and restarts |
| Single write per request | One `res.end` call, no `write`/`writeHead`/`setHeader` chain | 397 µs per loopback request, first byte at 369 µs (§5.4.5) |
| Connection reuse | Runtime HTTP/1.1 keep-alive, 5-second idle window, inherited not configured | TCP and parse setup amortised across requests on one socket |
| Runtime framing and header synthesis | `Content-Length` and the default header set computed by the runtime | No serialisation step, no schema mapping, no content negotiation |
| No middleware or interceptor chain | Nothing sits between the parser and the handler | Dispatch costs one function call; 50 concurrent requests completed in 21 ms |

Deliberately absent, each for the reason that it would add work without removing any: a caching tier (nothing is recomputed), response compression (a 14-byte plain-text body), HTTP/2 (no multiplexing need and no dependency permitted), connection pooling (no outbound connection) and static asset serving (no assets). The consequence is that the program contributes no bottleneck: capacity is decided by socket acceptance and the kernel, not by application work (§5.4.5).

#### 6.1.3.5 Capacity Planning Guidelines

| Planning dimension | Measured unit cost | Guideline |
|---|---|---|
| Per-instance baseline | ~49.8 MB idle, ~57.5 MB under load | Budget the runtime baseline per replica; it does not scale with request count or payload size |
| Per-request work | 397 µs end-to-end on loopback, 50 concurrent in 21 ms | Treat application cost as negligible; size for connections and network path, not for computation |
| Replica placement | One bindable port 3000 per host or namespace | Add hosts to scale out; do not attempt multiple processes on one host |
| Capacity lead time | 28–46 ms from start to readiness, plus host provisioning | A pre-provisioned standby host, not elasticity, is the practical capacity lever |

Four rules follow for a deployment. Measure load externally, because the service reports no traffic of its own. Plan at least one standby host, because same-host failover requires stopping the incumbent process first and therefore cannot be instantaneous. Treat the host's file-descriptor and accept-queue limits as the real ceiling, since the program sets none. And validate capacity with a body-length assertion rather than a status code, so that a saturated or misrouted instance cannot pass as healthy.


### 6.1.4 Resilience Patterns

Resilience in this process consists of two behaviours and one property: fail fast when it cannot start, stop immediately when signalled, and hold no state so that any instance is interchangeable. Every other pattern in this sub-section's scope is absent from the repository and, where it exists in a deployment, is supplied by the supervisor, the balancer or the platform.

#### 6.1.4.1 Fault Tolerance Mechanisms

| Fault class | Mechanism | Owner | Observed outcome |
|---|---|---|---|
| Port unavailable at start | None registered: the runtime's `error` event has no listener, so the process exits | Runtime | Exit `1`, 25-line `EADDRINUSE` trace on stderr, stdout empty, nothing served |
| Malformed or oversized request | Runtime HTTP parser rejects the message before dispatch | Runtime | `400 Bad Request` or `431 Request Header Fields Too Large`, connection closed; the handler is never invoked and the process keeps serving |
| Client disconnect or stalled request | Socket teardown and parser timeout | Runtime | No response produced; socket reclaimed; process unaffected |
| Operator signal | Default termination, no handler and no drain | Runtime | Exit `143` on `SIGTERM`, `130` on `SIGINT`; in-flight response cut; port released |
| Application-level failure | Cannot occur | — | No `5xx` path is reachable: the handler performs one non-fallible write |
| Host loss | None | — | Outage until the process is started elsewhere; no replication or promotion exists |

The mechanisms that do exist are structural rather than coded. Process isolation confines any crash to one instance with no shared resource to corrupt — no store, no lock file, no pid file, no session. Statelessness makes every instance interchangeable, so a replacement is correct from its first request. Deterministic output makes recovery verifiable: the response is byte-identical before and after a restart (md5 `bea8252ff4e80f41719ea13cdf007273`, §5.4.6). And the missing `error` listener is itself the fault-tolerance policy for start failure — it converts a recoverable condition into a loud, diagnosable termination rather than a process that looks alive while serving nothing (§5.4.3, ADR-006).

#### 6.1.4.2 Disaster Recovery Procedures

| Recovery objective | Value | Basis |
|---|---|---|
| Recovery point objective | Effectively zero data loss, because there is no data | Nothing is stored, written or queued; the response is a compile-time constant (ADR-003) |
| Recovery time objective | The process start time once a host exists; host provisioning dominates | Ready in 28–46 ms; the artefact needs no install, no configuration and no package download |
| Backup requirement | None for data; the source file and its git history are the only artefacts worth retaining | The running process writes nothing |
| Failover | Manual, or platform-driven; never automatic within the repository | No replication, election or health-based switching exists |
| Rollback | Replace the file with the previous revision and restart | No schema, cache or installed state to migrate or invalidate |

Recovery is a fixed sequence with observable checkpoints rather than a documented runbook that the code must support:

1. Provision a host with a Node.js runtime — any release that parses ES2015 arrow functions, verified on v22.23.5 — with TCP port 3000 free and no writable volume, secret or environment variable required (§3.6.6).
2. Obtain `helloworld.js` from the git remote; there is no build output, package registry or generated artefact to reconstruct.
3. Start it with `node helloworld.js`, retaining the pid if a supervisor is not used.
4. Confirm readiness by the single stdout line `Server running at http://127.0.0.1:3000/`; its absence, with a trace on stderr, is the failure signal.
5. Confirm the contract with `status=200 bytes=14` on any path, which distinguishes a serving process from one that bound but is misbehaving.

Two properties make this procedure reliable. It has no dependency ordering to get wrong, because nothing installs and nothing migrates. And its success is checkable by hash as well as by status, so a restore can be proven identical to the lost instance rather than merely plausible. The corresponding weakness, recorded in §5.4.6, is that availability rests on a single process with no in-repository compensation.

#### 6.1.4.3 Data Redundancy Approach

There is no data to replicate, and therefore no redundancy mechanism: no database replica, no read replica, no quorum, no snapshot, no object-store versioning and no log shipping.

| Asset | Where it is held | Redundancy in the system |
|---|---|---|
| Response payload | A string literal in the code segment of every instance | Implicit and complete: every replica and every restart serves the identical 14 bytes |
| Source file | The git repository, with `origin` as the only remote recorded | One remote; no mirror or backup job is defined in the repository |
| Runtime and host | The platform image and the host | The hosting environment's responsibility; the repository pins no runtime version |
| Socket and connection state | The kernel and the runtime's connection table | None, and none needed: it is rebuilt from zero on restart and invalidates nothing |

The redundancy that matters is therefore already present in the artefact rather than in an infrastructure pattern: because the payload cannot diverge between instances, a newly started replica needs no synchronisation, and a failed replica leaves no divergent copy behind. What the system holds no redundancy for is history — request accounting, audit and trend data are not retained at all, so any such requirement must be satisfied by proxy logs or a host log pipeline (§5.4.2).

#### 6.1.4.4 Failover Configurations

No failover configuration exists in the repository: no standby instance, no leader election, no replica promotion, no health-based traffic switch and no quorum. Failover is either manual or performed by the hosting platform, and the code contributes only the properties that make it possible.

| Failover mode | Configured in repository | Requirement to enable it |
|---|---|---|
| Restart after a crash or signal | No automation | A supervisor observing exit `1`, `143` or `130`; the port is released on exit so the restart binds immediately |
| Restart on the same host | No automation | The previous process must have exited first; while it holds port 3000 the replacement exits `1` with `EADDRINUSE` |
| Failover to a standby host | No | A second provisioned host, the same file, and a manual or balancer-level switch of traffic |
| Health-based ejection and re-admission | No | An external check — TCP connect or a `status=200 bytes=14` assertion — driving the balancer |
| Multi-zone or multi-region replica | No | Platform replication of the identical artefact; the program has no role in it |

The ordering that this produces is counter-intuitive but follows directly from the measurements: the fastest recovery is a same-host restart, because the port frees instantly and readiness takes 28–46 ms, while the slowest is host provisioning. What the repository cannot do is decide when to fail over. Any automatic failover must therefore originate outside the process, and any failover to the same host must be sequenced so that the old process has terminated before the new one starts.

#### 6.1.4.5 Service Degradation Policies

The service has a binary availability model: it either answers `200` with 14 bytes or it does not answer at all. There is no intermediate mode to degrade into, and no policy exists to select one.

| Degradation technique | Present | Behaviour under stress or failure |
|---|---|---|
| Partial or degraded response | No | Every served request receives the full constant reply; no reduced payload, placeholder or maintenance body exists |
| Explicit failure response (`503`, `429`, retry-after) | No | The handler cannot construct one, and the program has no rejection path once the port is bound |
| Load shedding or rate limiting | No | Requests are accepted until the kernel's accept queue and file-descriptor limits intervene; beyond that the kernel refuses connections, which is the only shedding in effect |
| Queueing or backpressure | No | No queue, buffer or admission control exists; the event loop is the only serialisation point and it holds no backlog of application work |
| Graceful shutdown with drain | No | `SIGTERM` and `SIGINT` terminate by runtime default with no drain phase, cutting in-flight responses (ADR-007) |
| Circuit-open fast failure | No | No breaker exists, in either direction (§6.1.2.5) |
| Time-based connection behaviour | Yes, inherited | An idle keep-alive connection is held for 5 seconds before the runtime closes it; this is the only time-based behaviour the service exhibits |

The policy that follows is a statement about operations rather than about code: the service is up or down, and it degrades only by becoming unavailable. Anything that resembles a degradation ladder — serving a cached greeting while upstream is unhealthy, returning `503` with a retry hint, shedding excess load, draining before exit — must be implemented in the proxy or orchestrator in front of port 3000, because no point exists inside the process at which such a decision could be made.


### 6.1.5 Required Diagrams

Three diagrams cover the areas this section's scope requires. Each is labelled with the identifier used to reference it from the sub-sections above, and each carries a note stating what it establishes.

#### Diagram 6.1-1 — Service Interaction

Shows the single service boundary, the one interaction path through it, and which parties on either side are supplied by the host rather than by the repository.

```mermaid
flowchart LR
    Client(["HTTP client, browser or probe"])
    subgraph Perimeter["Host-supplied perimeter - outside the repository"]
        Proxy["Reverse proxy or load balancer<br/>TLS termination, access log"]
        Super["Process supervisor<br/>start, signal, stdout capture"]
    end
    subgraph Service["Single service boundary - one process"]
        Sock["Listening socket<br/>wildcard TCP port 3000"]
        Runtime["Node http server<br/>parse, dispatch, frame"]
        Handler["Request listener<br/>constant 14-byte reply"]
        Banner["Readiness notifier<br/>41-byte stdout line"]
        Sock -->|"parsed request event"| Runtime
        Runtime -->|"request event"| Handler
        Runtime -->|"listening event"| Banner
    end
    Client -->|"HTTP/1.1 over plaintext TCP"| Proxy
    Proxy -->|"forward to port 3000"| Sock
    Handler -->|"res.end with the literal"| Runtime
    Runtime -->|"200 OK, four headers, 14 bytes"| Sock
    Sock -->|"response bytes"| Proxy
    Proxy --> Client
    Super -->|"node helloworld.js"| Runtime
    Super -->|"SIGTERM or SIGINT"| Runtime
    Banner -->|"readiness gate"| Super
```

What it establishes:

- The entire repository artefact sits inside one subgraph, and there is no edge from it to any peer service — the graph has no second service to connect to.
- The only application hop is `request event` → `res.end`; parsing, framing and header synthesis happen on the runtime's side of the boundary.
- Every cross-cutting and perimeter capability (TLS, access logging, restart policy, readiness interpretation) is drawn outside the boundary, because the program implements none of it (§6.1.2.1, §6.1.2.3).
- The startup and shutdown channels are operator-facing text and signals, not service interfaces: there is no health, metadata or registration endpoint on the diagram, and none exists in the code.

#### Diagram 6.1-2 — Scalability Architecture

Shows how the system scales — by placing one identical process per host network namespace behind an externally supplied balancing tier — and which placement the literal port makes impossible.

```mermaid
flowchart TB
    Consumers(["Consumers: browsers, probes, smoke tests"])
    subgraph Balance["External balancing tier - outside the repository"]
        Lb["Load balancer or DNS round-robin<br/>TCP connect health checks"]
    end
    subgraph HostA["Host A - one network namespace"]
        ProcA["Process A<br/>node helloworld.js on TCP 3000"]
    end
    subgraph HostB["Host B - one network namespace"]
        ProcB["Process B<br/>node helloworld.js on TCP 3000"]
    end
    subgraph Rejected["Rejected placement"]
        ProcA2["Second process on Host A<br/>same port, same namespace"]
    end
    Vertical["Vertical scaling inside a replica<br/>one JavaScript thread, extra cores idle"]
    Fail(["exit 1, no readiness banner"])
    Consumers --> Lb
    Lb -->|"host A port 3000"| ProcA
    Lb -->|"host B port 3000"| ProcB
    ProcA -.->|"if a second process binds first"| ProcA2
    ProcA2 -->|"EADDRINUSE"| Fail
    Vertical -.-> ProcA
```

What it establishes:

- Scale-out is replication of a byte-identical, stateless artefact, so no session affinity, cache warm-up or state transfer appears on the diagram (§6.1.3.1).
- Each replica owns its own port 3000 exclusively, which is why the balancing tier addresses hosts rather than processes and why no fan-out exists within a host (§6.1.2.4).
- The rejected placement is drawn explicitly: a second process in the same namespace terminates at bind with exit `1` and never reaches readiness.
- Vertical scaling stops inside a single replica at one JavaScript thread, so added cores do not raise per-instance capacity.

#### Diagram 6.1-3 — Resilience Pattern Implementation

Shows the fault paths that actually exist, the mechanism that answers each, and where a pattern this section's scope names is absent by construction.

```mermaid
flowchart TD
    Start(["Process bound to TCP 3000"])
    Start --> Alive{"Request reaches the socket?"}
    Alive -->|"no: process not running"| Down["Connection refused at the caller<br/>no fallback body, no retry in the program"]
    Down --> Restart["Supervisor or operator restarts<br/>no backoff imposed by the program"]
    Restart --> Start
    Alive -->|"yes"| Parse{"Runtime parser accepts the message?"}
    Parse -->|"no"| Reject["400 or 431 written by the runtime<br/>handler never invoked, process keeps serving"]
    Parse -->|"yes"| Serve["Handler writes the constant<br/>only operation, cannot fail"]
    Reject --> Serving(["Serving: 200 with 14 bytes"])
    Serve --> Serving
    Serving --> Absent["Absent: breaker, bulkhead, timeout budget<br/>no outbound dependency, no fallible operation"]
    Serving --> Signal{"SIGTERM or SIGINT received?"}
    Signal -->|"no"| Alive
    Signal -->|"yes"| Terminate["Default termination: exit 143 or 130<br/>in-flight response cut, no drain"]
    Terminate --> Restart
```

What it establishes:

- Only two recovery transitions exist — runtime parser rejection and process restart — and both are owned by the runtime or the supervisor rather than by program code (§6.1.4.1).
- The serving state has no degradation branch: a served request always receives the full `200` with 14 bytes, and an unserved one receives nothing (§6.1.4.5).
- Shutdown is a termination edge with no drain phase, so an in-flight exchange can be cut (ADR-007, §5.4.3).
- Circuit breaking, bulkheading and timeout budgets are marked absent with the reason they have no subject, rather than drawn as unimplemented branches (§6.1.2.5).


### 6.1.6 References

- `helloworld.js` — the entire system: one 142-byte expression composing the server, the inline request listener and the readiness callback. Source of every behavioural claim in this section: the literal port 3000, the wildcard bind, the constant 14-byte body, the single `console.log` banner, the absence of an `error` listener, the absence of any signal handler and the absence of any client, worker or storage construct.
- `""` (repository root) — established that the working tree and the tracked tree hold exactly one file and no sub-folder, manifest, lockfile, container definition, infrastructure descriptor or pipeline configuration. Basis for the "one artefact, no decomposition" finding in §6.1.1 and for the per-host single-instance constraint in §6.1.2.4.
- `README.md` (commit `29dfc01`, not present in the current tree) — recorded "Install: none — the project has no dependencies and no package manifest" and the single start path `node helloworld.js`, confirming that no install, build or configuration step exists that a scaling or recovery procedure would need to include.
- Git history across all refs (`git ls-tree -r HEAD`, `git log --all --name-only --diff-filter=A`) — established the complete set of paths ever added: `helloworld.js`, `README.md` and one project-guide document. Used to confirm that no service decomposition, deployment descriptor or operational script has ever existed in the repository, including on the documentation branches.
- [local] Node.js v22.23.5 runtime verification — direct observations underpinning §6.1.2 through §6.1.4: a single process with no child processes and one listening socket; seven OS threads with JavaScript on one event-loop thread; `/health` returning `200` with 14 bytes indistinguishable from any other path; a second instance exiting `1` with a 25-line `EADDRINUSE` trace and empty stdout; `SIGTERM` exiting `143` and `SIGINT` `130` with no drain; `PORT=4000` ignored and the listener remaining on 3000; the `/proc/net/tcp6` listening entry for the IPv6 wildcard on port 3000; and immediate port reuse on restart.
- [local] Keyword scan of the tracked source file — 0 occurrences for each of `redis`, `queue`, `kafka`, `amqp`, `grpc`, `axios`, `fetch`, `http2`, `cluster`, `child_process`, `fork`, `worker`, `circuit`, `retry`, `timeout`, `health`, `metrics`, `prometheus`, `docker`, `kubernetes`, `helm`, `nginx`, `replicas`, `autoscal`, `env`, `PORT`, `backup`, `failover`, `discovery`, `watchdog` and `pm2`. Establishes the absences asserted throughout this section against the only file that contains code, not merely against files found by name.
- No external or web sources were consulted; every statement in this section derives from the repository and from direct observation of the running process.


## 6.2 Database Design

### 6.2.1 Applicability Determination

**Database Design is not applicable to this system.**

Simple_JS_2 has no database, no schema, no datastore, no cache and no persistent storage of any kind. The entire system is one 142-byte expression statement in `helloworld.js`: it composes an HTTP server from Node's built-in `http` module, binds a literal port 3000, and answers every request with the compile-time constant `'Hello, World!\n'`. Nothing is read from storage, nothing is written to storage, nothing is retained between requests, and the process never opens a regular file. Every area this section is asked to document — entities and relationships, indexes, partitions, replicas, backups, migrations, retention, audit, pooling and read/write splitting — presupposes a stored dataset whose shape and lifecycle must be designed. No such dataset exists anywhere in the repository, so each area has no subject. The determination rests on five independently verifiable facts rather than on the size of the project.

| Basis for the determination | Observation | Verification |
|---|---|---|
| No store of any kind | The only module the program loads is Node's built-in `http`; there is no driver, ORM, connection string, schema file, migration directory or seed script on any branch | A case-insensitive sweep of the whole checkout for thirty persistence terms returns zero matches; `require` appears once in the repository and names `http` |
| No data to model | The response body is the literal `'Hello, World!\n'`, and `req` is never dereferenced, so no field, parameter or payload ever reaches a data model | The 14-byte body, md5 `bea8252ff4e80f41719ea13cdf007273`, is returned for every path, query, method and restart |
| No write path at run time | The running process holds zero regular-file descriptors and its working directory is unchanged after serving traffic | `/proc/<pid>/fd` contained only `/dev/null`, sockets, pipes and event-loop descriptors; the directory still held `helloworld.js` alone |
| No route to a store | No environment variable and no configuration file is read, so no deployment can point the program at a database | `PORT=4000` was set during a probe and the listener stayed on 3000; no manifest or configuration file exists on any branch |
| No schema artefact has ever existed | The complete set of paths ever added across all refs is three: the script, a five-line README and one project guide | `git ls-tree -r` on all six refs, plus a `git rev-list --all --objects` listing of every object in history |

**What stands in place of a schema.** In a data-bearing system the schema is the contract; here the contract is the wire message, and it is fixed entirely by a string literal and the runtime that frames it. This is the only structure a consumer can depend on, and it is the object of every "data model" statement in this section.

| Contract element | Value | Fixed by |
|---|---|---|
| Status line | `HTTP/1.1 200 OK`, unconditionally, for every path and method | The runtime; the handler has no branch that could choose another status |
| Response headers | `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` | The runtime, with `Content-Length` computed from the literal's byte length |
| Body | `Hello, World!` followed by one LF, 14 bytes | A string literal inside the single `res.end` call in `helloworld.js` |
| Declared media type | None — no `Content-Type` is sent | Nothing; absent by construction, so content negotiation cannot occur |

**Relationship to the rest of this specification.** This section does not restate its neighbours. The empty storage inventory, the persistence posture and the caching rationale are established in §3.5. The absence of per-request observability, access control and recovery machinery is established in §5.4.1, §5.4.2, §5.4.4 and §5.4.6. The absence of a data tier as a distributed-systems concern — replication, redundancy and RPO — is established in §6.1.4.2 and §6.1.4.3. What follows audits the four areas this section's scope names against the same evidence and records precisely what occupies each gap.

**Why the absences are decisions, not omissions.** The recorded delivery scope forbids introducing a manifest, lockfile, dependency, configuration or CI file, and forbids changing the program (§1.3). Within that constraint the omissions are deliberate and are recorded as such: ADR-003 states that no storage tier exists, and ADR-004 that no caching tier exists (§5.3). Any database added to this service would require a driver dependency, a connection configuration and a credential — three artefacts the scope explicitly excludes — so the absence is enforced by scope as well as by design.

**Conditions that would make this section apply.** A consuming organisation can wrap this artefact in a data-bearing platform, but the data layer would then be supplied entirely outside the repository and would owe nothing to this code. The section becomes applicable only if the program itself gains one of the following.

| Trigger | Artefact that would have to be added | Areas activated |
|---|---|---|
| A value that must survive a restart | A store, a schema and a driver dependency | §6.2.2, §6.2.3.1 |
| A second consumer reading the same records | Schema ownership, a format version and a migration path | §6.2.3.1, §6.2.3.2 |
| A record kept for a defined period | Retention policy, archive tier and a purge job | §6.2.3.3, §6.2.4.1 |
| A store reachable from the request path | Credentials, least-privilege grants and encryption at rest | §6.2.4.3, §6.2.4.5 |
| A requirement to attribute access | Per-event audit records carrying identity and time | §6.2.4.4 |
| Read volume exceeding one process | A connection pool, then read replicas | §6.2.5.3, §6.2.5.4 |
| Writes that must be durable under concurrency | Transactions, then batching and write routing | §6.2.5.5 |

Until one of those exists in the repository, persistence is a property of whatever platform hosts the process, and the sub-sections that follow record that boundary precisely rather than describing a design that does not exist.


### 6.2.2 Schema Design

Schema design presumes at least one entity whose attributes must be named, typed and constrained, and at least one relationship between such entities. The repository defines none. The complete inventory of schema artefacts is therefore empty, and the table below is the exhaustive statement of what does not exist — this is how the "document all indexes and constraints" requirement is satisfied for a system that has none.

| Schema artefact | Count in repository | Where it would live if one existed |
|---|---|---|
| Entities or tables | 0 | No schema file, no DDL, no migration on any branch |
| Columns, attributes or fields | 0 | No model class, type declaration or serialisation schema |
| Primary keys, unique keys, foreign keys | 0 | No table definition and no relationship to key |
| Indexes, views, sequences, triggers | 0 | No DDL and no query that could benefit from an index |
| Constraints (check, not-null, unique, referential) | 0 | No store to enforce them and no input to validate |

The structural reason is visible in the program's shape. `helloworld.js` declares no variable, constant, class or module-level binding, assigns nothing to `module.exports`, and defines no type; the file is a single expression statement evaluated for its side effect. There is no data definition to review because there is no data.

#### 6.2.2.1 Entity Relationships

No entity exists, so no relationship exists: there is no cardinality to declare, no identifying or non-identifying relationship to classify, no optionality to specify and no referential-integrity rule to enforce. Every relationship category a schema design normally enumerates is empty here.

| Relationship category | Present | Subject it would need |
|---|---|---|
| One-to-one, one-to-many, many-to-many | No | Two entities with keys; the system has zero |
| Identifying versus non-identifying | No | A foreign key; the system has none |
| Aggregation or composition | No | A parent record whose deletion cascades; no record exists |
| Self-referential or hierarchical | No | A nullable key pointing at its own table; no table exists |

The two objects the handler touches are runtime objects, not entities, and neither holds application data. `req` is never dereferenced — the program reads no method, URL, header or body — so it contributes no attribute to any model. `res` receives exactly one call, `res.end` with the constant literal, so it produces no stored representation of anything. Their lifetimes are a single request and they are reclaimed by the runtime; there is no identity, no key, and nothing to join.

The only relationship that exists anywhere in the system is the one between the source file and the bytes on the wire: a fixed, total mapping from the literal in `helloworld.js` to a 14-byte response, with no transformation in between. It is a compile-time constant, not a database relationship, and it is rendered in Diagram 6.2-1 (§6.2.6.1).

#### 6.2.2.2 Data Models and Structures

The system's complete data model is one immutable value. The table names every data element that exists at run time, where it is held, and how long it lives; no element has a persisted form.

| Data element | Type and size | Where it is held | Lifetime |
|---|---|---|---|
| Response body | String, 14 bytes (`Hello, World!` + LF) | The code segment of the process, as a literal inside `res.end` | The life of the process; identical in every instance |
| Readiness banner | String, 41 bytes | The code segment of the process, as a literal inside `console.log` | Written once, at successful bind |
| Request object | `IncomingMessage`, unbounded in principle | Runtime memory, passed to the listener | One request; never read, released after the handler returns |
| Response object | `ServerResponse` | Runtime memory and one kernel socket buffer | One request; written once, closed by the runtime |
| Listening socket | Kernel socket object, wildcard TCP port 3000 | The kernel socket table | From bind to process exit |

Four properties complete the model description. There is no serialisation layer, because the only outbound value is a string handed to a socket. There is no deserialisation layer, because inbound bodies are consumed and discarded by the runtime's parser and the handler never buffers them — verified by posting a form body, which returned the same `200` with 14 bytes and produced no growth in application memory. There is no model validation, because no input reaches application code: no schema, no validator, no coercion and therefore no rejection path. And there is no transfer object, entity or value object in the codebase, because no function or class is declared at all.

What a consumer can rely on instead is the byte-level contract recorded in §6.2.1: a fixed status, a fixed header set whose only varying member is `Date`, a fixed 14-byte ASCII body, and the absence of a declared media type. That contract has no version identifier, no optional fields and no extension point, so there is no forward or backward compatibility question to model.

#### 6.2.2.3 Indexing Strategy

No index exists, because there is no collection to index and no query for an index to accelerate. An index is a redundant structure that trades write cost and space for lookup speed against a predicate, an ordering or a join; the system performs none of the three.

| Index class | Present | Reason it has no subject |
|---|---|---|
| Primary, unique, composite, covering | No | No table, no key and no uniqueness rule to enforce |
| Secondary or non-clustered | No | No lookup by any attribute; the response does not depend on the request |
| Partial, filtered, expression-based | No | No predicate is ever evaluated against stored rows |
| Full-text or spatial | No | No text corpus and no geometry; the only string is a literal |

The only "lookup" on the request path is the constant-time retrieval of a string literal already in memory, which is a memory read and not a search: it has no plan, no scan and no selectivity to tune. The one search the system does cause is the kernel's dispatch of an incoming connection to the listening socket, which is a kernel socket-table lookup owned by the operating system and invisible to the repository.

The measurable consequence is that data access contributes nothing to request latency. A loopback request completes in 397 µs, of which 66 µs is connection establishment and 369 µs is time to first byte; the remainder is HTTP framing and the constant write. Adding an index to this system would be adding a structure with no reader.

#### 6.2.2.4 Partitioning Approach

No partitioning exists, because partitioning divides the rows of a dataset so that each partition can be scanned, stored or maintained independently, and there are no rows to divide.

| Partition dimension | Present | Reason it has no subject |
|---|---|---|
| Range, hash or list partitioning | No | No rows, no partition key and no table to split |
| Vertical or functional partitioning | No | No columns to separate and no capability to split out |
| Tenant or shard partitioning | No | No tenant, no tenant identifier and no shard map |
| Time-based or rolling partitions | No | No timestamped records are created, so nothing accumulates to roll over |

One dimension that does resemble partitioning exists in deployment rather than in data, and the distinction matters. Because the port is a literal and no host argument is passed, the program tolerates one instance per host or network namespace; scale-out is achieved by placing identical processes on distinct hosts behind an external balancer, and a second process on the same host exits `1` with an `EADDRINUSE` trace (§6.1.2.4, ADR-006). That is process replication over hosts, not data partitioning: the replicas share no dataset, so there is no partition boundary, no routing key and no cross-partition query to design. Because every instance answers byte-identically, no partition of the workload needs affinity or coordination, which is the one property that makes the external partitioning trivially correct.

#### 6.2.2.5 Replication Configuration

No replication is configured, because replication copies data from an authoritative copy to one or more others, and the system holds no data to copy.

| Replication mechanism | Present | Reason it has no subject |
|---|---|---|
| Primary–replica, physical or logical | No | No primary copy of any dataset and no write stream to ship |
| Multi-primary or quorum-based | No | No consensus, no election and no conflict to resolve |
| Synchronous versus asynchronous | No | No commit, therefore no durability-versus-latency trade-off to choose |
| Cross-region or cross-zone copies | No | No dataset to place in a second region and no residency rule to satisfy |

The redundancy the system does have is a property of the artefact, not a replication mechanism: every process, on every host, at every start, computes the same 14 bytes from the same literal. Nothing is synchronised, so there is no replication lag, no divergence and no consistency window a consumer must reason about; a newly started replica is correct from its first request with no warm-up or state transfer. Consequently the recovery point objective is effectively zero — not because replication is fast, but because there is nothing whose loss could differ between copies (§6.1.4.3, §5.4.6).

The one true replication channel in the project is the git remote holding `helloworld.js` and its history. It is human-triggered, concerns source rather than data, and is the only mechanism by which the artefact moves between hosts; Diagram 6.2-3 (§6.2.6.3) draws this channel and the absent data replication together.

#### 6.2.2.6 Backup Architecture

No backup exists in any form: no dump, no snapshot, no write-ahead archive, no incremental schedule, no off-site copy, no backup catalogue and no restore rehearsal.

| Backup element | Present | Consequence for this system |
|---|---|---|
| Full, incremental or differential backup | No | Nothing is written by the running process, so there is no subject to capture |
| Point-in-time recovery and log archiving | No | No transaction log exists, so no recovery point other than "nothing" is meaningful |
| Snapshot or volume-level capture | No | The artefact needs no writable volume, so there is no volume worth snapshotting |
| Restore rehearsal and integrity verification | No | Recovery is a file placement plus a start, verified by hash rather than by restore |

What must be retained is the source, and it is retained twice over without a backup product: in the git remote and in every running instance's code segment. Recovery of a data-bearing system is a restore procedure; recovery here is the sequence already recorded in §5.4.6 — provision a host with a Node runtime, place the single file on it, start the process, confirm the readiness banner and confirm `status=200 bytes=14`. That procedure needs no ordering discipline, because nothing installs and nothing migrates, and its success is checkable by hash: the body is byte-identical before and after a restart, md5 `bea8252ff4e80f41719ea13cdf007273`, which proves a recovery identical rather than merely plausible.

The corresponding weakness belongs in this section because it is a backup property: history is not retained. No request, status, timestamp or client is recorded, so if a deployment needs a record of what happened, that record cannot be reconstructed after the fact from anything this system stores — it must come from a proxy access log or from the supervisor's retention of stdout and stderr (§5.4.2).


### 6.2.3 Data Management

Data management covers the lifecycle of stored data: how its shape changes, how its format is versioned, how it ages out, how it is written and read, and how it is cached. The system stores nothing, so the lifecycle has no subject — but the questions are still answerable, because each has a definite answer that follows from the same evidence: the program writes no file, reads no file, opens no connection and retains no value between requests.

#### 6.2.3.1 Migration Procedures

No migration mechanism exists: no migration tool, no versioned migration directory, no DDL script, no schema-version table, no up/down pair and no data backfill.

| Migration capability | Present | What performs the equivalent today |
|---|---|---|
| Versioned schema migration, forward or backward | No | Nothing; no schema exists to migrate |
| Online migration with dual write and backfill | No | Nothing; there is no second write target and no rows to backfill |
| Expand-and-contract sequence across releases | No | Nothing; the contract has no field to add or remove |
| Migration runner wired into startup or CI | No | Nothing; startup performs one bind and no other step |

The only change procedure the system has is a code rollout, and it is atomic at the file level: replace `helloworld.js` with another revision and restart. Because no data outlives the process, that rollout carries no compatibility obligation — there is no old-format row for new code to read, no new-format row for old code to encounter during a rolling restart, and no point in time at which two versions must agree on a schema. Rollback is the same operation in reverse: check out the previous revision and restart, which is verified to restore a byte-identical response.

The one gap worth recording is procedural rather than structural: the repository holds no automated gate, so a rollout is validated only by `node --check helloworld.js` and whatever probe the operator runs. §5.4.6 records the same absence from a recovery angle, and the project's own risk register carries it as an accepted Medium-priority exposure with a smoke-test gate as the mitigation.

#### 6.2.3.2 Versioning Strategy

No versioning strategy governs data, because no data carries a format. What is versioned, and what is not, is set out below; the distinction matters to a consumer because only one of the five domains is observable at run time.

| Version domain | Mechanism | Present | Observable by a consumer |
|---|---|---|---|
| Schema or data-format version | Version column, header or metadata record | No | No |
| Migration version | Ordered migration identifiers | No | No |
| API version in the path | Versioned route prefix | No | No — every path returns the same body |
| API version in a header or media type | Content negotiation | No | No — no `Content-Type` is sent and no `Accept` is read |
| Source revision | Git commit identifier | Yes | No — not exposed on the wire |

Two consequences follow. Because the response carries no version identifier, `Date` being its only varying member, a client cannot tell which revision answered it; a consumer that must know the deployed revision has to read it from the deployment system, not from the service. And because no stored record carries a format marker, the repository has no reader/writer compatibility matrix to publish — there is no "minimum reader version" for data written by any writer, since nothing is written. The runtime version is likewise unpinned: the repository constrains no Node release, and behaviour was verified on v22.23.5, so header and parser details are a function of the host's runtime rather than of the codebase.

#### 6.2.3.3 Archival Policies

No archival policy exists: no retention window, no age-based tiering, no cold or object-storage target, no purge or compaction job, no legal-hold mechanism and no export path.

| Archive element | Present | Reason it has no subject |
|---|---|---|
| Retention window and expiry rule | No | No record is created, so nothing reaches an age that would trigger a rule |
| Tiering to cheaper storage | No | Nothing accumulates on primary storage, so nothing needs to move |
| Purge, compaction or vacuum job | No | No store to reclaim space in and no dead row to remove |
| Export, extract or reporting feed | No | No dataset to extract and no consumer of one |

The system is stateless, so every request is complete in itself and nothing survives to age. Where a deployment needs history — request counts, error trends, access patterns — it can only be built from sources outside the repository, and §6.2.4.4 records why the program cannot contribute to it. The two artefacts that are genuinely retained are the source file and its git history, and their retention is a repository-hosting policy rather than a system behaviour.

#### 6.2.3.4 Data Storage and Retrieval Mechanisms

This is the operative answer to how the system stores and retrieves data: it does neither. The payload is retrieved from the code segment of the running process, which is a memory read of a constant rather than a storage access.

| Operation | Mechanism | Cost basis |
|---|---|---|
| Store | None — no write call of any kind exists | Zero; no bytes leave the process except on the socket |
| Retrieve | A string literal is read from the process's own memory | A memory read; no parse, no deserialisation, no I/O, no network hop |
| Update | Not applicable — the value is a compile-time constant | Zero; the value cannot change while the process runs |
| Delete | Not applicable — nothing is retained, so nothing requires deletion | Zero; process exit reclaims everything |

The inbound path is equally bare. Request bodies are consumed and discarded by the runtime's HTTP parser, and because the listener never references `req`, no application code buffers, parses or stores a payload — a POST carrying a form body returned the same `200` with 14 bytes and produced no growth in the application's footprint. This is why the process's memory is flat at approximately 49.8 MB idle and 57.5 MB under load: footprint is the runtime baseline, not a function of request size or count.

The verification that no storage is touched at run time is direct. After serving traffic, the process's file-descriptor table contained only `/dev/null`, sockets, pipes and event-loop descriptors — not one regular-file handle, so no database file, write-ahead log, journal or lock file was ever opened — and its working directory still contained `helloworld.js` alone, so no data, log or spool file was created (§3.5.1 records the same result from the storage inventory's perspective).

#### 6.2.3.5 Caching Policies

No caching policy exists at any layer. A cache exists to hold a computed or fetched value so that a cheaper copy can answer a later request; here the answer is fixed at load time, which is the terminal state a cache can only approximate.

| Cache layer | Present | Why it would not change the outcome |
|---|---|---|
| In-process application cache | No | The value is already a literal in the code segment; a cache would add a lookup to a memory read |
| Distributed cache (Redis, Memcached) | No | No client, no connection, no key namespace and nothing to keep coherent |
| HTTP response caching (`Cache-Control`, `ETag`, `Last-Modified`) | No | No cache headers are emitted, so no intermediary is given a policy to apply |
| CDN or edge cache | No | No edge configuration exists in the repository and no origin policy is published |

Three properties make the absence a strength rather than a gap. The value cannot go stale, because it is not derived from any source of truth that could change. There is no invalidation path to design, so there is no window in which a consumer could read an out-of-date response. And there is no coherence problem between replicas, because every instance computes the same bytes independently (ADR-004, §3.5.3).

The one reuse mechanism the system does exhibit is HTTP keep-alive, inherited from the runtime and never configured by the program: an idle connection is held for five seconds before the runtime closes it, so successive requests on one socket amortise TCP setup and parsing. That is connection reuse, not caching — it does not alter the response body, has no entry, no key and no eviction policy, and it is drawn out under §6.2.5.3 where it is the only pooling-like behaviour the system has.


### 6.2.4 Compliance Considerations

Compliance obligations attach to stored and transmitted data: how long it may be kept, how it is protected and recovered, whose privacy it affects, how access to it is recorded, and who may read it. The system stores no data of any kind and reads no field from any request, so each obligation resolves to the same finding — the exposure is outside the repository, in the platform that hosts the process and in the network in front of it.

#### 6.2.4.1 Data Retention Rules

No retention rule exists: no time-to-live, no expiry or deletion job, no soft-delete or tombstone, no purge schedule and no deletion interface.

| Retention obligation | Mechanism | Present | Where the obligation must be met instead |
|---|---|---|---|
| Defined retention period per record | TTL, expiry job or partition drop | No | Not applicable — no record is created |
| Deletion on request or on schedule | Delete API, purge job or cascade rule | No | Not applicable — there is nothing to delete |
| Legal hold and defensible deletion | Append-only store with hold flags | No | Not applicable — no store holds the record |
| Retention of operational history | Access log or audit store | No | The proxy's access log and the supervisor's stdout/stderr retention |

Retention has no subject because the system accumulates nothing. Every request is answered and forgotten: the listener holds no reference after it returns, and the process retains no counter, no session and no record that a request ever occurred. This also means the system cannot retain data longer than a policy permits, which removes an entire class of retention risk — but it equally means the system cannot satisfy an obligation to retain anything. For a deployment under a regime that requires an access record, the retention rule would have to be implemented on the logging platform in front of port 3000, whose retention is entirely a configuration decision there.

#### 6.2.4.2 Backup and Fault Tolerance Policies

The backup and fault-tolerance policy is one sentence, and it is a policy rather than an omission: the process fails fast if it cannot bind, terminates immediately when signalled, and holds no state that a replacement would need to recover.

| Policy | Value for this system | Basis |
|---|---|---|
| Recovery point objective | Effectively zero data loss | There is no data; the response is a compile-time constant (§6.2.2.6) |
| Recovery time objective | Process start once a host exists; 28–46 ms to ready | No install, no configuration and no package download is required |
| Backup frequency and retention | None required for data | The running process writes nothing to capture |
| Fault-tolerance mechanism | Fail-fast bind gate plus runtime-default termination | No `error` listener and no signal handler exist (ADR-006, ADR-007) |

The distinction from a data-bearing policy is worth stating plainly. In a system with a store, fault tolerance is about keeping the store available and consistent, and backup policy is about bounding what a failure can destroy. Here no failure can destroy anything, so both policies collapse into availability policy: a restart is always sufficient, always correct and always byte-identical, and a supervisor that restarts the process on exit `1`, `143` or `130` is the whole recovery mechanism (§6.1.4.1, §5.4.6). A data-bearing version of this system would need three additions that do not exist: a backup schedule with a retention window, a rehearsed restore procedure with a measured duration, and encryption of backups at rest with key custody.

#### 6.2.4.3 Privacy Controls

No personal data is collected, processed, stored or disclosed, and the control that guarantees this is absolute rather than procedural: the request object is never dereferenced.

| Privacy control | Present | Basis |
|---|---|---|
| Data minimisation | Yes, to the extreme — zero fields are read | The listener reads no method, URL, header, cookie or body |
| Personal-data inventory | Empty | No IP address, user agent, referrer, identifier or payload reaches application code |
| Consent, notice or preference management | Not applicable | No data subject interaction exists to consent to |
| Pseudonymisation, encryption at rest, erasure path | Not applicable | Nothing is stored, so nothing can be encrypted, linked or erased |

Because no client data is captured, a data-subject request against this system has nothing to return and nothing to erase: the system holds no record that any individual contacted it. Two exposures nonetheless belong to a complete privacy account, and both sit outside the repository. First, the network perimeter: the service speaks plaintext HTTP with no TLS and binds the wildcard address on port 3000, so any client that can reach the port reads the greeting and any observer on the path sees it; the payload is a public constant, so no confidentiality requirement is violated today, but a deployment that ever placed real data behind this pattern would need TLS terminated at a proxy (ADR-005, §5.4.4). Second, the compensating logs: a proxy in front of the port records client addresses, paths and timestamps, so the privacy obligations a deployment actually owes are incurred by that log store, not by this program — and its retention, access control and erasure handling are configured there.

#### 6.2.4.4 Audit Mechanisms

No audit mechanism exists. An audit trail requires per-event records that carry who did what, when and with what outcome; the system produces none of those four elements, and produces no per-event record at all.

| Audit element | Present | Consequence |
|---|---|---|
| Per-request record with time and client | No | Traffic cannot be reconstructed after the fact from the program |
| Tamper-evident or append-only store | No | No store exists to hold a record, let alone protect it |
| Attribution of an action to an identity | No | Requests are anonymous; no identity is read, so none can be attributed |
| Correlation identifier propagated across components | No | A request cannot be followed, even in principle, beyond one hop |

The program's entire output is one 41-byte readiness line on stdout, written once per process start and unchanged by any amount of traffic, plus an unhandled `EADDRINUSE` trace on stderr when a start fails (§5.4.2). Neither is an audit record: neither carries a timestamp the program chose, an identity, a status or a request. The consequences for compliance are specific. An operator can prove that a process started and that it later exited with a given status; the operator cannot prove that a particular client was served, when, or how often. Volume is invisible from inside the system, because banner output is constant under load. And because every path, method and client receives the identical `200` with 14 bytes, even a perfect per-request log could not distinguish a legitimate consumer from a probe.

Where an audit obligation exists, it must be satisfied entirely outside the repository: access logging at a reverse proxy, retention and integrity protection of that log, and retention of the supervisor's stdout and stderr for start and stop events. This section records the boundary rather than a mechanism, because the codebase has no point at which an audit record could be emitted — the handler cannot see a client, and no other code runs per request.

#### 6.2.4.5 Access Controls

No access control exists at the data layer, because there is no data layer: no store to authenticate to, no user, no credential, no role, no grant and no key.

| Access-control layer | Present | Why it is absent or where it lives instead |
|---|---|---|
| Store authentication and credentials | No | No store and no connection; no secret exists in the repository |
| Per-table, per-row or per-column grants | No | No objects to grant privileges on |
| Encryption keys and key-management service | No | Nothing is encrypted at rest because nothing is stored |
| Privileged-access and administrative path | No | No administrative interface, no migration runner and no console |
| Network-level restriction of the service | No | `listen(3000)` passes no host, so the bind is the wildcard address on all interfaces |

The treatment here differs from §5.4.4 because the question is data access rather than request authentication. There is no dataset whose rows could be restricted, so least-privilege design has no object to apply to. What does exist is a single service-level boundary — reachability of TCP port 3000 — and it is open by construction: the program binds every interface and implements no TLS, no token check and no rate limit, so any client that can route to the port receives the greeting. The compensating control is therefore network placement: a firewall rule, a private network segment or proxy-only ingress, verified outside the repository, which is the control ADR-005 assigns to the perimeter.

For a future data-bearing version, this sub-section names the minimum that would be required and does not exist today: store credentials held outside source, least-privilege grants scoped to the operations actually used, encryption at rest with managed keys, and an audited administrative path for migrations and repairs.


### 6.2.5 Performance Optimization

Performance optimization in a data-bearing system addresses the cost of reaching data: query plans, index selectivity, cache hit rates, pooled connections, replica offload and batching. This system reaches no data, so none of those levers exists — and the measured cost of a request confirms it, because latency is dominated by connection setup and HTTP framing rather than by any data access.

#### 6.2.5.1 Query Optimization Patterns

No query exists to optimize: there is no SQL string, no query builder, no datastore call and no object-relational mapping, so there is no plan, no index selection, no join order, no N+1 pattern and no result-set size to tune.

| Optimization pattern | Present | Reason it has no subject |
|---|---|---|
| Plan analysis, index hints, covering indexes | No | No query planner and no index exist |
| Join strategy or N+1 elimination | No | No second table and no collection iteration |
| Pagination, projection or early termination | No | No result set; the response is one fixed value |
| Prepared statements or statement caching | No | No statement is ever parsed |

The measured profile shows where the cost actually accumulates. A loopback request takes 397 µs in total, of which 66 µs is TCP connect and 369 µs is time to first byte; the remainder inside the handler is a single allocation-free write of 14 bytes. Fifty concurrent requests completed in 21 ms, and 500 sequential requests took 2915 ms including client process start. Sustained throughput is therefore bounded by connection acceptance and by the runtime's framing, not by application work — which is why this sub-section's honest finding is that there is no data-access cost to optimize, and adding one would introduce the only meaningful latency source the system could have.

The single optimization that is present explains the profile: the response is precomputed at parse time as a string literal, so the work of producing the answer was moved out of the request path entirely. That is the strongest form of the pattern — the access was removed rather than made fast.

#### 6.2.5.2 Caching Strategy

The caching strategy is recorded in full in §6.2.3.5 and its rationale in §3.5.3; it is restated here only in performance terms, because a cache is normally a latency lever rather than a data-management one.

| Cache layer | Present | Effect on latency if added |
|---|---|---|
| In-process value cache | No | Negative: a lookup would replace a direct memory read of the literal |
| Distributed cache | No | Negative: every request would gain a network hop and a serialisation step |
| HTTP response cache headers | No | Neutral: a same-host consumer gains nothing; a proxy could, but the origin cost is already negligible |
| CDN or edge termination | No | Positive for a distant consumer only; the gain would be network distance, not application work |

There is no hit-rate, eviction, warm-up or coherence question to manage, and no stale-read window a consumer must reason about. What does reduce repeated cost is connection reuse: keep-alive holds an idle socket for five seconds so that successive requests amortise TCP setup and parsing on the same connection. That benefit is real — it removes most of the 66 µs connect component — but it is inherited from the runtime, not configured by the program, and it does not touch the bytes returned.

#### 6.2.5.3 Connection Pooling

No connection pool exists, because a pool amortises the cost of opening outbound connections and the program opens none: the listening socket is the only socket it ever creates, and no client connection, datastore connection or broker connection is made.

| Pool type | Present | Reason it is absent |
|---|---|---|
| Database connection pool | No | No database driver, connection string or credential exists |
| Outbound HTTP or RPC pool | No | No outbound call is made and no peer service is called |
| Worker or thread pool configured by the program | No | No worker count, thread-pool size or concurrency limit is set |
| Inbound connection reuse | Yes, inherited | The runtime's HTTP/1.1 keep-alive holds idle sockets for five seconds |

What exists at the connection layer is inbound only, and it sets no limits of its own: `createServer` is called with no options object, so the program declares no maximum connection count, no server timeout and no accept-backlog size. The effective ceiling is therefore the host's: file-descriptor limits, the kernel accept queue and the runtime's defaults. A deployment that needs a bound must impose it at the host or proxy, since no parameter inside the repository exposes one.

#### 6.2.5.4 Read/Write Splitting

No read/write splitting exists, because there is neither a read nor a write to route and no replica to route to. The distinction still has a precise answer: every request in this system is a read of a constant and performs no write at all, so the workload is entirely read-only by construction and yet requires no read replica, because the value being read is not stored anywhere a replica could hold it.

| Routing dimension | Present | Note |
|---|---|---|
| Primary for writes, replicas for reads | No | No primary, no replica, no write stream |
| Read-your-writes or monotonic-read guarantees | No | No write to observe and no lag that could violate a guarantee |
| Sticky routing or session affinity | Not needed | Every instance answers identically, so any replica serves any request |
| Connection-level routing by statement type | No | No statement and no connection pool to route from |

The absence is worth recording as a design property rather than a gap, because it makes scale-out trivially correct: a request served by any replica is indistinguishable from one served by any other, with no warm-up, no cache priming and no replication lag to tolerate (§6.1.3.1). If persistence were ever added, the workload shape — write-free, read-mostly, fully cacheable — would mean read replicas are the last optimization needed, not the first.

#### 6.2.5.5 Batch Processing Approach

No batch processing exists in any form: no scheduler, no timer, no queue consumer, no job runner, no bulk write, no cursor, no streaming pipeline and no export.

| Batch concept | Present | Reason it has no subject |
|---|---|---|
| Scheduled or cron-driven job | No | No timer or scheduler is created anywhere in the program |
| Queue or stream consumer | No | No broker, no topic, no offset and no producer |
| Bulk write, upsert or bulk load | No | Nothing is written, so there is nothing to aggregate into a batch |
| Extract, transform, export or report | No | No dataset to extract and no output channel besides the socket |

Work in this system is strictly per-request and synchronous: one request produces one write of 14 bytes, and nothing is deferred. Batching would therefore add latency without removing any per-unit cost, since there is no per-unit cost to amortise — the constant is already in memory. The only accumulation the system exhibits is concurrency, not batching: the event loop interleaves many in-flight requests, and 50 concurrent requests completed in 21 ms with every response returning `200`. Measured throughput on sequential calls is dominated by client process start rather than by the server, which is the clearest possible evidence that request handling performs no batchable work.


### 6.2.6 Required Diagrams

Three diagrams cover the areas this section's scope requires. Each is labelled with the identifier used to reference it from the sub-sections above, and each carries a note stating what it establishes — including, in every case, what it establishes by showing that nothing exists.

#### 6.2.6.1 Diagram 6.2-1 — Entity Model (ERD)

The entity model of a system with no store has one honest form: the far smaller model of the values that do exist. This diagram renders every data structure the repository defines. Both boxes are code-level or wire-level values rather than tables — neither is stored, neither has a key, and the single drawn relationship is a byte-for-byte mapping inside one process, not a foreign key between records.

```mermaid
erDiagram
    RESPONSE_BODY {
        string body "14 bytes: Hello, World! plus LF"
        string origin "compile-time literal in helloworld.js"
        string mutability "none once the file is parsed"
        string location "process code segment, never persisted"
    }
    WIRE_CONTRACT {
        string status "HTTP/1.1 200 OK, unconditional"
        string contentLength "14, computed by the runtime"
        string contentType "absent, so no media type is declared"
    }
    RESPONSE_BODY ||--|| WIRE_CONTRACT : "framed into on every request"
```

What it establishes:

- **Zero persisted entities.** No table, view or materialised structure appears, because no schema file, DDL or migration exists on any branch (§6.2.2).
- **Zero keys and zero constraints.** Neither box carries a primary key, unique key, foreign key, check or not-null rule, so there is no referential integrity for a store to enforce and no index or constraint list to publish (§6.2.2.1, §6.2.2.3).
- **One relationship, and it is not a join.** The single edge is a total mapping from a literal to the bytes on the wire, evaluated identically for every request; there is no cardinality choice, no optionality and no cascade behaviour.
- **Nothing to normalise.** An entity set of this size, with no key and one deterministic mapping, has no normal form to review, no denormalisation trade-off to justify and no migration to plan when it changes — a change is a source edit followed by a restart.

#### 6.2.6.2 Diagram 6.2-2 — Data Flow

The data flow diagram shows the complete path a value takes: from a literal in the process to a client's socket, with no storage node reachable at any point. The persistence tier is drawn explicitly and left unconnected, which is the finding.

```mermaid
flowchart LR
    Client(["HTTP client, browser or probe"])
    subgraph Process["Node process - the only deployable unit"]
        Sock["Listening socket<br/>wildcard TCP port 3000"]
        Parser["Runtime HTTP parser<br/>request body consumed and discarded"]
        Handler["Inline request listener<br/>req never dereferenced"]
        Literal[("String literal<br/>Hello, World! plus LF<br/>14 bytes in the code segment")]
        Frame["Runtime framing<br/>Content-Length 14, headers synthesised"]
    end
    subgraph Absent["Persistence tier - absent from the repository"]
        NoStore{{"No database, no cache, no queue, no file<br/>zero regular-file handles open at run time"}}
    end
    Client -->|"HTTP/1.1 plaintext"| Sock
    Sock --> Parser
    Parser -->|"request event, payload ignored"| Handler
    Literal -->|"memory read, no I/O"| Handler
    Handler -->|"res.end with the constant"| Frame
    Frame --> Sock
    Sock -->|"200 OK, 14 bytes"| Client
    Handler ~~~ NoStore
```

What it establishes:

- **No line reaches the persistence tier.** The only link to that subgraph is invisible, because no read or write path exists in the code — the process holds no regular-file descriptor and opens no client connection (§6.2.3.4).
- **The value originates in the code segment, not in a store.** The cylinder at the centre is a string literal, which is why retrieval costs a memory read and nothing else; it is also why the response cannot vary between requests, instances or restarts.
- **Inbound data is discarded before application code sees it.** The parser sits ahead of the handler and the handler never dereferences `req`, so request bodies, headers and paths leave no trace and cannot enter a stored form even accidentally (§6.2.2.2).
- **The only mutable element on the path is time.** Every other field of the response is fixed by the literal and by the runtime's framing, so the flow has no branch, no retry, no fallback and no cache to consult.

#### 6.2.6.3 Diagram 6.2-3 — Replication Architecture

Replication normally copies data from an authoritative copy to others. The architecture here replicates the artefact instead, and the difference shows up as the absence of every mechanism that would keep copies coherent.

```mermaid
flowchart TB
    subgraph Source["Source of truth - human-triggered"]
        Remote[("git remote origin<br/>helloworld.js, 142 bytes")]
    end
    subgraph HostA["Host A - one network namespace"]
        ProcA["Process A<br/>same 14-byte constant in its code segment"]
    end
    subgraph HostB["Host B - one network namespace"]
        ProcB["Process B<br/>same 14-byte constant in its code segment"]
    end
    subgraph NoDataRepl["Data replication - absent"]
        NoLog[["No primary, no replica, no change stream<br/>no snapshot shipping, no replication lag"]]
    end
    subgraph Rejected["Rejected placement"]
        ProcA2["Second process on Host A<br/>same literal port"]
    end
    Bystander([ ])
    Remote -->|"clone or pull, operator-initiated"| ProcA
    Remote -->|"clone or pull, operator-initiated"| ProcB
    ProcA ~~~ NoLog
    NoLog ~~~ ProcB
    ProcA2 -->|"EADDRINUSE at bind, exit 1"| Fail(["never reaches readiness"])
    Bystander ~~~ Rejected
```

What it establishes:

- **No data replication.** The subgraph marking replication is connected to nothing: there is no primary, no change stream, no snapshot and therefore no lag, divergence or consistency window to manage (§6.2.2.5).
- **Redundancy comes from the artefact.** Each host derives the identical 14 bytes from the same literal, so a replica is correct from its first request with no synchronisation, warm-up or state transfer — the recovery point objective is effectively zero because no copy can differ from another (§6.2.2.6).
- **The one real replication channel is source distribution, not runtime synchronisation.** Arrows run from the git remote outward and are operator-initiated; no arrow runs between processes, because the processes share nothing.
- **Hosts, not processes, are the unit of scale.** The rejected placement shows that a second process on the same host fails at bind, so replicas require distinct hosts or network namespaces — which is why read replicas, sharding and write routing have no role in this design (§6.2.2.4, §6.2.5.4).


### 6.2.7 References

- `helloworld.js` — the entire system, one 142-byte expression statement. Source of every behavioural claim in this section: the only module load (`http`), the constant 14-byte body inside `res.end`, the literal port 3000 with no host argument, the single `console.log` readiness line, the absent `error` listener, the never-dereferenced `req`, and the absence of any variable, class, export, filesystem call or storage construct.
- `""` (repository root) — established that the root is completely flat: exactly one child file, no sub-folder, no manifest, no lockfile and no configuration directory. Basis for the "no store of any kind" finding in §6.2.1 and the empty schema inventory in §6.2.2.
- `README.md` (commit `29dfc01`; present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, absent from the current tree) — recorded "Install: none — the project has no dependencies and no package manifest" and the single start path `node helloworld.js`, confirming that no install, connection or migration step could be part of deployment.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (390 lines, on the two documentation branches) — recorded the project's own statement of scope and prerequisites that this section's determination rests on: "No database, cache, broker, queue or external API. No environment variable is read" (§9.1) and "the program has no database, broker, cache, queue or third-party service to drive" (§4), plus the accepted-gap register covering the absent `Content-Type`, the hardcoded port and the banner-only logging.
- Git history across all refs (`git ls-tree -r` and `git rev-list --all --objects`) — established the complete set of paths ever added: `helloworld.js`, `README.md` and the single project-guide document. Used to confirm that no schema, migration, seed, fixture or persistence artefact has ever existed on any of the six refs, and that the documentation branches add no code beyond a comment line.
- [local] Keyword and persistence sweep of the checkout and of every object in history — a case-insensitive search for thirty persistence terms (`database`, `sql`, `sqlite`, `postgres`, `mysql`, `mongo`, `redis`, `memcach`, `sequelize`, `prisma`, `typeorm`, `knex`, `mongoose`, `orm`, `schema`, `migrat`, `seed`, `table`, `index`, `partition`, `replicat`, `shard`, `backup`, `persist`, `storage`, `fs.`, `writeFile`, `process.env`, `pool`, `transaction`, `cache`) returned zero matches in the worktree; the only historical hits are the Project Guide's own assertions of absence. The single `require` in the repository names `http`. This establishes the absences asserted throughout §6.2.1 to §6.2.5 against the only file that contains code, not merely against files found by name.
- [local] Runtime verification on Node.js v22.23.5, run in an isolated directory containing only `helloworld.js` — the observations underpinning §6.2.2, §6.2.3 and §6.2.5: a request returned `200` with the 14-byte body and the header set `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` and no `Content-Type`; the server process held **zero regular-file descriptors**, only `/dev/null`, sockets, pipes and event-loop descriptors; its working directory still contained `helloworld.js` alone after serving traffic, so no data, log or spool file was created; and the body hash `bea8252ff4e80f41719ea13cdf007273` matched the literal byte for byte.
- [local] Mermaid validation with mermaid-cli 12.2.0 — each of the three diagrams in §6.2.6 was parsed and rendered to SVG successfully, confirming the ERD, data-flow and replication diagrams are syntactically valid and renderable.
- No external or web sources were consulted. Every statement in this section derives from the repository and from direct observation of the running process.


## 6.3 Integration Architecture

### 6.3.1 Applicability Determination


**Integration Architecture is not applicable for this system.**

Simple_JS_2 integrates with no external system and no external service. The program opens no client socket, resolves no hostname, holds no credential, publishes no message, consumes no message, and is described by no gateway, route or interface definition. Its entire integration capability is one inbound HTTP/1.1 interface created by Node's built-in `http` module inside a single 142-byte expression in `helloworld.js`: a listening socket on port 3000 whose handler returns the compile-time constant `'Hello, World!\n'` for every request it receives.

That interface is nonetheless a real integration contract, because other systems do call this process. This section therefore does two things rather than one. It states the determination above with proof, and it documents the interface that does exist as precisely as an integration specification would — the protocol behaviour a caller can depend on (§6.3.2, §6.3.4.4), the message-handling posture that stands in place of queue and stream processing (§6.3.3), and the integration surface drawn as it actually is (§6.3.5). For each area this section's scope names, it records the mechanism occupying the gap and the party that owns it.

| Basis for the determination | Observation | Verification |
|---|---|---|
| No outbound path of any kind | The process holds one socket — the listener — and creates no client connection, no datastore connection and no broker connection | `/proc/<pid>/fd` showed a single socket descriptor, and `/proc/<pid>/net/tcp` a single listening entry in state `0A`; the keyword sweep returns 0 for `fetch`, `axios`, `http.request`, `https.`, `http2` and `grpc` |
| No message infrastructure | No producer, consumer, topic, queue, offset, acknowledgement, dead-letter or delivery guarantee exists | Keyword sweep of the only code file returns 0 for `queue`, `topic`, `kafka`, `amqp`, `rabbit`, `mqtt`, `redis` and `memcach`; no broker client can be present because no manifest or lockfile exists |
| No integration manifest, gateway or contract document | No proxy configuration, route table, OpenAPI document, container definition or infrastructure descriptor exists in any commit | `get_source_folder_contents("")` on the root returns exactly one file; `git log --all --name-only` returns three paths ever: `helloworld.js`, `README.md` and one project-guide document |
| No identity to authenticate or authorize | Nothing in the request is read, so no credential can be examined and no caller can be distinguished from another | Sweep returns 0 for `jwt`, `oauth`, `oidc`, `saml`, `bearer`, `api_key`, `authoriz` and `authentic`; a live request carrying `Authorization: Bearer faketoken` returned the ordinary `200` with the 14-byte body and no challenge |
| No third-party dependency to contract with | The only module loaded is a runtime built-in, and the project declares no dependencies at all | One `require` exists in the repository and it names `http`; the `README.md` on `origin/jr_br-16nov_1` states "Install: none — the project has no dependencies and no package manifest" |

**The one interface that does exist.** A consuming organisation integrates with exactly one thing: a TCP port. The contract it exposes is four elements long and none of them varies with the request.

| Contract element | Value | Fixed by |
|---|---|---|
| Address and transport | Plaintext TCP port 3000 on all interfaces, dual-stack; HTTP/1.1 and HTTP/1.0 callers both served | `listen(3000)` in `helloworld.js`, called with no host argument |
| Accepted requests | Every method, every path, every query string, absolute-form targets and `OPTIONS *`; the request is parsed and discarded | The handler never dereferences `req` |
| Response status and body | `HTTP/1.1 200 OK` with `Content-Length: 14` and the bytes `Hello, World!` plus one LF | The string literal inside the single `res.end` call |
| Response headers | `Date`, `Connection`, `Keep-Alive: timeout=5`, `Content-Length`; no `Content-Type`, no `Server`, no CORS, cache, `Allow` or rate-limit header | Runtime default framing, whose exact set shifts with protocol and method (§6.3.2.1) |

**Why the absences are decisions, not omissions.** Each integration mechanism that is missing follows from a recorded decision, and the seven ADRs in §5.3 make the consequence explicit rather than incidental.

| Area this section's scope names | Governing decision | What stands in its place |
|---|---|---|
| Authentication, authorization, rate limiting | ADR-005 — perimeter-owned security | Nothing in-process; a fronting proxy or orchestrator terminates TLS and enforces policy for all callers uniformly |
| Message processing, queues, streams, batch | ADR-002 — synchronous request–response is the only communication pattern | One runtime `request` event answered inline by one `res.end` call; no buffer, no backlog, no deferral |
| Third-party and legacy system interfaces | ADR-001 — one file on the built-in `http` module | One host-supplied platform dependency (the Node.js runtime) and no vendor contract |
| Versioning and published API documentation | ADR-001 plus the recorded scope forbidding new manifests, dependencies and configuration files (§1.3.2) | The git revision is the only version identifier, and this specification is the only description of the contract |

**Conditions that would make this section apply.** A deployment can place this process behind an integration tier, but that tier owes nothing to the repository and the program participates in none of it. The section becomes applicable only when the program itself gains one of the following.

| Trigger | Artefact that would have to be added | Sub-sections activated |
|---|---|---|
| Any outbound call — a webhook, an upstream API, an identity provider | A client, a credential, a timeout budget and a failure policy | §6.3.4.4, §6.3.2.2, §6.3.3.5 |
| A second consumer class with distinct rights | Identity read from the request plus a policy decision point | §6.3.2.2, §6.3.2.3 |
| Traffic that must be bounded per caller | A limiter with a key, a window and a rejection response carrying `429` | §6.3.2.4 |
| An interface that must change without breaking callers | A version surface in the path, a header or the media type | §6.3.2.5, §6.3.2.6 |
| Asynchronous, deferred or bulk work | A broker or scheduler plus an explicit delivery guarantee | §6.3.3.2, §6.3.3.4 |
| Publication to external developers | An OpenAPI document and the review process around it | §6.3.2.6 |

Until one of those exists, the integration architecture of this system is the surface of its own socket, and the sub-sections that follow specify that surface rather than a design that does not exist. The external integration point set itself is enumerated in §5.1.4, the third-party inventory in §3.4, the absence of a peer service in §6.1.2 and the wire contract from the data perspective in §6.2.1; this section does not restate them.


### 6.3.2 API Design


The system exposes one API and it has no design in the sense this area normally means: no resource model, no operation set, no authentication, no authorization, no quota, no version surface and no published description. What it has is a protocol, inherited whole from the host runtime, and a response that is identical for every request. The table below is the complete API specification of the system; its single most important property is that nothing in the request influences the reply, because the handler never dereferences the request object.

**Table 6.3-1 — Complete API specification**

| API element | Specification | Observed evidence |
|---|---|---|
| Transport and protocol | Plaintext HTTP/1.1 over TCP on wildcard port 3000; HTTP/1.0 callers served with close-delimited framing; no TLS, no HTTP/2, no HTTP/3 | `curl --http1.0` returned `HTTP/1.1 200 OK` with `Connection: close` and no `Content-Length` |
| Operations | None. Every method is accepted and no method is distinguished: no method-based dispatch, no `Allow` header, no `405` | GET, POST, PUT, DELETE, OPTIONS, TRACE and HEAD all returned `200` with the same 14-byte body |
| Resource addressing | None. Path, query string, matrix parameters and absolute-form targets are parsed and discarded; there is no route table | `/`, `/api/v1/things`, `/a/b?x=1` and `http://example.com/x` returned byte-identical responses |
| Response status | `200 OK` only. Application code has no branch that could select another status | Every probe, on every path and method, returned `200`; the only non-`200` responses observed come from the runtime's parser before dispatch |
| Response headers | `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`; no `Content-Type`, `Server`, `X-Powered-By`, CORS, cache, `Allow` or rate-limit header | Full `curl -i` capture; an `Origin`-bearing preflight returned the same four headers and nothing else |
| Authentication | None | A request carrying `Authorization: Bearer faketoken` returned `200` with the standard body and no challenge or `401` |
| Authorization | None. No caller, path, method or scope has a rule; all callers hold identical effective permission | No `401`, `403` or policy reference exists anywhere in the tree |
| Rate limiting | None. No quota, no window, no `429`, no `Retry-After`, no `X-RateLimit-*` | 200 concurrent requests returned 200 responses in 64 ms; a 20-request burst returned 20 × `200` |
| Versioning | None. No path prefix, no version header, no media type, no version field in the body | `/v1/...`, `Accept: application/json` and `Accept-Version: 2` changed nothing in the response |
| Documentation | None in the repository: no OpenAPI document, schema, collection or generated reference | No such artefact exists on any ref; the contract is recorded only in prose (this specification, §6.3.2.6) |

Two properties of that specification govern every consumer interaction. First, the API is two-phase: a protocol phase owned by the runtime and an application phase that owns exactly one output. Every response other than `200` originates in the protocol phase, before the handler is called, which is why the API's error vocabulary belongs to the runtime's parser and not to the application (§6.3.3.5). Second, the response is input-independent, so the only caller-supplied distinctions that could matter — identity, intent, payload, target — are all discarded; the integration carries no data into the system in any form.

#### 6.3.2.1 Protocol Specifications

The protocol layer is the Node.js `http` module acting on an unprejudiced configuration: `createServer` receives no options object, `listen` receives a port and no host, and no server-level timeout, header limit, keep-alive setting or connection cap is declared in the repository. Every protocol behaviour below is therefore a runtime default, verified on Node v22.23.5, and a change of host runtime can change it.

| Protocol element | Behaviour | Verification |
|---|---|---|
| Version negotiation | HTTP/1.1 is the response version for every request. An HTTP/1.0 request is answered `HTTP/1.1 200 OK` with `Connection: close` and no `Content-Length`, so the body is delimited by connection close. A request line carrying an unrecognised version token is rejected with `400` rather than `505` | `curl --http1.0`; raw `GET / HTTP/9.9` |
| Mandatory request fields | `Host` is required for HTTP/1.1 by the runtime's parser. Its absence produces `400 Bad Request` with `Transfer-Encoding: chunked` and an empty body | Raw `GET / HTTP/1.1` with no `Host` header |
| Persistent connections | Keep-alive is on by default and advertised as `Keep-Alive: timeout=5`. A client-supplied `Connection: close` is honoured and echoed. An idle connection is closed by the runtime after roughly six seconds | Idle socket closed at 6005 ms; `Connection: close` request echoed it with `Content-Length` present |
| Pipelining | Supported: requests written back to back on one connection are answered in order, one response per request | Two requests in a single write produced two ordered `200` responses |
| `Expect: 100-continue` | Honoured by the runtime, which writes an interim `HTTP/1.1 100 Continue` before the final response, although the handler never reads a body | Raw POST with `Expect: 100-continue` produced `100 Continue` followed by the `200` |
| Request targets | Origin-form, absolute-form and asterisk-form are all accepted and answered identically | `GET http://example.com/x HTTP/1.1` and `OPTIONS * HTTP/1.1` each returned `200` |
| CONNECT method | Routed to the runtime's `connect` event, which has no listener. No HTTP response is produced and the connection is left open — the only request class a caller can issue that receives nothing at all | Raw `CONNECT example.com:443`; zero bytes returned at 1.5 s |
| Protocol upgrade | `Upgrade: websocket` produces no `101 Switching Protocols`; the ordinary `200` is returned and the connection remains open. There is no WebSocket, server-sent-event or duplex surface | Raw upgrade handshake attempt |
| Request bodies | Never awaited and never read. A request declaring `Content-Length: 1000000` with no body bytes sent still received the full response; a `Transfer-Encoding: chunked` body was answered at the end of the headers | Raw POST with declared and never-sent body; raw chunked POST |
| Response framing | `Content-Length` is computed by the runtime from the literal's byte length. No chunked response is produced for a `200`, and no content coding or compression is applied | `Content-Length: 14` on every body-bearing response |
| Timeouts | No request, header or socket timeout is set by the program; the effective values are runtime defaults that the repository neither states nor constrains | `createServer` called with no options object; the only stated timing is the advertised keep-alive window |

The consequence for an integrator is that protocol compliance is a property of the host platform, not of the artefact. The repository pins no Node release — the `README.md` records no prerequisite line and the guide's risk register records the omission as accepted — so a consumer relying on a specific parser behaviour, such as the `400` returned for a missing `Host`, is relying on the deployment's runtime rather than on this codebase (§6.2.3.2). The defensible position is to pin the runtime in the hosting environment and to assert the four-element contract of Table 6.3-1 in a smoke test.

#### 6.3.2.2 Authentication Methods

No authentication method exists. The handler is passed the request object and never dereferences it, so no header, cookie, query parameter or client certificate can be examined: authentication cannot occur in this process even by accident. The table records each method a consumer might expect to find and what a caller actually experiences.

| Method | Present | Caller experience |
|---|---|---|
| Bearer token or JWT | No | An `Authorization: Bearer faketoken` header produced `200` with the standard body, no challenge and no `WWW-Authenticate` header |
| API key in header or query | No | Any header or query value is parsed and discarded; there is no key store and no comparison |
| HTTP Basic | No | No `401`, no realm and no credential check exist |
| Mutual TLS or client certificate | No | The listener is plaintext; the runtime is not configured with a TLS context or a `requestCert` option |
| Session cookie or signed session | No | No `Set-Cookie` is ever emitted and no cookie is ever read |
| Identity asserted by a fronting proxy | No, and it cannot be consumed | A proxy may add trusted identity headers, but the program reads no header, so such a header is inert inside the process |

Where authentication is required, it must be supplied entirely outside the repository: a proxy or gateway in front of port 3000 terminates TLS, runs its own scheme and admits or rejects the caller before the request reaches the socket (ADR-005, §5.4.4). Two consequences follow for the integration design. The service cannot distinguish an authenticated caller from an anonymous one, so it cannot vary its behaviour or its payload on identity — which is harmless here because the payload is a public constant. And a perimeter that authenticates cannot propagate an identity into the application in any actionable way, so downstream authorisation decisions belong at the perimeter as well, not in a token the service would never read.

#### 6.3.2.3 Authorization Framework

No authorization framework exists: no role, scope, permission, ownership, tenant or policy reference appears anywhere in the repository, and no point in the request path evaluates a rule. The framework's entire absence reduces to one observable fact — every caller has exactly the same effective permission, which is to receive the same 14 bytes.

| Authorization model | Present | Effective permission |
|---|---|---|
| Role-based or attribute-based policy | No | Identical for all callers: read the constant |
| Scope-based token authorization | No | No token is read, so no scope can restrict anything |
| Path-based or method-based restriction | No | Every path and every method is served, so a rule would have no subject to bind to |
| Tenant or ownership isolation | No | No tenant identifier is read and no record is owned by anyone |
| Response vocabulary for denial | No | No `401`, `403` or `404` path exists; a denial can only be produced at the network perimeter |

Authorization in this system is therefore reachability. The program binds the wildcard address on port 3000 with no TLS and no token check, so any client that can route to the port is authorized to read the greeting; the effective control is network placement — a firewall rule, a private segment or proxy-only ingress — configured outside the repository (§6.2.4.5). This is adequate for a public constant and would be inadequate for anything else: a deployment that placed a caller-specific payload behind this pattern would be unable to restrict who reads it without adding a policy decision point the program does not have.

#### 6.3.2.4 Rate Limiting Strategy

No rate limiting strategy exists at any layer of the repository: no quota, no window, no token bucket, no per-client counter and no rejection vocabulary. The only throttling in effect is the kernel's — the accept queue and the host's file-descriptor limits — and the program neither observes nor configures either.

| Limiter element | Present | Where it must be supplied instead |
|---|---|---|
| Quota key (client, token, IP, tenant) | No | The proxy, which alone can see a client identity |
| Window, algorithm and burst allowance | No | The proxy or API gateway configuration |
| Rejection response (`429`, `Retry-After`) | No | The proxy; the program cannot construct a non-`200` status |
| Per-client accounting and exposure headers | No | The proxy's metrics and `X-RateLimit-*` conventions, if adopted |

The measured behaviour confirms the absence rather than merely the missing code: 200 concurrent requests all returned `200` and completed in 64 ms, and a 20-request burst returned 20 × `200`. No admission control, no queueing and no load shedding occurs at that rate, because the handler performs one allocation-free write and holds no resource a second request must wait for.

Because every request is idempotent and side-effect free, a limiter placed in front of the port has an unusually simple job: it protects the host's sockets and the operator's budget, not the service's correctness, since no request can corrupt state or trigger costly work. A burst allowance is therefore a capacity decision about the host, not a correctness requirement of the integration (§6.1.3.5). What a limiter must not rely on is the program's own signalling: a limiter cannot be driven by service-reported saturation, because the process exposes no latency, concurrency or queue metric and its log volume is constant under load.

#### 6.3.2.5 Versioning Approach

No versioning approach exists. There is no version segment in any path, no `Accept`-based negotiation, no version header, no version field in the body and no separate endpoint per release. The only varying member of the response is the `Date` header, so a consumer cannot tell which revision answered it.

| Version surface | Present | Consequence for a consumer |
|---|---|---|
| Path prefix such as `/v1` | No | Every path is served identically, so a versioned path neither selects nor signals a version; it is discarded with the rest of the request |
| Request or response header | No | `Accept-Version: 2` was ignored; no version header is emitted |
| Media type or content negotiation | No | No `Content-Type` is sent and `Accept` is ignored, so no media-type version can be negotiated |
| Body or payload field | No | The body is a fixed literal with no field to carry a marker |
| Distinct port or endpoint per version | No, and not attainable in-process | The port is the literal 3000 and no configuration is read, so two versions cannot run side by side on one host (§6.1.2.3) |

Three consequences follow for integration. A release is atomic and safe, because the contract cannot drift: replacing the file and restarting restores a byte-identical response, verified by hash `bea8252ff4e80f41719ea13cdf007273` across restarts, so no consumer can observe a compatibility window (§5.4.6). A release is also invisible: a consumer that must know the deployed revision has to read it from the deployment system, since the service exposes none. And any change to the status, the header set or the body bytes is a breaking change by definition, because there is no vocabulary through which a consumer could opt into a new one — the only safe rule for a future change is additive at the perimeter (a proxy that serves the new contract on a new path or port) rather than in-process. The single version identifier in the project is the git commit that holds `helloworld.js` (§6.2.3.2).

#### 6.3.2.6 Documentation Standards

No API documentation standard is established in the repository, and no machine-readable API description exists: no OpenAPI or Swagger document, no JSON Schema, no Postman or Bruno collection, no generated reference, no changelog and no contract test. Nothing in any commit could be used to generate client code.

| Documentation artefact | Present | Where the contract is recorded instead |
|---|---|---|
| OpenAPI, Swagger or AsyncAPI document | No | This specification, §6.3.2 and Table 6.3-1 |
| Schema for request or response bodies | No | The body is a fixed literal; there is no structure to describe |
| Generated API reference or client SDK | No | The single JSDoc line on the documentation branches attaches to an expression statement and generates nothing, as the guide's register records |
| Consumer-facing README | On `origin/jr_br-16nov_1` only, five lines | `README.md` records "Install: none — the project has no dependencies and no package manifest" and `Run: node helloworld.js`; it documents no API |
| Contract test or smoke assertion in the repository | No | Operator-run checks only (§3.6.6) |

The practical standard this system imposes is the inverse of a published schema: the contract must be established by capture and asserted by observation, because no document in the repository states it. A consumer's integration test should therefore assert the four elements of Table 6.3-1 directly — status `200`, `Content-Length: 14`, body `Hello, World!` plus LF (or its md5 `bea8252ff4e80f41719ea13cdf007273`), and the absence of `Content-Type` — rather than assert a status alone. The distinction is not academic: `/health`, `/ready` and a nonexistent deep path all return `200` with the same body, so a status-only check cannot distinguish a correct instance from a misrouted or misbehaving one (§5.4.1). Where a formal description is required by a consuming organisation, it must be authored and maintained at the perimeter or in the consuming system, since the recorded scope forbids adding such a file to this repository (§1.3.2).


### 6.3.3 Message Processing


No message processing exists in this system. There is no broker, no queue, no topic, no stream, no consumer group, no offset, no scheduler, no job runner and no deferred continuation. The only message the system handles is an HTTP request, and it is handled synchronously, in the same event-loop turn in which it is dispatched, by a single call to `res.end` with a constant. What follows specifies that path precisely — because the posture it creates is what a consumer experiences when the process is slow, absent or overloaded — and records, for each mechanism this area names, that the mechanism has no subject.

#### 6.3.3.1 Event Processing Patterns

The only events in the system are the runtime's own server events. The program attaches one listener to one event and nothing else: no `EventEmitter` is created, no application event is named, no event schema, envelope or payload type exists, and there is no dispatch table, subscriber registry or handler chain.

| Pattern | Present | Mechanism that exists instead |
|---|---|---|
| Event-driven dispatch | Yes, runtime-owned | `request` is emitted per parsed request by the `http` server and invokes the inline listener; `listening` fires once after bind and invokes the readiness callback |
| Publish/subscribe or fan-out | No | One listener, one event, one output; there is no second consumer and no topic name |
| Event sourcing, choreography or orchestration | No | No event log, no saga, no compensating action and no multi-step conversation exists |
| Retryable or replayable event | No | Nothing is recorded, so nothing can be replayed; a failed exchange exists only in the caller's memory |
| Event correlation or tracing | No | No correlation identifier, trace context or message envelope is created or read |

Four runtime events are reachable on the server object, and the difference in how each is handled is the whole of the system's event design:

| Runtime event | Listener in the program | Effect |
|---|---|---|
| `request` | The inline arrow that calls `res.end` | The only application behaviour, invoked once per parsed request |
| `listening` | The inline arrow that calls `console.log` | Emits the readiness line once, after a successful bind |
| `error` | None | The event throws, so a bind failure terminates the process with exit `1` and an unhandled `EADDRINUSE` trace (§5.4.3) |
| `clientError`, `connect` | None | The runtime answers malformed input with `400` or `431` and closes the connection; a `CONNECT` request is routed to `connect`, receives no response and leaves the socket open (§6.3.2.1) |

Ordering and delivery follow from that structure. Ordering is guaranteed only within a connection: pipelined requests on one socket are answered in order, and there is no ordering relation between requests on different connections because the event loop interleaves them by arrival. Delivery is at-most-once in the sense that nothing is redelivered or acknowledged, and it is safe precisely because every request is idempotent — the same request answered twice produces the same bytes and no side effect, so a caller may retry freely (§6.1.2.6). There is no way to follow a request through the system: no identifier is generated, no log line is written per event and no counter is incremented, so even the arrival of an event is invisible afterwards (§5.4.2).

#### 6.3.3.2 Message Queue Architecture

No message queue architecture exists. A queue exists to decouple a producer from a consumer, to buffer work across a capacity or availability mismatch and to provide delivery guarantees — and this system's producer and consumer are the same connection: the request is answered before the client's next byte is read, so there is nothing to decouple, nowhere to buffer and no work to defer.

| Queue construct | Present | Substitute in this system |
|---|---|---|
| Broker, topic, exchange or partition | No | None; nothing is named, connected to or configured |
| Producer, consumer or consumer group | No | The runtime's parser is the producer and the inline listener the consumer, both inside one process |
| Durable buffer or backlog | No | The kernel's accept queue, which holds unrouted connections, not messages |
| Acknowledgement, offset or redelivery | No | The `200` response is the only acknowledgement, and TCP is the only delivery mechanism |
| Dead-letter queue or poison-message handling | No | A message the runtime cannot parse is rejected with `400`/`431` and dropped; there is no place to park it |
| Queue depth or lag metric | No | None is exposed; the process reports nothing about its own load |

The operational consequence is direct and worth stating for anyone integrating: because there is no buffer, an unavailable process does not delay a message, it refuses the connection. If the listener is bound, the request receives a complete answer; if it is not, the caller receives a connection refusal and nothing else — there is no intermediate state in which a request is accepted and later served (§6.1.4.5). The integration therefore has no asynchrony to design and no recovery semantics to negotiate: the caller either has its answer or must retry the whole exchange, and because retrying is safe, a simple bounded retry with backoff at the caller is the complete reliability mechanism.

#### 6.3.3.3 Stream Processing Design

No stream processing design exists. No stream is created, consumed, piped or transformed: the codebase contains no `Readable`, no `Writable` of its own, no `data`, `end` or `pipe` handler, no async iteration and no transform stage. The runtime's parser reads the socket, and the handler writes one string to the response.

| Stream construct | Present | Observed consequence |
|---|---|---|
| Inbound body consumption | No | The body is never awaited or read. A POST declaring `Content-Length: 1000000` whose body was never sent received the complete response; a chunked body was answered at the end of the headers |
| Backpressure or flow control | No | No application-level backpressure exists, because the handler never reads from the request; the response is 14 bytes and is written in one call |
| Transform, filter or enrichment stage | No | No mapping, projection, serialisation or schema conversion occurs between request and response |
| Outbound streaming (`Transfer-Encoding: chunked`) | No | `Content-Length: 14` is set by the runtime; no chunked or close-delimited streaming response is produced for a `200` |
| Push or duplex channel (SSE, WebSocket) | No | An `Upgrade: websocket` request is answered with the ordinary `200` and no `101`; there is no push surface |
| Windowed or stateful stream computation | No | No state, no window and no aggregation exists |

The notable property is the absence of backpressure working in both directions. Because the request body is never consumed, a caller can send a very large upload and the service answers before a single body byte arrives — which means the service cannot be made slow by payload size, and equally that it cannot detect or reject an oversized or malicious body through application logic. Where that matters, the bound must be imposed at the perimeter, since `createServer` is given no options object and the program sets no body-size limit.

#### 6.3.3.4 Batch Processing Flows

No batch processing flow exists: no cron entry, no timer, no `setInterval` or `setTimeout`, no job table, no bulk write, no cursor, no export and no report generation. Work is strictly per-request: one request produces one 14-byte write, and nothing is accumulated for later processing.

| Batch concept | Present | Why it has no subject |
|---|---|---|
| Scheduled or periodic job | No | No timer or scheduler is created anywhere in the program |
| Queue-drained or chunked worker | No | No queue and no worker exist |
| Bulk read, write, upsert or load | No | Nothing is written, so there is nothing to aggregate |
| Extract, transform, export or report | No | No dataset is held and no output channel exists besides the socket |
| Batch window, chunk size or checkpoint | No | No long-running process to tune or resume |

Concurrency is not batching, and the distinction matters for capacity planning. The event loop interleaves many in-flight requests and each is answered independently: 200 concurrent requests completed in 64 ms, every one returning `200`. No aggregation window, coordination point or shared buffer exists in that behaviour, which is why throughput scales with connection acceptance rather than with any batch efficiency (§6.1.3.5). Adding batching to this system would add latency without removing a per-unit cost, because the unit cost is one memory write.

#### 6.3.3.5 Error Handling Strategy

The error handling strategy is a division of ownership rather than a set of handlers in the code: protocol errors belong to the runtime, process errors belong to the supervisor, and application errors cannot occur because the handler performs one non-fallible write.

| Failure class | Detected and answered by | Client-visible outcome |
|---|---|---|
| Malformed request line or method token | Runtime parser, before dispatch | `400 Bad Request`, `Connection: close`, no body |
| Missing `Host` on HTTP/1.1 | Runtime parser, before dispatch | `400 Bad Request`, `Transfer-Encoding: chunked`, empty body |
| Header block beyond the parser limit | Runtime parser, before dispatch | `431 Request Header Fields Too Large`, `Connection: close` |
| Client disconnect or stall | Kernel and runtime socket teardown | No response produced; the socket is reclaimed and the process keeps serving |
| `CONNECT` request | Nothing: the `connect` event has no listener | No bytes at all; the connection is left open |
| Application-level exception | Nothing to detect — the handler calls `res.end` once and reads no input | Unreachable; no `5xx` path exists in the program |
| Port unavailable at start | Runtime, through the unlistened `error` event | Process exits `1` with an `EADDRINUSE` trace on stderr, writes no readiness line and serves nothing |
| Host loss | Nobody in the repository | Outage until the process is started elsewhere |

The strategy has no client-facing artifacts of its own: no error envelope, no error code, no message identifier, no `Retry-After` and no `Problem+JSON` body, because the program can emit only the one literal. It also has no server-side compensation: no retry, no backoff, no circuit breaker, no dead-letter path, no failure metric and no per-request error log. The only failure the program itself reports is a start failure, on stderr (§5.4.1).

What this leaves an integrator is a short, checkable contract. A `400` or `431` means the request itself is defective and retrying it unchanged will fail again. A connection refused means the process is not listening, and the correct response is a bounded retry with backoff governed by the caller, since the program imposes none. A `200` with 14 bytes is the only success signal, and it is also the only proof the instance is the one expected — which is why every health check and smoke test against this service asserts the body length rather than the status code (§6.3.2.6).


### 6.3.4 External Systems


The system has no external system on the far side of any call. It has one platform it depends on — the Node.js runtime on the host — and one interface other systems call into. This sub-section specifies both directions: what a third party or legacy client meets when it calls, and what the program itself depends on to run.

#### 6.3.4.1 Third-Party Integration Patterns

No third-party service is integrated and no integration pattern is implemented. Every category a consuming organisation would normally expect a repository to configure is empty, and empty for the same reason: there is no code, manifest or configuration in which a service could be named.

| Category | Service in use | Integration pattern available |
|---|---|---|
| Identity provider (OAuth, OIDC, SAML, API-key service) | None | None; the service cannot consume an asserted identity (§6.3.2.2) |
| API gateway, service mesh or ingress controller | None in the repository | Perimeter-supplied: a proxy in front of port 3000 (§6.3.4.3) |
| Message broker or event bus | None | None; there is no producer or consumer (§6.3.3.2) |
| Observability, APM, tracing or error tracking | None | Host-supplied: stdout and stderr retention only |
| Secrets manager, KMS or certificate authority | None | Not required; the program holds and needs no secret (§3.4.3) |
| Cloud SDK, managed database or storage service | None | None; the process opens no outbound connection |
| Webhook receiver or outbound notifier | None | None; there is no egress path at all |

The only integration pattern genuinely available to a consuming organisation is a perimeter proxy or sidecar that terminates TLS and enforces access control before forwarding plaintext HTTP to port 3000. That pattern is sound here for a reason worth naming: because the payload is a public constant and the service is stateless, the proxy needs no request inspection, no session affinity and no protocol translation. It also inherits a limitation — the program reads no header, so a proxy cannot propagate a trusted identity, a request identifier or a trace context into the application, and any such header is inert.

#### 6.3.4.2 Legacy System Interfaces

No legacy system interface exists: no adapter, connector, file-drop, fixed-width record, SOAP envelope, CORBA object, mainframe transaction or EDI exchange appears anywhere in the repository or in its history. What the system does have is an unusually broad base of compatibility for old clients, because it asks nothing of them.

| Legacy concern | Present | Note |
|---|---|---|
| HTTP/1.0 clients | Served | An HTTP/1.0 request is answered `HTTP/1.1 200 OK` with `Connection: close` and no `Content-Length`, so close-delimited parsing works for a client that predates chunked encoding |
| Clients without TLS capability | Served | The listener is plaintext; no handshake, cipher suite or certificate is required of the caller |
| Clients that require a declared content type | Not served | No `Content-Type` is emitted, so a browser or strict parser falls back to a default charset; the project's own register records this as an accepted integration risk |
| Binary, XML or fixed-width payload adaptation | Absent | There is no translation layer, because the payload is a fixed ASCII literal |
| Versioned or schema-bound legacy contract | Absent | Nothing a legacy client could negotiate against exists (§6.3.2.5) |
| Batch file exchange or scheduled feed | Absent | No filesystem write and no scheduler exist (§6.3.3.4) |

One documented mismatch matters to a legacy integrator who builds a URL from the startup banner. The banner names `http://127.0.0.1:3000/`, but the listener binds the wildcard address on every interface, so the printed address is correct only for a client on the same host. A legacy client that parses the banner to discover its endpoint will reach the loopback interface, not the interface the process actually serves on (§5.2.4). The integration contract is the port, not the banner text.

#### 6.3.4.3 API Gateway Configuration

No API gateway configuration exists in the repository: no upstream definition, route table, TLS context, authentication filter, rate-limit policy, transformation rule or logging directive. There is nothing in any commit that a gateway could consume, and the program offers no in-process feature to configure.

| Gateway duty | Present in repository | Configuration the host must supply |
|---|---|---|
| Upstream target | No | Forward to the host and port the process bound: port 3000 on the instance's address |
| TLS termination and certificate custody | No | Terminate at the gateway; the origin leg stays plaintext HTTP |
| Authentication and authorization | No | Enforce at the gateway for all callers; the service cannot distinguish them (§6.3.2.2, §6.3.2.3) |
| Rate limiting and load shedding | No | A limiter keyed on caller identity, since the service exposes no quota or saturation signal (§6.3.2.4) |
| Access logging and request audit | No | The gateway's log is the only record that a request occurred (§6.2.4.4) |
| Health checking | No endpoint distinguishes health from liveness | A TCP connect check, or an assertion that the response is `200` with a 14-byte body |
| Routing, rewriting, header injection | Not consumed by the program | A gateway may rewrite paths and add headers, but the program reads neither, so no routing rule can change the response |

Two properties make the gateway's job easy and one makes it non-negotiable. Easy: the upstream is a single static target with no affinity requirement, no session state and an identical response from every replica, so no sticky routing, cache priming or warm-up rule is needed (§6.1.3.1). Non-negotiable: everything a caller could need beyond a constant greeting — TLS, identity, quota, request logs, health semantics — exists only at that layer, because no extension point inside the process accepts it.

#### 6.3.4.4 External Service Contracts

The inbound contract is the four-element contract of Table 6.3-1, and the obligations run in both directions.

| Direction | Obligation | Detail |
|---|---|---|
| Caller to service | Send a well-formed HTTP/1.1 request with a `Host` header | Otherwise the runtime answers `400` before the handler is invoked; a header block beyond the parser limit yields `431` |
| Caller to service | Nothing else | Method, path, query, headers, cookies and body are all discarded; a body may be omitted, declared and never sent, or chunked |
| Service to caller | Return `200` with `Content-Length: 14` and the bytes `Hello, World!` plus LF | Byte-identical for every request, every instance and every restart; md5 `bea8252ff4e80f41719ea13cdf007273` |
| Service to caller | Hold an idle connection for about five seconds | Advertised as `Keep-Alive: timeout=5`; observed close at 6005 ms; `Connection: close` requests are honoured |
| Service to caller | Guarantee nothing else | No SLA, latency target, availability window, error vocabulary or version negotiation is defined in the repository |

The egress contract is empty: the process makes no outbound call, so no consumer needs to allow-list an egress address and no vendor needs to be notified of this integration. The dependency inventory is correspondingly short, and each entry is a host obligation rather than a library version.

| Dependency | Type and version | Pin in repository | Failure impact |
|---|---|---|---|
| Node.js runtime | Host platform; must parse ES2015 arrow functions and CommonJS (Node 4.0.0 or later); verified on v22.23.5 | None — no `engines` field, no manifest, no prerequisite line in the README | Without it nothing runs; an unexpected runtime version changes protocol details such as the parser's reject responses (§6.3.2.1) |
| `http` module | Built-in standard library; ships with the runtime, so no package version applies | Not applicable | Cannot be absent from a supported runtime; supplies parsing, framing and keep-alive |
| Host TCP/IP stack and port 3000 | Operating system resource; exclusive per host or network namespace | None — the port is a literal in the source | A port conflict terminates the process with exit `1` before it serves anything (§6.1.2.4) |
| Read-only access to `helloworld.js` | Local filesystem, read once at module load | Committed source, single file | An unreadable file means the process cannot load; nothing is written back at any point |
| Git remote `origin` | Source distribution channel for deployment, not a runtime dependency | Not applicable | A deployment cannot obtain the file; the running process is unaffected |
| Consumer-supplied proxy or gateway | Perimeter component, owned by the host, not a dependency of the program | None | Its absence exposes plaintext port 3000 directly to any client that can route to it |

Service levels exist only as measurements, not as commitments, because the repository states none: readiness is reached 28–46 ms after start, a loopback request completes in 397 µs, and 200 concurrent requests complete in 64 ms with no throttling (§6.1.3.5). Availability equals process uptime, since there is no failover, replication or health-based ejection in the repository (§6.1.4.4). Any contractual latency, availability or support commitment a consuming organisation needs must be agreed against the hosting platform, because the artefact supplies no mechanism to meet one and no document in which one is stated.


### 6.3.5 Required Diagrams


Four diagrams cover this section's scope: the integration surface end to end, the request pipeline that constitutes the API, and two sequence diagrams for the flows a consumer actually encounters — the served exchange and the rejected or unavailable one. Each is labelled with the identifier used to reference it from the sub-sections above, and each states what it establishes. All four parse and render successfully under mermaid-cli 12.2.0.

#### 6.3.5.1 Diagram 6.3-1 — Integration Flow

```mermaid
flowchart LR
    Client(["Consumer - browser, script, probe or smoke test"])
    subgraph Perimeter["Perimeter supplied by the host - outside the repository"]
        Proxy["Reverse proxy or API gateway<br/>TLS termination, authentication, rate limiting, access log"]
    end
    subgraph Process["Single Node process - the entire repository artefact"]
        Sock["Listening socket<br/>wildcard TCP port 3000"]
        Parser["Runtime HTTP parser<br/>request line, headers and body discarded"]
        Handler["Inline request listener<br/>never dereferences the request"]
        Frame["Runtime framing<br/>status, Date, Content-Length 14"]
    end
    subgraph Absent["Outbound integration - absent from the repository"]
        NoEgress{"No client socket, no broker, no vendor API,<br/>no DNS lookup, no credential"}
    end
    Client -->|"plaintext HTTP/1.1"| Proxy
    Proxy -->|"forward to port 3000"| Sock
    Sock --> Parser
    Parser -->|"request event, payload ignored"| Handler
    Handler -->|"res.end with the constant"| Frame
    Frame --> Sock
    Sock -->|"200 OK with 14 bytes"| Proxy
    Proxy --> Client
    Parser ~~~ NoEgress
```

What it establishes:

- The entire repository artefact is one subgraph with one inbound edge and one outbound edge, both on the same connection: there is no second system to call and no egress arrow anywhere in the graph (§6.3.1, §6.3.4.1).
- The only application hop is `request event` → `res.end`. Parsing, framing, `Date` synthesis and `Content-Length` computation happen on the runtime's side of the boundary, which is why protocol behaviour is a property of the host runtime rather than of this codebase (§6.3.2.1).
- Every capability a consumer needs beyond the constant — TLS, identity, quota, access log — is drawn outside the process, because the program implements none of it and reads no header through which it could be supplied (§6.3.2.2, §6.3.4.3).
- The outbound subgraph is connected to nothing and carries its own statement of absence: the process holds one socket descriptor, the listener, and resolves no name (§6.3.4.4).

#### 6.3.5.2 Diagram 6.3-2 — API Architecture

```mermaid
flowchart TD
    Req(["Inbound bytes on TCP port 3000"])
    Req --> Bound{"Process bound and listening?"}
    Bound -->|"no"| Refused["Connection refused at the caller<br/>no error envelope, no retry in the program"]
    Bound -->|"yes"| Parse{"Runtime parser accepts the message?"}
    Parse -->|"no - malformed request line or missing Host"| Bad["400 Bad Request<br/>connection closed, no body"]
    Parse -->|"no - header block beyond the parser limit"| Big["431 Request Header Fields Too Large<br/>connection closed"]
    Parse -->|"no - CONNECT method"| Hang["No response at all<br/>socket left open"]
    Parse -->|"yes"| Dispatch["request event dispatched to the inline listener"]
    Dispatch --> Classify{"Method, path, query or identity inspected?"}
    Classify -->|"never - nothing is read"| Write["Single res.end call<br/>Hello World plus LF, 14 bytes"]
    Write --> Stamp["Runtime adds Date, Connection and Content-Length"]
    Stamp --> Ok(["200 OK to every caller, identically"])
    AbsentLayers{"Absent layers - authentication, authorization, rate limiting, versioning, API documentation"}
    Dispatch ~~~ AbsentLayers
```

What it establishes:

- The API is two-phase. Only two outcomes originate in application code — the served request and the connection the process never accepted — while `400`, `431` and the unanswered `CONNECT` are produced by the parser before dispatch, which is why the error vocabulary of this API belongs to the runtime (§6.3.3.5).
- The `Classify` decision has exactly one exit. Every method, path, query and identity resolves to the same single write, so the API has no branching and no reachable `4xx` or `5xx` of its own (§6.3.2, Table 6.3-1).
- The layers an API architecture normally shows — authentication, authorization, rate limiting, versioning, documentation — are drawn as a detached node rather than as unimplemented stages, because no point in the pipeline could host them (§6.3.2.2 to §6.3.2.6).
- The unavailable path terminates at the caller, not inside the process: there is no queue, no backlog and no deferred acceptance, so an unbound port refuses rather than delays (§6.3.3.2).

#### 6.3.5.3 Diagram 6.3-3 — Message Flow for a Served Exchange

```mermaid
sequenceDiagram
    autonumber
    participant C as Consumer
    participant K as Kernel socket
    participant R as Node http runtime
    participant H as Inline request listener
    C->>K: connect to TCP port 3000
    K->>R: accepted connection
    C->>R: GET / HTTP/1.1 with Host header
    R->>R: parse request line and headers
    R->>H: request event carrying req and res
    Note over H: req is never dereferenced
    H->>R: res.end with the 14-byte literal
    R->>C: 200 OK, Date, Connection keep-alive, Keep-Alive timeout 5, Content-Length 14
    R->>C: Hello, World! plus LF
    C->>R: second request on the same connection
    R->>H: request event
    H->>R: res.end with the same literal
    R->>C: 200 OK with identical body
    Note over R,C: the runtime closes the idle connection after about six seconds
```

What it establishes:

- The exchange is one request in, one response out, with no messaging hop in between: the parser, the listener and the framing all run in the same process and the same event-loop turn (§6.3.3.1).
- Connection reuse is the only state a consumer can observe between requests. The second request on the same socket produces a byte-identical response, and the runtime — not the program — holds the idle timer that closes it at roughly six seconds (§6.3.2.1).
- Nothing in the flow records that it happened: no log line, counter, trace or correlation identifier is produced on either hop, which is why audit and traffic volume must be observed at the perimeter (§6.3.4.3).
- The request payload is consumed and dropped at the parse step, so the flow carries no data into the system at any point (§5.1.3).

#### 6.3.5.4 Diagram 6.3-4 — Message Flow for Rejected, Unread and Unavailable Exchanges

```mermaid
sequenceDiagram
    autonumber
    participant C as Consumer
    participant R as Node http runtime
    participant P as Process
    participant S as Supervisor or operator
    C->>R: request line that cannot be parsed
    R-->>C: 400 Bad Request and connection close
    Note over R: handler never invoked, process keeps serving
    C->>R: header block beyond the parser limit
    R-->>C: 431 Request Header Fields Too Large and connection close
    C->>R: POST declaring Content-Length 1000000 and no body
    R->>C: full 200 response before any body byte arrives
    C->>R: CONNECT example.com 443
    Note over R: routed to the connect event, which has no listener, so no bytes are returned
    P->>P: start and attempt to bind port 3000
    P-->>S: EADDRINUSE trace on stderr, exit code 1, no readiness line
    S->>P: restart once the port is free, with backoff configured outside the repository
    P-->>S: readiness line on stdout, then serving
```

What it establishes:

- The four failure outcomes a consumer can actually meet are visibly owned by different parties: `400` and `431` by the runtime's parser, silence by the unlistened `connect` event, and exit `1` by the process itself (§6.3.3.5).
- A request is never left waiting on its own body. The reply is written as soon as the headers are parsed, so payload size cannot delay or fail a response — the reason the service cannot be made slow by a large upload (§6.3.3.3).
- Recovery is entirely outside the process: the program emits no retry, no backoff and no fallback, so the restart cadence in the diagram belongs to the supervisor, which is also the only party that interprets the readiness line (§6.1.4.4).
- No dead-letter path, error envelope or error code appears, because there is no place to put a message and no second response the program could construct (§6.3.3.2).


### 6.3.6 References


- `helloworld.js` — the entire system: one 142-byte expression statement. Source of every contract claim in this section: the single `require('http')`, `listen(3000)` with no host argument, the constant `'Hello, World!\n'` inside `res.end`, the single `console.log` readiness line, the never-dereferenced `req`, the absent `error` listener, and the absence of any client, broker, gateway, credential or versioning construct.
- `""` (repository root) — established that the working tree is flat: exactly one child file, `helloworld.js`, with no sub-folder, manifest, lockfile, configuration directory or infrastructure descriptor. Basis for the "no integration manifest" finding in §6.3.1 and for the gateway findings in §6.3.4.3.
- `README.md` (commit `29dfc01`, present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, absent from the current tree) — five lines recording "Install: none — the project has no dependencies and no package manifest" and `Run: node helloworld.js`. Confirms that no integration dependency, prerequisite or API description is documented anywhere the project publishes for consumers.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (commit `5937dc2`, on the two documentation branches) — the project's own statements used in §6.3.1, §6.3.4.1, §6.3.4.2 and §6.3.4.4: "no database, broker, cache, queue or third-party service to drive"; "any external integration" never exercised; the accepted risk that no `Content-Type` is declared so a strict consumer receives no typed response; the accepted risk that the port is hardcoded, unauthenticated and bound to all interfaces; the port table recording one instance per host with `PORT` ignored; and the absence of any runtime version pin.
- Git history across all refs (`git log --all --name-only`, `git ls-tree -r` on `jr_br_22dec`, `main`, `origin/main`, `origin/jr_br-16nov_1`, `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`) — established the complete set of paths ever added: `helloworld.js`, `README.md` and the single project-guide document, and that the documentation branches carry a 242-byte version of the script differing only by one JSDoc comment line. Confirms no gateway, schema, client or integration artefact has ever existed on any branch.
- [local] Keyword sweep of the tracked file and of every blob in history — a case-insensitive search for 45 integration terms (`fetch`, `axios`, `http.request`, `https.`, `http2`, `grpc`, `kafka`, `amqp`, `rabbit`, `mqtt`, `redis`, `memcach`, `queue`, `topic`, `cron`, `schedul`, `setInterval`, `setTimeout`, `jwt`, `oauth`, `oidc`, `saml`, `bearer`, `apikey`, `api_key`, `x-api-key`, `authoriz`, `authentic`, `rate limit`, `throttl`, `swagger`, `openapi`, `api-doc`, `proxy`, `gateway`, `websocket`, `upgrade`, `cors`, `access-control`, `etag`, `if-none-match`, `v1`, `version`, `webhook`, `retry`, `backoff`, `circuit`, `timeout`) returned zero matches in `helloworld.js`; the only historical hits are the Project Guide's own assertions of absence. Establishes the absences asserted in §6.3.1 to §6.3.4 against the only file that contains code, not merely against files found by name.
- [local] Runtime verification on Node.js v22.23.5, with the server started as `node helloworld.js` and probed over loopback — the observations underpinning §6.3.2 to §6.3.5: the exact header set `Date`, `Connection`, `Keep-Alive: timeout=5`, `Content-Length: 14` and the absence of `Server`, `Content-Type`, CORS and cache headers; `200` with 14 bytes for GET, POST, PUT, DELETE, OPTIONS, TRACE, HEAD, arbitrary paths, absolute-form targets and `OPTIONS *`; no challenge for `Authorization: Bearer`; `Connection: close` and close-delimited framing for HTTP/1.0; `400` for a malformed request line, for a missing `Host` and for `HTTP/9.9`; `431` for a 20 KB header block; no bytes returned for `CONNECT`; no `101` for `Upgrade: websocket`; `100 Continue` honoured before the final response; two pipelined requests answered in order; a declared one-million-byte body answered in full with no body byte sent; idle keep-alive socket closed at 6005 ms; 200 concurrent requests answered in 64 ms with no `429`; and a single socket descriptor held by the process with no outbound connection.
- [local] Mermaid validation with mermaid-cli 12.2.0 — each of the four diagrams in §6.3.5 was parsed and rendered to SVG successfully, confirming the integration-flow, API-architecture and both message-flow diagrams are syntactically valid and renderable.
- No external or web sources were consulted. Every statement in this section derives from the repository, from the documentation on its branches, or from direct observation of the running process.


## 6.4 Security Architecture

### 6.4.1 Applicability Determination


**Detailed Security Architecture is not applicable for this system.**

The entire system is one 142-byte CommonJS statement in `helloworld.js`: it loads Node's built-in `http` module, creates a server whose listener is `(req, res) => res.end('Hello, World!\n')`, binds TCP port 3000 with no host argument, and prints one readiness line. The program has no principal to identify, no credential to verify, no session to manage, no permission to evaluate, no protected resource to guard, no stored data to encrypt, no key to custody and no log to audit. Every category a security architecture normally specifies is absent not because a control was deferred, but because the object each control would protect does not exist. The governing decision is recorded as ADR-005, *Security Mechanisms: Perimeter-Owned* (§5.3.6), and its consequence is stated there in the same terms: anything that can reach TCP port 3000 reads the greeting.

The determination is still itemized rather than merely asserted, because a statement of absence is only useful if a reader can see what stands in each gap and who owns it. §6.4.2 records the standard security practices the repository does satisfy. §6.4.3, §6.4.4 and §6.4.5 walk every area this section's scope names and record, for each, the mechanism occupying the gap, the party that must supply it, and the observation that establishes it. §6.4.6 consolidates the result into a control matrix, §6.4.7 records the compliance position, and §6.4.8 draws the flows and zones as they actually are rather than as they would be in a system with identities.

**Table 6.4-1 — Basis for the determination**

| Basis | Observation | Verification |
|---|---|---|
| No identity is read | The listener never dereferences the request: `req` appears only in the parameter list. Requests carrying `Authorization: Bearer faketoken`, `Cookie: session=abc123`, `X-Forwarded-User: root` and `X-API-Key: k` each returned the ordinary `200` with the 14-byte body, no challenge and no reflection | `grep -c 'req\.' helloworld.js` = 0; header-bearing `curl` probes |
| No credential, key or certificate exists | A sweep of the only code file for 60 security terms (`tls`, `https`, `jwt`, `oauth`, `saml`, `bearer`, `authoriz`, `authentic`, `cookie`, `session`, `password`, `secret`, `encrypt`, `bcrypt`, `crypto`, `helmet`, `cors`, `csrf`, `csp`, `hsts`, `rate limit`, `audit`, `mask`, `eval`, `exec`, `writeFile`, `readFile`) returned only `createServer` (1) and `log` (1). Every blob in git history carries the same one match; `README.md` carries none | Term sweep of `helloworld.js` and of all blobs in `git rev-list --all` |
| No protected resource | The only payload is the compile-time constant `'Hello, World!\n'`; there is no store, no file write, no session record and no owner of a record | Source; `helloworld.js` writes no file and the run directory gained no file beyond the redirect log |
| No transport security | The listener is plaintext. An `openssl s_client -connect 127.0.0.1:3000` probe reported `no peer certificate available` and a TLS `wrong version number` alert; `curl -k https://…:3000/` failed with error 35 | `openssl s_client`, `curl` TLS probe, ADR-005 |
| No audit surface | After a full probe sequence the process had written 41 bytes once, at startup: `Server running at http://127.0.0.1:3000/`. No per-request line exists | `cat` of the redirect log after the probe sequence; §5.4.2 |
| No dependency could supply a control | No manifest, lockfile or `node_modules` exists; the sole module loaded is the runtime built-in `http` | Repository root holds exactly one file; `origin/jr_br-16nov_1:README.md` states "Install: none — the project has no dependencies and no package manifest" |
| The absence is a decision, with its risk accepted | The project's own register records: "The server has no authentication, no TLS and binds all interfaces on port 3000, so any client that can reach the port reads the greeting" — Security, Low severity, Certain probability, mitigation "Restrict network exposure at the host or a fronting proxy", status "Open — accepted" | Project Guide, §6 Risk Assessment |

**Table 6.4-2 — What occupies each named area**

| Area named in scope | Mechanism occupying the gap | Owner |
|---|---|---|
| Identity, MFA, sessions, tokens, passwords | None in-process. The proxy or gateway in front of port 3000 authenticates the caller before the request reaches the socket | Host or consuming organisation |
| Roles, permissions, resource authorization | Reachability. Any client that can route to port 3000 is authorized to read the constant; narrowing that set is a firewall, private-network or ingress rule | Host network policy |
| Policy enforcement point | The network ingress and, optionally, the proxy — never the process, which evaluates no rule and cannot construct a `401` or `403` | Host or consuming organisation |
| Audit logging | The proxy's access log plus the supervisor's retention of the process's stdout and stderr | Host or consuming organisation |
| Encryption in transit | Plaintext HTTP/1.1 on port 3000; TLS terminates at the perimeter, and the origin leg remains unencrypted | Host or consuming organisation |
| Key management and masking | Not required: the program holds no key and there is no data to mask | Not applicable |
| Compliance evidence | Nothing in the repository; attestation must cover the hosting environment | Host or consuming organisation |

Two consequences are worth stating plainly, because they bound what a consuming deployment can build on this system.

- **Controls cannot be added in-process without changing the program, which the recorded scope forbids.** §1.3.2 excludes TLS, authentication, authorisation, rate limiting, CORS, request logging, metrics and any configuration file, and forbids modifying the program. A security requirement therefore cannot be satisfied by editing `helloworld.js`; it must be satisfied at the perimeter, or the scope must change.
- **The compensating property is the handler's shape, not a control.** Because `req` is never dereferenced, the process has no parsing surface, no injection sink, no upload path, no deserialisation step, no outbound call and no data to disclose. The strongest security statement available about this system is that it cannot misbehave with input it never reads.

**Table 6.4-3 — Conditions that would make this section applicable**

| Trigger | Artefact that would have to be added | Areas it would activate |
|---|---|---|
| A caller-specific or non-public payload | A protected resource plus a principal read from the request | §6.4.3, §6.4.4, §6.4.5.3 |
| Retained state — a record, a session or a counter | A store, a schema and therefore an at-rest encryption and retention rule | §6.4.5.1, §6.4.5.2, §6.4.5.5 |
| TLS terminated in the process | An `https` server, a key store, a certificate and its renewal path | §6.4.5.1, §6.4.5.2, §6.4.5.4 |
| A caller-attributable request trail | A request log with fields the program would have to read | §6.4.4.5, §6.4.6 |
| Quota, throttling or abuse defence in-process | A limiter keyed on a client identity and a rejection response the handler cannot currently construct | §6.4.4.2, §6.4.4.4 |

Until one of those exists, the security architecture of Simple_JS_2 is the architecture of its perimeter, and the in-process contribution is the shape of a handler that reads nothing.


### 6.4.2 Standard Security Practices Followed in Place of an In-Process Architecture


The repository satisfies a standard security baseline, but by subtraction rather than by control: each practice below holds because the surface it protects was never built. The table is the complete set of standard practices this system can claim, each with the observation that establishes it. None of them is an authentication, authorization or data-protection architecture, and none substitutes for one in a system that holds data.

**Table 6.4-4 — Standard practices satisfied by the repository as committed**

| Standard practice | How this system satisfies it | Verified by |
|---|---|---|
| Least functionality and minimal attack surface | One expression statement, one listener, one dependency (the built-in `http` module), no middleware, no routes, no static file serving, no admin surface | Repository holds one 142-byte file; the only `require` names `http` |
| Zero third-party supply chain | No manifest, lockfile, package registry artefact or transitive dependency exists, so there is no vulnerable package to pin, patch or audit | `get_source_folder_contents("")` returns one file; README records "no dependencies and no package manifest" |
| No secret material in source or configuration | No key, token, password, connection string or credential appears anywhere in the tree or in any historical blob, and the process reads no environment variable | 60-term sweep = 0 matches for `secret`, `password`, `token`, `key`, `credential`; `grep -i 'secret|key|token|pass|cred' /proc/<pid>/environ` returned nothing; project guide: "no secret or credential is referenced anywhere in the tree" |
| No injection, traversal or deserialisation surface | The handler reads no method, path, header, cookie or body, so no input reaches a sink. A probe of `/%00%2e%2e%2fetc%2fpasswd` with a `<script>` header returned the same `200` with the same 14 bytes | `req` is never dereferenced; traversal and header-injection probes |
| Least information disclosure | The response carries no `Server`, `X-Powered-By`, framework banner, stack trace or version string; the only headers are `Date`, `Connection`, `Keep-Alive: timeout=5` and `Content-Length: 14` | Full `curl -i` capture on every probed path and method |
| Fail-fast startup rather than a silent partial start | No `error` listener is registered, so a bind failure terminates the process with exit `1` and an `EADDRINUSE` trace instead of leaving a process that appears alive and serves nothing | ADR-006 (§5.3.7); §5.4.3 |
| Statelessness | No session, no cache, no counter and no record is held, so there is no state to corrupt, no session to fixate, no stale authorization to revoke and nothing to replay | §5.3.4, ADR-003; no store, file write or in-memory map exists |
| Read-only process and immutable artefact | The program writes no file, opens no log file and reads only its own source at load; the response body is byte-identical across restarts (md5 `bea8252ff4e80f41719ea13cdf007273`), so tampering with behaviour shows up as a changed digest | `/proc/<pid>/fd` showed one socket plus stdio and runtime pipes; restart hash comparison |
| No outbound egress path | The process opens no client socket, resolves no hostname and holds no credential that could leave the host, so there is no data-exfiltration channel in the program | Single socket descriptor in `/proc/<pid>/fd`; §6.3.1 |
| Perimeter-owned exposure control | Confidentiality, caller authentication, quota and audit are delegated wholesale to the host firewall, fronting proxy or orchestrator, and the delegation is explicit and documented rather than incidental | ADR-005 (§5.3.6); §5.4.4; project-guide risk register |

**Table 6.4-5 — Obligations these practices place on the host**

| Practice | Obligation it creates | Why the repository cannot discharge it |
|---|---|---|
| Perimeter-owned exposure control | Place a firewall, private network or proxy-only ingress in front of port 3000 and verify it externally | The listener binds the dual-stack wildcard address (`/proc/net/tcp6` entry `0000…:0BB8`, state `0A`) and a request to the host's non-loopback address returned `200` with 14 bytes |
| Runtime currency | Pin and patch the Node.js release in the host or image | The repository pins no runtime — no `engines` field, no manifest, no prerequisite line — and the only dependency it has is that runtime |
| Log retention and audit | Capture and retain stdout and stderr at the supervisor, and produce request-level audit at the proxy | The program writes 41 bytes once per process lifetime and never per request (§5.4.2) |
| Secret and configuration hygiene | Keep any credential the perimeter needs outside the repository | The repository has no configuration mechanism at all — `PORT` is ignored, no environment variable is read |
| Change control | Gate edits with the syntax check and a smoke assertion of status `200` and 14 bytes | No test suite, runner, lint configuration or CI pipeline exists; `node --check` is the only automated gate |

These practices are sufficient for exactly one thing: publishing a public constant to a network. They are **not** a security architecture for anything else, and the boundary is sharp. The moment the response varies by caller, the moment a record is retained, the moment a credential exists, or the moment the process parses input, every practice in Table 6.4-4 that depends on the absence of that surface stops applying — and the authentication, authorization and data-protection areas documented as vacant in §6.4.3 to §6.4.5 become requirements that must be designed rather than delegated.


### 6.4.3 Authentication Framework



No authentication framework exists in this system, at any layer. The listener is `(req, res) => res.end('Hello, World!\n')`: it receives the request object and never dereferences it, so no header, cookie, query parameter, body field or client certificate can be examined, and authentication cannot occur in this process even by accident. The response is identical for every caller, which means the service has no notion of who called it and no way to acquire one without changing the program.

**Table 6.4-6 — Authentication methods and what a caller experiences**

| Method | Present | Caller experience |
|---|---|---|
| Bearer token or JWT | No | `Authorization: Bearer faketoken` returned `200` with `Content-Length: 14`, no `WWW-Authenticate` header and no `401` |
| HTTP Basic credentials | No | `curl -u admin:wrongpass` returned the identical `200`; no realm, no challenge, no credential comparison |
| API key in header or query string | No | `X-API-Key: k` and any query parameter are parsed by the runtime and discarded; no key store exists to compare against |
| Mutual TLS or client certificate | No | The listener is plaintext and no TLS context or `requestCert` option is configured; `openssl s_client` reported no peer certificate |
| Session cookie or signed session | No | No `Set-Cookie` is ever emitted — the full header set is `Date`, `Connection`, `Keep-Alive`, `Content-Length` — and no cookie is read |
| Identity asserted by a fronting proxy | No, and not consumable | A proxy may add `X-Forwarded-User` or similar, but the program reads no header, so the assertion is inert inside the process |

#### 6.4.3.1 Identity Management

The system has no identity model. There is no user, account, service account, tenant, organisation, device or client registry, no directory lookup, no provisioning or de-provisioning path and no identifier of any kind stored or emitted. The only identity-adjacent datum that exists anywhere near the request is the peer address in the kernel's socket table, and the program never reads it, never logs it and never reflects it.

| Identity construct | Present | Consequence |
|---|---|---|
| User, account or principal | No | No request can be attributed to a person or a system; every caller is anonymous and interchangeable |
| Tenant or organisation identifier | No | No isolation exists because nothing is owned by anyone and nothing is partitioned |
| Service account or client registration | No | No onboarding or offboarding step exists; access is a network fact, not a registered entitlement |
| Peer address or client certificate subject | Not read | Available to the kernel and to a proxy, invisible to the program and absent from the response and from every log line |
| Identity propagation into the application | Not possible | A perimeter may authenticate, but it cannot hand the result inward: no header is read, so no identity reaches a decision point in-process |

The practical consequence for identity management is that the authoritative identity record for this service lives entirely outside it: in the proxy's authentication configuration or the orchestrator's service registry. Because no identity is consumed, no lifecycle event — a joiner, a leaver, a role change — requires any change to this repository, and equally, none can be enforced by it. Where an audit needs to attribute a request to a caller, the attribution must be made at the perimeter, since the only party that sees the caller as an entity is the one terminating the connection.

#### 6.4.3.2 Multi-Factor Authentication

Multi-factor authentication is not applicable: the system has no first factor, so there is no second. No knowledge factor, possession factor, inherence factor, one-time code, push approval or hardware token is accepted, enrolled, challenged or verified anywhere in the program, and no step-up mechanism exists for a sensitive operation — because no operation is sensitive and none is distinguished from another.

| Factor class | Supported | Note |
|---|---|---|
| Knowledge (password, PIN) | No | No credential is accepted or stored; there is no comparison step in the code |
| Possession (TOTP, push, hardware key) | No | No authenticator enrolment, no shared secret, no code window and no `WebAuthn` or FIDO surface exists |
| Inherence (biometric) | No | No device binding, no client attestation and no biometric channel is present |
| Step-up for a privileged operation | No | There is no privileged operation; every request receives the same constant |

Where an organisation requires MFA for the endpoint, the requirement attaches to whatever fronts port 3000, and it must be enforced there in full. A useful property of this arrangement is that MFA at the perimeter cannot be bypassed through the application: since the program makes no authorization decision of its own, there is no in-process path that could grant a caller more than the perimeter allowed. The corresponding limitation is symmetric — the program cannot detect that MFA was skipped by a perimeter misconfiguration, because it observes nothing about the caller.

#### 6.4.3.3 Session Management

No session management exists. The program creates no session, assigns no session identifier, sets no cookie and holds no server-side record of a client between requests. There is no login, no logout, no session expiry, no idle timeout policy, no renewal, no revocation and therefore no session-fixation or session-hijacking surface in the process — a class of vulnerability that is absent because its subject is absent.

The one thing a client can observe as continuity between requests is connection reuse, and it is important not to mistake it for a session. HTTP/1.1 keep-alive is a runtime default: the response advertises `Keep-Alive: timeout=5`, an idle socket is closed by Node at roughly six seconds, and a caller that sends `Connection: close` is honoured and echoed. That is a transport detail with no identity behind it — the second request on a reused connection is served exactly as the first, with no carry-over of prior state, because there is none to carry.

| Session element | Present | Mechanism in its place |
|---|---|---|
| Session identifier | No | Nothing is generated; the response carries no cookie and no identifier header |
| Server-side session record | No | No store, no cache and no in-memory map exists; the process is stateless across requests |
| Expiry, idle timeout or renewal policy | No | The only timer is the runtime's keep-alive idle close at about six seconds, which ends a connection, not an identity |
| Logout or revocation | No | Nothing to log out of and nothing to revoke; terminating the connection is the whole of the client's control |
| Session-fixation defence | Not applicable | No identifier is accepted from the client, so none can be fixed or pre-set |

#### 6.4.3.4 Token Handling

No token is issued, transported, parsed, validated, refreshed or revoked. The program has no token format, no signing key, no verification step, no claim set and no clock-based expiry logic — a search of the tree finds no `jwt`, `oauth`, `oidc`, `bearer`, `hmac` or `sign` construct, and no cryptographic module is loaded. Because the response does not vary with any header, a token's presence, absence, validity or garbage content makes no difference to the outcome.

| Token operation | Present | Evidence |
|---|---|---|
| Issuance | No | No endpoint or code path returns a token; the only output is the constant greeting |
| Presentation and parsing | No | `Authorization` is one of the headers the runtime parses and the handler never reads |
| Validation (signature, issuer, audience, expiry) | No | No verifier, no key and no clock check exists; a deliberately fake bearer token was accepted like any other request |
| Revocation or rotation | No | No token store and no revocation list exists, so neither is meaningful |

Token handling is therefore a perimeter responsibility in full: the token is minted, verified and revoked by the identity provider or gateway in front of port 3000, and the only constraint this system imposes on that design is that a token cannot be propagated inward — nothing in the process would read it, so no downstream decision can depend on it.

#### 6.4.3.5 Password Policies

No password policy exists, and none could: the system holds no credential store, performs no password verification and has no enrolment flow in which a policy could be applied. There is no complexity rule, minimum length, history check, rotation interval, lockout threshold, rate limit on attempts, or breached-password screening — and no password to which any of them would attach.

| Policy element | Present | Reason it cannot exist here |
|---|---|---|
| Credential storage and hashing | No | No account record and no datastore; the process writes no file and holds no secret |
| Policy enforcement (length, complexity, history) | No | No password is ever submitted, so there is no point at which a rule could be evaluated |
| Rotation and expiry | No | Nothing to rotate; the program holds no credential at all |
| Lockout and attempt throttling | No | No attempt is counted and no caller is distinguished, so no counter has a key |
| Secret scanning exposure | Nil | A 60-term sweep for `password`, `secret`, `token`, `key` and `credential` returns zero matches in `helloworld.js` and in every historical blob; the project guide records the security-baseline check as passing with "no secret … introduced" |

A consuming deployment that fronts this service with a password-based login inherits the entire policy obligation at that layer. Nothing in this repository constrains or weakens such a policy, and nothing in it can enforce one — which also means a weak perimeter password policy cannot be compensated for inside the application.


### 6.4.4 Authorization System



No authorization system exists. There is no role, scope, permission, ownership, tenant or policy reference anywhere in the repository, no decision point in the request path, and no response vocabulary for a denial: the handler cannot construct a `401`, `403` or `404`, because it has exactly one outcome. The whole of the system's authorization reduces to a single observable fact — every caller holds the same effective permission, which is to receive the same 14 bytes.

**Table 6.4-7 — Authorization models and effective permission**

| Model | Present | Effective permission |
|---|---|---|
| Role-based or attribute-based policy | No | Identical for every caller: read the constant greeting |
| Scope- or claim-based token authorization | No | No token is read, so no scope can restrict anything |
| Path-, method- or host-based restriction | No | Every path and verb is served identically, so a rule would have no subject |
| Tenant, ownership or record-level isolation | No | No tenant identifier is read and no record exists to own |

The one authorization mechanism that is real is network placement, and it is configured entirely outside the repository: because `listen(3000)` is called with no host argument, the process binds the dual-stack wildcard address, so any client that can route to the port is authorized. Narrowing that set — a firewall rule, a private segment, a security group or proxy-only ingress — is the required compensating control, and it must be verified in the hosting environment rather than in this codebase (ADR-005, §5.3.6; §5.4.4).

#### 6.4.4.1 Role-Based Access Control

Role-based access control is not implemented, and the system has no subject to which a role could be assigned. There is no role definition, no role catalogue, no role assignment, no role hierarchy and no separation-of-duties rule. Every request that reaches the socket is served without a role being consulted, resolved or required.

| RBAC element | Present | Note |
|---|---|---|
| Role definition and catalogue | No | No role name, no policy document and no configuration in which a role could be declared |
| Role assignment to a principal | No | There is no principal; identity is not read (§6.4.3.1) |
| Role hierarchy or inheritance | No | No approval chain, delegation or superuser concept exists |
| Role-conditioned behaviour | No | The handler has one branchless outcome; no role could change a byte of the response |

The authorization effect is worth stating precisely, because it is absolute: administrator, anonymous visitor, health probe, misconfigured internal client and hostile scanner all receive byte-identical responses with byte-identical headers. There is no privileged view to protect, no administrative endpoint to hide and therefore no privilege escalation path inside the process — the only way to obtain more than the greeting is to obtain it from a different system entirely.

#### 6.4.4.2 Permission Management

No permission management exists. There is no permission model, no permission set attached to a role, no grant, no deny, no assignment workflow, no approval step, no expiry of a grant and no administrative interface through which any of those could be managed. Because no caller is identified, there is nothing to which a grant could be attached, and because there is no store, there is nowhere a grant could be recorded.

| Management capability | Present | Substitute |
|---|---|---|
| Permission model and catalogue | No | None; the only capability is "read the constant", held universally |
| Grant, deny and revocation | No | Network policy at the host; removing a caller means removing its route to the port |
| Administrative or approval surface | No | The proxy's or orchestrator's own console |
| Grant expiry and review | No | The host's firewall or ingress review process |

Permission management for this service is therefore configuration management of the network and of the proxy, and it belongs to the party that owns those systems. Two properties make that delegation unusually clean: revocation takes effect on the next packet, because no cached permission exists in the process to outlive the network change; and there is no privilege set to review for excess, because every caller has the same one.

#### 6.4.4.3 Resource Authorization

Resource authorization is not implemented because there is no protected resource. The only thing the system serves is a compile-time constant — `'Hello, World!\n'`, 14 bytes, md5 `bea8252ff4e80f41719ea13cdf007273` — and it is public by design. No path, query parameter, header, body field or matrix parameter selects a different resource, so there is no object whose access could be checked.

| Resource-level control | Present | Observed behaviour |
|---|---|---|
| Path- or object-level authorization | No | `/`, `/api/v1/things`, `/does/not/exist/deeply` and `OPTIONS *` all returned `200` with the same body |
| Row- or field-level filtering | No | There is no dataset and no field; the response is a literal |
| Traversal and path-canonicalisation defence | Not needed | `/%00%2e%2e%2fetc%2fpasswd` returned the greeting; no filesystem path is ever dereferenced |
| Denial vocabulary | No | No `401`, `403` or `404` path exists; the only non-`200` responses are the runtime parser's `400` and `431`, which are protocol rejections, not policy decisions |

The absence of resource authorization is not a gap that can be closed incrementally: turning this service into one that serves per-caller resources would require reading the request, holding data, holding identity and holding policy — four things the program does not do and the recorded scope forbids adding (§1.3.2).

#### 6.4.4.4 Policy Enforcement Points

There is no policy enforcement point in the process, no policy decision point behind it and no policy information point to consult. The program evaluates no rule at any point in the request lifecycle: not at connection acceptance, not at parse time, not in the handler and not before the response is framed. The runtime's parser does reject malformed messages with `400` or `431`, but that is a protocol conformance check on bytes, not a decision about a principal, a resource or an action.

**Table 6.4-8 — Where each enforcement duty must be discharged**

| Enforcement duty | Enforcement point in this system | What the perimeter must do instead |
|---|---|---|
| Caller authentication | None | Authenticate at the proxy or gateway before forwarding to port 3000 (§6.4.3) |
| Authorization decision | None | Apply path, host or method rules at the proxy; the process has no rule to consult (§6.4.4) |
| Transport encryption | None | Terminate TLS at the proxy; the origin leg is plaintext HTTP (§6.4.5.4) |
| Quota and throttling | None | Limit per caller at the proxy, which alone can see a client identity (§6.3.2.4) |
| Request-shape rejection | The runtime parser only, for bytes it cannot parse | Enforce body-size, header and method policy at the proxy; `createServer` receives no options object |
| Audit of the decision | None | Record the decision in the proxy's access log (§6.4.4.5) |

Two design constraints follow. First, the effective enforcement point is the network ingress: because the listener accepts on the wildcard address, a bypass path around the proxy exists wherever a client can route directly to port 3000, so the perimeter rule must be exclusive rather than additive. Second, an enforcement point cannot delegate inward: a proxy may authenticate a caller, but the program cannot receive the result, so any decision that depends on identity has to be made and recorded at the point of enforcement (ADR-005, §6.3.4.3).

#### 6.4.4.5 Audit Logging

The system produces no audit trail. It writes exactly one line per process lifetime — `Server running at http://127.0.0.1:3000/`, 41 bytes, emitted once after a successful bind — and nothing per request, per caller or per outcome. After a full probe sequence covering credential-bearing requests, a traversal attempt, a TLS handshake attempt and both a loopback and a non-loopback call, the process's output was still that single banner. There is no log level, no timestamp format, no structured field, no correlation identifier, no log rotation and no log destination other than stdout.

| Audit element | Present | Where the record must come from instead |
|---|---|---|
| Request record (who, what, when, result) | No | The proxy's access log, which alone sees a caller identity and a status |
| Authentication and authorization decisions | No | The proxy or identity provider's own audit stream |
| Security event detection (probe sweeps, traversal attempts, credential stuffing) | No | The proxy, WAF or network sensor; the program cannot distinguish such a request from any other |
| Retention, tamper-evidence and review | No | The host's log pipeline, with the supervisor retaining stdout and stderr |

The one audit-adjacent capability the repository does offer is integrity evidence of the artefact rather than of the traffic: the process writes no file, holds one socket, and returns a byte-identical body across restarts, so the source hash and the response digest together prove that the instance being audited is the instance that was reviewed. Everything that must answer "who called this service, and were they allowed to" is recorded — or not — outside the repository, which is why §6.4.6 treats audit as a wholly perimeter-supplied control.


### 6.4.5 Data Protection



There is no data to protect. The system stores nothing, transmits nothing outbound and receives nothing it retains: the only payload is the compile-time constant in the handler, and the only inbound data — method, path, headers, cookies and body — is parsed by the runtime and discarded unread. For a data-protection review the system is empty by construction, and the control set that would normally attach to data classification, encryption at rest, key custody and masking has no subject here.

**Table 6.4-9 — Data inventory and classification**

| Data class | Present in system | Classification |
|---|---|---|
| Personal, financial, health or biometric data | None | Not applicable — no record of any kind is created, read or stored |
| Credentials, secrets, tokens or keys | None | Not applicable — a 60-term sweep of the file and of every historical blob returns zero matches for `password`, `secret`, `token`, `key` and `credential` |
| Business or tenant data | None | Not applicable — the response is a public literal with no owner |
| Operational metadata | Banner line only, on stdout | Public, non-sensitive; names `http://127.0.0.1:3000/` as text |

#### 6.4.5.1 Encryption Standards

No encryption is implemented or configured at any layer of the repository, in either direction. No cryptographic module is loaded — the only `require` names `http`, and the sweep returns zero matches for `crypto`, `cipher`, `encrypt`, `hash`, `bcrypt` and `argon` — so the program cannot encrypt, hash, sign or verify anything even if it had cause to.

| Encryption surface | Present | Evidence |
|---|---|---|
| Encryption in transit to the client | No | Plaintext HTTP/1.1 on TCP port 3000; `openssl s_client` reported `no peer certificate available` and a TLS `wrong version number` alert; `curl -k https://…:3000/` failed with error 35 |
| Encryption at rest | Not applicable and absent | Nothing is written: no file, no datastore, no cache, no log file |
| Cipher-suite or protocol-version policy | No | No TLS configuration exists in the repository, so no minimum version, suite list or renegotiation rule is stated |
| Hashing, signing or message authentication | No | No hash or signature is computed anywhere; response integrity rests on the constant itself |

Where transport encryption is required, it must be supplied by the perimeter, and the repository imposes no constraint on how: a proxy terminating TLS 1.2 or 1.3 in front of port 3000 gives the client an encrypted leg while the origin leg stays plaintext HTTP. Two consequences must be understood by whoever configures it. The encrypted segment ends at the proxy, so the link between proxy and process is unencrypted and must be protected by network placement on the same host or a trusted segment. And the process never sees a `Forwarded` or `X-Forwarded-Proto` header, so it cannot know whether its client arrived over TLS.

#### 6.4.5.2 Key Management

No key, certificate, certificate authority, trust store or key-custody mechanism exists in the repository, and no key material has ever been committed to it. There is no key generation, no derivation, no wrapping, no storage, no access policy, no rotation schedule, no revocation path, no HSM or KMS integration and no secret-injection mechanism at runtime — the program reads no environment variable, so it could not receive a key even if one were provisioned.

| Key-management element | Present | Where it must live |
|---|---|---|
| Symmetric or asymmetric key material | No | Not required by the program; the proxy's TLS keys belong to the perimeter |
| Server certificate and chain | No | The TLS-terminating proxy or ingress controller |
| Certificate lifetime and renewal | No | The perimeter's certificate automation; the repository has no hook to receive a renewed certificate |
| Signing-key custody, rotation and revocation | No | The identity provider or gateway that issues tokens |
| Trust-store configuration | No | The host's or proxy's trust configuration |

The key-management obligation this system creates is therefore procedural rather than programmatic: keep every key outside the repository, provision it to the perimeter, and renew it there. The repository's contribution is that the obligation is small — it holds no secret, so no leak from source, git history or a build artefact is possible, and an audit of the tree for key material is a single-file check that the project's own register records as passing.

#### 6.4.5.3 Data Masking Rules

No data masking rules exist, and no masking is needed: masking exists to hide sensitive fields in data that is displayed, logged or exported, and this system neither holds nor emits a field that could be sensitive. The response has no body structure beyond a fixed literal and no headers beyond `Date`, `Connection`, `Keep-Alive` and `Content-Length`, so there is no field to redact, truncate, tokenise or pseudonymise.

| Masking surface | Present | Rule that applies |
|---|---|---|
| Sensitive fields in the response | None | The body is the constant `Hello, World!` with a trailing newline; there is no field set |
| Request values echoed to the client | None | Nothing is reflected; a `<script>` header returned the same constant response |
| Log redaction | Not applicable | No request is logged, so no logged value needs masking |
| Token or key appearance in output | None | The banner is the only output and contains only a loopback URL |

The practical rule a consuming deployment should adopt is the inverse: any masking that becomes necessary indicates that data reached a component that should not hold it. For this service, the correct posture is to keep payload-bearing requests away from the port entirely — because the program discards bodies unread, any sensitive data sent to it is silently dropped rather than protected, and the perimeter is the only place a masking or minimisation rule can be applied.

#### 6.4.5.4 Secure Communication

All communication with this system is plaintext. The listener is created by `require('http').createServer(...)` and bound with `listen(3000)` and no host argument, so it accepts unencrypted HTTP/1.1 on the dual-stack wildcard address; there is no TLS record layer, no certificate exchange, no protocol downgrade protection and no security header of any kind in the response.

**Table 6.4-10 — Transport properties as observed**

| Property | Observed value | Security consequence |
|---|---|---|
| Bound address | Dual-stack wildcard (`/proc/net/tcp6` entry `0000…:0BB8`, state `0A`); a request to the host's non-loopback address returned `200` with 14 bytes | Reachable from any network that can route to the port; exposure control is entirely external |
| Protocol and encryption | HTTP/1.1 in cleartext; an HTTP/1.0 caller is also served | Request and response bytes are readable and modifiable by any party on the path |
| Security headers | None. No `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options` or `Access-Control-*` | No browser-side protections are asserted; a proxy must add them if they are required |
| Information disclosure headers | None. No `Server`, `X-Powered-By` or framework banner | Minimal fingerprinting surface; the response reveals only the runtime's framing |
| Startup banner accuracy | Prints `http://127.0.0.1:3000/` while the listener binds all interfaces | The banner can mislead an operator into believing the service is loopback-only, which is a genuine exposure risk to check at deployment |

The last row deserves emphasis as a security finding rather than a cosmetic one. An operator who reads `Server running at http://127.0.0.1:3000/` may reasonably conclude the service is unreachable from off-host, while the kernel socket table shows the wildcard bind and a non-loopback request is in fact answered. Any exposure review of a deployment must therefore verify reachability from a second host rather than trust the banner, and firewall or proxy placement must be configured before the first start rather than after.

#### 6.4.5.5 Compliance Controls

No compliance control framework is implemented, documented or evidenced in the repository. There is no access-control policy document, no data-handling policy, no retention schedule, no change-management record, no security-testing regime and no control-to-evidence mapping. The project's own documentation records the position directly: it states that no secret, input surface or injection sink was introduced, that no external service or credential is involved, and that there is no repository permission beyond read access.

| Control family | Status in repository | Where evidence must come from |
|---|---|---|
| Access control to the system | Absent — no authentication or authorization (§6.4.3, §6.4.4) | Host firewall, proxy rules and the identity provider's records |
| Data confidentiality and retention | Not applicable — no data is stored or transmitted outbound | Not applicable; the perimeter's data-handling policy covers anything it captures |
| Logging, monitoring and audit | Absent — one banner line, no request trail (§6.4.4.5) | Proxy access logs and the supervisor's stdout/stderr retention |
| Change management and code integrity | Minimal — `node --check` is the only gate; the git commit is the only version identifier | The consuming organisation's pipeline and review process |
| Supply-chain integrity | Strong, by absence — zero third-party dependencies, one runtime-provided module | The host's runtime provenance and image-build controls |

Read together, these rows mean that a compliance attestation for a service built on this repository must attest to the hosting environment and the perimeter, not to the code. The code contributes one genuinely attestable property — a single, dependency-free, secret-free file whose response is byte-identical across restarts — and nothing else. Where a regulator or customer requires control evidence for confidentiality, access or audit, that evidence cannot originate here (§6.4.7).


### 6.4.6 Security Control Matrix



The matrix below is the consolidated security position of the system. It has a deliberate shape: no control is recorded as partially implemented, because no control is implemented at all. Each row is either satisfied by absence — the surface the control would protect was never built — or absent and delegated to a named party outside the repository. The status vocabulary is therefore three-valued, and it is used strictly.

**Table 6.4-11 — Security control matrix**

| Control | Control area | Status in repository | Supplied by |
|---|---|---|---|
| SC-01 Caller authentication | Authentication | Absent — no credential is read or verified | Proxy or gateway (§6.4.3) |
| SC-02 Multi-factor authentication | Authentication | Absent — no first factor exists | Identity provider at the perimeter (§6.4.3.2) |
| SC-03 Session management | Authentication | Not applicable — no session, no cookie, no server-side state | Not applicable (§6.4.3.3) |
| SC-04 Token issuance and validation | Authentication | Absent — no token is minted, read or verified | Identity provider; tokens are not consumed inward (§6.4.3.4) |
| SC-05 Password and credential policy | Authentication | Not applicable — no credential store exists | Identity provider, if password login is used (§6.4.3.5) |
| SC-06 Role-based access control | Authorization | Absent — no role, no principal, no policy document | Proxy rules on path, host or method (§6.4.4.1) |
| SC-07 Permission management and revocation | Authorization | Absent — nothing to grant or revoke | Network and ingress configuration (§6.4.4.2) |
| SC-08 Resource authorization | Authorization | Not applicable — the only resource is a public constant | Not applicable; the payload is public by design (§6.4.4.3) |
| SC-09 Policy enforcement point | Authorization | Absent — no rule is evaluated anywhere in the process | Network ingress and proxy (§6.4.4.4) |
| SC-10 Audit logging | Authorization | Absent — one banner line per process lifetime, no request trail | Proxy access log plus supervisor retention (§6.4.4.5) |
| SC-11 Encryption in transit | Data protection | Absent — plaintext HTTP/1.1 on port 3000 | TLS-terminating proxy or ingress (§6.4.5.1) |
| SC-12 Encryption at rest | Data protection | Not applicable — nothing is written or stored | Not applicable (§6.4.5.1) |
| SC-13 Key and certificate management | Data protection | Absent — no key material in the tree or in history | Perimeter certificate automation and PKI (§6.4.5.2) |
| SC-14 Data masking and minimisation | Data protection | Not applicable — no sensitive field is held or emitted | Perimeter policy for anything it captures (§6.4.5.3) |
| SC-15 Security response headers | Data protection | Absent — no HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options` or CORS header | Proxy response transformation (§5.4.4) |
| SC-16 Input validation and injection defence | Application security | Satisfied by absence — the request is never dereferenced, so there is no sink | Not applicable; no input reaches application logic |
| SC-17 Dependency and supply-chain control | Application security | Satisfied by absence — zero third-party packages; only the built-in `http` module | Host image and runtime provenance (§6.4.2) |
| SC-18 Secret management | Application security | Satisfied by absence — no secret exists in the tree, in history or in the process environment | Host secret store for perimeter credentials only |
| SC-19 Exposure and network placement control | Infrastructure | Absent — the listener binds the dual-stack wildcard address | Firewall, private network, security group or proxy-only ingress (§5.3.6) |
| SC-20 Rate limiting and abuse defence | Infrastructure | Absent — no counter, quota or rejection path | Proxy, WAF or network policy (§6.3.2.4) |
| SC-21 Runtime patch currency | Infrastructure | Absent — no runtime version is pinned in the tree | Host image and platform patching (§6.4.2) |
| SC-22 Integrity verification of the artefact | Operations | Available — source hash plus byte-identical response across restarts (md5 `bea8252ff4e80f41719ea13cdf007273`) | Operator-run assertion; no automated gate exists |

**Table 6.4-12 — Threat exposure matrix**

| Threat | Mechanism in this system | Residual exposure |
|---|---|---|
| Credential theft, replay or stuffing | No credential is accepted or stored, so there is nothing to steal from the process | Shifts entirely to the perimeter's authentication; the process cannot detect an attempt |
| Unauthorized read of the payload | Reachability is authorization: any client that can route to port 3000 receives the greeting | Accepted — the payload is a public constant with no data behind it (project-guide risk register) |
| Eavesdropping or modification on the wire | Plaintext HTTP with no integrity protection | High on any untrusted path; removable only by terminating TLS at the perimeter |
| Injection — SQL, command, template, header, log | No parser, no interpreter, no sink and no log to inject into; `req` is never read | Not reachable in-process |
| Path traversal or arbitrary file read | No filesystem path is dereferenced; the traversal probe returned the greeting | Not reachable in-process |
| Remote code execution via a dependency | No third-party dependency exists; the only module ships with the runtime | Limited to runtime vulnerabilities, which the host must patch (§6.4.2) |
| Session hijacking, fixation or CSRF | No session, no cookie and no authenticated action to forge | Not applicable |
| Privilege escalation | One permission exists and every caller holds it | Not applicable in-process; the real risk is a proxy bypass path around the perimeter |
| Data exfiltration | No data is held and no outbound call is made | Not reachable — the process holds one listening socket and no egress |
| Denial of service or resource exhaustion | No limiter; request bodies are discarded unread and the response is 14 bytes | Bounded in cost per request, unbounded in volume; must be limited at the perimeter |
| Repudiation of a request | No request record exists anywhere in the process | Fully exposed; only the proxy's access log can attribute traffic |

Two readings of the matrix are worth carrying into a deployment review. First, the controls that are truly satisfied — SC-16, SC-17, SC-18 — are satisfied by the handler's shape and by the absence of dependencies, which means they are lost the moment the program begins to read input or a package is added; they are properties to preserve in review, not controls to rely on indefinitely. Second, every absent control in Table 6.4-11 maps to one of two external owners, the network placement of the host or the fronting proxy, so a deployment review that cannot name those two configurations cannot claim any of the missing controls at all.


### 6.4.7 Compliance Requirements



The repository discharges no regulatory or contractual compliance obligation, and it also creates almost none. It holds no personal, financial, health or credential data, stores nothing, transmits nothing outbound and ships no third-party component, so the obligations that normally attach to a software component — data-subject rights, retention limits, cardholder-data scope, licence attribution, vulnerability disclosure for a package — have no subject in this tree. What remains is a short list of obligations that attach to how the single process is hosted, and those must be evidenced by the hosting environment.

**Table 6.4-13 — Framework applicability**

| Framework or obligation | Applicability | Basis | Required action |
|---|---|---|---|
| PCI DSS | Not applicable to the repository | No cardholder data is received, processed or stored; the constant greeting is not a cardholder-data environment | If a proxy logs or buffers payment traffic, scope belongs to that proxy, not here |
| GDPR, UK GDPR, CCPA/CPRA | Not applicable to the repository | No personal data is collected, stored or emitted; the program does not read a client identifier | Treat the perimeter's access log — which will contain client IPs — as the only personal data in the solution, and govern it there |
| HIPAA | Not applicable | No protected health information exists or can be stored | Not applicable |
| SOX / IT general controls | Inherited by the deployment | Change management and access control apply to the hosting platform, not to this artefact | Apply the organisation's change and access controls to the repository and the host |
| ISO/IEC 27001, SOC 2 | Host-scoped | The repository is one file with no controls to audit; the controls live in the perimeter, the host and the pipeline | Include the host and proxy in the audit scope and exclude the application's internals |
| CIS Benchmarks / OS and runtime hardening | Host-scoped | The only dependency is the Node.js runtime, which the repository does not pin | Harden and patch the host image; state the runtime version there, since the tree states none |
| Supply-chain assurance (for example NIST SSDF) | Strongly met | Zero third-party dependencies, no manifest, no lockfile, no install step, one runtime-provided module | Record the runtime's provenance and the source commit as the supply-chain evidence |
| Open-source licence attribution | Not applicable | No third-party component is distributed, so no licence notice is required | None |

**Table 6.4-14 — Evidence available for an audit**

| Evidence | Available in repository | Where to obtain it instead |
|---|---|---|
| Proof of what is deployed | Yes — the git commit and the file hash; the response body md5 `bea8252ff4e80f41719ea13cdf007273` is byte-identical across restarts | Repository history plus an operator-run response assertion |
| Proof of no secret in source | Yes — the 60-term sweep of `helloworld.js` and of every historical blob returns zero matches for credential terms | Repeatable as a one-file check in any pipeline |
| Access-control evidence | No | Firewall rule, security-group and proxy policy exports; identity-provider logs |
| Audit trail of requests | No | Proxy access log and the supervisor's retained stdout and stderr |
| Transport-encryption evidence | No | Proxy TLS configuration and certificate inventory |
| Runtime patch and vulnerability evidence | No | Host image manifest and patch records |

Three requirements are worth stating explicitly because they are the ones a reviewer will ask for and none of them can be met from inside the program.

- **Exposure must be verified from outside the host.** The startup banner names `http://127.0.0.1:3000/` while the listener binds the dual-stack wildcard address (`/proc/net/tcp6` entry `0000…:0BB8`, state `0A`), so an internal reading of the banner is not evidence of confinement. A reachability test from a second host is.
- **Attribution must be recorded at the perimeter.** With no request log in the process, a claim that a given caller accessed the service can only be supported by the proxy's access log or the network sensor, retained under the organisation's retention policy.
- **The compliance narrative must describe an absence honestly.** A reader of this specification should conclude that the system's compliance posture is thin, deliberate and portable: thin because no control exists in-process, deliberate because ADR-005 chose perimeter ownership, and portable because the whole artefact is one secret-free file that a compliant platform can host without inheriting a liability from it.


### 6.4.8 Required Diagrams



Three diagrams are required for this section, and each is drawn to show what actually happens rather than a design that does not exist. Read together they make three points: the authentication step is a property of the perimeter and not of the process; authorization is the network path itself; and the process holds no zone worth attacking beyond availability. All three parse and render successfully under mermaid-cli 12.2.0.

#### 6.4.8.1 Diagram 6.4-1 — Authentication Flow

```mermaid
flowchart TD
    C(["Client - browser, script, probe or scanner"]) --> Reach{"Route to TCP port 3000 exists?"}
    Reach -->|"no"| NoRoute["Connection refused at the caller<br/>no response, no log, no trace"]
    Reach -->|"yes"| Perim{"Perimeter proxy in front of the port?"}
    Perim -->|"absent - repository default"| Sock["Listener accepts<br/>dual-stack wildcard port 3000"]
    Perim -->|"present"| Auth{"Proxy authenticates the caller?<br/>token, MFA, mTLS, password"}
    Auth -->|"rejects"| Deny["Proxy returns its own 401 or 403<br/>request never reaches the socket"]
    Auth -->|"admits"| Sock
    Sock --> Parser["Runtime HTTP parser<br/>request line, headers and body discarded"]
    Parser --> Handler["Inline listener<br/>req never dereferenced"]
    Handler --> Resp["200 OK with Date, Connection,<br/>Keep-Alive and Content-Length 14"]
    Resp --> C
    NoAuth{"No credential check, no session,<br/>no token validation, no MFA in the process"}
    Handler ~~~ NoAuth
```

What it establishes:

- Authentication has two possible branches and only one of them exists in the repository. The right-hand path through `Perim` and `Auth` is entirely perimeter-supplied; the default path goes from network reachability straight to the socket, which is why a credential-bearing request and an anonymous one produce the same result (§6.4.3, Table 6.4-6).
- Every rejection in the diagram occurs before the handler, either at the network (`NoRoute`) or at the proxy (`Deny`). The process itself has no rejecting branch, so it cannot construct a `401` and cannot participate in an authentication decision (§6.4.4.4).
- The credentials named in the `Auth` node — token, MFA, mTLS, password — are all verified against the caller by a component that can see the caller. None of them survives the hop into the process, because the parser discards the headers that would carry them (§6.4.3.1).
- The absorbed assertion `NoAuth` is drawn detached rather than as a stage, because no point in the pipeline could host it: `req` is never dereferenced, so there is no place to insert a check (§6.4.3).

#### 6.4.8.2 Diagram 6.4-2 — Authorization Flow

```mermaid
flowchart TD
    Req(["Any request arriving on port 3000"]) --> Reach{"Can the client route to the port?"}
    Reach -->|"no"| Blocked["Blocked by firewall, security group,<br/>private network or missing route"]
    Reach -->|"yes"| Eval{"Identity, role, scope, path or method evaluated?"}
    Eval -->|"never - nothing in the request is read"| Grant["Granted - the constant greeting"]
    Eval -->|"only at the proxy, outside the process"| ProxyDec{"Proxy policy allows this caller and path?"}
    ProxyDec -->|"no"| Denied["Proxy denial with its own status code"]
    ProxyDec -->|"yes"| Grant
    Grant --> Same["One permission, held by every caller"]
    Same --> Out(["200 OK with 14 bytes, identically"])
    Blocked --> Owner["Revocation is a network or proxy change,<br/>owned outside the repository"]
    NoPolicy{"No RBAC, no permission model,<br/>no policy decision point, no 403 vocabulary"}
    Eval ~~~ NoPolicy
```

What it establishes:

- The authorization decision has exactly one variable that the system controls, and it is reachability. `Reach` is the only branch whose outcome the deployment determines in-process terms — a firewall rule, a security group, a private route or a proxy-only ingress (§6.4.4).
- The `Eval` node has no yes-branch inside the process. Every caller that gets past `Reach` receives `Grant`, so the effective permission is universal and identical: no role, scope or path can differentiate two callers (§6.4.4.1, Table 6.4-7).
- Denial exists only where an enforcement point exists — `Blocked` at the network and `Denied` at the proxy. The process has no denial vocabulary at all: its two non-application outcomes are the runtime's `400` and `431`, which are protocol rejections rather than policy decisions (§6.4.4.3).
- `Owner` states where revocation lives. Removing a caller is a network or proxy change that takes effect on the next packet, because no permission is cached in the process to outlive it (§6.4.4.2).

#### 6.4.8.3 Diagram 6.4-3 — Security Zone Diagram

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted zone - any network that can route to the port"]
        U1["Browser or end user"]
        U2["Script or automated client"]
        U3["Scanner, probe or abusive client"]
    end
    subgraph Perimeter["Perimeter zone - supplied by the host, absent from the repository"]
        FW["Firewall, security group or<br/>private network boundary"]
        PX["TLS-terminating proxy or gateway<br/>authentication, quota, access log, headers"]
    end
    subgraph ProcessZone["Host zone - one Node process, the whole artefact"]
        Sock["Listening socket<br/>dual-stack wildcard TCP 3000"]
        Handler["Inline listener<br/>constant response, req never read"]
    end
    subgraph EmptyZone["No-data zone - nothing exists to protect"]
        N1{"No datastore, no file write,<br/>no session, no key, no secret"}
    end
    U1 --> FW
    U2 --> FW
    U3 --> FW
    FW --> PX
    PX -->|"plaintext HTTP to port 3000"| Sock
    Sock --> Handler
    Handler --> N1
    Bypass["Bypass path when no perimeter exists -<br/>direct plaintext access to the greeting"] -.-> Sock
    U3 -.-> Bypass
```

What it establishes:

- Only one of the four zones exists in the repository. `ProcessZone` is the artefact in full — a socket and an inline handler — while `Untrusted` and `Perimeter` belong to the deployment and `EmptyZone` records that the trust boundary the process protects encloses nothing (§6.4.1, §6.4.5).
- The perimeter holds every security function the process lacks: encryption, caller identity, quota, response headers and the access log that supplies the only audit trail available (§6.4.4.5, SC-09 to SC-15 in Table 6.4-11).
- The `Bypass` edge is the diagram's most important warning. Because the listener binds the dual-stack wildcard address, a client that can route directly to port 3000 reaches the greeting without crossing the perimeter, so a proxy-only design is only valid when the network rule makes the proxy the exclusive path (§6.4.5.4, SC-19).
- Traffic crosses from `Perimeter` to `ProcessZone` in cleartext. The encrypted segment ends at the proxy, so the last hop requires co-location or a trusted segment, and the process cannot tell whether its caller arrived over TLS (§6.4.5.1).


### 6.4.9 References



- `helloworld.js` — the entire system and the source of every security claim in this section: the single `require('http')`, the inline listener `(req, res) => res.end('Hello, World!\n')` whose `req` parameter is never dereferenced, `listen(3000)` with no host argument, and the one `console.log` readiness line that names `http://127.0.0.1:3000/`. Establishes the absence of TLS, authentication, authorization, sessions, tokens, credentials, security headers, logging and any filesystem or network egress path.
- `""` (repository root) — established that the working tree holds exactly one file, `helloworld.js`, with no manifest, lockfile, configuration directory, test, CI definition or infrastructure descriptor. Basis for the zero-third-party-dependency and no-secret findings in §6.4.2 and for SC-17 and SC-18 in Table 6.4-11.
- `README.md` (present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, absent from the current tree) — five lines recording `Install: none — the project has no dependencies and no package manifest` and `Run: node helloworld.js`. Confirms that no dependency, prerequisite, credential or security instruction is published to consumers.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (on the two documentation branches) — the project's own security statements quoted in §6.4.1, §6.4.2 and §6.4.5: the accepted risk row "The server has no authentication, no TLS and binds all interfaces on port 3000, so any client that can reach the port reads the greeting" (Security, Low, Certain, "Open — accepted"); the mitigation "Restrict network exposure at the host or a fronting proxy"; the compliance-matrix row "Security baseline — No secret, input surface or injection sink introduced ✅ Pass"; "No access issues identified: no credentials, no external service, no repository permission beyond read access"; and "no secret or credential is referenced anywhere in the tree".
- Git history across all refs (`git log --all --name-only`, `git ls-tree -r` on `main`, `jr_br_22dec`, `origin/main`, `origin/jr_br-16nov_1`, `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`) — established the complete set of paths ever committed: `helloworld.js`, `README.md` and the single project-guide document. Confirms no key material, certificate, policy document, gateway configuration or security artefact has ever existed on any branch.
- [local] Keyword sweep of the tracked file and of every blob in `git rev-list --all` — a case-insensitive search for 60 security terms (`tls`, `https`, `createServer`, `cert`, `key`, `jwt`, `oauth`, `oidc`, `saml`, `bearer`, `apikey`, `api_key`, `authorization`, `authenticat`, `cookie`, `session`, `password`, `secret`, `encrypt`, `decrypt`, `hash`, `bcrypt`, `argon`, `crypto`, `cipher`, `helmet`, `cors`, `csrf`, `csp`, `hsts`, `x-frame`, `x-content-type`, `strict-transport`, `content-security`, `access-control`, `rate limit`, `throttl`, `audit`, `log`, `mask`, `scrub`, `process.env`, `eval`, `exec`, `spawn`, `child_process`, `writeFile`, `readFile`, `connect`, `GET`, `POST`, `url`, `parse`, `header`, `req.`, `res.setHeader`, `setCookie` and others) returned only `createServer` (1) and `log` (1, from `console.log`) in `helloworld.js`, and `req\.` matched zero times. The two historical `helloworld.js` blobs carry the same single match each; `README.md` carries none; the project guide carries five, all of them its own risk and compliance statements.
- [local] Runtime probes on Node v22.23.5, the server started as `node helloworld.js` from a scratch copy of the file (source md5 `ddf4264bd5f8b46589268ae3da9aa9bc`) — the observations underpinning §6.4.3 to §6.4.8: the exact header set `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` and the absence of `Set-Cookie`, `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Access-Control-*`, `Server` and `X-Powered-By`; `200` with 14 bytes for `Authorization: Bearer faketoken`, `curl -u admin:wrongpass`, `X-Forwarded-User: root`, `X-Remote-User: admin`, `Cookie: session=abc123`, `X-API-Key: k`, a POST with `Content-Type: application/json`, `TRACE`, `/%00%2e%2e%2fetc%2fpasswd` and a `<script>` header; the body md5 `bea8252ff4e80f41719ea13cdf007273`; `curl -k https://127.0.0.1:3000/` failing with OpenSSL error 35 "wrong version number"; `openssl s_client -connect 127.0.0.1:3000` reporting `no peer certificate available`; the dual-stack wildcard bind visible as `/proc/net/tcp6` entry `0000…:0BB8` in state `0A`; a request to the host's non-loopback address returning status 200 with 14 bytes; the process output still holding only the 41-byte banner after the whole probe sequence; `/proc/<pid>/fd` holding one `socket:[…]` plus stdio and runtime pipes; and `grep -i 'secret|key|token|pass|cred' /proc/<pid>/environ` returning no matches.
- [local] Mermaid validation with mermaid-cli 12.2.0 (`mmdc`) — each of the three diagrams in §6.4.8 was parsed and rendered to SVG successfully (255,839 / 296,296 / 209,606 bytes), confirming the authentication-flow, authorization-flow and security-zone diagrams are syntactically valid and renderable.
- Cross-references within this specification, not evidence files: §1.3.2 for the recorded scope that forbids adding TLS, authentication, authorisation, rate limiting, logging or any manifest; §5.3.6 for ADR-005, perimeter-owned security; §5.4.2 for the logging and tracing posture; §5.4.4 for the authentication and authorization gap table; §5.4.6 for the exposure-incident recovery row; §6.3.2.4 for rate limiting; §6.3.4.3 for the gateway duties.
- No external or web sources were consulted. Every statement in this section derives from the repository, from the documentation on its branches, or from direct observation of the running process.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Detailed Monitoring Architecture is not applicable for this system.**

Simple_JS_2 is one 142-byte Node.js statement in `helloworld.js`. It emits one fixed 41-byte line on stdout when the port binds, then answers every request with a 14-byte constant. There is no metric to publish, no request to log, no span to propagate and no threshold to evaluate inside the process, and the repository holds no scrape configuration, alert rule or dashboard definition in any commit. The determination rests on the evidence below rather than on the size of the system.

| Concern this section must document | Verdict | Evidence |
|---|---|---|
| Metrics collection | Absent | Keyword scan of `helloworld.js` returns 0 for `metrics`, `prometheus`, `statsd`, `datadog`, `newrelic`; no counter, gauge or histogram exists, and `req` is never read so nothing per-request could be counted |
| Log aggregation | Absent in the program, host-owned in deployment | One `console.log` call is the only write: 41 bytes per process start, no timestamp, no level, no request log; measured stdout size 41 bytes before and after 100 and after 200 requests |
| Distributed tracing | Absent | Single-hop exchange; 0 occurrences of `trace`, `otel`, `opentelemetry`; no trace identifier is generated, and because no header is ever read, a propagated `traceparent` is ignored |
| Alert management | Absent | No alert client, webhook, threshold or notification target in any commit; probes of `/metrics` return the greeting, not a metric surface |
| Dashboard design | Absent | No dashboard, scrape configuration, or observability manifest exists in the working tree or in any commit ever made to the repository |

**The practices that stand in place of that architecture.** Observability in this system is black-box and external, built on the four signals recorded in §5.4.1 and expanded in the sub-sections that follow:

1. **A readiness gate on stdout.** A supervisor captures stdout and treats the presence of `Server running at http://127.0.0.1:3000/` within a start grace window as the only positive readiness signal the program produces. Start-to-banner measured 26–28 ms across three runs, so a 1-second window leaves roughly a 35× margin.
2. **A black-box HTTP probe that asserts the body, not the status.** `status = 200` alone proves nothing, because `/health`, `/ready`, `/metrics` and a deep nonexistent path all return `200` with the same bytes. The probe must assert 14 bytes, optionally against body md5 `bea8252ff4e80f41719ea13cdf007273`.
3. **Exit-status monitoring.** `1` means the bind failed and the port is owned by another process; `143` and `130` mean signal termination; `0` never occurs.
4. **A TCP connect check on port 3000.** The cheapest liveness signal, and the only one that does not depend on the handler's response content.
5. **Host-level accounting.** RSS, thread count, file descriptors and CPU are readable from the process by any host collector: 7 threads, 22 descriptors and 57.4 MB RSS were observed on an idle instance.
6. **Edge access logs.** Every request-level fact — rate, method, path, status, duration, client address — exists only in a proxy or load balancer in front of port 3000, because the program inspects none of it (§5.4.2).

**Why the absences are decisions rather than gaps.** The recorded scope forbids adding a manifest, dependency, configuration file or observability library, and forbids changing the program (§1.3.2, ADR-001 in §5.3.1); the project's own risk register names request logging and a metrics surface as work that would harden the server and sits outside the agreed scope. No telemetry vendor is integrated — monitoring, APM, error-tracking and tracing are all recorded as absent services in §3.4.1 — so any monitoring in a real deployment is supplied by the host and by the platform in front of it, never by the repository.

**Scope of the rest of this section.** The sub-sections below therefore do not describe an architecture that exists in the code. They document, for each area the specification requires, what the system can actually be observed to do, which signals a monitoring tier can therefore collect, and where each missing mechanism must be supplied. §5.4.1 records the signal inventory; this section turns it into an operating model with metric definitions, thresholds, runbooks and escalation.


### 6.5.2 Monitoring Infrastructure

No monitoring infrastructure is deployed by the repository, and none could be started by it: the program opens no outbound connection, so it cannot push to a collector, and it exposes no route that a collector could pull. What follows documents, for each infrastructure concern, the channel that exists in its place and the collection arrangement a deployment must add. The monitoring architecture is drawn in §6.5.5.1.

#### 6.5.2.1 Metrics Collection

The program collects and publishes no metric. It contains no counter, gauge, histogram or timer, imports no metrics client, and never inspects the request it answers, so the raw material of every application metric — request count, status, path, duration — is discarded by the runtime before the handler is reached. A request to `/metrics` returned `HTTP/1.1 200 OK`, four headers and the 14-byte greeting, identical to `/`, so a scraper configured against this service would record a successful scrape of an empty body rather than a metric set.

| Metric class | Collectable from this system | Collection channel |
|---|---|---|
| Process and port liveness | Yes | External HTTP probe or TCP connect to port 3000 |
| Request rate, method, path, status | Only at the edge | Proxy or load-balancer access log |
| Latency, throughput, concurrency | Only at the edge | Proxy request timings; the program measures nothing |
| Response correctness | Yes, black-box | Probe body length (14 bytes) and body md5 `bea8252ff4e80f41719ea13cdf007273` |
| Resource usage (RSS, CPU, fds, threads) | Yes | Host collector reading the process, for example `/proc/<pid>` |
| Application counters, custom metrics | No | Nothing exists to export them |

The direction of collection is therefore forced: pull or probe only, from outside. A push-based agent would have to be installed beside the process rather than by it, and any metric carrying a request dimension must be derived at the edge where the request is still visible.

#### 6.5.2.2 Log Aggregation

The program writes one log line per process lifetime plus one failure trace on stderr. Both are unformatted text, and both are the supervisor's to aggregate.

| Channel | Volume measured | Content | Aggregation requirement |
|---|---|---|---|
| stdout | 41 bytes, once per start | `Server running at http://127.0.0.1:3000/` plus LF | Capture, timestamp on arrival, tag with host and process identity |
| stderr | 0 bytes on success; 26 lines / 1043 bytes on a failed bind | Unhandled `EADDRINUSE` trace, Node version, absolute path to the script | Capture, classify as a start failure, retain for the incident record |
| Request log | Never produced | Nothing — `req` is never dereferenced | Must come from the proxy access log |
| Application log file | Never written | Nothing | Not applicable; the process writes nothing to disk |

Three properties shape the aggregation design. **Volume is constant.** stdout measured 41 bytes before load, after 100 sequential requests and after 200 requests, so log volume carries no traffic information and retention cost is negligible — the line is an event, not a stream. **There are no timestamps or levels.** The single line is byte-identical on every successful start (md5 `8cad1f3a77460d577f65785ef8e9b61e` in two consecutive runs), so the aggregator must stamp arrival time and must distinguish events by process identity rather than by content. **The failure trace is the only diagnostic text the system ever produces**, and it contains an absolute host filesystem path and the runtime version, which is both the most useful field in an incident and the only information-disclosure surface in the system (§3.4.3).

#### 6.5.2.3 Distributed Tracing

There is no distributed tracing, and no span can originate inside the process. The system has a single hop — client to port 3000 — with no downstream call, no queue, no database and no peer service (§6.1.2.2), so there is no call graph to trace. The tracing gap that remains is correlation: the program reads no header, so a `traceparent` or correlation identifier propagated by an ingress is neither echoed nor logged, and a request cannot be tied to a log line or a response body.

| Tracing element | Present | Consequence |
|---|---|---|
| Trace identifier generation | No | Requests are indistinguishable in any record the program produces |
| Context propagation (headers) | No — headers are never read | An ingress-supplied trace context stops at the socket |
| Span emission or OTLP export | No exporter, no SDK, no agent | No trace data exists to ship |
| Edge-generated spans | Available externally | The only feasible tracing layer: the proxy spans the request and records duration itself |

A deployment that needs trace-level visibility must create the span entirely in the proxy or gateway in front of port 3000, and must accept that the span has no child — the process contributes no measurable internal segment because it performs one constant write.

#### 6.5.2.4 Alert Management

No alert is defined, evaluated or sent by the system. There is no threshold constant, no notification client, no webhook URL and no alerting configuration in any commit, so alert management is entirely a function of the monitoring tier a consumer deploys. What the system offers that tier is a small, fully characterised set of detectable conditions: the presence of the banner, the exit status, the reachability of the port and the exact bytes of the response.

| Condition | Detection mechanism | Meaning | Default severity |
|---|---|---|---|
| Readiness banner absent within grace window | Supervisor stdout capture | The process did not bind; stdout is empty and a trace is on stderr | Critical |
| Exit status `1` | Supervisor | Port 3000 was already owned; the second instance terminated | Critical |
| TCP connect to port 3000 fails | TCP check or HTTP probe | Nothing is listening: the process is stopped or the host is down | Critical |
| Response not `200` or not 14 bytes | HTTP probe with body assertion | A different service answers the port, or the source has been edited | Critical |
| Response `200` with 14 bytes | HTTP probe | Serving — the only positive state, and the only state the program can be in while alive | None |
| RSS, fd or CPU beyond a host baseline | Host collector | Capacity margin or descriptor accumulation, not an application fault | Warning |

Two structural limits govern alert design. Every condition above is detected **outside** the process, so a dead host produces silence rather than an alert, and absence-of-signal must be treated as failure rather than as health. And no condition can be raised for application error rate, because no `5xx` path is reachable — the handler performs one non-fallible write (§6.1.4.1). Deduplication, grouping, silencing and inhibition all belong to the monitoring platform; nothing in the repository participates.

#### 6.5.2.5 Dashboard Design

No dashboard exists in the repository. A dashboard for this service must be assembled from four independent sources, because no single one of them sees both availability and traffic: the supervisor (start events and exit status), the probe (availability and correctness), the host collector (resources) and the proxy (all request-level facts). The layout, with its panels grouped by the question a responder asks, is drawn in §6.5.5.3.

| Panel group | Panels | Data source | What it answers |
|---|---|---|---|
| Availability | Probe success ratio, time since last banner, restart count | Probe and supervisor | Is an instance serving now, and how often has that changed? |
| Traffic and correctness | Requests per second, edge latency p50/p95/p99, response-body size distribution | Proxy and probe | Is traffic being served, how fast, and with the expected 14 bytes? |
| Capacity | RSS, open file descriptors, thread count, CPU | Host collector | Is the instance approaching a host limit? |
| Change context | Restart and deploy annotations, open incidents, log-volume check | Supervisor and incident log | What changed before the symptom, and is the expected 41 bytes per start present? |


### 6.5.3 Observability Patterns

The observability patterns available to this system are all black-box patterns. Each one below is stated with the signal it uses, the measured baseline that makes it usable as a threshold, and the limit on what it can prove.

#### 6.5.3.1 Health Checks

The service has no health endpoint and cannot acquire one without a source change: every path is answered by the same handler, which never reads the URL. Probes against five distinct paths and two methods returned identical results, which is the single most important fact for configuring a health check against this service.

| Probe | Status observed | Body bytes | Informational value |
|---|---|---|---|
| `GET /` | `200` | 14 | Proves the port answers and the handler ran |
| `GET /health`, `GET /healthz`, `GET /ready` | `200` | 14 | None beyond `GET /` — indistinguishable from any other path |
| `GET /metrics` | `200` | 14 | None — a scrape would record an empty metric set over a `200` |
| `GET /does/not/exist/deeply` | `200` | 14 | None — no path is special |
| `POST /` with a body | `200` | 14 | No method is special; the body is never read |
| `HEAD /` | `200` | 0 (suppressed by HTTP) | Headers prove the process is serving without transferring the body |

The two health concepts must therefore be defined explicitly, because the wire contract does not distinguish them:

- **Liveness** — a TCP connect to port 3000 succeeds, or a probe receives any response at all. Cheap, and sufficient to distinguish a running process from a stopped one.
- **Readiness** — the 41-byte banner has appeared on stdout since the process started. This is the only positive readiness signal the program emits, and it is a push event rather than a polled endpoint (§5.2.4). Start-to-banner measured 26–28 ms, so the gate must tolerate at least that delay.
- **Correctness** — the probe receives status `200` *and* a 14-byte body, ideally matched against md5 `bea8252ff4e80f41719ea13cdf007273`. This is the only assertion that detects a different service answering the port or an edit to the greeting literal.

The anti-pattern to avoid is a status-only check: it passes against `/health` on a service that has no health route, against a misconfigured proxy that answers everything with `200`, and against a rewritten handler.

#### 6.5.3.2 Performance Metrics

The program measures nothing about itself, so every performance metric is measured at the client or the proxy and includes connection setup and network time. The baselines below were measured on Node v22.23.5 over loopback and are recorded so that a deployment can set thresholds with a known starting point; §5.4.5 records the complementary figures from the project's own validation runs.

| Metric | Measured baseline | Measurement method |
|---|---|---|
| Start to ready | 28 ms, 26 ms, 27 ms in three runs | Spawn to the appearance of the banner on stdout |
| Edge latency, 200 sequential requests | p50 0.4 ms, p95 0.5 ms, p99 0.8 ms, max 3.6 ms | Client-reported total request time per call |
| Concurrency behaviour | 50 concurrent requests, all `200`, 38 ms wall | 50 parallel clients against one instance |
| Response size | Exactly 14 bytes, every request | Content-Length plus body byte count |
| Handler cost inside the process | Not measurable | No timing instrumentation exists; the only handler operation is one `res.end` |

Because the handler performs no computation, no I/O and no allocation beyond writing a constant, application time does not appear in these figures: latency is dominated by TCP setup, runtime framing and the client itself. A latency threshold for this service is therefore a statement about the network path and the edge, not about the program, and a regression in latency is far more likely to indicate host saturation or a proxy fault than a code change.

#### 6.5.3.3 Business Metrics

The business transaction is "a client receives the greeting". The program cannot count it: with no request log, no counter and no read of the request, the only record of a served request is the client's own observation or the proxy's access log. Business metrics for this system are correspondingly few, and their collection point is the edge.

| Candidate business metric | Available from the program | Where it must be obtained |
|---|---|---|
| Requests served per interval | No — volume invisible from inside | Proxy access log or probe count |
| Distinct consumers or clients | No — client address never read | Proxy log fields |
| Response correctness rate | Only black-box | Probe comparing body length and md5 |
| Service availability for the greeting | Only black-box | Probe success ratio |
| Payload or greeting version served | Indirectly | Body md5 of the response, which changes if the literal changes |

The one business-level signal the program does carry is the exactness of the payload. Because the greeting is a compile-time constant, any deviation in the 14 bytes — a truncated body, an injected response, a modified source file — is a business-visible defect, and a body-hash assertion is the cheapest monitoring control that detects it.

#### 6.5.3.4 SLA Monitoring

No service-level agreement, availability target or error budget is defined in the repository; §5.4.5 records the performance values that exist as observations only. SLA monitoring for this system must therefore be defined by the consumer and measured entirely from outside, and this sub-section specifies the indicators that are measurable and the reason each target is achievable.

| Service-level indicator | Definition | Measurement point |
|---|---|---|
| Availability | Successful probes ÷ total probes over the window | External HTTP probe, body-asserting |
| Correctness | Responses with 14 bytes and the expected md5 ÷ total responses | External HTTP probe |
| Readiness latency | Time from process start to the banner line | Supervisor stdout capture |
| Edge latency | p95 of client-observed request duration | Proxy or probe timing |
| Restart recovery | Time from process exit to the next successful probe | Exit-status event joined to probe history |

| Candidate objective | Target | Basis for achievability |
|---|---|---|
| Monthly availability | 99.9% (≈43 minutes of budget in a 30-day month) | No `5xx` path exists, the process cannot degrade under load, and a restart reaches readiness in 26–46 ms once a host is available; the residual risk is host and port contention, not the program |
| Correctness of the greeting | 100% of successful responses carry 14 bytes | The body is a compile-time constant, byte-identical across restarts |
| Readiness latency | p95 ≤ 500 ms | Measured 26–28 ms, so the objective leaves more than an order of magnitude of headroom for host loading |
| Restart recovery | ≤ 30 s including supervisor detection | Process start is 26–46 ms and the port is released immediately on exit; the interval is dominated by supervisor poll cadence |

Two cautions belong with these numbers. Availability here equals process uptime on a single instance, because the literal port permits one instance per host and no redundancy exists inside the repository (§6.1.4), so any objective must be underwritten by supervision and a standby host rather than by the code. And an availability objective measured only with a status-code probe would be met by a service that is answering incorrectly, which is why the correctness indicator must be monitored alongside it.

#### 6.5.3.5 Capacity Tracking

Capacity is decided by the runtime baseline, the kernel's connection limits and the host's descriptor budget, not by application work. Four host-level signals are enough to track it, all of them available from outside the process.

| Capacity signal | Observed baseline | Collection point |
|---|---|---|
| Resident memory | 57.4 MB idle; 58.1 MB after 100 requests | Host collector; the increase is runtime allocation, not per-request retention |
| Open file descriptors | 22 on an idle instance | Host collector; growth indicates connection accumulation, since the program opens no files |
| Thread count | 7, of which one executes JavaScript | Host collector; constant by construction |
| Listening sockets | 1 wildcard entry on TCP port 3000 | Kernel socket table or host exporter |

Three planning rules follow from these measurements and from §6.1.3.5. The per-instance memory cost is a flat runtime baseline, so replica count — not request volume — sets total memory. The descriptor and accept-queue limits of the host are the real concurrency ceiling, because the program sets no connection cap, no server timeout and no backlog. And scale-out adds hosts rather than processes, because a second bind on the same host exits `1`. Capacity alerting should therefore watch host-level ceiling proximity — descriptor count and accept-queue behaviour — rather than any application gauge, since no application gauge exists.


### 6.5.4 Incident Response

Incident response for this service is short, because there are only three failure modes and each has a single recovery action. Nothing in the repository performs any part of it: detection is external, notification is platform-supplied, and the program's contribution is a banner, an exit status and a trace. The procedures below are written against verified behaviour so that a responder is never asked to diagnose something the system cannot report.

#### 6.5.4.1 Alert Routing

No routing rule exists in the repository. Routing must be configured in the monitoring platform against the signals in §6.5.2.4, and the useful routing keys are the probe name, the host identity and the supervisor's process identity — never a request attribute, because no request attribute reaches any record the system produces.

| Signal | Route to | Urgency | Rationale |
|---|---|---|---|
| Probe failing, or TCP connect refused | On-call operator for the host | Immediate page | Total outage: nothing is serving and no degradation path exists |
| Exit status `1` with `EADDRINUSE` | On-call operator for the host | Immediate page | The service will not start until port 3000 is free; a restart loop will not converge |
| Banner absent within grace window | On-call operator for the host | Immediate page | The process started but never bound; stdout is empty and the trace names the cause |
| Response not 14 bytes or md5 mismatch | Repository owner via platform owner | Business-hours ticket, page if prolonged | Content deviation implies a different service on the port or an unverified source change |
| Host resource threshold breach | Platform owner | Business-hours ticket | Capacity margin, not an application fault; the program sets no limits of its own |

#### 6.5.4.2 Escalation Procedures

No escalation policy is recorded in the repository, so the tiers below are the minimum a deployment must define. They are ordered by where the remedy lives: the first tier restarts, the second tier frees a host resource, and the third tier changes the program.

| Tier | Trigger | Remedy available | Typical interval |
|---|---|---|---|
| T1 — on-call operator | Any pageable signal | Start or restart the process; confirm the banner and a 14-byte response | Minutes; recovery from restart is 26–46 ms plus supervisor detection |
| T2 — platform owner | Two restarts fail, or a host is unreachable | Stop the process holding port 3000, or provision a replacement host | Tens of minutes, dominated by host provisioning |
| T3 — repository owner | Response content differs from the documented 14 bytes | Decide whether the greeting or the listener changed, and whether the change ships | Unbounded; this is a source change under §1.3.2 constraints |

Escalation is cheap to justify in this system because the diagnosis at each tier is unambiguous: `143` and `130` mean a signal stopped the process, `1` means the port was taken, and a probe that returns the wrong bytes means the code or the port owner changed. There is no ambiguous middle state in which a process is alive but partially degraded, so escalation should never wait for further evidence.

#### 6.5.4.3 Runbooks

Each runbook below is executable as written and states the expected observation at every step, because the system's only feedback is text and a status.

**RB-1 — Nothing is serving (probe fails or connect refused)**

1. Confirm the port is closed: a request to `http://127.0.0.1:3000/` is refused and no listening entry for port `0BB8` exists in the kernel socket table.
2. Start the process: `node helloworld.js` from the repository root, under the supervisor if one is used.
3. Confirm readiness: the single 41-byte line `Server running at http://127.0.0.1:3000/` appears on stdout within about a second (measured 26–28 ms).
4. Confirm the contract: a probe returns status `200` with a 14-byte body, md5 `bea8252ff4e80f41719ea13cdf007273`.
5. If step 3 produces no line and stderr carries a trace, go to RB-2.

**RB-2 — Start fails with exit status 1 (`EADDRINUSE`)**

1. Read stderr: 26 lines beginning with an unhandled `'error'` event and ending with `code: 'EADDRINUSE'`, `address: '::'`, `port: 3000`. stdout is empty.
2. Identify the owner of port 3000 from the host's listening sockets and stop that process. A running instance is a valid explanation: starting a second one on the same host always fails, because the port is a literal in the source.
3. Restart, then repeat RB-1 steps 3 and 4. The port is released the moment the previous process exits, so no wait or cooldown is required.
4. If the port is held by an unrelated process, do not attempt to reconfigure this service — the port cannot be changed without a source change (§6.1.3.1) — and escalate to T2.

**RB-3 — The response is not the documented greeting**

1. Compare the observed body against 14 bytes and md5 `bea8252ff4e80f41719ea13cdf007273`.
2. If the status is not `200` or the header set differs from `Date`, `Connection`, `Keep-Alive`, `Content-Length`, suspect that another service owns port 3000; verify the listener and repeat RB-2.
3. If the service answers but the bytes differ, compare `helloworld.js` with the expected revision in git. Because the greeting is a compile-time constant, any change to it is a source change and belongs to T3.
4. Record the observed body and the file's git revision in the incident record.

**RB-4 — Host lost or replaced**

1. Provision a host with a Node.js runtime that parses ES2015 arrow functions, with TCP port 3000 free.
2. Obtain `helloworld.js` from the git remote; there is no install, build or configuration step.
3. Start the process and run RB-1 steps 3 and 4. Recovery is complete when a probe returns the 14-byte body.

**RB-5 — Repeated restarts**

1. Inspect the exit-status history: alternating `143`/`130` with successful probes indicates supervisor-driven churn rather than failure; repeated `1` indicates port contention with a racing instance.
2. Confirm no second instance is configured on the same host, since the literal port allows exactly one.
3. Add a start delay or a backoff rule at the supervisor if the churn is a restart-loop artefact — the program imposes none of its own (§6.1.2.6).

#### 6.5.4.4 Post-Mortem Process

No incident record, retrospective template or evidence-preservation rule exists in the repository. Post-mortem analysis must be assembled from four external artefacts, and the reconstruction it permits is narrow by construction.

| Evidence available | What it establishes | What it cannot establish |
|---|---|---|
| Supervisor stdout capture | Whether the process ever reached readiness, and when | Anything about traffic, since the line is written once per start |
| stderr trace and exit status | Whether the failure was a bind conflict (`1`, `EADDRINUSE`) or a signal (`143`, `130`) | Why a signal was sent, unless the supervisor recorded it |
| Probe history | The outage window, with the resolution of the probe interval | Which clients were affected |
| Proxy access log | Request-level traffic, statuses and durations at the edge | Anything the program did internally, which is nothing observable |

The review must therefore state its own limits explicitly: because the program produces no request log and no metrics, a per-request reconstruction is impossible, and load at the time of the incident cannot be recovered from the system's own output. Where a causal statement depends on traffic, it must be supported by proxy data or declared unproven. A minimal record contains the detection time, the signal that fired, the exit status, the stdout and stderr contents, the outage window from probe history, the action taken, the time to a passing probe, and the change history of `helloworld.js` since the last healthy period.

#### 6.5.4.5 Improvement Tracking

No improvement register, backlog item, issue template or action-item file exists in the repository. Tracking improvements for this system means tracking them outside it, against the capabilities whose absence caused the incident. The candidates below are the ones the recorded evidence points to, each with the reason it is not already present.

| Candidate improvement | Incident class it removes | Why it is absent today |
|---|---|---|
| Request logging in the handler | Post-mortems that cannot attribute traffic or failures | The scope forbids changing the program; the handler deliberately reads nothing (§1.3.2) |
| A distinguished health route or metrics endpoint | Probes that cannot distinguish this service from any other `200` responder | Requires a routing decision the listener does not make; the path is never read |
| A configurable port | Start failures caused by port contention, and same-host replication | The port is a literal with a fail-fast bind (ADR-006) |
| A start-up smoke test in CI | Unverified source edits reaching a host | No manifest, pipeline or test suite exists in any commit (§3.6) |
| Declared `Content-Type` and complete header set | Client-side decoding ambiguity noted in the project's own caveat list | Would change the response bytes; outside the documentation-only scope |

Two governance points follow. Because the system has no automated regression protection, a source change is verified only by a human running `node --check` and one request assertion, so any improvement that touches the program must ship with that manual gate until a test exists. And because every improvement above requires changing either the program or the repository's file set, each is a scope decision for the repository owner rather than an operational fix.


### 6.5.5 Required Diagrams

Three diagrams cover the areas this section's scope requires. Each is labelled with the identifier used to reference it from the sub-sections above and carries a note stating what it establishes.

#### Diagram 6.5-1 — Monitoring Architecture

Shows the whole monitoring path: the three signals the repository actually emits, the host layer that captures them, and the platform layer that a consumer must supply.

```mermaid
flowchart LR
    subgraph RepoArtefact["Repository artefact - helloworld.js"]
        BannerOut["Readiness banner<br/>41 bytes on stdout, once per start"]
        ErrTrace["Failure trace on stderr<br/>26 lines, only on EADDRINUSE"]
        ListenSock["Listening socket<br/>wildcard TCP port 3000"]
    end
    subgraph HostLayer["Host layer - outside the repository"]
        SupCap["Supervisor capture<br/>stdout, stderr, exit status"]
        KernelAcct["Kernel accounting<br/>RSS, file descriptors, threads"]
        EdgeProxy["Reverse proxy<br/>access log, request timings"]
    end
    subgraph PlatformLayer["Monitoring platform - supplied by the consumer"]
        EventStore["Event and log store<br/>start and failure events only"]
        MetricsStore["Metrics store<br/>probe results and host gauges"]
        RuleEngine["Dashboards and alert rules"]
    end
    BlackBox["External probe<br/>asserts 200 and 14 bytes"]
    OnCall["On-call responder"]
    BannerOut --> SupCap
    ErrTrace --> SupCap
    ListenSock --> BlackBox
    BlackBox --> MetricsStore
    SupCap --> EventStore
    SupCap --> MetricsStore
    KernelAcct --> MetricsStore
    EdgeProxy --> EventStore
    EdgeProxy --> MetricsStore
    EventStore --> RuleEngine
    MetricsStore --> RuleEngine
    RuleEngine --> OnCall
```

What it establishes:

- Only three signals originate in the repository, and two of them are one-shot text events rather than a stream: the banner on success and the trace on a failed bind (§6.5.2.2).
- Nothing in the repository appears in the platform layer — no exporter, no agent, no alert client — so every arrow crossing the host boundary is supplied by a supervisor, a collector or a proxy (§6.5.1).
- The probe reads the socket directly and never touches a metrics route, because no such route exists; `/metrics` returns the greeting (§6.5.2.1).
- Request-level telemetry enters the pipeline only through the proxy, which is why the edge is drawn as a source of both logs and metrics (§6.5.2.5).

#### Diagram 6.5-2 — Alert Flow

Shows which conditions can fire, how each is classified, and where the response terminates — including the two escalation points at which the responder runs out of authority to fix the problem.

```mermaid
flowchart TD
    subgraph Detect["Detection - all external to the process"]
        D1["Banner absent within grace window"]
        D2["Exit status 1 with EADDRINUSE trace"]
        D3["TCP connect to port 3000 refused"]
        D4["Response not 200, or not 14 bytes"]
        D5["Host gauge beyond baseline: RSS, fds, CPU"]
    end
    Page["Page on-call operator<br/>critical severity"]
    Ticket["Open business-hours ticket<br/>warning severity"]
    RB1["RB-1 start the process<br/>confirm banner and 14 bytes"]
    RB2["RB-2 free port 3000<br/>then restart"]
    RB3["RB-3 verify body bytes<br/>and git revision"]
    Check{"Probe returns 200<br/>with 14 bytes?"}
    RB4["RB-4 provision replacement host"]
    Tier2["T2 platform owner<br/>port owner or host supply"]
    Tier3["T3 repository owner<br/>decide whether the program changes"]
    Close["Resolved - record outage window<br/>and exit status"]
    D1 --> Page
    D2 --> Page
    D3 --> Page
    D4 --> Page
    D5 --> Ticket
    Page --> RB1
    Page --> RB2
    Page --> RB3
    RB1 --> Check
    RB2 --> Check
    RB3 --> Check
    Check -->|"yes"| Close
    Check -->|"no"| Tier2
    Tier2 -->|"host replaced"| RB4
    RB4 --> Check
    RB3 -->|"bytes differ"| Tier3
    Ticket --> Close
    Tier3 --> Close
```

What it establishes:

- Five conditions are detectable and none is raised by the program; silence itself is the most severe signal, because a dead host produces no event at all (§6.5.2.4).
- There is no degraded state on the diagram: a probe either returns the exact 14 bytes or the flow escalates (§6.1.4.5).
- Escalation leaves the responder's control at exactly two points — port ownership and host provisioning — which is why T2 and T3 exist (§6.5.4.2).
- Every recovery path converges on the same single assertion, `200` with 14 bytes, which is the only proof the system can offer that it is healthy (§6.5.3.1).

#### Diagram 6.5-3 — Dashboard Layout

Shows the four panel rows a monitoring tier should present, in the order a responder reads them, with the source that feeds each row.

```mermaid
flowchart TB
    subgraph Row1["Row 1 - availability"]
        P1["Probe success ratio<br/>body-asserting"]
        P2["Time since last banner<br/>process age"]
        P3["Restart count<br/>exit 143, 130, 1"]
    end
    subgraph Row2["Row 2 - traffic and correctness"]
        P4["Requests per second<br/>proxy-supplied"]
        P5["Edge latency p50, p95, p99<br/>proxy-supplied"]
        P6["Response body size distribution<br/>expected 14 bytes"]
    end
    subgraph Row3["Row 3 - host capacity"]
        P7["Resident memory MB<br/>baseline about 57 MB"]
        P8["Open file descriptors<br/>baseline 22"]
        P9["CPU percent and thread count<br/>7 threads"]
    end
    subgraph Row4["Row 4 - change and incident context"]
        P10["Restart and deploy annotations"]
        P11["Open incidents and escalation tier"]
        P12["Log volume check<br/>41 bytes per start"]
    end
```

What it establishes:

- Availability first: the top row answers "is it serving" from the only signals that can answer it, and every later row is context rather than status (§6.5.2.5).
- The second row is entirely proxy-supplied, which makes visible that the program contributes no traffic data of its own (§6.5.2.1).
- Capacity baselines are stated as constants — 57 MB, 22 descriptors, 7 threads — so a departure is visible without a historical trend being available from the service (§6.5.3.5).
- The fourth row exists because post-incident reconstruction depends on change history and on the constant 41-byte log volume, neither of which is derivable from a metric series (§6.5.4.4).


### 6.5.6 Metrics Definitions and Alert Thresholds

The definitions below are the metric set a monitoring tier can actually collect from this system. Every one is either black-box or host-level; none requires code that does not exist. Metric identifiers are stable names for use in dashboards and alert rules, and each baseline is a measured observation on Node v22.23.5 rather than a target.

#### 6.5.6.1 Metrics Definitions

| Metric | Definition | Source | Observed baseline |
|---|---|---|---|
| `service_probe_success` | Probes returning `200` with a 14-byte body, as a ratio over the window | External HTTP probe | 1.0 whenever the process is running |
| `service_probe_latency_ms` | Client-observed duration of the probe request, reported as p50/p95/p99 | External HTTP probe | p50 0.4 ms, p95 0.5 ms, p99 0.8 ms, max 3.6 ms |
| `service_body_bytes` | Length of the response body of a served request | External HTTP probe | Exactly 14 on every request |
| `service_body_md5` | Digest of the response body, used as a content-identity assertion | External HTTP probe | `bea8252ff4e80f41719ea13cdf007273`, identical across restarts |
| `service_time_to_ready_ms` | Interval from process start to the banner line on stdout | Supervisor stdout capture | 28, 26 and 27 ms in three consecutive runs |
| `service_banner_present` | Whether the 41-byte readiness line has been observed for the current process | Supervisor stdout capture | Present within one second of every successful start |
| `service_process_up` | Whether a listening socket exists on TCP port 3000 | TCP check or kernel socket table | 1 listening entry while running, 0 after exit |
| `service_restarts_total` | Count of process starts observed in the window, derived from banner events or supervisor records | Supervisor | One per successful start; no counter exists inside the process |
| `service_exit_status` | Last exit status reported for the supervised process | Supervisor | `143` on `SIGTERM`, `130` on `SIGINT`, `1` on `EADDRINUSE`; `0` never observed |
| `service_log_bytes` | Bytes written to stdout and stderr per process lifetime | Supervisor logging | 41 bytes stdout on success; 0 bytes stderr; unchanged after 100 and after 200 requests |
| `service_requests_total` | Requests served per interval | Proxy access log | Not derivable from the service; approximately 2,500 per second per loopback client in sequential probing |
| `service_error_ratio` | Fraction of responses that are not `200` | Proxy access log | 0 for well-formed traffic; the handler has no `5xx` path |
| `host_rss_bytes` | Resident memory of the Node process | Host collector or `/proc` | 57.4 MB idle; 58.1 MB after 100 requests |
| `host_open_fds` | Open file descriptors owned by the process | Host collector or `/proc` | 22 on an idle instance |
| `host_threads` | OS threads in the process | Host collector or `/proc` | 7, of which one runs JavaScript |
| `host_listen_sockets` | Listening sockets held by the process | Host collector or kernel socket table | 1, the wildcard entry on port 3000 |

#### 6.5.6.2 Alert Threshold Matrix

Thresholds are stated with the measured baseline they are derived from. Any value marked as having no in-repository source must be tuned by the consuming deployment on its own host, because the repository defines no threshold of any kind.

| Alert | Condition and threshold | Severity | Action |
|---|---|---|---|
| `ServiceDown` | Probe fails or TCP connect to port 3000 is refused for 2 consecutive intervals at a 30-second interval | Critical | Page on-call; run RB-1 |
| `ReadinessGateMissed` | No banner on stdout within 1,000 ms of process start (baseline 26–28 ms, so a 35× margin) | Critical | Page on-call; read stderr and run RB-2 if the trace is `EADDRINUSE` |
| `StartFailed` | Exit status `1` observed at any time | Critical | Page on-call; run RB-2 — the port is owned elsewhere and a restart cannot converge |
| `ResponseMismatch` | Probe returns a body that is not exactly 14 bytes, or a status other than `200`, for 2 consecutive intervals | Critical | Page on-call; run RB-3, then escalate to T3 if the bytes legitimately changed |
| `FlappingInstance` | More than 3 restarts within 15 minutes | Warning | Investigate supervisor cadence, port contention and host pressure; RB-5 |
| `DescriptorGrowth` | `host_open_fds` above 100, or rising monotonically for 15 minutes (baseline 22) | Warning | Inspect connection accumulation and host descriptor limits |
| `MemoryBaselineShift` | `host_rss_bytes` above 150 MB, or growing across restart cycles (baseline 57.4 MB) | Warning | Check runtime version and host memory pressure; the program retains no request state |
| `ProbeLatencyHigh` | `service_probe_latency_ms` p95 above 50 ms for 5 minutes (baseline 0.5 ms) | Warning | Attribute to network path, proxy or host saturation; the handler adds no measurable work |
| `UnexpectedLogVolume` | More than 41 bytes on stdout per process start, or any stderr output after a successful start | Warning | A start-time output beyond the banner indicates an edited source or a different process on the port |
| `ProbeSilent` | No probe result received for 2 intervals | Critical | Absence of signal is treated as failure, because a dead host emits nothing |

#### 6.5.6.3 Service Level Requirements

The repository defines no service-level requirement; §5.4.5 records the same absence and states that performance values there are observations. The requirements below are therefore what a consumer can hold this system to without changing it, each expressed as an indicator with a measurement point, a candidate target and the measured behaviour that makes the target attainable.

| Requirement | Indicator and target | Measurement point | Basis |
|---|---|---|---|
| Availability | Probe success ratio ≥ 99.9% per calendar month, a budget of about 43 minutes in 30 days | External body-asserting probe at 30-second intervals | No `5xx` path and no degradation state exist; residual risk is host loss and port contention, not the program |
| Correctness of the greeting | 100% of successful responses carry 14 bytes with md5 `bea8252ff4e80f41719ea13cdf007273` | External probe | The body is a compile-time constant, byte-identical across restarts |
| Readiness | p95 time to ready ≤ 500 ms from process start | Supervisor stdout capture | Measured 26–28 ms, leaving more than an order of magnitude of headroom |
| Recovery | Successful probe within 30 seconds of a restart being issued | Supervisor event joined to probe history | Readiness is 26–46 ms and the port is released immediately on exit; the interval is supervisor detection latency |
| Edge latency | p95 client-observed latency ≤ 50 ms | Probe or proxy timing | Measured p95 of 0.5 ms on loopback; the allowance covers real network paths |
| Integrity of the artefact | Response bytes change only through a reviewed source change | Body md5 compared to the recorded value | Any deviation implies an edited source or a different service answering port 3000 |

Three conditions of validity accompany these requirements. They are **operations commitments, not program properties**: the program cannot enforce, degrade gracefully toward, or report on any of them, so each is met by supervision, host capacity and a body-asserting probe in front of port 3000. They are **single-instance commitments**: with one instance per host and no redundancy in the repository, an availability target holds only while a standby host or a fast restart path exists outside the repository (§6.1.4.4). And they are **jointly necessary**: availability measured without the correctness indicator can be satisfied by a service that answers every request wrongly, which for a greeting endpoint is indistinguishable from an outage to its consumers.


### 6.5.7 References

- `helloworld.js` — the entire system and the source of every behavioural claim in this section: the literal port 3000, the wildcard bind, the constant 14-byte body, the single `console.log` banner, the absence of an `error` listener, the absence of any signal handler, and the absence of any metrics, logging, tracing or alerting construct. Establishes that observability in this system is the banner line plus the response bytes and nothing else.
- `""` (repository root) — established that the working tree holds exactly one file and no sub-folder, manifest, lockfile, pipeline configuration, dashboard definition, scrape configuration or observability manifest. Basis for the absent-infrastructure findings in §6.5.1 and §6.5.2.
- `README.md` (commit `29dfc01`, present on `origin/jr_br-16nov_1`, not in the current tree) — recorded "Install: none — the project has no dependencies and no package manifest" and the single start path `node helloworld.js`, confirming that no agent, collector or instrumentation step could be installed as part of deployment.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, not in the current tree) — recorded the project's own risk register, which names request logging, a configurable port, a stated runtime and a smoke-test gate as work outside the agreed scope; used in §6.5.4.5 and §6.5.1 to establish that the missing instrumentation is a scope decision.
- Git history across all refs (`git ls-tree -r <ref>`, `git rev-list --objects --all`, `git log --all --name-only`) — established the complete set of paths ever added: `helloworld.js`, `README.md` and one project-guide document. Confirms that no monitoring configuration has ever existed in the repository, on any branch.
- [local] Runtime verification on Node v22.23.5, loopback — direct observations underpinning §6.5.2 through §6.5.6: the 41-byte banner with no timestamp and 0 bytes on stderr; response headers exactly `Date`, `Connection`, `Keep-Alive: timeout=5`, `Content-Length: 14` with no `Content-Type`; `/health`, `/healthz`, `/ready`, `/metrics` and `/does/not/exist/deeply` all returning `200` with 14 bytes; `POST` returning `200` with 14 bytes and `HEAD` returning headers only; stdout at 41 bytes before and after 100 and after 200 requests; a failed second start exiting `1` with empty stdout and a 26-line / 1043-byte `EADDRINUSE` trace; `SIGTERM` exiting `143` and `SIGINT` `130` with the port released and no listening entry remaining; start-to-banner of 28, 26 and 27 ms; 200 sequential probe samples at p50 0.4 ms, p95 0.5 ms, p99 0.8 ms and max 3.6 ms; 50 concurrent requests all returning `200` in 38 ms wall; 7 threads, 22 open descriptors and 57 420 kB RSS idle rising to 58 112 kB after 100 requests; banner md5 `8cad1f3a77460d577f65785ef8e9b61e` and body md5 `bea8252ff4e80f41719ea13cdf007273` identical across restarts; and a clean `git status` throughout, confirming that the running process writes nothing into the repository.
- [local] Keyword scan of the tracked source file — 0 occurrences for each of `prometheus`, `metrics`, `metric`, `statsd`, `datadog`, `newrelic`, `sentry`, `health`, `healthz`, `ready`, `trace`, `otel`, `opentelemetry`, `winston`, `pino`, `morgan`, `alert`, `dashboard`, `env`, `process.env`, `PORT`, `console.error`, `setTimeout` and `cluster`; the single match for `log` is the `console.log` call itself. Establishes the absences asserted throughout this section against the only file that contains code, rather than against files found by name.
- Sections of this specification consulted for consistency: §1.1 (system summary and stakeholders), §3.4 (absence of third-party and monitoring services), §5.2 (component identifiers C-1 to C-6), §5.4 (the four observability signals, logging and tracing posture, and recorded performance values), §6.1 (single-service architecture, scaling and resilience boundaries).
- No external or web sources were consulted; every statement in this section derives from the repository and from direct observation of the running process.


## 6.6 Testing Strategy

### 6.6.1 Testing Approach

**Detailed Testing Strategy is not applicable for this system.**

The entire deliverable is one executable statement in `helloworld.js` — 142 bytes that load Node's built-in `http` module, create a server and answer every request with a 14-byte constant. A layered testing strategy has nothing to attach to: the file exports nothing, so there is no unit boundary behind which logic can be isolated; it reads no input, so there is no case partition or validation matrix; it holds no state, opens no file, calls no peer service and writes no database, so there is no fixture, no seed and no mock; and it has no manifest, no build step and no configuration, so there is no environment to vary. No test file, runner configuration, CI pipeline, lint configuration or git hook exists in any commit on any ref, and the only automated check that has ever run against it is `node --check helloworld.js`, a syntax parse.

What this section therefore documents, and what it deliberately does not invent:

1. **The basic unit-testing approach** — a dependency-free `node:test` + `node:assert` suite that the repository can adopt without adding a manifest, a package or a build step. Both viable patterns were executed against the current source on the verified runtime (Node v22.23.5) and pass green; the measured results are quoted in the sub-sections rather than assumed.
2. **The black-box verification that stands in its place today** — the 100-check manual harness recorded in the project guide (`§3 Test Results`), which is the only evidence that the response contract and lifecycle hold.
3. **For each area the specification requires** — what exists, what is out of scope by construction rather than by omission, and the residual risk of leaving it that way.

The two facts that decide every recommendation below are the zero-dependency posture (no manifest, no lockfile, no installed packages — so jest, mocha, vitest, c8, nyc, supertest, sinon, playwright and cypress are all excluded before their merits are considered) and the literal port `3000`, which is not injectable and therefore forces any server-spawning suite to own that port exclusively.

#### 6.6.1.1 Applicability Determination

The determination rests on evidence, not on the size of the program.

| Testing concern | Applies | Basis |
|---|---|---|
| Unit testing | Applicable, minimal | One statement, one constant response, one callback: assertions on bytes, headers, banner text and the exit signal |
| Mocking, fixtures, test data seeding | Not applicable | No collaborator to substitute, no input to fabricate, no store to seed; `req` is never dereferenced |
| Service and database integration | Not applicable | No downstream service, no database, no queue, no cache, no third-party API in the tree or in any commit |
| Process-boundary integration | Applicable | The real seam is the spawn, the TCP socket and the signal-driven shutdown — the only place a defect can hide |
| End-to-end (UI automation, cross-browser) | Not applicable as UI | No HTML, CSS or client-side code is served; the only client-visible artefact is plain text |
| End-to-end (documented start path) | Applicable | `node helloworld.js` from a clean checkout, banner, serve, restart identity, clean shutdown |
| Performance and load | Applicable, narrow | Baselines exist to assert against; no instrumentation exists in the program, so all measurement is client-side |
| Security testing | Applicable, narrow | No input surface and no credentials to test; the residual surface is network exposure of the wildcard bind |

**What exists in place of a suite.** The project's own validation record is a manual harness of 100 checks, executed with general-purpose tools rather than a test framework, all passing. It is the current regression evidence for every behavioural claim in this specification, and it is the template any adopted suite should reproduce.

| Harness area | Tools used | Checks | Result |
|---|---|---|---|
| Documentation conformance | POSIX `diff`, `cmp`, `od`, `grep` | 36 | 36 pass |
| HTTP request handling | `curl` 8.x | 52 | 52 pass |
| Process lifecycle | shell, `curl` | 6 | 6 pass |
| Static syntax gate | `node --check` | 2 | 2 pass |
| Browser client | headless Chrome | 4 | 4 pass |
| **Total** | — | **100** | **100 pass, 0 fail** |

**What that harness does not do.** It is not repeatable by a machine, it does not run on a change, and it leaves no artefact behind. The project's risk register records the consequence as its highest technical risk: *"No automated tests or CI exist, so the server's behaviour is guarded by a syntax check alone and any future edit ships unverified"* — severity Medium, probability high for any later change, mitigation "add a smoke-test gate running the syntax check plus the documented start-and-request assertions", status open and accepted. Everything in §6.6.2 and §6.6.3 is written as the concrete form of that mitigation, with the measured behaviour of each command stated so the gate can be adopted without further investigation.

#### 6.6.1.2 Unit Testing

**Frameworks and tools.** Every tool below ships with the runtime, so the zero-dependency posture survives adoption: no manifest, no install step and no lockfile are required. The runtime was executed to confirm each capability before it was named.

| Tool | Provenance | Role | Verified |
|---|---|---|---|
| `node --test` | Built-in test runner | Suite execution, discovery, hooks, reporters, concurrency | Yes — v22.23.5 |
| `node:test` | Built-in module | `test`, `describe`, `before`, `after`, name patterns | Yes |
| `node:assert/strict` | Built-in module | Byte, status, header and exit-signal assertions | Yes |
| `node:child_process` | Built-in module | Spawns the system under test for the spawn pattern | Yes |
| `node:http` | Built-in module | The probe client, and also the program's only dependency | Yes |
| `node:crypto` | Built-in module | md5 body identity (`bea8252ff4e80f41719ea13cdf007273`) | Yes |
| `node --check` | Runtime flag | Syntax parse; the only gate that exists today | Yes — exit 0 |

Coverage instrumentation is also built in (`--experimental-test-coverage`, with `--test-coverage-lines`, `--test-coverage-branches` and `--test-coverage-functions` thresholds), and its behaviour against this program is pattern-dependent — see the coverage requirement below.

**Test organization structure.** Two files are the whole of a proportionate suite, and the split follows the seam each pattern can actually observe:

```
helloworld.js                  # system under test — unchanged, no test hook added
test/
  unit/greeting.test.mjs       # in-process: require the file, assert its responses
  e2e/lifecycle.test.mjs       # spawn: documented start path, banner, serve, shutdown
```

Discovery was verified for this layout: with `test/greeting.test.mjs` in place, a bare `node --test` from the project root found and ran the file (2 tests, 2 pass, exit 0). Two discovery caveats were also measured and must be documented for whoever adopts the suite: `node --test <directory>` does not discover that directory on this runtime (it attempts to execute the path as a module, producing `MODULE_NOT_FOUND` and a single failing test), so either run `node --test` with the test directory as the working directory or pass explicit file paths; and glob arguments are expanded by the shell, so quote patterns such as `"test/**/*.test.mjs"` only where the shell would otherwise mangle them.

**Pattern selection.** Because `helloworld.js` assigns nothing to `module.exports`, there is no callable surface: the file's behaviour is a side effect of being loaded or executed. That yields exactly two honest patterns, and each sees something the other cannot.

| Pattern | What it exercises | Coverage visible | Binding constraint |
|---|---|---|---|
| In-process (`require` the file inside the test process) | The handler, the banner write and the response contract | Yes — built-in coverage reports `helloworld.js` at 100.00 line, 100.00 branch, 100.00 function | The listener is never exposed, so the process must be forced to exit (`--test-force-exit`); measured hang without it |
| Spawn (`child_process` runs `node helloworld.js`) | The documented start path, the socket, the banner, the exit signal and port release | No — the application file never appears in the coverage report | Owns TCP port 3000 for the suite's duration, so suites cannot overlap |

Both were executed against the repository's own file. The spawn suite reported 2 tests, 2 pass, 0 fail in 110.6 ms with start-to-banner of 27–35 ms and a 2 ms shutdown; the in-process suite reported 1 test, 1 pass, 0 fail in 100 ms. Neither wrote anything into the repository (`git status` clean throughout), because the program has no write path.

**Mocking strategy.** There is nothing to mock, and the one thing that would need substituting cannot be substituted cleanly.

| Candidate for mocking | Decision | Reason |
|---|---|---|
| `http` module | No mock | It is the system under test; stubbing it would assert the stub, not the program. `--experimental-test-module-mocks` is available on the runtime but has no legitimate use here |
| Incoming request (`req`) | No fixture | Never dereferenced, so no request shape can influence any outcome; a fixture would document a dependency the code does not have |
| Port `3000` | Cannot be injected | The port is a literal in `listen(3000, …)` and no `process.env` read exists (`PORT=4000` was ignored in a recorded probe), so tests must own the port rather than redirect it |
| Downstream services, database, queue | None exist | No client, driver or connection string appears in the tree; a stub would test a fiction |
| Clock, randomness, filesystem | Not used | The program calls none of them; timing assertions belong to thresholds, not to behaviour |

The single design change that would unlock isolated, parallel, port-independent tests is making the port configurable and exporting the server handle — one edit to `listen(3000, …)` plus a `module.exports`. That change is a source change: it is forbidden by the recorded scope (ADR-001, §5.3.1) and would alter the exact artefact the specification describes. Until it is decided, the constraint stands and serialization is the correct answer rather than a workaround.

**Code coverage requirements.** Coverage is measurable and the target is exact, but only through the in-process pattern; the spawn pattern reports coverage that means nothing, which is the most important trap in this area.

| Configuration | Report contents | Threshold behaviour |
|---|---|---|
| Spawn pattern, `--experimental-test-coverage` | Test file only, at 100%; `helloworld.js` absent entirely | `--test-coverage-lines=100` passes vacuously — measured pass 2, fail 0, gate exit 0 with the application unmeasured |
| Spawn pattern with `--test-coverage-include='helloworld.js'` | A summary line of 100.00% with no row for the application | Misleading: the filter matches nothing in the measuring process, so the gate still cannot fail |
| In-process pattern, `--experimental-test-coverage` | `helloworld.js` at 100.00 line, 100.00 branch, 100.00 function | A real gate, because the file is loaded in the measured process |

The requirement that follows is concrete: **coverage must be collected from the in-process suite, and the in-process suite must be run with `--test-force-exit`.** A coverage threshold configured against a spawn-only suite is worse than no threshold, because it reports success while measuring nothing. The 100% figures are achievable rather than aspirational: the program has zero branches, zero loops and two functions (the request listener and the listen callback), and a single request plus a successful bind executes both.

**Test naming conventions.** Conventions are proposed, since none exist in the repository, and are chosen to match the repository's lowercase single-word file naming:

| Element | Convention | Example |
|---|---|---|
| Test file | `<subject>.test.mjs` under `test/unit/` or `test/e2e/` | `test/unit/greeting.test.mjs` |
| Suite (`describe`) | The contract point under test, in noun form | `describe('greeting response')` |
| Test (`test`) | `<behaviour> <expected> when <condition>`, stated as the wire fact | `test('answers 200 with 14 bytes on any path and method')` |
| Matrix identifier | `UT-nn` (unit) and `E2E-nn` (end-to-end), referenced from this section | `UT-03` |
| Failure message | The request that failed, as the assertion message | `assert.equal(res.statusCode, 200, 'GET /a/b/c')` |

Test names must state the observable contract, not the implementation: "answers 200 with the 14-byte greeting on a deep path" survives a rewrite of the handler, whereas "calls res.end" does not.

**Test data management.** There is no fixture, seed, snapshot or teardown dataset, because the system has no state. All test data is five literal constants, and they are the contract itself — a change to any of them is a source change that must be reviewed rather than a test-data edit:

| Constant | Value | Source of truth |
|---|---|---|
| Listening port | `3000` | The literal in `listen(3000, …)` and the banner text |
| Response body | `Hello, World!` plus LF, 14 bytes | The literal in `res.end` |
| Body digest | md5 `bea8252ff4e80f41719ea13cdf007273` | Digest of the 14 bytes; identical across restarts |
| Readiness banner | `Server running at http://127.0.0.1:3000/` plus LF, 41 bytes | The `console.log` in the listen callback |
| Response headers | `Date`, `Connection`, `Keep-Alive`, `Content-Length: 14` — no `Content-Type` | Observed on the wire |

Because assertions compare bytes rather than parsed values, no encoding assumption is required beyond ASCII, and no test needs cleanup: the program writes no file, opens no handle and holds no state between requests. The one piece of mutable test state is the port itself, which is released by the OS on exit (a restart binds `3000` immediately, with no `TIME_WAIT` cooldown observed).

**Unit test inventory.** The suite this section specifies is small enough to enumerate completely. Each row names one assertion the repository can execute today with no added dependency; the requirement identifiers are those of §2.2 and §2.5.

| Test ID | Assertion | Requirement | Pattern |
|---|---|---|---|
| UT-01 | Banner equals the 41-byte readiness line on a successful bind | F-003-RQ-001 | Spawn |
| UT-02 | Exactly one banner line is written per process lifetime; serving adds no output | F-003-RQ-001, F-003-RQ-004 | Spawn |
| UT-03 | `GET /` returns status 200 | F-002-RQ-002 | In-process |
| UT-04 | Body is exactly 14 bytes, `Hello, World!` plus LF, and `Content-Length: 14` | F-002-RQ-002 | In-process |
| UT-05 | Body digest equals md5 `bea8252ff4e80f41719ea13cdf007273`, identical across restarts | F-002-RQ-005 | Spawn |
| UT-06 | Eight path shapes return identical 200/14-byte responses | F-002-RQ-001 | In-process |
| UT-07 | Six methods return identical 200/14-byte responses; `HEAD` returns 200 with no body | F-002-RQ-003, F-002-RQ-004 | In-process |
| UT-08 | `SIGTERM` terminates the child with `signal: 'SIGTERM'` and releases the port | F-005-RQ-001, F-005-RQ-003 | Spawn |
| UT-09 | `SIGINT` terminates the process; a subsequent start binds port 3000 immediately | F-005-RQ-002, F-005-RQ-003 | Spawn |
| UT-10 | A second instance exits with status 1 and `EADDRINUSE` while the first keeps serving | F-001-RQ-003 | Spawn |
| UT-11 | The port is reachable on the host interface, not only on loopback (wildcard bind) | F-001-RQ-002 | Spawn |
| UT-12 | `PORT=4000` in the environment changes nothing; `3000` still serves | F-004-RQ-004 | Spawn |
| UT-13 | `node --check helloworld.js` exits 0 and the file has no load beyond `http` | F-004-RQ-003, F-004-RQ-001 | Static |
| UT-14 | stderr stays empty and the working tree stays clean across a serve cycle | F-003-RQ-002 | Spawn |

**Example test patterns.** Each pattern below is a form that was executed against this repository; the comments state the measured behaviour that makes the form correct rather than the obvious alternative.

Pattern 1 — readiness gate instead of a sleep (the banner is the only positive readiness signal, measured 27–35 ms after spawn):

```js
const child = spawn(process.execPath, ['helloworld.js'], { stdio: ['ignore', 'pipe', 'pipe'] });
child.stdout.on('data', (d) => { banner += d; });            // poll this against a deadline, never sleep
```

Pattern 2 — assert the bytes, not the status (every path and method answers `200`, so a status-only assertion passes against a rewritten handler):

```js
assert.equal(res.statusCode, 200);
assert.deepEqual(Buffer.concat(chunks), Buffer.from('Hello, World!\n'));  // 14 bytes, exact
```

Pattern 3 — assert the signal, not the shell's exit code (`child_process` reports `code: null, signal: 'SIGTERM'`; only a shell reports 143):

```js
child.kill('SIGTERM');
const [code, signal] = await once(child, 'exit');
assert.equal(signal, 'SIGTERM');                              // code is null, not 143
```

#### 6.6.1.3 Integration Testing

**Service integration test approach.** There are no services to integrate with, so integration testing here means one boundary: the operating system's socket and process layer, exercised from outside the program.

| Integration surface | Present | Test approach |
|---|---|---|
| Downstream HTTP or RPC service | No — no client, no URL, no SDK | None possible; nothing to stub |
| Database or schema | No — no driver, no connection string, no DDL | None possible; no state to assert |
| Message broker, queue or cache | No — no client, no endpoint | None possible |
| Process and TCP socket (port 3000) | Yes — the system's whole interface | Spawn the documented command and probe the socket |
| Signals and process exit | Yes — the only lifecycle contract | Send `SIGTERM`/`SIGINT`, assert signal, exit and port release |
| Proxy or gateway in front of the port | Outside the repository | Contract-tested at the edge, not here |

The negative half of that table is as important as the positive half: a test that stubs a database for this system would assert the stub, and would document an integration that does not exist.

**API testing strategy.** The API is one endpoint whose contract is insensitive to path and method, which inverts the usual API testing emphasis: the matrix exists to prove *invariance*, not variation. Because every request is answered identically, a test that samples one path proves almost nothing — the set below is the minimum that would catch a regression if the handler were ever changed to branch on the request.

| Dimension | Cases | Assertion |
|---|---|---|
| Path shapes | `/`, `/a/b/c`, `/q?x=1`, `//double`, `/trailing/`, `/favicon.ico`, `/does/not/exist/deeply` | 200 with the same 14 bytes for every one |
| Methods | `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH`; `HEAD` | 200 with 14 bytes; `HEAD` 200 with body suppressed by HTTP |
| Request bodies | `POST` with a payload, including an encoded-script string | Identical response; the payload is never read and never reflected |
| Headers on the response | `Date`, `Connection`, `Keep-Alive: timeout=5`, `Content-Length: 14` | Present as listed; no `Content-Type` is sent (a known caveat, not a defect to assert away) |
| Protocol versions | HTTP/1.1 and HTTP/1.0 | `keep-alive` versus `Connection: close`, as the runtime frames them |

**Database integration testing.** Not applicable: the program imports nothing but `http`, holds no connection, issues no query and persists nothing, so there is no schema to validate, no migration to run, no transaction to roll back and no seed data to load. The response is a compile-time constant, which is also why the system's recovery objectives in §5.4.6 reduce to zero data loss — there is no data.

**External service mocking.** Not applicable, and unnecessary rather than merely unimplemented: the client target is a loopback IP literal, so no name resolution is involved; no third-party API, webhook, identity provider or telemetry endpoint appears in the tree (an absence recorded in §3.4); and the program makes no outbound connection, so no stub server can be reached. The one external component a deployment may add — a reverse proxy or gateway in front of port 3000 — should be tested at its own layer with its own tooling, and its contract with this service is a single assertion: pass the request through and preserve the 14 response bytes, since the program sends no `Content-Type` and attaches no cache directive.

**Test environment management.** The environment is the smallest that can exist and still run something. All of it is host-supplied, because the repository defines none of it.

| Requirement | Value | Consequence for tests |
|---|---|---|
| Runtime | A Node.js release that parses arrow functions; v22.23.5 verified | Unpinned in the repository, so the version is an environment variable of the test run and must be recorded in the report |
| Install step | None | A clean checkout is runnable; the test phase needs no `npm install` and no cache |
| Configuration | None — no file, no environment variable, `PORT` ignored | Tests must not attempt to configure the system; they own port 3000 instead |
| Port | TCP 3000 free on the host, one instance per host | Serialize suites; a second concurrent bind exits 1 with an unhandled `EADDRINUSE` trace |
| Network | Loopback only, plus the host interface for the wildcard-bind assertion | IPv6 loopback was unreachable in the observation environment (`[::1]:3000` refused) and no IPv6 claim should be asserted |
| Working tree | Clean before and after the run | The program writes no file, so any change to `git status` is itself a test failure |
| Teardown | `SIGTERM` the child, await exit, confirm the port is free | No drain period, no lock file; the port is reusable immediately |

#### 6.6.1.4 End-to-End Testing

**E2E test scenarios.** End-to-end here means the documented start path from a clean checkout to a served response and a clean stop — the path a README reader follows.

| Scenario | Steps | Pass condition |
|---|---|---|
| E2E-01 documented start | `node helloworld.js` from a clean checkout | One 41-byte banner on stdout within the readiness window; stdout otherwise silent |
| E2E-02 primary request | `GET /` against the started process | `200`, `Content-Length: 14`, body `Hello, World!` plus LF |
| E2E-03 arbitrary request | Any path, any method, with and without a payload | Identical `200` and 14 bytes; nothing reflected |
| E2E-04 restart identity | Stop, start again, re-probe, compare bytes and banner | Byte-identical banner and body across restarts |
| E2E-05 clean shutdown | `SIGTERM`, then `SIGINT` on a fresh start | Signal observed; port released; no surviving process or socket |
| E2E-06 single instance | Start twice on one host | Second exits 1 with `EADDRINUSE`; first continues serving |
| E2E-07 browser read | Navigate a headless browser to the URL | Greeting rendered as plain text, no console error, no failed request, no executed script |

**UI automation approach.** There is no user interface to automate: the response is 14 bytes of plain text, with no HTML, no CSS, no client-side JavaScript, no DOM to query and therefore no selector strategy, page object model or component harness. "UI automation" reduces to a browser navigation whose assertion is the rendered text, and the four navigations recorded in the project guide are the whole of it.

| Browser-test concern | Applies | What the test can assert |
|---|---|---|
| Selectors and DOM state | No | Nothing to select; the document is text/plain or a sniffed fallback |
| Console and page errors | Narrowly | No message and no failed request — verified across four navigations |
| Layout and overflow | Narrowly | Text renders on one line; a 375 px viewport produced no horizontal overflow |
| Script execution | No | No script is served or referenced, so nothing can execute |
| Content-type handling | Yes | The response declares no type, so the browser infers it (`text/plain`, decoded as windows-1252) — the only genuine client-side variance |

**Test data setup and teardown.** Setup and teardown are process steps, not data steps: nothing is seeded, nothing is truncated, nothing is rolled back.

1. **Setup** — assert the working tree is clean, assert port 3000 is unbound, capture the runtime version, spawn `node helloworld.js` with piped stdout and stderr, then poll for the banner against a deadline (measured 27–35 ms; a 1-second deadline leaves roughly a 30× margin) and fail with the stderr trace if the deadline passes.
2. **Exercise** — run the assertions; never reuse a server across scenarios that need a fresh start, because a stateful-looking pass could hide a bind failure.
3. **Teardown** — send `SIGTERM`, await the `exit` event, assert `signal: 'SIGTERM'` and `code: null`, then confirm the port accepts a new bind. Teardown must run even when an assertion fails, or the next suite inherits a bound port and fails for the wrong reason.
4. **Isolation** — no per-test database, tenant or dataset exists, so isolation is limited to the port; suites that spawn the server cannot overlap, which is why §6.6.2.2 mandates serial execution.

**Performance testing requirements.** No load-testing tool is present (no k6, autocannon, artillery or locust in the tree or in any commit), and nothing in the program measures itself, so every threshold is client-observed and includes connection setup. The thresholds below are stated against the recorded baselines so a regression can be distinguished from a host artefact.

| Requirement | Threshold | Recorded baseline |
|---|---|---|
| Time to ready | Banner within 1,000 ms of spawn | 26–46 ms across runs; 27–35 ms in the runs for this section |
| Request latency (loopback) | p95 ≤ 5 ms for 200 sequential requests | p50 0.4 ms, p95 0.5 ms, p99 0.8 ms, max 3.6 ms |
| Concurrency | 50 concurrent requests all `200` within 1,000 ms | 50 requests in 21–38 ms wall |
| Shutdown | Port released within 500 ms of `SIGTERM` | Exit observed in 2 ms with no drain period |
| Memory | No growth attributable to request count | ~49.8 MB idle, ~57.5 MB after load — runtime baseline, not retention |

Two cautions belong with those numbers. Because the handler performs one constant write, latency measures the network path, the runtime's framing and the client — a regression is far more likely to indicate host saturation or a fault in a fronting proxy than a change to this file. And a throughput figure for this service is bounded by the host's descriptor and accept-queue limits, never by application work, so a performance gate should assert the four contract behaviours above rather than a requests-per-second number.

**Cross-browser testing strategy.** Cross-browser testing exists only in the sense that different clients may handle an untyped 14-byte response differently. The strategy is therefore a short table of what variance is plausible and which assertion covers it.

| Browser concern | Plausible variance | Strategy |
|---|---|---|
| MIME handling | No `Content-Type` is sent; browsers infer `text/plain` and may decode as windows-1252 | Assert the rendered text equals `Hello, World!` in at least one real browser; accept that the type is inferred, not declared |
| Newline rendering | A trailing LF may render as a line break or be trimmed | Assert on the text, not on the visual line count |
| Charset | ASCII only, so no encoding divergence exists beyond windows-1252 versus UTF-8 for identical bytes | No action needed; the payload is 7-bit clean |
| Layout engine | No markup, styling or script to lay out | No layout assertion beyond "no horizontal overflow" at a narrow viewport |
| Browser matrix breadth | One engine is sufficient evidence for a plain-text body | Run the four navigations in one headless Chrome; adding engines would test the browser, not the service |


### 6.6.2 Test Automation

No automation exists in the repository today, and this sub-section is written as the adoptable form of the mitigation the project's risk register already names ("add a smoke-test gate running the syntax check plus the documented start-and-request assertions"). Every command, flag and exit status below was executed against the current source, so the gate can be installed without a discovery phase.

#### 6.6.2.1 CI/CD Integration and Automated Triggers

**What exists.** No CI platform is configured in any commit: no `.github/workflows`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci` or `azure-pipelines` file, no `package.json` (so no npm script target — `npm start` fails with `ENOENT … package.json`), and no git hook (`core.hooksPath` is unset and `.git/hooks` holds only samples). No automated test has ever run against this repository.

**What a pipeline needs from the repository.** Almost nothing, which is the advantage: with zero dependencies and no build step, a job requires a Node.js runtime, a checkout and a free TCP port 3000. There is no install stage, no cache to restore, no artefact to upload and no environment variable to inject — and adding a `package.json` purely to obtain an `npm test` target would violate the recorded dependency posture, so the gate must invoke `node` directly.

| Pipeline stage | Command | Blocks on failure |
|---|---|---|
| Syntax gate | `node --check helloworld.js` | Yes — exit 0 required |
| Unit suite (coverage-visible) | `node --test --test-force-exit --experimental-test-coverage --test-coverage-lines=100 test/unit` | Yes |
| End-to-end suite (spawned process) | `node --test --test-concurrency=1 test/e2e` | Yes |
| Contract probe (optional, post-deploy) | `curl -fsS -o /dev/null -w '%{http_code} %{size_download}' http://127.0.0.1:3000/` expecting `200 14` | On a deployed instance, alerts rather than blocks |

The stage split follows coverage, not taste: the unit stage must be the in-process suite, because only that suite can measure `helloworld.js` (§6.6.1.2), and the end-to-end stage must be serialized, because every spawn suite owns port 3000 (§6.6.2.2).

**Automated triggers.** With no pipeline in place, this table is the trigger set a CI configuration should implement; the "Local equivalent" column makes each one reproducible by hand today.

| Trigger | What runs | Local equivalent |
|---|---|---|
| Push to any branch | Syntax gate plus the full suite | `node --check helloworld.js && node --test --test-concurrency=1` |
| Pull request | Full suite, failing the merge on any failure | Same command, run in a clean checkout |
| Tag or release | Full suite plus the contract probe against the started process | `node helloworld.js` in one shell, then the `curl` assertion in another |
| Pre-push hook (optional) | Syntax gate only, to keep the hook fast | `node --check helloworld.js` |
| Development loop (manual) | Re-run on save, not a gate | `node --test --watch` |

A pre-commit hook is deliberately not recommended as the sole gate: hooks are per-clone and absent from this repository, so they protect one machine rather than the change. The gate that matters is the one on the shared branch, and a missing hook must never be the reason a change ships unverified.

**The one trap that must be configured around.** A gate whose command is a bare `node --test` passes when no test file exists: measured on this runtime, a repository with zero test files produced `tests 0 / pass 0 / fail 0` and exit code 0. A pipeline built on that command silently stops protecting the moment the suite is deleted, moved or renamed. The gate must therefore name the suite path explicitly (as in the table above) or assert a non-zero test count in the reported output.

#### 6.6.2.2 Parallel Test Execution

The runtime supports parallelism — `--test-concurrency=<n>` controls the number of test files executed at once, and files run in separate processes — but this system's literal port makes parallelism unsafe rather than merely unhelpful, and the measured behaviour is unambiguous.

| Configuration | Files | Result |
|---|---|---|
| `--test-concurrency=4`, two suites that both spawn the server | 2 | 2 pass, 1 fail — the second spawner cannot bind port 3000 |
| `--test-concurrency=1`, same two suites | 2 | 3 tests, 3 pass, 0 fail |
| In-process suite only, default concurrency | 1 | 1 pass — but the listener is never released, so the process must be force-exited |

The rule that follows: **any suite that starts the server runs serialized (`--test-concurrency=1`), and the whole run should be serialized while the port remains a literal.** Two suites cannot share the port, the port cannot be redirected (`PORT` is ignored), and no ephemeral-port option exists without a source change — so concurrency here multiplies failure probability without reducing wall time, which is already ~110 ms for the full spawn suite.

Parallelism is recoverable in one of two ways, both of which are decisions rather than test changes: make the port injectable (`PORT` or an argument) and export the server handle, which allows per-worker ports and in-process reuse; or run each parallel worker in its own network namespace or host. Neither is available inside the current artefact, and a suite that emulates them with retry loops should be rejected — a retry would convert a genuine port leak into a green run.

#### 6.6.2.3 Test Reporting Requirements

Reporting is satisfied entirely by the runtime's built-in reporters, so no reporting dependency is needed: `--test-reporter=spec|dot|tap|junit|lcov` with `--test-reporter-destination=<path>` was exercised for each of the first four, and the JUnit reporter was confirmed to emit a `<testsuites>` document with one `<testcase name="…" time="…">` element per test — the form a CI platform consumes for pass/fail and duration trends.

| Report | Format | Consumer |
|---|---|---|
| Human-readable console | `spec` reporter, one line per test | The reviewing engineer |
| Machine-readable results | `junit` XML to a file via `--test-reporter-destination` | CI test-results ingestion, trend history |
| Coverage | `--experimental-test-coverage` summary, optionally `lcov` output | Coverage gate and trend |
| Failures | Assertion message plus stack, on the failing test | Whoever fixes it |

Two reporting requirements are specific to this system. First, **the report must record the runtime version**, because the repository pins none and the observed behaviour (default header set, parser limits, signal exit codes) is a property of the runtime. Second, **tests must not write to the console**, since output from a spawned child that is echoed by the test interleaves with the reporter stream — measured while running the JUnit reporter, where the child's banner and the test's own log lines appeared between XML elements and made the document unusable for ingestion. Child stdout and stderr belong in a buffer that an assertion reads, not in the reporter's channel.

#### 6.6.2.4 Failed Test Handling and Flaky Test Management

**Failed test handling.** The behaviours below were each observed, and each dictates a concrete rule.

| Failure mode | Observed behaviour | Handling rule |
|---|---|---|
| Any assertion fails | Runner exits 1; the failing test is listed with its assertion message and stack | Job fails; no partial pass is acceptable for a suite this small |
| In-process suite run without `--test-force-exit` | Run never terminates (a 5-second wrapper timed out at 124) because the listener keeps the event loop alive | Always pass the flag; set a job-level timeout as a backstop |
| Two suites contend for port 3000 | Second child exits 1 with an unhandled `EADDRINUSE` trace; one test fails | Serialize; treat `EADDRINUSE` in a test as an isolation defect, not a product defect |
| A test fails before teardown | `after` hooks still execute | Keep teardown idempotent, and assert the signal there so a leaked process is caught |
| Teardown assertion fails | Reported as an additional failure alongside the original | Read the first failure as the cause, the teardown failure as a symptom of it |
| A spawned child is left running | The next run fails with `EADDRINUSE` until it is killed | Teardown must always run and must verify the port is free |

No retry mechanism exists in the runtime (v22.23.5 exposes no retry or rerun flag, only `--test-only`, `--test-name-pattern`, `--test-update-snapshots` and `--watch`). That is the correct posture for this system: every failure here is deterministic and reproducible, so a retry would only delay the discovery of a real port leak or a genuine contract change.

**Flaky test management.** There is no flake history to manage, because no suite exists; the risk is nonetheless enumerable, since each source below was observed while validating the patterns. The control column is the required design rule, not a tuning suggestion.

| Flake source | Mechanism | Control |
|---|---|---|
| Fixed sleep before the first probe | Server may not have bound within the sleep; margin depends on host load | Poll stdout for the banner against a deadline (baseline 27–35 ms, deadline 1,000 ms) |
| Parallel spawn suites | Both children race for port 3000 | `--test-concurrency=1`, and one spawn suite per run |
| In-process listener never closed | Run hangs, CI job times out | `--test-force-exit`, plus a job timeout |
| Asserting an exit code of 143 | `child_process` reports `code: null, signal: 'SIGTERM'`; only a shell reports 143 | Assert the signal and discarding the numeric code |
| Tight latency thresholds | Client-observed timing includes host noise | Assert contract behaviours always; keep timing assertions with ≥5× headroom over baseline |
| Console output inside tests | Interleaves with reporter streams and breaks JUnit ingestion | Buffer child output; never log from a test |
| Reused server across scenarios | A bind failure is masked by a server started earlier | One spawn per scenario; assert the banner each time |

The quarantine policy is short because the suite is short: a test that flakes is a defect in the test, fixed in the same change, and is never marked skipped without a linked explanation — a skipped assertion in a fourteen-assertion suite (§6.6.1.2) removes a measurable share of the system's entire regression protection.


### 6.6.3 Quality Metrics

The repository defines no quality metric, target or gate today; the values below are derived from measured behaviour so that each one is attainable and each one is falsifiable. A gate that cannot fail is worse than no gate, and the coverage and discovery pitfalls already recorded in §6.6.1.2 and §6.6.2.1 are exactly the shapes a vacuous gate takes here.

#### 6.6.3.1 Code Coverage and Success-Rate Targets

Coverage for this system is complete or meaningless, with nothing in between: the program has one expression statement, zero branches, zero loops and two functions (the request listener and the listen callback), so a single request plus a successful bind executes every line of it.

| Metric | Target | Basis |
|---|---|---|
| Line coverage of `helloworld.js` | 100% | Measured at 100.00% by the in-process pattern; the file is 1 statement long |
| Branch coverage | 100% | Measured at 100.00%; the program contains no conditional |
| Function coverage | 100% | Measured at 100.00%; two anonymous functions, both exercised |
| Coverage source | In-process suite only | The spawn pattern never lists `helloworld.js` in the report, so it cannot supply a coverage number |
| Coverage of test code | Not gated | Test files are excluded from the threshold by intent; gating them measures the suite, not the product |

Two enforcement rules make the 100% target real. The threshold must be applied to the run that loads the file (`--test-coverage-lines=100` with the in-process suite), and the report must be inspected at least once when the gate is introduced: with a spawn-only suite the same flag reported success at 100% while `helloworld.js` was entirely absent from the report, and with `--test-coverage-include='helloworld.js'` it printed an all-files summary of 100% with no row for the application. Either form would pass forever while measuring nothing.

Success-rate requirements are correspondingly absolute, because the suite is small enough that any tolerated failure hides a real one.

| Requirement | Value | Rationale |
|---|---|---|
| Pass rate on the default branch | 100% of executed tests | Fourteen assertions guard the entire behavioural contract (§6.6.1.2) |
| Tolerated failures per run | 0 | Every failure here is deterministic; there is no environment-dependent path |
| Skipped tests | 0, unless a linked explanation is recorded | One skipped assertion removes ~7% of the regression protection |
| Test count floor | 1 unit suite plus 1 end-to-end suite present and discovered | Guards the `tests 0 / exit 0` vacuous pass measured on a bare `node --test` |
| Requirement traceability | Every F-00n-RQ-nnn with behavioural content maps to a test ID | Mirrors the traceability matrix of §2.5.1, which records that today every row is demonstrated manually |

#### 6.6.3.2 Performance Test Thresholds

No performance objective exists in the repository, and none can be enforced by the program, which measures nothing about itself. The thresholds below are therefore test assertions against recorded baselines, set with headroom wide enough that host noise does not fail a correct build and narrow enough that a real regression does.

| Threshold | Value | Baseline used to derive it |
|---|---|---|
| Time to ready | Banner within 1,000 ms of spawn | 26–46 ms observed across runs; 27–35 ms in the runs for this section |
| Sequential latency | p95 ≤ 5 ms, p99 ≤ 10 ms over 200 loopback requests | p50 0.4 ms, p95 0.5 ms, p99 0.8 ms, max 3.6 ms |
| Concurrency | 50 concurrent requests, all `200` with 14 bytes, within 1,000 ms | 50 requests completed in 21–38 ms wall |
| Shutdown | Exit on `SIGTERM` within 500 ms; port rebindable immediately | Exit observed in 2 ms; no drain phase exists |
| Memory | No per-request growth: RSS after load within the idle baseline plus a small runtime allowance | ~49.8 MB idle, ~57.5 MB after load — runtime allocation, not retention |
| Output volume | stdout stays at 41 bytes per process start regardless of request count | Measured unchanged after 100 and after 200 requests |

The interpretation rule matters as much as the numbers: because the handler performs one constant write and no I/O, a latency regression indicates the host, the network path or a fronting proxy rather than this file. A performance gate should therefore hard-fail on the contract assertions (status, body bytes, digest, banner, exit signal) and treat latency thresholds as a reported advisory unless the failure persists across runs.

#### 6.6.3.3 Quality Gates

Four gates cover the whole of what can go wrong with this artefact; a fifth is optional and belongs to a deployment rather than to the repository.

| Gate | Command | Pass criterion |
|---|---|---|
| G1 — syntax | `node --check helloworld.js` | Exit 0; the file parses as a single statement |
| G2 — contract and coverage | `node --test --test-force-exit --experimental-test-coverage --test-coverage-lines=100 test/unit` | All tests pass; `helloworld.js` at 100/100/100 |
| G3 — process lifecycle | `node --test --test-concurrency=1 test/e2e` | All tests pass; no `EADDRINUSE`; port released after each scenario |
| G4 — artefact containment | `git ls-files` inventory compared against the expected two-path set | No manifest, lockfile, dependency directory or configuration file appears |
| G5 — deployed contract (optional) | `curl` assertion of `200` and 14 bytes, or a body-digest comparison | Status 200, 14 bytes, md5 `bea8252ff4e80f41719ea13cdf007273` |

Each gate catches a distinct class of change, which is why none is redundant: G1 catches a broken edit before anything runs; G2 catches a changed greeting, a changed port or a lost response header; G3 catches a leaked process, a lost shutdown path or a second-instance regression; G4 catches the introduction of a dependency, manifest or pipeline file that the documented architecture forbids; G5 catches an edited source or a different service answering the port in a real deployment.

Two configuring rules keep the gates honest. A gate must name what it runs (never a bare `node --test`, which exits 0 with zero tests), and a gate must fail closed — a suite that cannot find its files is a failure, not a pass. Where a platform supplies retries, they must be capped at one and recorded in the report, because for this system a flaky result is a defect in the test (§6.6.2.4).

#### 6.6.3.4 Documentation and Security Testing Requirements

**Documentation requirements.** Because the delivery's own value is its documentation, documentation accuracy is a quality metric with a testable form.

| Documentation requirement | Testable assertion |
|---|---|
| Every command in the README runs as written | `node helloworld.js` starts the service and prints the banner from a clean checkout |
| The README's "Install: none" claim holds | No manifest, lockfile or dependency directory exists in the tracked tree |
| Every documented byte is exact | Banner 41 bytes, body 14 bytes, digest `bea8252ff4e80f41719ea13cdf007273` |
| No placeholder or unfinished marker ships | A scan of every tracked file returns no TODO, FIXME or placeholder marker |
| The runtime prerequisite is stated wherever a reader needs it | The Node release used by the gate is recorded in the test report, since the repository pins none |
| Test documentation states what it does not cover | The uncovered list of §6.6.3.5 appears with the suite, so a reader never over-reads a green run |

**Security testing requirements.** There is no authentication, no authorization, no session, no input parsing and no data store, so conventional security testing (credential handling, injection, authorization bypass, session fixation) has no target. The residual surface is exposure and information disclosure, and it is testable in a short, specific set.

| Security concern | What the test must establish |
|---|---|
| Network exposure of the wildcard bind | The port answers on the host interface, not only on loopback — confirming the exposure that must be compensated for by a firewall, private network or proxy-only ingress |
| Injection and reflection | An encoded-script path and a request payload are never reflected or interpreted; the response is byte-identical to a plain `GET /` |
| Absence of transport security | The service speaks plaintext HTTP only; no certificate, no TLS option and no key material exists in the tree |
| Secret and credential hygiene | No credential, token, key or connection string appears in any tracked file; the only URL is the loopback banner |
| Information disclosure through diagnostics | The `EADDRINUSE` trace on stderr carries the runtime version and an absolute host path, so stderr must be retained by the supervisor rather than returned to a client |
| Denial of service | No rate limit, no connection cap and no timeout exist in the program, so the test records that availability protection is the fronting proxy's responsibility, not the service's |
| Data protection | Nothing is stored, so no data-at-rest control is testable; the body is a compile-time constant |

Security testing for this system is therefore an assertion about configuration and exposure, not about code paths — and its output is a deployment requirement (restrict the port) rather than a code fix, because the program cannot narrow its own bind without a source change.

#### 6.6.3.5 Test Execution Resource Requirements

The suite is small enough that resource planning is trivial, but stating it makes the gate reproducible on any runner, including a laptop and a free CI tier.

| Resource | Requirement | Basis |
|---|---|---|
| Compute | One CPU core, one process for the runner plus one spawned guest at a time | Suites are serialized; the full spawn suite ran in 110.6 ms |
| Memory | ~60 MB for the service process plus the runner's own footprint | Service RSS measured ~49.8 MB idle, ~57.5 MB after load |
| Network | Loopback, plus the host interface for the wildcard-bind assertion; no egress | The program makes no outbound connection |
| Ports | TCP 3000 free, one instance per host | The port is a literal in the source |
| Disk | None written by the suite or the program | No file, log or temp artefact is produced; `git status` stays clean |
| Browser (optional) | One headless browser launch for four navigations | The only client-side assertion in the harness |
| Runtime | A Node.js release that parses arrow functions and provides the built-in test runner; v22.23.5 verified | Required for `--test`, coverage flags and reporters |

**Explicitly uncovered by any test.** Recorded here so a green run is never read as more than it is: how a Markdown host renders the README; IPv6 loopback (unreachable in the observation environment, `[::1]:3000` refused); clients that demand a declared `Content-Type` (none is sent); sustained load or multi-instance hosting (the literal port forbids a second instance per host); and any behaviour of a fronting proxy or gateway, which belongs to that component's own test layer.


### 6.6.4 Required Diagrams

Three diagrams cover the areas this section's scope requires. Each carries the identifier used to reference it and a note stating what it establishes; the commands and thresholds they show are the ones measured in §6.6.2 and §6.6.3, not illustrative placeholders.

#### Diagram 6.6-1 — Test Execution Flow

Shows the gate sequence from a change to a verdict, including the two decision points at which a suite can appear to pass while proving nothing.

```mermaid
flowchart TD
    Start(["Change pushed or pull request opened"]) --> Syntax{"G1 node --check<br/>exits 0?"}
    Syntax -->|"no"| Fail["Gate fails<br/>nothing executed"]
    Syntax -->|"yes"| Unit["G2 in-process suite<br/>node --test --test-force-exit"]
    Unit --> Coverage{"helloworld.js measured<br/>at 100 line and branch?"}
    Coverage -->|"no"| Fail
    Coverage -->|"yes"| Serial["G3 spawn suite<br/>--test-concurrency=1"]
    Serial --> PortFree{"Port 3000<br/>bindable now?"}
    PortFree -->|"no"| Leak["Leaked process from an<br/>earlier run"]
    Leak --> Fail
    PortFree -->|"yes"| Spawn["Spawn node helloworld.js<br/>capture stdout and stderr"]
    Spawn --> Ready{"41-byte banner within<br/>1000 ms?"}
    Ready -->|"no"| Trace["Attach stderr trace to<br/>the failure record"]
    Trace --> Fail
    Ready -->|"yes"| Probe["Probe socket: 200 and<br/>14 bytes across paths and methods"]
    Probe --> Stop["SIGTERM, assert signal,<br/>confirm port released"]
    Stop --> Contain{"G4 containment:<br/>expected tracked paths only?"}
    Contain -->|"no"| Fail
    Contain -->|"yes"| Pass(["Pass: junit report plus coverage<br/>tagged with the runtime version"])
```

What it establishes:

- Both vacuous-pass traps are explicit decision nodes: coverage must be *measured* on `helloworld.js` (not merely reported), and the port must be free before a spawn suite starts, otherwise a leaked child from an earlier run fails the next run for the wrong reason.
- The in-process suite runs before the spawn suite because it supplies the coverage evidence and needs no port; the spawn suite then runs alone, which is the only serialization the literal port allows.
- Every failure path converges on the same verdict, and the ready check carries the stderr trace into the record, since the `EADDRINUSE` trace is the only diagnostic text this system ever produces.
- The pass node carries two artefacts, the JUnit document and the coverage summary, and stamps the runtime version — necessary because the repository pins no runtime.

#### Diagram 6.6-2 — Test Environment Architecture

Shows the three layers a test run spans and which of them the repository supplies: it supplies the guest only.

```mermaid
flowchart LR
    subgraph RunnerLayer["Test runner process - node --test"]
        SuiteFiles["Suite files<br/>test/unit, test/e2e"]
        AssertLib["node:assert/strict<br/>node:crypto digest"]
        Capture["Captured child stdout<br/>and stderr buffers"]
        Report["Reporters: spec, junit<br/>coverage summary"]
    end
    subgraph GuestLayer["System under test - spawned child"]
        GuestProc["node helloworld.js<br/>RSS about 50 to 58 MB"]
        GuestBanner["stdout: 41-byte banner<br/>once per start"]
        GuestTrace["stderr: EADDRINUSE trace<br/>only on a failed bind"]
    end
    subgraph HostLayer["Host environment - supplied by operator or CI"]
        Runtime["Node.js runtime<br/>v22.23.5 verified, unpinned"]
        Socket["TCP port 3000<br/>one instance per host"]
    end
    subgraph ClientLayer["Client layer - optional"]
        HeadlessBrowser["Headless browser<br/>four navigations"]
        ContractProbe["curl contract probe<br/>status 200 and 14 bytes"]
    end
    SuiteFiles -->|"spawn with piped stdio"| GuestProc
    GuestBanner --> Capture
    GuestTrace --> Capture
    Capture --> AssertLib
    AssertLib --> Report
    Runtime --> GuestProc
    GuestProc --> Socket
    Socket --> HeadlessBrowser
    Socket --> ContractProbe
```

What it establishes:

- The repository contributes exactly one box, the guest process; the runtime, the port and every client are supplied outside it, which is why a test run needs no install, no configuration and no fixture.
- The guest writes two streams and nothing else, so all assertions read either a captured stream or the socket — there is no third observation channel to instrument.
- The runner never shares a process with the guest, which is what makes the spawn pattern blind to coverage and the in-process pattern necessary for it (§6.6.1.2).
- Both optional clients reach the same socket, so the browser check and the `curl` probe assert the same 14 bytes from different stacks rather than different behaviour.

#### Diagram 6.6-3 — Test Data Flow

Shows where the five literal constants originate and which assertion each one drives, making visible that this suite has no fixtures and no generated data.

```mermaid
flowchart TD
    subgraph Constants["Test data - literal constants, no fixture file"]
        K1["Port 3000"]
        K2["Body: Hello, World! plus LF, 14 bytes"]
        K3["Digest: md5 bea8252ff4e80f41719ea13cdf007273"]
        K4["Banner: 41 bytes on stdout"]
        K5["Header set: Date, Connection,<br/>Keep-Alive, Content-Length 14"]
    end
    subgraph Exchange["Wire and process exchange"]
        Req["Probe request<br/>method and path varied"]
        Resp["Response: 200 with constant body"]
        Out["stdout banner"]
        Sig["Exit signal from SIGTERM"]
    end
    subgraph Assertions["Assertion layer"]
        A1["Byte equality on the body"]
        A2["Digest identity across restarts"]
        A3["Banner equality"]
        A4["Signal observed and port released"]
    end
    Verdict(["Gate verdict"])
    K1 --> Req
    Req --> Resp
    K2 --> A1
    K5 --> A1
    Resp --> A1
    K3 --> A2
    A1 --> A2
    K4 --> Out
    Out --> A3
    Sig --> A4
    A2 --> Verdict
    A3 --> Verdict
    A4 --> Verdict
```

What it establishes:

- Every input to every assertion is a constant taken from the source or the wire, so the suite has no test data to seed, refresh, mask or clean up — the constants *are* the contract, and editing one is a source change rather than a test-data change.
- The digest assertion sits downstream of the byte assertion on purpose: byte equality localises a failure to the body, while digest identity proves the bytes did not change across a restart.
- The port is the only input that is not compared but consumed — it selects the socket the probe targets, which is also the reason two suites cannot run at once.
- Teardown feeds a verdict of its own: a suite that serves correctly but leaks the listener or fails to exit is a failing run, not a passing one with a warning.


### 6.6.5 References

- `helloworld.js` — the entire system under test and the source of every testable fact in this section: the literal port `3000`, the wildcard bind, the constant 14-byte body written by `res.end`, the 41-byte `console.log` banner inside the listen callback, the absence of any export, signal handler, error listener or request inspection. Establishes that the file has no callable surface (so tests must use the in-process or spawn pattern), that the port cannot be injected (so suites cannot overlap), and that no write path exists (so teardown has nothing to clean up).
- `""` (repository root) — established that the working tree holds exactly one file with no sub-folder, no `package.json`, no lockfile, no `test/` directory, no CI configuration, no lint configuration and no `.blitzyignore`. Basis for the absence findings throughout §6.6.1 and for the pipeline design in §6.6.2.1.
- Git history across all refs (`git ls-tree -r <ref>`, `git rev-list --objects --all`, `git log --all --name-only`, `git show-ref`, `git config --get core.hooksPath`) — established the complete set of paths ever committed: `helloworld.js`, `README.md` and one project-guide document. Confirms that no test file, runner configuration, workflow or hook has ever existed on any branch, and that `core.hooksPath` is unset with a clean working tree.
- `README.md` (commit `29dfc01`, present on `origin/jr_br-16nov_1`, not in the current tree; 117 bytes, five lines) — recorded "Install: none — the project has no dependencies and no package manifest" and the single start path `node helloworld.js`. Basis for the environment requirement in §6.6.1.3 that a test phase needs no install step, and for the documentation assertions in §6.6.3.4.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, not in the current tree) — source of the existing manual harness in §6.6.1.1 (100 checks: 36 documentation conformance, 52 HTTP request handling, 6 process lifecycle, 2 static syntax, 4 browser, all passing, with its tools listed as POSIX `diff`/`cmp`/`od`/`grep`, `curl` 8.x, shell, `node --check` and headless Chrome), of its "Not Covered" list reused in §6.6.3.5, and of the risk register entry naming the missing smoke-test gate that §6.6.2 operationalises.
- [local] Prototype suites executed against the tracked `helloworld.js` on Node v22.23.5, with test files written only under `/tmp` so the checkout stayed clean — established the two admissible patterns and their measured behaviour: the spawn pattern (banner-gated readiness, `node:http` probe, `SIGTERM` teardown) passing 2/2 in 110.6 ms with start-to-banner 27–35 ms and shutdown in 2 ms; the in-process pattern passing 1/1 in 100 ms and requiring `--test-force-exit` (a 5-second wrapper without the flag timed out at 124); `child_process` reporting `code: null, signal: 'SIGTERM'` while a shell reports 143; built-in coverage reporting `helloworld.js` at 100.00 line/branch/function in-process and never listing it when spawned; `--test-coverage-lines=100` passing vacuously against the spawn pattern and `--test-coverage-include='helloworld.js'` printing an all-files 100% with no application row; `--test-concurrency=4` over two spawn suites failing 1 of 3 tests on port contention while `--test-concurrency=1` passed 3/3; `node --test` with no test files exiting 0 at `tests 0`; `node --test <directory>` failing with `MODULE_NOT_FOUND` while bare `node --test` from the project root discovered `test/*.test.mjs` successfully; `node --check helloworld.js` exiting 0; the response body measuring 14 bytes with md5 `bea8252ff4e80f41719ea13cdf007273` and the banner 41 bytes; and a child's echoed stdout interleaving into the `junit` reporter output.
- [local] Keyword scan of the only source file and of every path ever committed, for `jest`, `mocha`, `vitest`, `node:test`, `assert`, `supertest`, `c8`, `nyc`, `coverage`, `eslint`, `prettier`, `describe(`, `it(`, `test(` — no match in any tracked file, establishing the absence of test tooling against the code that exists rather than against files found by name.
- [local] Runtime capability probe (`node --help`) — established the built-in toolchain this section specifies: `--test`, `--test-reporter=spec|dot|tap|junit|lcov`, `--test-reporter-destination`, `--test-concurrency`, `--test-only`, `--test-name-pattern`, `--test-update-snapshots`, `--test-force-exit`, `--experimental-test-coverage` with `--test-coverage-lines`/`-branches`/`-functions`/`-include`/`-exclude`, `--experimental-test-module-mocks`, `--experimental-test-isolation`, `--watch`, and the absence of any retry or rerun flag.
- Sections of this specification consulted for consistency: §2.2 and §2.5 (requirement identifiers F-001-RQ-001 to F-006-RQ-004 and the record that every requirement is demonstrated manually), §3.6 (no build, no pipeline, no test runner, `node --check` as the only automated gate, runtime v22.23.5 unpinned), §5.4 (recorded performance baselines, error-handling boundaries, authentication and exposure posture used by the security requirements), §6.5 (signal inventory, body digest, exit-status semantics and diagram-numbering convention reused here).
- No external or web sources were consulted; every statement in this section derives from the repository, from the documentation refs it carries, or from direct execution of the tracked source on the verified runtime.


# 7. User Interface Design

## 7.1 UI Determination: No User Interface Required

**No user interface required.**

`Simple_JS_2` defines no user interface. The repository holds one source file, `helloworld.js` (142 bytes on the default branch `jr_br_22dec` and `main`; 242 bytes with a JSDoc summary line on the two documentation refs), whose entire behaviour is a constant HTTP reply:

```javascript
require('http').createServer((req,res)=>res.end('Hello, World!\n')).listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'));
```

There is no markup, no stylesheet, no client-side script, no template, no view layer, no component tree, no image, icon or font asset, and no static-file directory anywhere in the working tree, in any local or remote branch, or anywhere in the repository's full history. A history-wide path enumeration returns exactly three paths — `helloworld.js`, `README.md` and `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — and a history-wide grep for `html` and `css` matches only the project guide's own sentence recording the absence of a UI. The response is never negotiated, never templated and never varies: a request carrying a browser's `Accept: text/html,application/xhtml+xml,...` header and a `Mozilla/5.0` user agent receives precisely the bytes every other client receives.

| UI attribute | Finding | Evidence |
|---|---|---|
| UI source files | Zero | Only `helloworld.js` is tracked on `jr_br_22dec`, `main` and `origin/main` |
| Markup / styling / client script | None | No `.html`, `.htm`, `.css`, `.scss`, `.jsx`, `.tsx`, `.vue`, `.svelte`, `.ejs`, `.hbs`, `.pug` file in any branch |
| Templates or view engine | None | Handler calls `res.end` with a string literal; no renderer is required, configured or present |
| Static assets (images, icons, fonts) | None | No `.svg`, `.png`, `.jpg` file; `/favicon.ico` is answered with the 14-byte greeting rather than an icon |
| Client build tooling | None | No `package.json`, lockfile, bundler config or transpiler config in the tree |
| Content negotiation | None | Response is byte-identical for any `Accept`, `Accept-Language` or `User-Agent` |
| Response type declaration | None | No `Content-Type` header, so no browser rendering mode is selected by the server |

**The one human-visible surface.** A browser pointed at `http://127.0.0.1:3000/` does display something, but what it displays is a side effect of the browser's own default handling of an untyped response, not a designed interface. The server sends `HTTP/1.1 200 OK` with `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5` and `Content-Length: 14`, and no `Content-Type`, `charset`, `Cache-Control`, `ETag`, `Last-Modified`, `Set-Cookie` or `Content-Language` header. The browser therefore infers `text/plain` and renders the 14 ASCII bytes `Hello, World!` plus one newline in its default plain-text presentation. The project's own runtime validation records the same result — `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` states "❌ **No user interface exists** — the server returns raw text with no HTML, CSS or client-side code, so there is no screen-level interface to verify", alongside "✅ **Browser rendering** — four navigations rendered exactly `Hello, World!` as preformatted plain text, with no console message, no failed request and no script execution".

```mermaid
flowchart LR
    subgraph Client["Client tier (not provided by this repository)"]
        Browser["Browser navigation<br/>or any HTTP client"]
        DefaultRender["Browser default plain-text rendering<br/>preformatted Hello, World!"]
    end
    subgraph Server["Server tier (the entire application)"]
        Listener["Inline anonymous request listener<br/>res.end of constant string"]
        Body["200 OK, Content-Length 14<br/>no Content-Type"]
        Listener --> Body
    end
    Browser -->|"any method, any path<br/>greeting never varies"| Listener
    Body -->|"14 ASCII bytes"| DefaultRender
```

Consequently the remaining sub-sections of this document record the absence of each UI concern rather than describing an implementation, and each cites the repository evidence that establishes the absence.


## 7.2 Core UI Technologies

No UI technology is involved in this project, on either side of the connection.

**Server side.** The only technology that participates in producing the human-readable output is the Node.js built-in `http` module, loaded by `require('http')` at `helloworld.js:1`. It supplies `createServer` and the server's `listen`; nothing else is imported, and no manifest, framework, template engine or static-file middleware is present. The project declares no `package.json`, so no UI-oriented package could be installed without first adding the manifest the recorded scope forbids (see §1.3 and §3.1.3).

**Client side.** The repository provides no client technology whatsoever. There is no HTML document to parse, no CSS to apply, no JavaScript to execute and no asset to fetch. Every rendering decision observed in a browser belongs to the browser's user-agent defaults, not to this codebase.

| UI technology layer | Typical role | Present in this repository | Evidence |
|---|---|---|---|
| Markup language | Structure a document (HTML/XHTML) | No | No `.html`/`.htm` file in any branch or in full history; no `<` character anywhere in `helloworld.js` |
| Styling language | Layout, colour, typography (CSS/SCSS) | No | No `.css`/`.scss` file; history-wide grep for `css` matches only the project guide's statement that no UI exists |
| Client-side runtime | DOM behaviour, state, events (vanilla JS, React, Vue, Svelte) | No | No `.jsx`, `.tsx`, `.vue`, `.svelte` file; the sole `.js` file is server-side and starts a listener |
| Templating / server-side view engine | Compose rendered output per request (EJS, Handlebars, Pug, JSX-SSR) | No | The handler writes a string literal through `res.end`; no `.ejs`, `.hbs`, `.pug` file and no view directory |
| Static asset pipeline | Serve and version images, icons, fonts | No | No image, icon or font file; `/favicon.ico` returns the greeting body instead of icon bytes |
| Build / transpile toolchain | Bundle, minify, polyfill client code | No | No `package.json`, lockfile, bundler or transpiler configuration in the tree |
| Accessibility or i18n layer | Landmarks, ARIA, locale catalogs | No | No markup to annotate, no locale resource, and no `Accept-Language` handling in the handler |
| Design-system library | Shared components and tokens | No | No dependency of any kind is declared or vendored |

The only technology that a user's browser supplies — HTML parsing engine, CSS engine, JavaScript engine, default stylesheet — is not this project's technology and is not configured, constrained or tested by it. A browser receiving this response has nothing to parse as a document and nothing to execute; it falls back to plain-text presentation.


## 7.3 UI Use Cases

The repository defines no UI use case. No user story, persona, journey, wireframe, prototype, acceptance criterion or design reference exists in the tree, and the entry document `README.md` — five lines on the documentation refs — limits itself to "Install: none — the project has no dependencies and no package manifest." and "Run: `node helloworld.js`". The only use cases the system supports at all are the non-UI, protocol-level ones catalogued in §2.1 Feature Catalog: accept a connection, answer any request, announce readiness, run without setup, shut down cleanly.

| Candidate UI use case | Supported | Why not |
|---|---|---|
| Navigate between screens or views | No | One response exists, identical for every path; there is no second destination to navigate to |
| Enter and submit data through a form | No | No markup, no form, no input element; posted bodies are ignored and never read from `req` |
| Sign in, register or manage a profile | No | No authentication, session, cookie or identity concept; `Set-Cookie` is never sent |
| View a list, table, chart or dashboard | No | No state is held, no data source exists, and the body is a 14-byte constant |
| Search, filter or sort | No | Query strings are never parsed — `/q?x=1` answered 200 with the same bytes |
| Read notifications, errors or validation feedback | No | The program has no error path; every request yields 200 and no failure message is ever rendered |
| Personalise or localise the display | No | No locale, preference or `Accept-Language` handling; the greeting is a fixed English string literal |
| Configure the display theme or layout | No | No styling surface exists for a user to influence |

**The single human-facing scenario that does exist** is not a UI use case but a diagnostic one: a person opens `http://127.0.0.1:3000/` in a browser to confirm that the process is running and reachable, and sees the greeting rendered as plain text. The project guide records exactly this — "✅ **Browser rendering** — four navigations rendered exactly `Hello, World!` as preformatted plain text, with no console message, no failed request and no script execution". That action exercises the wire protocol through a browser's presentation layer; it does not exercise an interface this repository supplies.

If a UI were ever required, its use cases would have to be authored first: the repository holds no source from which UI requirements could be derived, and creating them would extend the recorded scope rather than document it.


## 7.4 UI / Backend Interaction Boundaries

There is no UI/backend boundary in this system, because there is no separate UI tier. The single process in `helloworld.js` is simultaneously the whole backend and the source of everything a client displays. What would otherwise be an interface contract between client and server collapses into the HTTP response envelope the listener writes on port 3000.

**The physical boundary.** The only integration surface is a TCP socket bound to port 3000 on all interfaces when the process starts with `node helloworld.js`. The startup banner advertises `http://127.0.0.1:3000/`, while the bind itself passes no host argument to `listen(3000, ...)`, so the server is reachable on non-loopback addresses as well. Everything a browser sends crosses that socket; nothing else connects the two sides.

**The behavioural boundary.** The handler receives `req` and never reads it. Method, URL, query string, headers, cookies and body are all ignored, so no attribute of a client request can influence the output. The reply is fixed at the code level, not negotiated at the boundary:

| Interface attribute | Observed behaviour |
|---|---|
| Transport / protocol | HTTP/1.1 over TCP, port 3000, keep-alive with `timeout=5` |
| Request fields consumed | None — `req` is passed to the listener and never dereferenced |
| Response status | `200 OK` for every path and every method (GET, POST, PUT, DELETE, OPTIONS, PATCH all verified 200; HEAD returns 200 with the body suppressed by HTTP itself) |
| Response headers | `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` — no others |
| Response body | `Hello, World!` plus one LF, 14 ASCII bytes, byte-identical across requests, paths, methods and restarts |
| Payload format | Untyped plain text; no `Content-Type` is declared, and no JSON, XML or HTML schema is produced |
| Content negotiation | Absent — a browser-style `Accept: text/html,application/xhtml+xml,...` request receives the same bytes |
| CORS | Absent — no `Access-Control-Allow-Origin` or related header, so a cross-origin `fetch`/XHR from browser script would be refused by the browser while top-level navigation succeeds |
| Cookies / sessions | Absent — no `Set-Cookie`, no `Cookie` parsing, no session store |
| Authentication / authorization | Absent — any client that reaches the port reads the greeting |
| Error signalling | Absent — there is no error status, no error page and no failure branch; a client cannot distinguish success from failure through the interface |
| Caching | Absent — no `Cache-Control`, `ETag`, `Last-Modified` or `Expires` |
| API versioning / schema contract | Absent — no version segment, no documented request or response schema beyond the constant body |

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser (no app code)
    participant S as helloworld.js listener
    U->>B: enter http://127.0.0.1:3000/ (possibly /favicon.ico next)
    B->>S: GET / with Accept text/html, UA Mozilla
    S-->>B: 200 OK, Content-Length 14, no Content-Type
    Note over S: req is never read<br/>response is a string literal
    B->>B: infer text/plain, render default plain-text view
    B->>S: GET /favicon.ico
    S-->>B: 200 OK, 14-byte "Hello, World!" instead of icon bytes
    B-->>U: preformatted Hello, World!, no script, no console output
```

**Implication for any future client.** A consumer of this service cannot build a meaningful interface on it as it stands: it exposes no data, no error channel, no content type and no origin policy. Any real UI would require a new server-side contract — typed responses, status semantics, at minimum — and therefore lies outside the recorded scope rather than inside an undocumented part of it.


## 7.5 UI Schemas

No UI schema exists, in any sense of the term. The repository declares no component props, no state or store shape, no route schema, no form or validation schema, no design token set and no client data contract — because it declares no client code at all. There is likewise no machine-readable interface description: no OpenAPI/Swagger document, no JSON Schema, no GraphQL SDL, no Protocol Buffers definition and no TypeScript declaration file in any branch.

| Schema category | Present | Evidence |
|---|---|---|
| Component / props schema | No | No component definition of any kind; no `.jsx`, `.tsx`, `.vue`, `.svelte` file |
| View-model or store state shape | No | No state, no reducer, no store, no client session |
| Route schema / screen map | No | No router; the listener matches no path and answers all paths identically |
| Form or input validation schema | No | No input is collected or read; `req` is never dereferenced |
| API request/response schema (OpenAPI, JSON Schema, protobuf) | No | No specification file in the tree; the only contract is the constant body in `helloworld.js:1` |
| Type declarations | No | No `.d.ts`, no `tsconfig.json`, no JSDoc `@param`/`@returns` tags — the documentation refs carry a single tag-free summary line |
| Design tokens / theme schema | No | No CSS, no token file, no theme configuration |

The nearest thing to a schema this system possesses is the fixed HTTP response envelope, which is fully described by four lines of observable output: status `200 OK`; headers `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`; no `Content-Type`; and a body of exactly the bytes `Hello, World!` followed by LF. That envelope is not declared anywhere in the code — it is a consequence of `res.end` being passed a string literal (Node supplies the default headers, `Content-Length` follows from the 14-byte payload) — so it exists as behaviour rather than as a documented or validated contract. §7.4 tabulates it in full.


## 7.6 Screens Required

No screens are required by this system, and none exist. A screen inventory cannot be derived from the repository because there is no markup, no view layer and no navigation structure from which screens could be enumerated: a history-wide search finds no `.html`, `.htm`, `.jsx`, `.tsx`, `.vue`, `.svelte`, `.ejs`, `.hbs` or `.pug` file on any branch.

| Screen-inventory attribute | Finding |
|---|---|
| Number of screens | Zero |
| Screen names / identifiers | None — nothing in the code, README or project guide names a screen |
| Route table | One implicit catch-all: every path (`/`, `/a/b/c`, `/q?x=1`, `//double`, `/trailing/`, `/favicon.ico`, `/does/not/exist/deeply`) maps to the same response — verified across all of them |
| Navigation graph | Empty; no link, redirect or `Location` header exists, so no destination can be reached from any other |
| Landing / entry screen | None designed; a browser navigating to `http://127.0.0.1:3000/` renders the greeting through its own plain-text fallback |
| Error, empty, loading or 404 screens | None — there is no 404 path, no empty state, no loading state and no error screen; every request yields 200 |
| Modal, dialog, overlay | None |
| Responsive / breakpoint variants | None defined; the single 14-byte line cannot overflow any viewport width |
| Screenshots, mockups or design references | None in the repository |

**What a user actually sees.** A browser that loads `http://127.0.0.1:3000/` displays `Hello, World!` as one line of preformatted text in the browser's default presentation for an untyped response, and additionally issues `GET /favicon.ico`, which the same catch-all listener answers with the 14-byte greeting rather than icon bytes — so no custom tab icon can appear. The project guide records the same outcome for four navigations: "rendered exactly `Hello, World!` as preformatted plain text, with no console message, no failed request and no script execution". That view is the browser's artefact, not a screen this project defines or owns.


## 7.7 User Interactions

No user interaction is defined, supported or observable beyond browser-level navigation. The application registers no event listener, binds no keyboard or pointer handler, defines no form control, exposes no focusable element and ships no client-side script — its only JavaScript runs in the Node process, not in the browser.

| Interaction class | Present | Behaviour observed |
|---|---|---|
| Click, tap, hover, focus, drag | No | No interactive element exists in the response; the browser's plain-text view offers nothing to activate |
| Keyboard input or shortcuts | No | No handler is registered anywhere; keystrokes reach only the browser chrome |
| Form submission | No | No form is delivered; a posted body is accepted and ignored — `POST /some/deep/path` with a body returned the same 14 bytes |
| Link following / client-side routing | No | The response contains no `href`, no redirect and no router |
| Query-parameter driven change | No | `/q?x=1` answered identically to `/`; the query string is never parsed |
| Method-driven change | No | GET, POST, PUT, DELETE, OPTIONS and PATCH all returned 200 with the identical body; HEAD returned 200 with the body suppressed by HTTP |
| Header, cookie or language driven change | No | `Accept`, `User-Agent` and `Accept-Language` are never read; no cookie is set or consumed |
| State transition after interaction | No | The program holds no state between requests, so no interaction could change a later response |
| Real-time push (WebSocket, SSE) | No | Only `http.createServer` is used; no upgrade path, no event stream, no timer-driven output |
| Client-visible feedback on failure | No | There is no failure branch; the only runtime failure is an `EADDRINUSE` trace on stdout/stderr at startup, which no browser sees |

**The only interactions a person can perform** are those the browser itself offers around the request: typing the URL, pressing reload, using back/forward, or opening the same address from another tab. Each produces the identical result because the server's contribution is a constant. Navigation is therefore effectively idempotent and stateless by construction rather than by design — repeated requests were verified byte-identical, and the response is identical after a process restart.


## 7.8 Visual Design Considerations

The project specifies no visual design, because it delivers no designed surface. Every visible property a user perceives originates in the browser's handling of an untyped plain-text response, not in this codebase: there is no stylesheet, no font declaration, no palette, no spacing scale, no grid, no breakpoint, no icon set and no brand asset anywhere in any branch.

| Visual attribute | What determines it | What the project specifies |
|---|---|---|
| Rendering mode | Browser's inference from the missing `Content-Type` — the project guide records `text/plain`, decoded as windows-1252 | Nothing; no `Content-Type` is sent |
| Typography | Browser default for plain text (typically a monospace preformatted presentation) | Nothing; no font family, size, weight or line-height is declared |
| Colour and contrast | Browser default text and canvas colours for the plain-text view, which a user's theme or dark mode may invert | Nothing; no colour value exists in the repository |
| Layout and spacing | Browser default document padding around the text node | Nothing; no margin, padding, width or max-width is declared |
| Content copy | One fixed string literal, `Hello, World!` plus LF, 14 ASCII bytes, English, repeated identically for every request | The string is the system's core property (§1.2.2), not a design choice that can be edited freely |
| Character set behaviour | All 14 bytes are ASCII, so the missing charset declaration cannot change any glyph — UTF-8 and windows-1252 decode identically here | Nothing; no `charset` parameter is emitted |
| Iconography / favicon | `/favicon.ico` is answered with the greeting body, containing no image bytes; no custom tab icon can be shown | Nothing; no icon file exists |
| Responsiveness | Not applicable — a single 14-byte line cannot wrap or overflow at any viewport width | No breakpoint or responsive rule |
| Dark mode / theming | Browser and OS preference only | No theme tokens, no `prefers-color-scheme` handling |
| Caching presentation | No `Cache-Control`, `ETag`, `Last-Modified` or `Expires`, so refresh behaviour is the browser's default heuristic | Nothing |
| Localisation and RTL | Not applicable — the body is a fixed English literal and no locale header is read | No locale resources, no `dir` attribute, no translated strings |
| Accessibility | Only what the browser gives untyped text: the greeting is exposed to assistive technology as text, with no headings, landmarks, labels, focus order or skip targets to provide | No ARIA, no semantics, no contrast or zoom guarantees, and no accessibility testing |
| Branding | None visible; the name `Simple_JS_2` appears only in `README.md`, which is documentation rather than an interface | No logo, no product name, no footer, no metadata |

Because the visual result is entirely the browser's default, it is not reproducible or testable from the repository: the same bytes may appear in a different font, colour or spacing across browsers, platforms and user themes. The project records the observable outcome only as a functional check — "✅ **Browser rendering** — four navigations rendered exactly `Hello, World!` as preformatted plain text" in `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — and makes no claim about appearance.

Should a visual interface ever be required, it would first require the project constraints to change: the recorded scope forbids adding a manifest, a dependency, a test or a configuration file (§1.3.2), and §3.1.2 treats a single-language, single-file program as the only shape those constraints permit. Any stylesheet, font, icon or markup asset would be a scope extension, not a design detail.


## 7.9 References

- `helloworld.js` — the entire application (142 bytes on `jr_br_22dec`/`main`, 242 bytes with a JSDoc summary line on the documentation refs): supplies the `http.createServer` listener, the constant `res.end('Hello, World!\n')` body, the `listen(3000, ...)` bind and the startup banner; establishes that no markup, stylesheet or client script is served and that `req` is never read.
- `README.md` — present on `jr_br-16nov_1` and `blitzy-380feb27-8694-4752-8839-b884419c6960`, five lines / 117 bytes: establishes that the only documented operations are "Install: none" and "Run: `node helloworld.js`", and that no UI, screen or interaction is described.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` — the project's own runtime validation: establishes "❌ **No user interface exists** — the server returns raw text with no HTML, CSS or client-side code", the four-navigation browser rendering result (preformatted plain text, no console message, no failed request, no script execution) and the missing-`Content-Type` / windows-1252 inference.
- `blitzy/documentation/` — folder holding only project documentation; contains no source, markup or UI asset.
- `blitzy/` — folder whose sole descendant is the documentation directory; confirms the tree holds no application, static or client directories.
- Git refs examined for completeness: `jr_br_22dec`, `main`, `origin/HEAD`, `origin/main`, `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`, `origin/jr_br-16nov_1` — the union of all tracked paths is `helloworld.js`, `README.md` and the project guide; a history-wide object enumeration (`git rev-list --all --objects`) and a history-wide grep for `html`/`css` return no UI source of any kind.
- Live response probes against `node helloworld.js` on Node.js v22.23.5 — established the exact presentation payload: `HTTP/1.1 200 OK` with `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` and no `Content-Type`; identical 14-byte ASCII body for `GET /`, `HEAD /`, `POST /some/deep/path` with a body, `GET /favicon.ico`, and a browser-style `Accept`/`User-Agent` request.

No web sources were consulted for this section; every statement rests on the repository files and direct runtime observation listed above.


# 8. Infrastructure

## 8.1 Deployment Environment

**Detailed Infrastructure Architecture is not applicable for this system.** Simple_JS_2 defines no infrastructure to document: no provisioning template, no image recipe, no environment descriptor, no topology specification and no host inventory exists in the repository, on any branch, in any commit. A scan of every object ever committed (`git rev-list --objects --all`) for Docker, Compose, Kubernetes, Helm, Terraform, CloudFormation, Pulumi, Ansible, Makefile, systemd, supervisor, nginx, `.github`, GitLab CI, CircleCI, Azure Pipelines or any manifest, lockfile or `.env` path returns nothing; the full history holds three paths — `helloworld.js`, `README.md` and one project-guide document — and the current branch holds only `helloworld.js`.

What remains, and what this section therefore documents, is the **minimum a host must supply to run the single `helloworld.js` process** and the **build-and-distribution contract** around it. That contract is small enough to state exactly: one Node.js runtime, one free TCP port, one 142-byte source file, one process, no state.

| Infrastructure concern | State in this repository | Where the obligation falls |
|---|---|---|
| Host provisioning | Absent — no IaC of any kind | Supplied by whoever runs the service (§8.1.2) |
| Runtime platform | Node.js on `PATH`, unpinned; verified on v22.23.5 | Supplied by the host; no version constraint is expressed in the tree |
| Deployable unit | `helloworld.js`, 142 bytes, sha256 `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa` | The file is the artefact (§8.5.1) |
| Configuration surface | None — `PORT` is ignored, no environment variable is read | Nothing to configure; the port is a literal in the source |
| Persistent storage | None — the process opens no file and writes no directory | No volume, backup or retention policy is required (§8.1.2.4) |
| Inbound network | TCP port 3000 on all interfaces (`::`), plaintext HTTP | The host firewall or a fronting proxy controls exposure (§8.1.1.3) |
| Outbound network | None — the program opens no client connection and resolves no name | No egress rule is required except to fetch the source at deploy time |
| Cloud services | None (§8.2) | — |
| Containers | None in the repository; optional in deployment (§8.3) | — |
| Orchestration | Not required (§8.4) | — |
| CI/CD | None; deployment is a manual checkout and start (§8.5) | The consumer's pipeline, if any |

### 8.1.1 Target Environment Assessment

#### 8.1.1.1 Environment Type

The system is **host-agnostic and single-instance**: it is an on-premises-shaped workload that runs unchanged on a laptop, a virtual machine, a bare-metal server, a platform-as-a-service runtime, or inside a container. Nothing in the code selects a platform. `helloworld.js` loads exactly one module — Node's built-in `http` — creates one server, binds one literal port and writes one line to stdout, so the only environmental properties that can affect it are the presence of a Node.js runtime and the availability of TCP port 3000.

| Environment dimension | Determination | Evidence |
|---|---|---|
| Hosting model | Single host, single process, no cluster | One `createServer(...).listen(3000)` expression; no `cluster`, `worker_threads` or child process |
| Cloud vs on-premises | Neither is expressed; the program cannot tell them apart | No provider SDK, no metadata-service call, no region or zone reference |
| Operating system | Any OS with a Node.js runtime: Linux, macOS, Windows | No native module, no shell invocation, no path or permission dependency; verified on Ubuntu 24.04.5 |
| Operating-system state required | Runtime install only — no user, no directory, no service definition | The process writes nothing, reads nothing and opens no file descriptor beyond its socket and stdio |
| Runtime version floor | Any Node.js that parses ES2015 arrow functions (4.0.0 or later) | The single statement uses an arrow function and `const`-free syntax only; verified on v22.23.5 |
| Instance count per host | Exactly one | Port 3000 is a literal; a second start exits `1` with an unhandled `EADDRINUSE` trace |
| Availability shape | Single point of failure by construction | No replication, no health route, no failover mechanism exists in the repository |

**Runtime support window.** The repository pins no runtime, which is the one infrastructure decision left to the host. The release this repository was validated on, Node 22, is a Maintenance LTS line with end-of-life on 2027-04-30; Node 24 is Maintenance LTS until 2028-04-30; Node 26 is the Active LTS line as of 2026-10-28, supported until 2029-04-30. A new deployment should therefore target an active LTS line rather than the verified one, because the program's API surface (`http.createServer`, `server.listen`, `res.end`, `console.log`) is stable across all of them.

#### 8.1.1.2 Geographic Distribution

There is **no geographic distribution requirement and no geographic capability**. The service holds no data, performs no data residency-relevant operation and contains no locale, timezone, currency or regional branch; §1.3.1.2 records the same absence for market coverage. Every instance answers identically on every host, so "distribution" reduces to a network-reachability question: how far the port is exposed.

| Geographic concern | Position |
|---|---|
| Multi-region deployment | Not applicable — no state to replicate, no user affinity, no regulatory driver |
| Latency-based routing | Not applicable — the handler performs one constant write, so latency is a property of the network path, not of the program (client-observed p50 0.4 ms on loopback) |
| Data residency | Not applicable — no data is stored, logged or transmitted beyond the 14-byte constant |
| Localisation | Not applicable — the body is a fixed ASCII literal, `Hello, World!` plus LF |
| Banner text vs. reality | `http://127.0.0.1:3000/` is a **string**, not a liveness probe; the process binds all interfaces and never contacts `127.0.0.1`. A banner on a remote host therefore describes no address that host actually serves |

If geographic redundancy is required, it must be built entirely outside the repository: independent single-instance hosts per region behind anycast or DNS-based routing, with no coordination between them, because there is nothing to coordinate.

#### 8.1.1.3 Resource Requirements

The measured profile is unusually flat: the process costs a **fixed runtime baseline** and no incremental cost per request. All figures below were measured on Node v22.23.5 over loopback during this analysis, except where marked as recorded in §6.5.

| Resource | Requirement and measured baseline | Scaling behaviour | Sizing guidance |
|---|---|---|---|
| CPU | One core is sufficient; the handler performs one constant write with no computation, no I/O and no allocation beyond the response buffer | Independent of concurrency: 2,000 sequential keep-alive requests completed in 186 ms (~10,750 req/s) and 200 concurrent requests in 48 ms (~4,170 req/s) on one host | 1 vCPU; a shared-baseline vCPU (for example Google e2-micro's 0.25-vCPU baseline) is adequate for probe-rate traffic |
| Memory | Resident memory is a flat runtime baseline, not a per-request cost: 48.3 MB idle, 58.2 MB after 2,000 requests; §6.5.3.5 records 57.4 MB idle and 58.1 MB after 100 requests | Grows with replica count, never with traffic; the process retains no request state | 128 MB of host RAM is ample; a 512 MB instance is the practical cloud floor. If a hard `--max-old-space-size` cap is imposed, keep the default heap |
| Storage | The application is 142 bytes. The Node.js distribution dominates: the runtime binary alone is 125 MB and a full installation (with the bundled package manager tree) measured 567 MB on this host | No growth: no logs are written to disk, no temp file, no cache | 1 GB of disk is sufficient beyond the runtime; snapshots and backups are unnecessary (§8.1.2.4) |
| Network — inbound | TCP port 3000, plaintext HTTP, all interfaces; exactly one listening socket | Concurrent connections are bounded by the host's descriptor limit and accept queue (both 1,024 on this host), not by the program | Open 3000 only to the intended client population; terminate TLS at a fronting layer (§8.1.1.4) |
| Network — outbound | None. Response payload is 14 bytes, headers total roughly 100–140 bytes, so egress volume is negligible | Bandwidth is a function of request count only; the smallest provider transfer allowance (500 GB/month) covers on the order of 10⁹ responses | No egress planning is required for any realistic probe or smoke-test workload |
| Ports and sockets | 1 listener, 22 open file descriptors at idle, 7 OS threads of which one runs JavaScript | Descriptors rise only with connection accumulation; they were unchanged at 22 after 2,000 requests | Alert on descriptor growth rather than sizing for it (§8.6) |
| Host limits | The kernel's `net.core.somaxconn` and the process `ulimit -n` (both 1,024 here) are the true concurrency ceilings | Not configurable from the program: no backlog argument, no server timeout, no keep-alive tuning beyond Node's 5-second default | Raise host limits rather than the program's; the program has no capacity knob |

Two consequences follow for sizing. **Vertical scaling is pointless beyond one small core** — the workload has no compute to give more CPU to — and **horizontal scaling is bounded by the literal port**, so a second instance needs a second host or a container network namespace with a distinct host-port mapping (§8.3). Per-request cost is effectively zero; the monthly bill is the fixed cost of keeping one small host alive.

#### 8.1.1.4 Compliance and Regulatory Requirements

The system is **empty from a data-governance standpoint**, which makes most compliance obligations vacuous and concentrates the rest into transport and exposure controls. §1.3.1.2 records the same finding: no store to classify, no retention rule to set, no data flow to map. The only bytes leaving the process are the response body — a compile-time constant — and one startup line on stdout.

| Regulatory concern | Position in this system | Control a regulated deployment must add |
|---|---|---|
| Personal, financial, health or credential data | None processed, stored or transmitted; the handler never reads `req` | Nothing to classify; no DLP, masking or retention control applies |
| Data residency and cross-border transfer | Not applicable — no data at rest or in transit beyond the constant | None |
| Encryption in transit | Absent — plaintext HTTP, no TLS, no certificate, no HTTPS listener | Terminate TLS at a reverse proxy or load balancer in front of port 3000; the program cannot be configured for TLS |
| Authentication and authorisation | Absent — any client that reaches the port receives the greeting | Network-level restriction (security group, firewall, private network, mTLS at the proxy); the program has no notion of a caller |
| Audit logging | Absent — no request log, no timestamp, no level | Edge access logging at the proxy, with retention set there; the process itself contributes 41 bytes per start (§6.5.2.2) |
| Information disclosure | The only disclosure surface is the `EADDRINUSE` trace on stderr, which prints the runtime version and the **absolute host path** to the script | Do not expose stderr to untrusted readers; treat it as an operator-only channel (§6.5.4.1) |
| Software supply chain / licensing | No third-party dependency of any kind, so no licence obligation and no transitive CVE surface beyond Node itself | Record the Node release in use; scan the runtime image if one is adopted (§8.3.5) |
| Access and change control | None in the repository — no protected-branch policy, no required review, no signed commits | Enforce in the hosting platform: protected default branch, mandatory review, commit signing |

Two properties are worth stating explicitly because they cut both ways: the program is **unauthenticated and unencrypted by construction** and cannot be hardened without a source change, which the recorded scope forbids (§1.3.2); and because the body is a constant with no data behind it, the practical exposure is a greeting rather than a disclosure — the control that matters is keeping the port off untrusted networks, not protecting the payload.

### 8.1.2 Environment Management

#### 8.1.2.1 Infrastructure as Code Approach

**There is no Infrastructure as Code approach, because there is no infrastructure to declare.** No Terraform, CloudFormation, Pulumi, Ansible, Chef, Puppet, Salt, cloud-init or provisioning script exists in the repository or in any commit ever made to it. Environment creation is therefore manual, and the closest thing to a declarative environment descriptor is the source file itself, which fixes the two values a host must satisfy: the runtime family and the listening port.

| IaC concern | State | Consequence |
|---|---|---|
| Provisioning tool | None | Host creation is a manual or out-of-band step, unrepeatable from this repository |
| Declared resources | None — no host, network, firewall, DNS or certificate is described anywhere | Every resource around the process is undocumented and unversioned |
| Environment reproducibility | Partial and accidental: the application layer is byte-reproducible because it is one immutable file; the host layer is not reproduced at all | Two hosts can run the same bytes on different runtimes and firewalls without any record of the difference |
| Drift detection | Not possible | Nothing declares a desired state, so nothing can diverge from one |
| The only declared contracts | Port `3000` (literal in `listen(3000, …)`) and the runtime family (Node.js, unpinned) | These are the values an external IaC module must encode if one is written |

A consumer that needs repeatability must express it outside this repository — a Terraform module or a base image that installs a Node LTS release, opens TCP 3000, copies `helloworld.js` and runs `node helloworld.js` under a supervisor. The three facts such a module has to encode are the runtime family, the literal port and the absence of any required environment variable, secret or volume.

#### 8.1.2.2 Configuration Management Strategy

**The configuration surface is empty.** The program reads no environment variable, no argument, no flag, no file and no service registry entry; `process.env` does not appear in the source, and a probe with `PORT=4000` set left the listener on 3000. The single knob a deployment would want — the port — is a compile-time literal, so the only way to change it is to edit `helloworld.js`, which the recorded scope forbids.

| Configuration mechanism | Supported | Observed behaviour |
|---|---|---|
| Environment variables | No | `PORT=4000` is ignored; the listener stays on 3000 (recorded in §1.3.2) |
| Command-line arguments or flags | No | The program parses no `process.argv` entry |
| Configuration file | No | No file is read; no `.env`, JSON, YAML or INI loader exists |
| Secret manager or vault | No | No credential, token or certificate is required or accepted |
| Service discovery or registry | No | The process registers nowhere and resolves no name |
| Feature flags or runtime toggles | No | Behaviour is fixed by the file contents |
| The one effective knob | The source file | Editing `helloworld.js` is the only way to change the port, the body or the banner |

Configuration management for this system therefore means **artefact management**: the deployed state is exactly the git revision of `helloworld.js` on the host, and "configuration drift" means the file on disk differing from the reviewed commit. A deployment record should capture the commit SHA and the Node release; those two values, plus the host exposure rules, determine everything the service can do. Running one instance per host under a supervisor is the arrangement the project guide records for the literal-port constraint; no supervisor configuration is shipped, so its definition is also host-owned.

#### 8.1.2.3 Environment Promotion Strategy

**No environment separation exists.** The repository defines no development, staging or production environment, no per-environment variable set, no environment-specific file and no promotion configuration — and it could not use one, since the program reads no configuration. The service behaves identically wherever a Node runtime and a free port exist, so any environment distinction is a property of the hosts and the network paths, not of the code.

The de facto promotion mechanism is **git branch and merge order**, which the repository does exercise:

| Promotion stage | Repository mechanism | Gate observed |
|---|---|---|
| Development | Working branch (`jr_br_22dec` in the current checkout; `jr_br-16nov_1` for the documentation delivery) | None automated; `node --check` at most |
| Review | Pull request | Pull request #1 was merged through the GitHub API (merge commit `eccc3a9`, "Merge pull request #1"), so review is human and out-of-band |
| Acceptance / default branch | `main`, which still holds only the original `helloworld.js` at `7cfcaae` | No required check, no protected-branch rule and no CI status can gate a merge, because no CI exists |
| Production | Host checkout of the chosen ref followed by `node helloworld.js` | The documented post-start assertions only: the 41-byte banner and `status=200 bytes=14` |
| Documentation-only refs | `origin/blitzy-380feb27-…` and `origin/jr_br-16nov_1` carry `README.md` and the project guide that `main` lacks | The outstanding publish step in the project guide is to merge those refs into the default branch |

Two consequences matter operationally. Promotion is **binary**: there is no stage in which a change is exercised against representative load or a reviewer's environment other than a local run, so the first production evidence of a change is production itself. And promotion is **content-identical**: because the artefact is the file, promoting a commit promotes exactly the bytes that were reviewed — there is no build step that could produce a different artefact from the reviewed source, which is the one reproducibility property this repository does have.

#### 8.1.2.4 Backup and Disaster Recovery

**No backup is required, because there is no state to back up.** The process opens no file, writes no directory, holds no cache and connects to no datastore; a clean `git status` was observed while the service ran and answered requests. The only recoverable asset is the source file, and it is already replicated to a git remote.

| Recovery dimension | Position | Basis |
|---|---|---|
| State to protect | None | No filesystem write, no database, no queue, no cache |
| Backup mechanism | Git remote (`https://github.com/rjhonsi-blitzy/Simple_JS_2.git`) | The single tracked file and its full history; a plain clone restores everything |
| Recovery point objective (RPO) | The last pushed commit — effectively zero for a service that changes rarely and holds no data | Nothing is generated at runtime, so no committed change can be lost by a host failure |
| Recovery time objective (RTO) | Seconds once a host exists: clone, then `node helloworld.js`; measured start-to-ready is 37 ms on this host and 26–28 ms per §6.5.3.2 | The interval is dominated by host provisioning and the supervisor's detection cadence, not by the application |
| Standby strategy | Cold standby suffices — a host image or a one-command bootstrap | Because there is no state to synchronise, a warm standby adds nothing but cost |
| Failure domains | One host, one process, one port | A host loss is a total outage; recovery is a replacement host (§6.5.4.3, RB-4) |
| Data-loss risk | None beyond unreviewed local edits to `helloworld.js` | No runtime artefact is written anywhere |

**Disaster-recovery procedure**, executable as written and matching the runbooks in §6.5.4:

1. Provision or identify a host with a Node.js LTS runtime and TCP port 3000 free.
2. Clone the repository and check out the intended ref; there is no install, build or configuration step.
3. Start the process under the host supervisor: `node helloworld.js` (backgrounded as `node helloworld.js > server.log 2>&1 &` if unsupervised, retaining `$!`).
4. Confirm the 41-byte banner `Server running at http://127.0.0.1:3000/` on stdout, then assert the wire contract: status `200` with a 14-byte body, md5 `bea8252ff4e80f41719ea13cdf007273`.
5. Record the commit SHA and the Node release in the incident record; recovery is complete at the first passing probe.

The limits of that plan are worth stating: because the repository holds no failover mechanism and no second instance is possible on the same host, a declared availability target is underwritten by supervision plus a replacement host, not by the code (§6.5.6.3). There is also nothing to fail back to — after recovery the replacement host is the production host.

#### 8.1.2.5 Maintenance and Lifecycle Procedures

| Procedure | Steps | Expected observation |
|---|---|---|
| Start | `node helloworld.js` from the repository root, under the supervisor or backgrounded with stdout captured | One 41-byte banner within about a second (measured 37 ms); port 3000 listening |
| Readiness verification | Capture stdout and look for the banner, or probe any path for `200` with 14 bytes | `status=200 bytes=14` (md5 `bea8252ff4e80f41719ea13cdf007273`) |
| Restart | Signal the process, confirm exit, start it again | `SIGTERM` exits `143` and releases the port immediately; `SIGINT` exits `130`; no drain period and no shutdown hook exist |
| Upgrade | Check out the new commit and restart; there is no install step and no schema to migrate | Identical banner and bytes, or the changed body if the greeting was edited |
| Rollback | Check out the previous commit (for example `7cfcaae`) and restart | The previously verified bytes; nothing else to unwind |
| Runtime upgrade | Replace the Node.js installation, then restart and re-run the readiness and contract checks | No API in use is version-sensitive; verified from Node 4 upward by syntax, and on v22.23.5 in practice |
| Port conflict recovery | Identify the process holding 3000 and stop it, then restart | Without it, start exits `1` with a 26-line `EADDRINUSE` trace; the port cannot be changed without a source edit |
| Decommission | Signal the process, remove it from supervision, delete the host | No data to export, no DNS record shipped, no certificate to revoke, no volume to detach |


## 8.2 Cloud Services

**The system does not use cloud services.** Nothing in the repository provisions, addresses or consumes one: there is no provider SDK, no cloud resource identifier, no service endpoint, no credential, no IAM role, no managed database, queue, bucket, secret store or CDN reference anywhere in `helloworld.js` or in any commit ever made. The program makes no outbound network call at all — its only socket is the listening socket it creates — so it cannot depend on a cloud service even indirectly, and it runs identically on a laptop with no internet route.

| Cloud capability | State | Reason it is absent |
|---|---|---|
| Compute service (managed runtime, serverless, container service) | Not used | The workload is one long-lived listening process; nothing in the repository selects a hosting product |
| Managed data services (database, cache, queue, object store) | Not used | No state exists: the process reads and writes no data (§8.1.2.4) |
| Identity, secrets or key management | Not used | No credential, token or certificate is read; the port is plaintext and the handler has no notion of a caller |
| Observability or APM SaaS | Not used | No metric, trace or log shipper is integrated; the only output is 41 bytes on stdout (§6.5.2) |
| CDN, DNS, load balancer, API gateway | Not used | No address, hostname, certificate or upstream is referenced; any front door is the host's own |
| Managed CI/CD or registry | Not used | No pipeline or image artefact exists (§8.5) |

**The one external service in the delivery chain is GitHub**, at `https://github.com/rjhonsi-blitzy/Simple_JS_2.git`, and it is a source-hosting dependency rather than a runtime one: the running service never contacts it, and an outage there cannot interrupt a running instance — it only prevents a clone, a push or a deployment that has not yet happened.

| Dependency | Role | Failure impact on the running service |
|---|---|---|
| GitHub (git remote `origin`) | Source of truth for `helloworld.js` and its history; host of pull request #1 | None at runtime; blocks deploy, rollback and recovery-by-clone (§8.1.2.4) |
| Node.js runtime distribution | The only runtime requirement | Cannot start without it; no other package, registry or licence server is involved |
| Host network path | Reachability of TCP port 3000 | Total outage if unreachable; the program has no alternative listener |

### 8.2.1 Hosting Cost Envelope

No cloud provider is selected, so no hosting cost is committed by this repository. What can be stated precisely is the **cost envelope the workload implies**: because the process costs a flat ~48–58 MB and one vCPU share, and because per-response cost is effectively zero, the monthly bill is the price of the smallest host a provider sells, plus a public IPv4 address where the provider charges separately, plus negligible egress.

Egress arithmetic is exact enough to bound: one response is the 14-byte body plus roughly 100–140 bytes of headers, so a million responses move well under 0.2 GB — about $0.012 at AWS's first $0.09/GB tier and about $0.002 at DigitalOcean's $0.01/GiB. Egress is therefore not a planning variable at any realistic probe or smoke-test rate; the fixed host price is the entire bill, and the fixed cost does not change with traffic.

Indicative monthly list prices for the smallest suitable instance, on-demand, 730 hours, USD before tax (published provider prices, late 2026 — estimates, not a repository commitment):

| Instance class | vCPU / RAM | USD per month | Notes |
|---|---|---|---|
| DigitalOcean Basic droplet | 1 / 512 MiB | 4.00 | Public IPv4 and 500 GiB transfer included; the lowest all-in floor below |
| AWS Lightsail 0.5 GB | 2 / 512 MB | 5.00 | 20 GB SSD, 1 TB transfer, static IPv4 included |
| AWS EC2 t4g.nano | 2 / 0.5 GiB | 3.07 compute, ≈6.72 all-in | EBS and public IPv4 ($0.005/hour ≈ $3.65) billed separately |
| Google Cloud e2-micro | 2 shared (0.25 vCPU baseline) / 1 GiB | 6.11 compute, ≈9.76 all-in | Free-tier eligible in us-west1/us-central1/us-east1, excluding the IPv4 charge |
| Azure Standard_B1s | 1 / 1 GiB | 7.59 compute, ≈11.24 all-in | IP, disk and egress billed separately |
| Hetzner CX23 (EU) | 2 / 4 GB | ≈6.49 net plus ≈0.60 IPv4 | 40 GB NVMe, 20 TB transfer; capacity has been intermittently unavailable |

The conclusion for cost planning is that **the floor is roughly $4–8 per month and the ceiling for one production instance with a public address is roughly $12**, with every provider's smallest offer sufficient by a wide margin: 512 MB of RAM is about nine times the measured idle footprint, and a shared vCPU answers thousands of requests per second. Two cost traps are worth naming: providers that bill a public IPv4 separately add 50–100% to the smallest instance's price, and any configuration that runs **two** instances to obtain redundancy doubles the fixed cost while gaining nothing from the second host until the first fails, because there is no state or traffic to share.

### 8.2.2 High Availability, Security and Compliance Considerations Without Cloud Services

Absent a cloud provider, the availability levers a provider would supply must be reproduced by hand, and some cannot be reproduced at all in the repository:

| Concern | Cloud-native option not used | What the deployment must do instead |
|---|---|---|
| High availability | Multi-AZ managed runtime, autoscaling group, managed load balancer | Run one supervised instance per host and accept host-level failure, or add a second host behind an external balancer and accept that the two instances share nothing |
| Health management | Platform health checks and automatic replacement | Supervise the banner on stdout and probe for `200` with 14 bytes; no health route exists to check (§6.5.3.1) |
| Security controls | Managed WAF, IAM, TLS termination, private networking | Host firewall or security group on 3000, TLS terminated at a proxy, no credential to manage |
| Compliance evidence | Provider audit logs, configuration-compliance services | Edge access logs (the only request record that can exist) plus the git history of the single source file |
| Cost governance | Provider cost explorer and budgets | Nothing meters usage; the bill is a fixed host price, so budget alarms are unnecessary |

Because the program cannot be reconfigured, none of these controls can be moved into it: every one is enforced at the host, the network or a fronting proxy, and the system's own contribution to any of them is a constant 14-byte response and one startup line.


## 8.3 Containerization

**The system does not use containers.** No `Dockerfile`, `.dockerignore`, Compose file, `Containerfile`, Buildpacks configuration, Kubernetes manifest, Helm chart or image reference exists in the repository or in any commit ever made, and no image is published. The deployable unit is the 142-byte source file executed by a Node.js runtime on the host; containerization is one possible packaging choice a consumer may make, not a property of the system.

The absence has a concrete operational consequence that no packaging change removes: the port is a literal inside the program, so **on a bare host exactly one instance can run** (a second start exits `1` with an `EADDRINUSE` trace). A container is the only way to exceed that limit without editing the source, because each container receives its own network namespace and its literal port 3000 can be mapped to a different host port. Everything below documents the constraints such an image must honour; none of it exists in the repository today.

### 8.3.1 Container Platform and Image Strategy

| Image decision | Recommended choice | Reason |
|---|---|---|
| Container runtime | Any OCI-compatible engine (Docker, Podman, containerd) | The image needs nothing from the runtime beyond a process, an environment and a TCP port |
| Base image family | Debian/glibc official `node` image on an active LTS line | Official Linux binaries require glibc ≥ 2.28 and kernel ≥ 4.18 on the 22/24/26 lines; glibc images also avoid the musl caveats below |
| Base image tag | Pin the minor and the distribution, for example `node:24-bookworm-slim`, rather than `node:lts` | `node:lts` currently resolves to Node 26; the repository pins nothing, so the digest is the only stable identity |
| Alpine variant (`node:*-alpine`) | Avoid unless the host cannot run Debian | Alpine uses musl; `docker-node` documents musl builds as Experimental for amd64 and untested on other architectures, and glibc-built binaries do not run under musl |
| Node version choice | Node 24 (Maintenance LTS to 2028-04-30) or Node 26 (Active LTS to 2029-04-30), not the verified Node 22 (EOL 2027-04-30) | The program uses only `http.createServer`, `listen`, `res.end` and `console.log`, all stable across these lines |
| Architecture | `linux/amd64` or `linux/arm64`; arm32 only on the 22 line | The official images publish amd64 and arm64 for the 22, 24 and 26 majors; arm32v6/v7 exist for 22 alone |
| Added OS packages | None | No dependency is installed, so no `apk add`, `apt-get` or `libatomic` step arises on the 22/24 lines (`libatomic` becomes a runtime requirement from Node 25) |

### 8.3.2 Required Image Contract

Any image that wraps this service must reproduce five facts about the program exactly; changing any of them changes what the deployment means.

| Image element | Required value | Reason |
|---|---|---|
| Instruction set | One `COPY helloworld.js` and `CMD ["node", "helloworld.js"]`; no build stage, no `RUN npm install` | There is no manifest, no lockfile and no dependency to install; a build stage would only add layers |
| Exposed port | `EXPOSE 3000` (documentation only — the program binds 3000 regardless) | The port is a literal in the source; the mapping must be `-p <host-port>:3000` |
| Filesystem | Read-only root filesystem is sufficient; no volume, no writable directory | The process opens no file and writes nothing |
| User | `USER node` (the non-root user the official image provides) | Nothing requires root; the listener is on port 3000, above the privileged range |
| Environment | None — no variable is read, `PORT` included | Configuration cannot be injected; a `-e PORT=…` flag is silently ignored |
| Signals | The runtime's default handling: `SIGTERM` exits `143`, `SIGINT` exits `130`, port released immediately | No `STOPSIGNAL` override is needed and no entrypoint wrapper should trap signals; there is no drain logic in the program |
| Health probe | `CMD-SHELL` probe asserting `200` with a 14-byte body, not status alone | Every path returns `200`, so a status-only probe proves only that something answers |

### 8.3.3 Image Versioning and Build Optimisation

No image versioning approach is defined, because no image exists. If one is introduced, the only traceable identity is the pair (commit SHA, base-image digest), since the repository has no tag, no `version` field and no changelog: `main` and `jr_br_22dec` both sit at commit `7cfcaae`, and the source file's sha256 is `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa`.

| Build property | State | Optimisation available |
|---|---|---|
| Build context size | 142 bytes of application plus the git directory | Exclude `.git` with a `.dockerignore`; there is nothing else to exclude |
| Build duration | One `COPY` and one `CMD` — no compilation, no dependency resolution | Nothing to optimise; the layer cache is irrelevant at this size |
| Layer count | Two application layers at most | Add the source below the base image so a greeting change invalidates only the final layer |
| Multi-stage build | Not warranted | There is no build output to copy forward |
| Image size | Dominated entirely by the runtime: the Node binary alone is 125 MB and a full installation measured 567 MB on this host | Choose `-slim` variants; strip the bundled package manager if the runtime permits it |
| Reproducibility | Achieved by digest pinning the base image plus the immutable source file | The pair (source sha256, base digest) fully determines the image |

### 8.3.4 Security Scanning Requirements

No scanning requirement is configured in the repository, and swapping that would be part of introducing a container. The CVE surface is narrow by construction — there is no third-party package, no lockfile to audit and no transitive dependency — so the only thing to scan is the base image and the Node runtime inside it.

| Scanning concern | Requirement for a deployment that containerises |
|---|---|
| Image vulnerability scan | Scan the built image on every build (for example Trivy or Grype) and fail the build on a fixable critical or high finding; the finding set will be runtime and OS packages only |
| Dependency audit | Not applicable — `require('http')` is a built-in module; there is no `package.json`, so no `npm audit` surface |
| Secret and configuration scan | Not applicable for secrets (none exist); assert instead that no `ENV PORT` is baked in, since it would falsely imply configurability |
| Base image currency | Rebuild on base-image digest change; the Node 22 line leaves Maintenance LTS support on 2027-04-30 |
| Runtime hardening | Non-root user, read-only root filesystem, no added capabilities, no mounted volume, no writable `/tmp` requirement |
| Image provenance | Sign the image and record the source commit SHA in the tag and label, since the repository carries no version metadata of its own |

### 8.3.5 What Containerisation Buys and Costs

| Effect | Detail |
|---|---|
| Gains | More than one instance per host, via distinct host-port mappings to each container's 3000; an immutable, digest-addressable artefact; a pinned runtime; a portable package that needs no host-side Node install |
| Loses | The 142-byte artefact becomes a layered image of hundreds of megabytes; a runtime, engine and registry enter the delivery chain that the repository deliberately does not have |
| Unchanged | The wire contract (port 3000 inside, `200` with 14 bytes), the single startup line, the absence of configuration, the absence of any signal handling beyond the default, and the one-instance-per-network-namespace limit |


## 8.4 Orchestration

**The system does not require orchestration.** It is one stateless process that binds one port, reads no configuration, contacts no service and needs no coordination with any peer; there is no second process to schedule, no replica set to converge, no service registry to join and no volume to attach. No orchestration artefact of any kind exists in the repository — no Kubernetes manifest, Helm chart, Compose file, Nomad job, ECS task definition or Swarm stack — and no cluster, node pool or control plane is referenced in any commit.

Orchestration's core capabilities each resolve to nothing here:

| Orchestration capability | Why it does not apply |
|---|---|
| Scheduling and placement | There is exactly one workload to place, on exactly one host (the port is a literal and a second bind exits `1`) |
| Replica management and self-healing | Replicas are impossible on a bare host; supervision of one process is the whole of the self-healing requirement, and a host supervisor or `systemd` unit suffices (§8.1.2.5) |
| Service discovery and load balancing | The service has no upstreams, no peers and no downstreams; nothing needs to find it except clients that already know the host and port |
| Auto-scaling | No scaling signal exists: the program publishes no metric and the workload's footprint is flat in traffic, so a horizontal pod autoscaler would have nothing to read and no capacity problem to solve (§8.1.1.3) |
| Rolling updates and canary releases | Rolling updates require two concurrently serving instances, which the literal port prevents on one host; deployment is a restart measured in tens of milliseconds (§8.5.2) |
| Configuration and secret injection | There is nothing to inject: no environment variable, secret, ConfigMap or mounted file is read by the program |
| Persistent volume orchestration | The process writes nothing, so no persistent volume claim has meaning |
| Resource quotas and limits | The only meaningful bound is memory for the runtime baseline (~48–58 MB) and the host's descriptor ceiling; these are host- or container-level settings, not scheduling policy |

### 8.4.1 Conditions That Would Make Orchestration Meaningful

The decision is reversible, and the conditions below are the ones that would reverse it. Each is a change to the program or to the delivery model, not to the deployment script.

| Condition | Why it changes the decision | Precondition |
|---|---|---|
| A configurable port | Removes the one-instance-per-host limit, making multi-replica deployment possible without containers | Requires editing `helloworld.js` — outside the recorded scope (§1.3.2) |
| Containerised delivery | Gives each instance its own network namespace, so several can run per host with distinct host ports | Introduces an image, engine and registry (§8.3) |
| A metrics or health endpoint | Supplies the signal an autoscaler or readiness gate needs | Requires editing the program; today every path returns `200` with the same bytes |
| Real traffic with an availability target | Creates a reason to run more than one instance and balance across them | A second host or a container network, plus an external balancer; nothing in the repository performs this |
| Graceful shutdown | Makes rolling replacement of instances safe rather than abrupt | Requires a signal handler; today `SIGTERM` exits `143` immediately with no drain |

Until one of those holds, an orchestrator would add a control plane, an API server, a scheduler and a container runtime to supervise a single process that a three-line unit file already supervises — cost and failure surface without a corresponding capability. The proportionate arrangement is one supervised instance per host, with the readiness banner as the only positive startup signal and an external probe as the only liveness signal (§6.5.3.1).


## 8.5 CI/CD Pipeline

**No CI/CD pipeline exists.** There is no `.github/workflows`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci`, `azure-pipelines.yml`, `bitbucket-pipelines.yml` or `drone.yml` in the working tree or in any commit; `core.hooksPath` is unset and `.git/hooks` holds only the sample scripts, so no hook runs on commit or push; and there is no pipeline product configured anywhere in the delivery chain. Deployment is a manual checkout followed by `node helloworld.js` — the only start path the project has ever recorded.

The absence is a scope decision rather than an oversight: the recorded scope forbids introducing a manifest, lockfile, dependency, test, configuration or CI file (§1.3.2), and the project guide's risk register names the missing smoke-test gate as work left outside it. What follows documents the pipeline that would be needed, the gates that exist instead, and the exact commands the manual pipeline runs.

### 8.5.1 Build Pipeline

#### 8.5.1.1 Source Control Triggers

| Trigger | Configured | Effect |
|---|---|---|
| Push to any branch | No workflow file exists | Nothing runs; the change is visible only to whoever looks at the remote |
| Pull request opened or updated | No | No status check, no review automation, no build |
| Tag created | No | No tags exist in the repository at all |
| Schedule | No | No nightly or periodic job |
| Manual dispatch | No | No workflow to dispatch |
| Pre-commit / pre-push hook | No | `.git/hooks` contains only samples and `core.hooksPath` is unset |
| Server-side merge rule | Not configured in the repository | Pull request #1 was merged through the GitHub API (merge commit `eccc3a9`), which is the only recorded integration event |
| The effective trigger | `git clone` or `git pull` at deploy time | The host fetches the chosen ref and starts the process; nothing validates it first |

#### 8.5.1.2 Build Environment Requirements

There is no build environment, because there is no build. The requirements below describe the smallest environment in which the documented gates and start path can run, which is what any future pipeline would need to provision.

| Requirement | Value | Basis |
|---|---|---|
| Node.js runtime | Any release from 4.0.0 upward; Node 24 or 26 LTS recommended, v22.23.5 was the validated release | Arrow-function syntax is the only syntactic requirement; the APIs used are stable across those lines |
| Package manager | None needed | No manifest, no lockfile, no `node_modules`; `require('http')` is a built-in |
| OS and container runtime | None required | The gates are shell commands; a Docker or Kubernetes runtime would add nothing |
| Network access for the build | Git only, to clone the repository | No registry, no package fetch, no external service |
| Build duration | Effectively instantaneous — one syntax parse of a single 142-byte file | Measured `node --check helloworld.js`: exit 0 with no output |
| Provisioning alternative | GCP `cloud-shell` style remote scripting has been used to produce the gate output in the guide, showing how the shell can substitute for a CI runner | Same commands, manually invoked |

#### 8.5.1.3 Dependency Management

**There are no dependencies to manage.** The program loads exactly one module, Node's built-in `http`, through a bare `require('http')` call; there is no `package.json`, no `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` or `node_modules` directory in the tree or in any commit, and no `dependencies` or `devDependencies` field could exist without a manifest.

| Dependency concern | State | Consequence for a pipeline |
|---|---|---|
| Third-party packages | None | No install step, no registry credential, no audit step, no lockfile integrity check |
| Transitive dependency surface | None | No CVE exposure beyond the Node runtime itself |
| Version resolution or pinning | Not applicable to packages; the runtime version is unpinned and unstated | A pipeline must supply the runtime version explicitly, since the repository will not |
| Upgrades | Only the runtime | A runtime upgrade is a change to the pipeline image, not to the repository |
| Licence compliance | Nothing to scan | No third-party licence obligation exists |

#### 8.5.1.4 Artefact Generation and Storage

No artefact is generated, and none is stored. The deployable unit is the source file, so "build output" and "source" are the same bytes — the property that makes the delivery reproducible at all.

| Artefact concern | State | Detail |
|---|---|---|
| Build output | None | No `dist/`, `build/`, `out/` or compiled directory can exist; nothing is transpiled, bundled or minified |
| Deployable artefact | `helloworld.js` | 142 bytes, sha256 `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa` on this branch; the documentation refs carry a 242-byte version with one JSDoc line above the same statement |
| Artefact repository | Git, at `https://github.com/rjhonsi-blitzy/Simple_JS_2.git` | No registry, image, bucket or package feed exists; the commit SHA is the artefact identifier |
| Integrity verification | Byte comparison (`cmp`, `diff`), or the sha256 above | The file is text, LF-terminated and stable, so a deployed copy can be verified exactly |
| Version metadata | None — no tag, no `version` field, no changelog | A deployment record must name the commit SHA; nothing else identifies the release |

#### 8.5.1.5 Quality Gates

The only automated gate in the repository is a syntax parse; every other gate is a human or out-of-band assertion. The table distinguishes what a pipeline would run automatically from what the project records as verification performed by hand.

| Gate | Automated in the repository | Command and expected result |
|---|---|---|
| Syntax check | Yes — the only automated gate | `node --check helloworld.js` → no output, exit 0 (whole-tree form: `for f in $(git ls-files '*.js'); do node --check "$f"; done`) |
| Lint or format check | No | No ESLint, Prettier, EditorConfig or equivalent configuration exists |
| Unit or integration tests | No | No test runner, no test file, no `node:test` usage; nothing guards a future edit |
| Start-and-request smoke test | No | `node helloworld.js`, then `curl -s -o /dev/null -w 'status=%{http_code} bytes=%{size_download}\n' http://127.0.0.1:3000/` → `status=200 bytes=14` |
| Readiness assertion | No | The banner `Server running at http://127.0.0.1:3000/` (41 bytes) appears on stdout once after the bind |
| Response-identity assertion | No | Body of 14 bytes, md5 `bea8252ff4e80f41719ea13cdf007273` |
| Documentation conformance | No | The project guide records 36 byte-comparison checks against the specified README and comment text (`cmp`, `diff`, `od`) |
| HTTP behaviour matrix | No | The guide records 52 checks over eight paths and six methods, all returning `200` with the same 14 bytes |
| Lifecycle checks | No | The guide records six checks covering `SIGTERM` → 143, `SIGINT` → 130, port release and second-instance contention → exit 1 |
| Dependency or licence scan | Not applicable | Zero dependencies |

The gap this leaves is stated plainly in the project guide's own risk table: because `node --check` is the only automated guard, any edit to `helloworld.js` ships unverified unless the host or the consumer adds a smoke test. The smallest gate that would close it is the three-command sequence above — syntax, start, body assertion — and it needs no dependency, no manifest and no build step.

#### 8.5.1.6 The Manual Pipeline as Executed

What exists instead of a pipeline is a repeatable shell sequence, all of whose steps are recorded in the project guide's command reference:

```bash
node --version                              # confirm the runtime, e.g. v22.23.5
node --check helloworld.js                  # only automated gate: no output, exit 0
node helloworld.js > server.log 2>&1 &      # start; retain $! for shutdown
curl -s -o /dev/null -w 'status=%{http_code} bytes=%{size_download}\n' http://127.0.0.1:3000/
```

### 8.5.2 Deployment Pipeline

#### 8.5.2.1 Deployment Strategy

The strategy is **stop-and-replace on a single host** — a recreate deployment. Blue-green, canary and rolling strategies are all unavailable: each needs two instances serving concurrently, and the literal port permits one per host.

| Strategy | Feasible | Reason |
|---|---|---|
| Recreate (stop, replace, start) | Yes — the only option on a bare host | One process, one port; measured start-to-ready is 37 ms, so the outage window is the restart plus supervisor detection |
| Blue-green | No, on one host | Requires two listeners on 3000; possible only with a second host or two containers on distinct host ports |
| Canary or percentage rollout | No | No traffic-splitting mechanism exists in the program and no client population is known to it |
| Rolling replacement | No, on one host | Requires a second instance to serve while the first is replaced |
| In-place file edit with restart | Yes | The artefact is text; replacing it and restarting is the whole upgrade path |

Two properties make this tolerable rather than reckless. The process starts in tens of milliseconds, so the outage is dominated by supervisor cadence rather than by the program. And there is no installed state, schema, cache or session to migrate, so a replacement instance is immediately in the same state as the one it replaces — the only state in the system is the file.

#### 8.5.2.2 Environment Promotion Workflow

Promotion is manual and branch-based, with no gate that can fail automatically. The workflow below is the one the repository's own history and project guide describe, and it is the only one that has ever been executed.

| Step | Action | Verification |
|---|---|---|
| 1. Change | Edit `helloworld.js` on a working branch, or add documentation files | `node --check helloworld.js` → exit 0 |
| 2. Local validation | Start the process and assert the wire contract | Banner on stdout; `status=200 bytes=14`; body md5 unchanged unless the greeting was intentionally edited |
| 3. Review | Open a pull request against the default branch | Human review; no status check can be required, because no CI exists (PR #1 was merged through the API) |
| 4. Merge | Merge to `main` (still at `7cfcaae` in this checkout; the documentation set remains on `jr_br-16nov_1` and `origin/blitzy-380feb27-…`) | Merge commit is the promotion record |
| 5. Deploy | On the target host: `git fetch && git checkout <sha>`, then restart the supervised process | Banner on stdout within about one second |
| 6. Post-deploy validation | Probe any path and assert the body | `200` with 14 bytes, md5 `bea8252ff4e80f41719ea13cdf007273` |
| 7. Record | Log the commit SHA, the Node release and the validation result | The only release record that exists |

The outstanding promotion item the project guide records is publishing the documentation set to the default branch and re-running the documented command from the merged state — the one delivery step the scope left open.

#### 8.5.2.3 Rollback Procedures

Rollback is a checkout of the previous commit and a restart, and it is complete in seconds because the artefact carries no state.

| Rollback trigger | Procedure | Verification |
|---|---|---|
| Wrong body or unexpected banner after deploy | `git checkout 7cfcaae -- helloworld.js` (or the previous verified SHA), restart | `status=200 bytes=14` with md5 `bea8252ff4e80f41719ea13cdf007273` |
| Process fails to start after deploy | Inspect stderr, restore the previous file, restart | The banner appears; stderr empty on success |
| Port left occupied by the replaced process | Stop the process holding 3000, then start the restored file | Listening socket present on 3000; exit codes `143`/`130` from the stopped process |
| Runtime upgrade causes a fault | Reinstall the previous Node release and restart; no code change required | Identical wire contract; the API surface is version-stable |
| Host lost | Provision, clone, start (§8.1.2.4) | Banner plus body assertion |

There is **no automated rollback** — no health-gated deploy, no automatic revert on failed probe, no blue-green swap back. The only automatic behaviours are the runtime's own: a failed bind exits `1` immediately rather than half-starting, and the port is released the instant the process exits, so a restart never has to wait for a cooldown.

#### 8.5.2.4 Post-Deployment Validation

Validation is entirely black-box, and it must assert content rather than status, because every path — including `/health`, `/ready`, `/metrics` and a deep nonexistent path — returns `200` with the same 14 bytes.

| Validation | Command or signal | Pass condition |
|---|---|---|
| Process started | Supervisor stdout capture | `Server running at http://127.0.0.1:3000/` (41 bytes) within a 1-second window; measured 26–37 ms |
| Port listening | TCP connect, or the kernel listening-socket table | A listening entry for port `0BB8` (`3000`) exists |
| Wire contract | `curl -s -o /dev/null -w 'status=%{http_code} bytes=%{size_download}\n' http://127.0.0.1:3000/` | `status=200 bytes=14` |
| Content identity | Body digest, or a byte comparison | md5 `bea8252ff4e80f41719ea13cdf007273` |
| No startup error | stderr capture | 0 bytes; any `EADDRINUSE` trace means the deploy failed and the previous instance is still running |
| Shutdown contract | `kill -TERM <pid>` then `wait` | Exit status `143`, port released, no listener remaining |

Because no probe can distinguish a healthy instance from a stale one on this service, the post-deploy check must confirm that the **expected** bytes are served by the **new** process — which in practice means checking the process identity or start time alongside the response, since the previous instance would have passed the same assertion.

#### 8.5.2.5 Release Management

| Release concern | State | Consequence |
|---|---|---|
| Version numbering | None — no tag, no `version` field, no changelog | The commit SHA is the release identifier: `7cfcaae` (server), `c1ce18e` (JSDoc line), `29dfc01` (README), `5937dc2` (project guide), `eccc3a9` (merge of PR #1) |
| Release notes | None in the repository; the project guide records status and outstanding tasks | Release communication is out of band |
| Change approval | Human review only; no policy as code | A protected default branch and required review would have to be configured in the hosting platform |
| Environment naming | No environments exist (§8.1.2.3) | "Production" is whichever host is serving; there is no per-environment release track |
| Frequency | Event-driven and rare: five commits on a single day, none since | Nothing constrains frequency, and nothing validates a change before it ships |
| Distribution | Clone or fetch from GitHub at deploy time | No package feed, image registry or release asset exists |
| Compatibility promises | None expressed | The wire contract — port 3000, `200`, 14 bytes — is the only interface consumers can rely on |


### 8.5.3 Gate Execution Environment

Every gate result this section cites was produced in a **local POSIX shell on a Linux host with a Node.js runtime on `PATH`** — no hosted CI runner, cloud shell, remote scripting service or pipeline product was involved, and none is recorded anywhere in the project. The project guide's own test-results table names the harness that produced its 100 recorded checks, and it is entirely local tooling:

| Harness component | Role in the recorded gates | Checks the guide records |
|---|---|---|
| `node --check` | Static syntax gate over the single script | 2 passed, 0 failed |
| `curl` 8.x | HTTP matrix and the `status=200 bytes=14` assertion | 52 passed, 0 failed |
| POSIX `diff`, `cmp`, `od`, `grep` | Byte-for-byte documentation conformance | 36 passed, 0 failed |
| Shell process control (`kill`, `wait`, `/proc`) | Lifecycle, port release and second-instance contention | 6 passed, 0 failed |
| Headless Chrome | Rendering of the plain-text response at 200 | 4 passed, 0 failed |

Three consequences follow for anyone building a pipeline around this system. The gate set is **dependency-free**, so any runner image needs only a Node runtime and a shell — no package manager, browser driver or test framework — and the Chrome check is the one optional row, since it verifies rendering rather than the wire contract. The gate set is **cheap**, running in well under a second for the first four rows. And the gate set is **entirely absent from the repository**: the harness exists only in the environment that ran it, so a pipeline must recreate these commands from the table in §8.5.1.5 rather than invoking a configured script.


## 8.6 Infrastructure Monitoring

The repository deploys no monitoring agent, exporter, collector or dashboard, and the program emits exactly two signals: one 41-byte line on stdout per successful start and a failure trace on stderr. §6.5 documents the application-observability position in full — no metrics, logging pipeline, tracing or alert rules exist, and the metric set a tier can collect is black-box and host-level only. This sub-section covers the **infrastructure tier** that must supply everything else: what the host and the network must measure, against which measured baselines, and what each signal can and cannot prove.

### 8.6.1 Resource Monitoring

Resource monitoring is entirely host-side, because the process publishes nothing about itself. Four gauges are sufficient to characterise the instance, and all four have measured baselines to alert against.

| Resource signal | Measured baseline | Collection point | What a departure indicates |
|---|---|---|---|
| Resident memory | 48.3 MB idle; 58.2 MB after 2,000 requests; 57.4 MB idle and 58.1 MB after 100 requests per §6.5.3.5 | Host collector or `/proc/<pid>/status` (`VmRSS`) | Runtime or host pressure, not request retention — the program stores nothing per request |
| Open file descriptors | 22 at idle, unchanged after 2,000 requests | Host collector or `/proc/<pid>/fd` | Connection accumulation, since the program opens no file of its own |
| Thread count | 7, of which one runs JavaScript; constant | Host collector or `/proc/<pid>/status` (`Threads`) | A change means a different runtime or runtime configuration, not application behaviour |
| Listening sockets | 1 wildcard entry on TCP port 3000 | Kernel socket table (`/proc/net/tcp6`) or host exporter | 0 means the process is gone; more than 1 is impossible from this program |
| Host ceilings | `ulimit -n` = 1,024 and `net.core.somaxconn` = 1,024 on this host | Host configuration | These, not the program, bound concurrency; the program sets no backlog, timeout or cap |

Two rules follow. **Scale is horizontal or not at all**: the footprint is flat in traffic, so a rising memory or descriptor trend is a host or runtime artefact rather than capacity pressure from load, and the response is investigation, not resizing. **The host is the instrument**: because the process reports nothing, the host collector is the only source for these four values, and a dead host removes the source as well as the service — absent data must be treated as failure, not as health.

### 8.6.2 Performance Metrics Collection

Every performance metric is measured outside the process — at the client or at a proxy in front of port 3000 — because the handler performs no measurable work: it reads nothing from the request and writes a constant.

| Metric | Measured baseline (Node v22.23.5) | Collection point |
|---|---|---|
| Start to ready | 37 ms on this host; 26–28 ms across three runs in §6.5.3.2 | Supervisor capture of the banner on stdout |
| Sequential throughput, keep-alive | 2,000 requests in 186 ms (≈10,750 req/s) | Synthetic client |
| Concurrent throughput | 200 concurrent requests in 48 ms (≈4,170 req/s), all `200` | Synthetic client |
| Client-observed latency | p50 0.4 ms, p95 0.5 ms, p99 0.8 ms, max 3.6 ms over 200 sequential samples | Client timing or proxy logs |
| Response size | Exactly 14 bytes on every request | Probe body-length assertion |
| Availability | Binary: `200` with 14 bytes, or no answer | External probe; every path and method answers identically, so only content proves the right service is answering |

The interpretation that matters for thresholds is that none of these numbers describes the program's internal cost — there is no internal cost. Latency and throughput describe the network path, the proxy and the host, so a regression points at infrastructure rather than at a code change; and because there is no `5xx` path and no degradation state, availability is binary rather than graded.

### 8.6.3 Cost Monitoring and Optimisation

Cost monitoring is trivial here because spend is a fixed host price and does not vary with traffic: the workload's cost is the smallest instance the provider sells, plus a public IPv4 address where billed separately (§8.2.1), plus egress that is negligible at roughly 0.2 GB per million responses.

| Cost driver | Behaviour | Optimisation |
|---|---|---|
| Compute | Fixed — one instance, ~48–58 MB and a vCPU share, idle or saturated | Choose the smallest offer; nothing above 1 vCPU improves anything |
| Public IPv4 | Fixed, and on AWS/Azure/GCP larger than the compute line at the smallest sizes (≈$3.65/month) | Prefer providers that include the address (DigitalOcean $4, Lightsail $5), or an IPv6-only bundle |
| Egress | Proportional to request count, negligible: ≈$0.012 per million responses at $0.09/GB | No action; a 500 GB monthly allowance covers on the order of 10⁹ responses |
| Redundancy | Doubles the fixed cost | Justify a second host only against an availability objective; the second instance shares no state and adds nothing until the first fails |
| Waste to watch | Idle over-provisioning: multi-vCPU, large memory, managed platform features unused by the workload | Right-size to 512 MB–1 GB; delete any host that is not serving |
| Metering gap | The program emits no usage data, so cost attribution cannot come from the service | Use provider billing data alone; per-request cost accounting is not derivable from the system |

### 8.6.4 Security Monitoring

The security-relevant facts are all properties of the deployment rather than of the code, and each has a concrete signal an operator can watch.

| Security concern | Signal to monitor | Why it matters here |
|---|---|---|
| Exposure of port 3000 | Security-group or firewall rule changes; listening-socket inventory; external port scan of the host | The process binds **all interfaces** (`::`), so anything that reaches the port receives the greeting — there is no TLS and no authentication to stop it |
| Unexpected clients or volume | Proxy or load-balancer access logs | The program logs no request, so the edge is the only place a request is ever visible |
| Content substitution | Body length and md5 of the response on every probe (expected 14 bytes, `bea8252ff4e80f41719ea13cdf007273`) | A different service answering 3000, or an edited source file, is detectable only through the bytes |
| Information disclosure through stderr | Access to the process's stderr stream | The only diagnostic the system emits is the `EADDRINUSE` trace, which prints the Node version and the absolute path to the script |
| Runtime vulnerability exposure | Base-image and Node release currency against the support window | There is no third-party dependency to scan; the runtime is the entire surface (Node 22 reaches end-of-life 2027-04-30) |
| Unauthorised change | Host file integrity of `helloworld.js` against sha256 `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa`; git history of the remote | Configuration drift here means the deployed file differing from the reviewed commit; nothing else can change behaviour |

Because the program is plaintext, unauthenticated and bound to all interfaces by construction — and cannot be hardened without a source change, which the recorded scope forbids (§1.3.2) — the only effective security control is **network placement**: keep port 3000 off untrusted networks, terminate TLS and enforce identity at a fronting proxy, and treat every exposure change as a security event to be reviewed.

### 8.6.5 Compliance Auditing

No audit record is produced by the system: there is no request log, no access log, no timestamped event and no retention configuration in any commit. Compliance evidence therefore has to be assembled from four external artefacts, and its limits should be stated in any audit response rather than discovered later.

| Evidence need | Available source | Limit |
|---|---|---|
| Who accessed the service, when | Proxy or load-balancer access log | Only if a proxy exists; the program records nothing, and cannot |
| What version was running | Git history of `helloworld.js` plus the deployment record (commit SHA, Node release) | No tag, version field or changelog exists to corroborate |
| Whether the service was available | External probe history | Resolution is the probe interval, not continuous |
| Whether the deployment was reviewed | Hosting-platform pull-request and merge records | No policy as code; PR #1 was merged through the API with no required check |
| Whether configuration changed | Host file digest plus firewall-rule change history | No IaC exists, so no declarative baseline can be diffed |
| Data handling | Not applicable — no data is stored, processed or transmitted beyond the constant | Nothing to classify, retain or delete (§8.1.1.4) |

The practical consequence for a regulated consumer is that the **audit trail lives entirely outside the system**, in the proxy's logs and the hosting platform's change records, and its completeness is a property of those systems. Inside the repository, the only durable audit artefact is the git history of the single source file.


## 8.7 Required Diagrams

Four diagrams cover the areas this section's scope requires. Each is identified so the sub-sections above can reference it, and each states what it establishes. The diagrams distinguish what the repository actually supplies (one source file and its two output channels) from what a host and a consumer must supply around it.

### 8.7.1 Infrastructure Architecture

Diagram 8.7-1 — the whole infrastructure surface of the system, layer by layer, with the absent tiers drawn explicitly.

```mermaid
flowchart TD
    Client["HTTP client, browser or health probe"]
    subgraph EdgeTier["Edge tier - optional, supplied by the host or consumer"]
        Firewall["Host firewall or security group<br/>TCP 3000 exposure policy"]
        Proxy["Reverse proxy or load balancer<br/>optional TLS termination and access log"]
    end
    subgraph HostTier["Host tier - supplied outside the repository"]
        Supervisor["Supervisor or systemd unit<br/>restart policy and stdout capture"]
        subgraph NodeRuntime["Node.js runtime - host-selected, unpinned in the repository"]
            HttpModule["Built-in http module"]
            AppProcess["One process per host<br/>port 3000, 7 threads, 22 descriptors"]
        end
        HostCollector["Host collector<br/>RSS 48 to 58 MB, descriptor and thread counts"]
    end
    subgraph RepoTier["Repository artefact - the entire deployment unit"]
        SourceFile["helloworld.js<br/>142 bytes, one statement"]
        BannerLine["Readiness banner<br/>41 bytes on stdout, once per start"]
        ErrorTrace["EADDRINUSE trace on stderr<br/>only on a failed bind"]
    end
    subgraph AbsentTier["Deliberately absent - not in the repository"]
        NoCloud["No cloud service, container, orchestrator, CI pipeline or IaC definition"]
    end
    Client --> Firewall
    Firewall --> Proxy
    Proxy --> AppProcess
    Supervisor -->|"starts and restarts"| AppProcess
    SourceFile -->|"loaded by"| HttpModule
    HttpModule --> AppProcess
    AppProcess --> BannerLine
    AppProcess -.->|"bind failure"| ErrorTrace
    AppProcess --> HostCollector
    BannerLine --> Supervisor
    ErrorTrace --> Supervisor
```

What it establishes:

- Only the fourth band exists in the repository, and it holds a single file; every other band is supplied by a host, a supervisor, a proxy or a collector (§8.1.1.1).
- The supervisor's inputs are the two text channels the program does produce — the banner and the failure trace — and nothing else crosses the boundary upward (§8.6.1).
- The host collector reads the process from outside because the process reports nothing about itself; the four baselines beside it are the sizing facts from §8.1.1.3.
- The absent band is drawn rather than omitted, because the absence of a cloud service, container, orchestrator and pipeline is the architectural decision this section documents (§8.2–§8.5).

### 8.7.2 Deployment Workflow

Diagram 8.7-2 — the deployment path as it actually runs: local gates, human review, a stop-and-replace on the host, and a content-asserting post-deploy check.

```mermaid
flowchart TD
    Change(["Change to helloworld.js"]) --> Syntax["node --check helloworld.js"]
    Syntax -->|"syntax error"| Fix["Edit the file"]
    Fix --> Syntax
    Syntax -->|"exit 0"| LocalStart["Start locally: node helloworld.js"]
    LocalStart --> BannerCheck{"41-byte banner on stdout"}
    BannerCheck -->|"no"| FreePort["Read stderr EADDRINUSE trace, free port 3000"]
    FreePort --> LocalStart
    BannerCheck -->|"yes"| WireCheck{"curl assertion: status=200 bytes=14"}
    WireCheck -->|"no"| Fix
    WireCheck -->|"yes"| PullRequest["Open a pull request to the default branch"]
    PullRequest --> Merge["Merge - human review only, no required status check"]
    Merge --> Checkout["On the host: git fetch and git checkout of the commit"]
    Checkout --> StopOld["Signal the running process: SIGTERM, exit 143"]
    StopOld --> StartNew["node helloworld.js under supervision"]
    StartNew --> PostCheck{"Post-deploy probe: 200, 14 bytes, md5 match"}
    PostCheck -->|"no"| Rollback["Check out the previous commit and restart"]
    Rollback --> PostCheck
    PostCheck -->|"yes"| Record["Record commit SHA, Node release and result"]
    Record --> ReleaseDone(["Release complete"])
```

What it establishes:

- There is no build stage: the gate sequence runs against the source file that is also the artefact, so nothing can differ between what was reviewed and what is deployed (§8.5.1.4).
- The only automated decision point in the whole flow is `node --check`; every other gate — banner, body bytes, review — is executed by a person or an out-of-band script (§8.5.1.5).
- Deployment is stop-then-start on one host, with no blue-green, canary or rolling alternative available because the port is a literal (§8.5.2.1).
- Rollback re-enters at the validation point rather than restarting the flow, which is possible only because the artefact has no installed state to unwind (§8.5.2.3).

### 8.7.3 Environment Promotion Flow

Diagram 8.7-3 — the promotion path the repository actually has: a working branch and a human gate, with no staging tier and no environment-specific configuration.

```mermaid
flowchart LR
    subgraph DevTier["Development - working branch"]
        WorkBranch["Working branch<br/>jr_br_22dec or jr_br-16nov_1"]
        LocalGate["node --check, local start, 200 with 14 bytes"]
    end
    subgraph ReviewTier["Review - GitHub pull request"]
        PullReq["Pull request against the default branch"]
        HumanReview["Human review; no CI status can be required"]
    end
    subgraph AcceptedTier["Accepted - default branch"]
        MainBranch["main at 7cfcaae<br/>helloworld.js only"]
    end
    subgraph ProductionTier["Production - one host per instance"]
        HostProcess["Supervised process on TCP port 3000"]
        HostProbe["External probe: 200 with 14 bytes"]
    end
    DocRefs["Documentation refs<br/>origin/blitzy-380feb27 and origin/jr_br-16nov_1<br/>carry README.md and the project guide"]
    NoStaging["No staging tier exists - the program reads no configuration, so no environment can differ"]
    WorkBranch --> LocalGate
    LocalGate --> PullReq
    PullReq --> HumanReview
    HumanReview --> MainBranch
    MainBranch -->|"clone or checkout the commit"| HostProcess
    HostProcess --> HostProbe
    DocRefs -.->|"outstanding publish step: merge to main"| MainBranch
    NoStaging -.-> PullReq
```

What it establishes:

- Promotion is branch-based and manual: the gate between review and production is a human merge, recorded as merge commit `eccc3a9` for the one pull request the repository has seen (§8.1.2.3).
- `main` and `jr_br_22dec` both sit at `7cfcaae`, so the documentation delivery still lives on separate refs — the publish step the project guide leaves open is the last link in this flow.
- There is no staging tier to promote through: a configuration-free program behaves identically on every host, so a staging environment would prove nothing a local run has not already proved.
- Production's only durable evidence is the external probe, which is why the two production nodes are a process and a probe rather than a deployment record (§8.5.2.4).

### 8.7.4 Network Architecture

Diagram 8.7-4 — the network path into the service, its dual-stack wildcard bind, the optional fronting controls, and the absence of any outbound traffic.

```mermaid
flowchart LR
    subgraph ClientPop["Client population"]
        Browser["Browser"]
        Probe["Health probe"]
        Smoke["Smoke-test client or curl"]
    end
    subgraph NetPath["Network path"]
        DnsName["Optional DNS name<br/>supplied by the host or consumer"]
        Fw4["Inbound TCP 3000 over IPv4"]
        Fw6["Inbound TCP 3000 over IPv6<br/>dual-stack bind, not exercised here"]
    end
    subgraph FrontLayer["Optional fronting layer"]
        TlsTerm["TLS termination<br/>certificate owned here, not by the program"]
        AccessLog["Access log<br/>the only request record that can exist"]
    end
    subgraph ServiceSide["The service itself"]
        WildcardSock["Wildcard listening socket<br/>all interfaces on port 3000"]
        ConstantHandler["Constant handler<br/>200, 14 bytes, LF terminated"]
        NoEgress["Outbound connections: none<br/>no DNS lookup, no API call, no egress rule"]
    end
    Browser --> DnsName
    DnsName --> Fw4
    Probe --> Fw4
    Smoke --> Fw4
    Fw4 --> TlsTerm
    TlsTerm --> WildcardSock
    Fw6 --> WildcardSock
    TlsTerm --> AccessLog
    WildcardSock --> ConstantHandler
```

What it establishes:

- The only ingress is TCP port 3000, bound on the wildcard address, so the host firewall or security group is the single exposure control; the program offers no allow-list, authentication or rate limit (§8.6.4).
- TLS and request logging are optional fronting services owned by the deployment: the program speaks plaintext HTTP, sends no `Content-Type`, and records no request (§8.1.1.4).
- IPv6 is drawn as a parallel path because Node's default bind is dual-stack, though `[::1]` was never exercised in this environment and no IPv6 claim is made for the response path.
- The isolated node inside the service band is the outbound direction: there is none, which is why this service needs no egress rule, no DNS resolution and no credential for any external system (§8.2).


## 8.8 References

- `helloworld.js` — the entire system and the source of every behavioural fact in this section: the literal `listen(3000)`, the absent host argument (wildcard bind), the constant 14-byte body written by `res.end`, the single `console.log` banner, the absence of an `error` listener, the absence of any signal handler, and the absence of any read of `process.env`, file or argument. Artefact identity: 142 bytes, sha256 `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa`.
- `""` (repository root) — established that the working tree holds exactly one tracked file and no sub-folder, manifest, lockfile, container definition, IaC template, orchestration manifest, pipeline configuration or monitoring configuration. Basis for the non-applicability determinations in §8.2, §8.3, §8.4, §8.5 and §8.6.
- Git history across every ref (`git log --all --name-only`, `git rev-list --objects --all`, `git ls-tree -r <ref>`, `git for-each-ref`) — established the complete set of paths ever committed (`helloworld.js`, `README.md`, `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md`), the absence of any infrastructure-shaped path in history, the five commits (`7cfcaae`, `c1ce18e`, `29dfc01`, `5937dc2`, `eccc3a9`), the branch set (`main`, `jr_br_22dec`, `origin/jr_br-16nov_1`, `origin/jr_br_22dec`, `origin/blitzy-380feb27-…`), the absence of tags, and the remote `https://github.com/rjhonsi-blitzy/Simple_JS_2.git`.
- `README.md` (commit `29dfc01`, present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-…`, not in the current tree) — recorded "Install: none — the project has no dependencies and no package manifest" and the single start path `node helloworld.js`; establishes that no install, build or configuration step exists to automate or gate.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (present on `origin/blitzy-380feb27-…` and `origin/jr_br-16nov_1`, not in the current tree) — supplied §9.1 host prerequisites (Node on `PATH` verified at v22.23.5, port 3000 free, one instance per host), §9.2 clone-only acquisition, the background start and stop procedures, the test-results tally and harness (36 documentation conformance, 52 HTTP matrix, 6 lifecycle, 2 syntax gate, 4 browser), the risk register entries for missing regression protection, the hardcoded port, the unstated runtime version and the absent TLS and authentication, the outstanding publish step, and Appendix A/B (command reference and the port table: TCP 3000 on all interfaces, no TLS, `PORT` ignored). Used throughout §8.1.2, §8.5 and §8.6.
- Sections of this specification consulted for consistency: §1.3 (scope boundaries, forbidden artefacts, out-of-scope capabilities, unsupported use cases), §3.6 (development and deployment posture, artefact identity, topology and contract values), §6.5 (monitoring position, measured baselines, runbooks RB-1 to RB-5, candidate service-level objectives).
- `[local]` Runtime verification on Ubuntu 24.04.5 with Node v22.23.5, loopback and a scratch copy outside the repository — direct observations underpinning §8.1.1.3, §8.1.1.4, §8.1.2.4, §8.5.2 and §8.6: start-to-banner 37 ms; stdout 41 bytes and stderr 0 bytes on success; `GET /` → `200` with 14 bytes, `time_total` 3.6 ms, body md5 `bea8252ff4e80f41719ea13cdf007273`; headers `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`; `VmRSS` 48,276 kB idle rising to 58,208 kB after 2,000 requests; 22 open descriptors and 7 threads, unchanged under load; 2,000 sequential keep-alive requests in 186 ms (≈10,750 req/s) and 200 concurrent requests in 48 ms (≈4,170 req/s); `SIGTERM` → exit `143` with the port released and no listening entry remaining; `node --check helloworld.js` → exit 0; host ceilings `ulimit -n` 1,024 and `net.core.somaxconn` 1,024; Node binary 125 MB and a full installation 567 MB; `docker`, `kubectl`, `terraform`, `ansible` and `pm2` absent from `PATH`, `systemd` present.
- `[web]` Node.js release schedule and supported platforms — https://github.com/nodejs/Release and https://endoflife.date/nodejs: Node 26 Active LTS from 2026-10-28 (EOL 2029-04-30), Node 24 Maintenance LTS (EOL 2028-04-30), Node 22 Maintenance LTS (EOL 2027-04-30, the release verified here); used for the runtime support window in §8.1.1.1 and the base-image guidance in §8.3.1.
- `[web]` Docker Official Image for Node.js — https://github.com/nodejs/docker-node (README and `versions.json`), https://hub.docker.com/_/node and https://raw.githubusercontent.com/nodejs/node/v24.x/BUILDING.md: published variants (`bookworm`, `trixie`, `-slim`, `alpine`), default Debian base per major, amd64/arm64 and arm32 availability, glibc ≥ 2.28 and kernel ≥ 4.18 requirements for the 22/24/26 lines, musl/Alpine support status, and `libatomic` becoming a runtime requirement from Node 25; used in §8.3.1 and §8.3.2.
- `[web]` Hosting price sources for the estimates in §8.2.1 — https://www.digitalocean.com/pricing/droplets, https://aws.amazon.com/lightsail/pricing/, the AWS EC2 on-demand price list (t4g.nano, t4g.micro), the Azure Retail Prices API (Standard_B1s), https://cloud.google.com/free/docs/free-cloud-features (e2-micro free tier) and https://docs.hetzner.com/cloud/servers/overview; plus public-IPv4 charges (https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/, Google Cloud external-IP pricing, DigitalOcean Reserved IPs pricing) and egress tiers (AWS data transfer out, Azure bandwidth, Google Cloud VPC network pricing, DigitalOcean bandwidth billing). All figures are published list prices as of late 2026 and are presented as estimates; no cost is committed by this repository.
- No source in the repository, and no external source, states a provider, region, account or hosting product for this system. §8.2.1 is a cost envelope derived from the workload's measured size, not a selection.


# 9. Environment Setup & Validation

Environment setup and validation depend on the environment set used to run the project. This Technical Specification is derived from the codebase alone.

# 10. Appendices

## 10.1 Additional Technical Information

The sections above state what the system does; this appendix records the measured reference data behind those statements that no earlier section reproduces in full. Four kinds of information belong here: the byte-exact HTTP exchange as the runtime emits it on the wire, the Node.js runtime defaults that produce the observed framing and limits, the digests and byte counts of every artefact in the repository's history, and the git provenance that explains why the two entry documents are absent from the checked-out branch. A final sub-section consolidates the identifier conventions the document uses across sections. Every value was observed in the environment described in 10.1.1; nothing here is proposed, estimated or inferred from documentation.

### 10.1.1 Verification Environment

All measurements in this specification were taken on one host. Recording the exact toolchain matters because the repository pins no runtime version (§3.1.3), so the version below is an observation about the verification host, not a constraint expressed by the project.

| Component | Version observed | Role in the recorded evidence |
|---|---|---|
| Node.js runtime | v22.23.5 | Executes `helloworld.js`; originates every HTTP framing, signal and timing observation in this document |
| npm | 11.21.3 | Ships with the runtime and is present on the host; the project never invokes it, because no manifest exists |
| curl | 8.5.0 (libcurl 8.5.0, OpenSSL 3.0.13, nghttp2 1.59.0) | Client used for the status, size and header assertions (`status=200 bytes=14`) |
| git | 2.43.0 | Ref enumeration, blob scans across all commits, and byte comparison of documented variants |
| Host OS and architecture | Ubuntu 24.04.5 LTS, x86_64 | Kernel socket table (`/proc/net/tcp6`), signal delivery, `/proc` resource telemetry |
| Raw-socket client | Python 3 (ad hoc, not part of the project) | Only used to capture byte-exact request and response frames in 10.1.4 |

### 10.1.2 Artefact Digests and Byte Counts

The repository has held exactly four blobs in its entire history: two versions of the program, the README, and the project guide. The digests below fix the identity of each, so a reviewer can prove that a checked-out file is the artefact the specification describes. Earlier sections record the body and banner digests (§2.4.7, §6.5.6.1) and the sha256 of the default-branch program (§8.1); this table consolidates those and adds the values not previously recorded.

| Artefact and location | Bytes / lines | sha256 | md5 |
|---|---|---|---|
| `helloworld.js` — `main`, `jr_br_22dec`, `7cfcaae` | 142 bytes, 1 line | `7ea2abcb0805c59850e394c643ba07919e2086f7b04d367f5dc804dc47c8ccaa` | `ddf4264bd5f8b46589268ae3da9aa9bc` |
| `helloworld.js` — documented variant, `origin/jr_br-16nov_1` | 242 bytes, 2 lines | `7155a805da5a4e8d29ceea3ceb2537018e1e797358e13e89c35fc96164b0e736` | `bee2b86d0d09068bda341effeb4787c5` |
| `README.md` — `origin/jr_br-16nov_1` | 117 bytes, 5 lines | `d063f58f873d942f428324878150d3cba61da77930a60734b6d9f587a1f103ed` | `f7bbe379c3c2d325bb05a42fda70d855` |
| Response body `Hello, World!` plus LF | 14 bytes | `c98c24b677eff44860afea6f493bbaec5bb1c4cbb209c6fc2bbb47f66ff2ad31` | `bea8252ff4e80f41719ea13cdf007273` |
| Readiness banner plus LF | 41 bytes, 1 line | — (not previously computed) | `8cad1f3a77460d577f65785ef8e9b61e` |

**Byte-level structure.** The 142-byte program is a single line of pure ASCII terminated by one LF; `od -c` shows no byte above `0x7F`, no BOM and no CRLF, and the file ends `… 3 0 0 0 / ' ) ) ; \n`. One distinction matters when the source is compared against captured response bytes: the newline that ends the greeting is written in the source as the two-character escape sequence `\n` inside the string literal, whereas the byte that ends the file is a real `0x0A`. The source therefore contains two characters where the response contains one byte, which is why a byte-for-byte `cmp` between the file and the response correctly fails. The documented variant is the same statement preceded by a single 100-byte JSDoc line, so the executable line is identical: a `cmp` of the statement alone reports no difference.

```javascript
/** HTTP request handler that replies to every request with the plain-text body 'Hello, World!'. */
require('http').createServer((req,res)=>res.end('Hello, World!\n')).listen(3000,()=>console.log('Server running at http://127.0.0.1:3000/'));
```

### 10.1.3 Git Provenance and Retrieval of the Documentation Set

The two entry documents are reachable but not present in the checked-out tree, which is why several sections cite them by ref rather than by path (§1.2.2, §3.6.4, §6.5.7). The object database holds five commits, six trees, four blobs and no tags; the checkout is branch `jr_br_22dec` at `7cfcaae` with a clean working tree, and the remote `origin` is `https://github.com/rjhonsi-blitzy/Simple_JS_2.git`.

| Ref | Commit | Content carried |
|---|---|---|
| `main`, `origin/main`, `jr_br_22dec`, `origin/jr_br_22dec` | `7cfcaae` "Add a simple HTTP server that responds with 'Hello, World!'" | `helloworld.js` only, 142 bytes |
| `origin/jr_br-16nov_1` | `eccc3a9` "Merge pull request #1" | The merge of the documentation line into the program line: `helloworld.js` 242 bytes, `README.md`, project guide |
| Documentation line, itself | `c1ce18e` → `29dfc01` → `5937dc2` | Handler JSDoc line; then `README.md`; then the project guide |
| `origin/blitzy-380feb27-8694-4752-8839-b884419c6960` | `5937dc2` "Adding Blitzy Project Guide: Project Status and Human Tasks Remaining" | `helloworld.js` 242 bytes, `README.md`, project guide |

```mermaid
flowchart LR
    C0["7cfcaae<br/>initial server commit<br/>helloworld.js 142 B"]
    C1["c1ce18e<br/>handler JSDoc line added"]
    C2["29dfc01<br/>README.md 117 B added"]
    C4["5937dc2<br/>project guide added"]
    C3["eccc3a9<br/>merge of pull request 1"]
    R1["main, jr_br_22dec<br/>and their origin refs"]
    R2["origin/jr_br-16nov_1"]
    R3["origin/blitzy-380feb27<br/>8694-4752-8839-b884419c6960"]
    C0 --> C1 --> C2 --> C4
    C0 --> C3
    C4 --> C3
    C0 --> R1
    C3 --> R2
    C4 --> R3
```

The three commands below read the absent documents without checking out or altering the working tree; they are the retrieval paths a reviewer needs to verify the claims in §2.1.7, §2.2.7 and the runbooks of §6.5.4.

```bash
git show origin/jr_br-16nov_1:README.md
git show origin/jr_br-16nov_1:helloworld.js
git show "origin/jr_br-16nov_1:blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md"
```

### 10.1.4 Measured Wire Reference

Earlier sections name the four response headers and their values; this sub-section records the frame exactly as the runtime wrote it, because header order and letter case are observable to any client and to any proxy rule that inspects them. The captures are byte-exact, taken with a raw socket on loopback.

```text
GET /any/path?q=1 HTTP/1.1 + Host: x
HTTP/1.1 200 OK\r\nDate: …\r\nConnection: keep-alive\r\nKeep-Alive: timeout=5\r\nContent-Length: 14\r\n\r\nHello, World!\n
```

| Request shape | Status line and header set observed | Body |
|---|---|---|
| `HTTP/1.1` GET with `Connection: keep-alive` (default) | `HTTP/1.1 200 OK`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` | 14 bytes, `Hello, World!` plus LF |
| `HTTP/1.1` GET with `Connection: close` | `HTTP/1.1 200 OK`, `Date`, `Connection: close`, `Content-Length: 14` | 14 bytes |
| `HTTP/1.0` GET | `HTTP/1.1 200 OK`, `Date`, `Connection: close`; no `Content-Length`, no `Keep-Alive` | 14 bytes, delimited by connection close |
| `HEAD` (any version) | `HTTP/1.1 200 OK`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`; no `Content-Length` | None |

Two details complete the picture. **Header order is fixed** as `Date`, `Connection`, `Keep-Alive`, `Content-Length` for a persistent connection, because that is the order in which the runtime appends them; a proxy rule or log parser may rely on the set, but not on any position being stable across HTTP versions. **Header case is Node's canonical capitalisation** — `Date`, `Connection`, `Keep-Alive`, `Content-Length` — confirmed in the raw capture above. The project guide records the same four headers in lowercase (`connection`, `content-length`, `date`, `keep-alive`), a difference of presentation rather than behaviour: that list was transcribed from a browser's developer-tools view, which normalises names to lowercase for HTTP/1.1, whereas the bytes on the wire use the capitalised form. HTTP header names are case-insensitive, so both records are correct for their vantage point; the captured frame is authoritative for anything that reads raw bytes.

No `Content-Type`, `Cache-Control`, `ETag`, `Last-Modified`, `Expires`, `Vary`, `Allow`, `Access-Control-*` or security header is ever emitted, which is why §5.3.5 and §5.4.4 record caching and permissive-web controls as absent rather than misconfigured.

### 10.1.5 Node.js Runtime Defaults Governing Observed Behaviour

The program configures nothing (§3.2.1, ADR-006), so every limit and timeout a consumer meets is a runtime default inherited at creation. Naming them converts the observed behaviour of §4.1.2 and §5.4.3 from assertions into consequences, and tells an operator which values change if the runtime version changes on the host.

| Setting (v22.23.5 default) | Value | Observable behaviour it governs |
|---|---|---|
| `http.maxHeaderSize` | 16 384 bytes (16 KiB) | The `431 Request Header Fields Too Large` returned for a 20 000-byte header value (§4.1.2, D-3); the parser rejects before the listener is called |
| `server.keepAliveTimeout` | 5 000 ms | The `Keep-Alive: timeout=5` header, and the idle close that ends a reused connection (W-03) |
| `server.headersTimeout` | 60 000 ms | How long a client may take to deliver the header block before the runtime ends the connection without invoking the listener |
| `server.requestTimeout` | 300 000 ms | Upper bound on a complete request; unreachable in practice, because the body is never read and the response is written immediately |
| `server.timeout` | `0` (no socket inactivity timeout) | A connected socket is never closed for inactivity by the server itself; only keep-alive and the parser's own limits apply |
| `server.maxRequestsPerSocket` | `0` (unlimited) | Connections, not request counts, are the constraint — hence the descriptor-based capacity guidance of §8.1.1.3 |

Two consequences follow. First, none of these values is a design decision of the project and none can be tuned from it: changing any requires a source edit that the recorded scope forbids (§1.3.2), so the only lever is the Node release the host installs. Second, the runtime version is the one uncontrolled variable in the system (§3.1.3), and a host that runs a different Node line may exhibit different parser limits or default headers while the repository's bytes stay identical.

### 10.1.6 Cross-Section Identifier Conventions

Identifiers are used consistently but are defined in several different sections; this table is the single index to them.

| Prefix or form | Meaning | Introduced in | Example |
|---|---|---|---|
| `F-###` | Feature in the catalog | §2.1.1 | `F-002` Invariant Static Greeting Response |
| `F-###-RQ-###` | Requirement within a feature, with MoSCoW priority | §2.2.1 | `F-002-RQ-002` exact 14-byte body |
| `ADR-###` | Reconstructed architecture decision record | §5.3.1 | `ADR-006` literal port, fail-fast startup |
| `C-#` | Component in the runtime composition | §5.1.2 | `C-3` the inline request listener |
| `DF-#` | Data flow across the system boundary | §5.1.3 | `DF-3` response synthesis |
| `W-##` | Executable workflow | §4.1.1 | `W-05` start failure on a bound port |
| `D-#` | Decision point, owned by the runtime or the caller | §4.1.2 | `D-1` is TCP port 3000 free? |
| `EP-#` | Error-handling path in a workflow | §4.1.2 | `EP-1` start failure, exit 1 |
| `RB-#` | Runbook executed by a responder | §6.5.4.3 | `RB-2` start fails with exit status 1 |
| `Diagram X.Y-Z` | Diagram identifier within a section | §4.4, §6.5.5 | `Diagram 6.5-1` monitoring architecture |

Identifier numbering carries meaning in two places: feature identifiers run `F-001` to `F-006` in priority order within the catalog, and requirement suffixes are sequential within their feature. No identifier has been renumbered or reused, so a reference in any section resolves to exactly one object.


## 10.2 Glossary

Definitions below are specific to this document's usage. Where a term has a general meaning in software engineering, the definition here states what it denotes for this one-file service, so that a reader who meets the term in one section can rely on it meaning the same thing in every other.

| Term | Definition as used in this specification | Section |
|---|---|---|
| Artefact (deployable artefact) | The unit that is deployed and run. Here it is the source file itself, `helloworld.js`, because no build step produces a separate output; the phrase never refers to a generated bundle in this document | §3.6.2 |
| Banner (readiness banner) | The single 41-byte line `Server running at http://127.0.0.1:3000/` plus LF that the `listen` callback writes to stdout once after the port is bound. It is the only positive readiness signal the program emits | §2.1.4 |
| Black-box probe | An external check that asserts status `200` **and** a 14-byte body. Because every path answers identically, a status-only check proves nothing about which service replied | §6.5.3.1 |
| Body (greeting) | The constant 14-byte payload `Hello, World!` followed by one LF, written by `res.end`. It is the only payload the system holds or emits | §2.1.3 |
| Composition root | The single expression in `helloworld.js` where the server, the request listener and the readiness callback are wired together. It is the whole program: a change to it is a whole-system change | §5.1.2 |
| Connection reuse (keep-alive) | The runtime's persistence of an HTTP/1.1 connection for further requests, with a 5-second idle window. It is a runtime behaviour, not an application feature, and the program cannot observe or influence it | §4.1.2 |
| Consumer | Any party that calls the service — client, browser, probe, smoke test, smoke-test fixture, or the proxy or load balancer placed in front of port 3000 | §1.3.1.1 |
| Determinism | The property that the reply is byte-identical for every request, path, method, client and restart, because the body is a compile-time literal and the request is never read. It is the system's principal design guarantee | §2.4.2 |
| Documented variant | The 242-byte form of the program present on the documentation refs: the 142-byte statement preceded by one 100-byte JSDoc summary line. The executable line is unchanged | §2.1.7 |
| Documentation refs | The two git refs that carry `README.md` and the project guide — `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960` — as distinct from the default branch, which carries only the program | §3.6.4 |
| Fail fast | The startup policy of letting a bind failure terminate the process with exit 1 and an unhandled-error trace, instead of retrying or continuing to appear alive while serving nothing | §5.4.3 |
| Feature | One of the six catalogued capabilities `F-001` to `F-006`. Features are analytical facets of one statement, not separable modules | §2.1.1 |
| Greeting endpoint | The system seen from a consumer's side: a deterministic HTTP endpoint whose only contract is status `200` and a 14-byte body, used to prove a runtime, a port and a network path work | §1.1 |
| Idempotent request | A request with no side effect, so repeated, retried and concurrent requests are indistinguishable. Every request to this service is idempotent by construction, which is why no idempotency contract is needed | §4.3.1 |
| Literal port | TCP port 3000 written as a constant in the source and repeated in the banner text and the README run command. It cannot be changed without editing the program, and it limits the host to one instance | §2.4.1 |
| Operator | Whoever starts, stops and supervises the process — by pid, since the program has no name of its own and stopping by name could affect other Node processes | §2.2.6 |
| Perimeter | The host firewall, reverse proxy, gateway or orchestrator outside the repository. It owns TLS termination, authentication, rate limiting, access logging and exposure control, none of which exists in-process | §5.3.6 |
| Project Guide | `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md`, the delivery's own status and verification record, present on the documentation refs only | §6.5.7 |
| Race and interleaving | Not applicable in the usual sense: each request's handler runs to completion with no asynchronous call and no shared mutable state, so there is nothing to serialise | §4.3.1 |
| Recorded scope | The delivery constraint that the program must not change and that no manifest, lockfile, dependency, test, configuration or CI file may be added. Most absences in this specification are decisions under this rule rather than gaps | §1.3.2 |
| Recovery point / recovery time objective | Zero data loss and a recovery time dominated by host provisioning, because no state is persisted: recovery is "provision a host, place the file, start the process" | §5.4.6 |
| Runbook | A numbered recovery procedure, `RB-1` to `RB-5`, executable as written and stating the expected observation at each step | §6.5.4.3 |
| Runtime defaults | The values Node.js supplies when the program configures nothing — response headers, the 5-second keep-alive window, parser size limits and signal exit codes. They are inherited rather than chosen | §10.1.5 |
| Supervisor | The host-level process manager that launches the process, captures stdout and stderr, records the exit status and restarts on failure. It is the only party that can observe readiness | §6.5.2.2 |
| Unhandled `error` event | What a bind failure becomes because the program registers no `error` listener on the server object: the event throws inside the runtime, a trace goes to stderr and the process exits 1 | §5.4.3 |
| Wildcard bind (dual-stack) | Binding with no host argument, so the listener occupies the IPv6 wildcard address and serves IPv4 clients through dual-stack. The banner's `127.0.0.1` is text, not the bind address | §1.2.1 |
| Zero-dependency operation | The property that the only module loaded is Node's built-in `http`, so there is no install step, no lockfile, no transitive tree and no supply chain to audit | §2.1.5 |


## 10.3 Acronyms

Every acronym used in this specification is expanded below, with the context in which it appears. Acronyms whose expansions are industry-standard appear once; the two that could be misread in this document are RPO and RSS, both of which concern the absence of stored data and the runtime's memory rather than anything feed- or sync-related.

| Acronym | Expansion | Where it appears in this document |
|---|---|---|
| ADR | Architecture Decision Record | §5.3 — seven decisions reconstructed from the code, `ADR-001` to `ADR-007` |
| API | Application Programming Interface | §3.2.2 (the four-call API surface), §4.1.3 (no contractual API is exposed) |
| APM | Application Performance Monitoring | §3.4.1 — recorded as an absent third-party service category |
| ASCII | American Standard Code for Information Interchange | §3.1.1 (source encoding), §2.2.3 (untyped body treated as ASCII) |
| AWS | Amazon Web Services | §3.7 — absent from the default technology stack mapping |
| BOM | Byte Order Mark | §3.1.1 — the source file has none |
| CDN | Content Delivery Network | §3.4.1 (absent), §5.3.5 (rejected as a consumer-side caching option) |
| CI/CD | Continuous Integration / Continuous Delivery | §3.6.4 — no pipeline exists; deployment is a checkout and a start |
| CORS | Cross-Origin Resource Sharing | §5.4.4 — no `Access-Control-*` header is emitted |
| CPU | Central Processing Unit | §8.1.1.3 — one core suffices; capacity guidance |
| CRLF | Carriage Return plus Line Feed | §3.1.1 — the source file uses LF only |
| CSS | Cascading Style Sheets | §3.7 — absent from the default technology stack mapping |
| CVE | Common Vulnerabilities and Exposures | §8.1.1.4 — no transitive CVE surface beyond the Node runtime itself |
| DDL | Data Definition Language | §3.5.2 — no schema or migration of any kind exists |
| DLP | Data Loss Prevention | §8.1.1.4 — no control applies, because no data is processed |
| DNS | Domain Name System | §1.3.2 (no lookup is performed), §8.1.1.2 (routing is a host concern) |
| EADDRINUSE | Node.js/OS socket error code: address already in use | §2.1.2, §4.1.2, §6.5.4.3 — the exit-1 start failure |
| ENOENT | Node.js/OS error code: no such file or directory | §2.2.5 — the failure `npm start` produces because no manifest exists |
| EOL | End of Life | §3.1.3, §8.1.1.1 — runtime support windows, since no version is pinned |
| ES5 / ES2015 | ECMAScript 5 (2009) / ECMAScript 2015 (6th edition, "ES6") | §3.1.1 — arrow functions set the ES2015 floor; the rest of the file is ES5-shaped |
| fd | File descriptor | §6.5.3.5, §8.1.1.3 — 22 open descriptors at idle; the real concurrency ceiling |
| HTML | Hypertext Markup Language | §3.7 — absent; the response carries no markup |
| HSTS | HTTP Strict Transport Security | §5.4.4 — no security header is emitted, and no TLS exists in-process |
| HTTP | Hypertext Transfer Protocol | Throughout — the system's only functional interface |
| HTTPS | HTTP Secure (HTTP over TLS) | §1.3.2 — any HTTPS front door belongs to the hosting environment |
| IaC | Infrastructure as Code | §3.7, §8.1.2.1 — absent; no declarative infrastructure exists |
| ID | Identifier | Throughout — feature, requirement, component and diagram identifiers |
| IPv4 / IPv6 | Internet Protocol version 4 / version 6 | §1.3.1.2 — the wildcard listener is IPv6 dual-stack and serves IPv4 clients |
| JSDoc | JavaScript documentation comment convention | §2.1.7 — the single summary line in the documented variant |
| JSON | JavaScript Object Notation | §8.1.2.2 — named among configuration formats the program does not read |
| KMS | Key Management Service | §3.4.1 — recorded as an absent secrets-management category |
| KPI | Key Performance Indicator | §1.2.3 — every indicator is a binary property measured externally |
| LF | Line Feed | §3.1.1, §10.1.2 — the single terminating byte of the source and of the response body |
| LTS | Long-Term Support | §3.1.3, §8.1.1.1 — Node 22 is Maintenance LTS; no version is pinned by the repository |
| md5 | Message-Digest algorithm 5 | §2.4.7, §6.5.6.1, §10.1.2 — the digest used to assert body and banner identity |
| MoSCoW | Must have, Should have, Could have, Won't have | §2.2.1 — the requirement priority scheme |
| mTLS | mutual Transport Layer Security | §5.3.6, §8.1.1.4 — client-certificate authentication, rejected in-process and delegated to the proxy |
| OIDC | OpenID Connect | §3.4.1 — recorded as an absent identity-provider category |
| OS | Operating System | Throughout — socket ownership, signal delivery and process accounting |
| OTLP | OpenTelemetry Protocol | §6.5.2.3 — no exporter or SDK exists, so no trace data is shipped |
| p50 / p95 / p99 | 50th, 95th and 99th percentiles | §6.5.3.2, §6.5.6.1 — client-observed latency baselines |
| PID | Process Identifier | §2.2.6, §5.3.8 — the process is stopped by pid, never by name |
| POSIX | Portable Operating System Interface | §3.6.1, §5.1.4 — signals, exit statuses and the tools used for verification |
| RPO / RTO | Recovery Point Objective / Recovery Time Objective | §5.4.6, §8.1.2.4 — effectively zero data loss; recovery bounded by host provisioning |
| RSS | Resident Set Size — resident memory of the process | §2.4.7, §6.5.3.5, §10.1.5 — about 50–58 MB, dominated by the runtime |
| SAML | Security Assertion Markup Language | §3.4.1 — recorded as an absent identity-provider category |
| SDK | Software Development Kit | §3.4.1, §6.5.2.3 — no vendor SDK is present for any service |
| SIGINT / SIGTERM | Signal: interrupt / signal: terminate | §2.1.6, §5.3.8 — exit 130 and exit 143 under Node's default handling |
| SLA | Service Level Agreement | §5.4.5, §6.5.3.4 — none is defined; an SLA can only be an operations commitment |
| SSO | Single Sign-On | §1.3.2 — no identity provider participates in the system |
| TCP | Transmission Control Protocol | Throughout — the listener owns TCP port 3000 exclusively |
| TLS | Transport Layer Security | Throughout — absent in-process; terminated at the perimeter |
| UI | User Interface | §7 — the determination that no user interface is required |
| URL | Uniform Resource Locator | §2.1.4 — the loopback URL in the banner is text, not a probe target |
| UTF-8 | Unicode Transformation Format, 8-bit | §3.1.1 — the encoding of `README.md`; the response body is plain ASCII |
| VSZ | Virtual Set Size — virtual memory size of the process | §2.4.7 — reported alongside RSS as a runtime baseline |
| WAF | Web Application Firewall | §5.4.4 — a perimeter control that must be supplied outside the repository |
| YAML | YAML Ain't Markup Language | §8.1.2.2 — named among configuration formats the program does not read |

**Local identifier prefixes.** The document also uses non-standard prefixes defined within this specification rather than by an external standard: `F-` (feature), `RQ` (requirement), `C-` (component), `DF-` (data flow), `W-` (workflow), `D-` (decision point), `EP-` (error path), `RB-` (runbook) and `ADR-` (architecture decision record). Their meaning, origin and numbering rules are consolidated in §10.1.6.


## 10.4 References

- `helloworld.js` — the entire program and the source of every behavioural claim in this appendix: the literal port 3000, the wildcard bind, the constant 14-byte body, the single readiness banner, the absent `error` and signal listeners, and the absence of any configuration, logging or instrumentation construct. Basis for the digests in 10.1.2 and the wire reference in 10.1.4.
- `""` (repository root) — established that the working tree is flat with exactly one file, `helloworld.js`, and holds no manifest, lockfile, sub-folder, hook, CI configuration or test fixture. Basis for 10.1.5 (nothing is configured) and for the environment inventory in 10.1.1.
- `README.md` (commit `29dfc01`, present on `origin/jr_br-16nov_1`, absent from the checked-out tree) — 5 lines, 117 bytes: the project name `Simple_JS_2`, the statement that nothing needs installing, and the run command `node helloworld.js`. Basis for its digest in 10.1.2 and for the retrieval commands in 10.1.3.
- `helloworld.js` documented variant (commit `c1ce18e`, 242 bytes, present on `origin/jr_br-16nov_1`) — the 142-byte statement preceded by one 100-byte JSDoc line, the executable line byte-identical to the default-branch file. Basis for the documented-variant digest in 10.1.2.
- `blitzy/documentation/Project Guide - 380feb27-8694-4752-8839-b884419c6960.md` (commit `5937dc2`, present on `origin/jr_br-16nov_1` and `origin/blitzy-380feb27-8694-4752-8839-b884419c6960`) — the delivery's status and verification record: 100 checks across documentation conformance, HTTP handling, lifecycle, syntax and a browser pass; the accepted caveats; and the observation that IPv6 was disabled in the validating environment. Source of the lowercase header listing reported in 10.1.4 and of the documentation-set provenance in 10.1.3.
- `.git` (refs, commits, trees and blobs) — established the complete object inventory used throughout this appendix: five commits, six trees, four blobs, zero tags; `main` and `jr_br_22dec` both at `7cfcaae`; `origin/jr_br-16nov_1` at `eccc3a9`; `origin/blitzy-380feb27-8694-4752-8839-b884419c6960` at `5937dc2`; remote `origin` = `https://github.com/rjhonsi-blitzy/Simple_JS_2.git`; clean working tree. Basis for 10.1.2 and 10.1.3.
- [local] Exhaustive blob scan across all five commits — the only code blobs are the 142-byte and 242-byte `helloworld.js`, and no blob contains `process.env`, `setTimeout`, `setInterval`, `fs.`, `child_process` or any `require` other than `http`. Establishes that the runtime-default and absent-configuration statements in 10.1.5 hold for the entire history, not just the current tree.
- [local] Runtime verification on Node v22.23.5, Ubuntu 24.04.5 LTS, x86_64 — byte-exact socket captures of the four response shapes in 10.1.4 (`Date`–`Connection`–`Keep-Alive`–`Content-Length` order, canonical header capitalisation, HTTP/1.0 without `Content-Length`, `HEAD` without a body); the 41-byte banner and `SIGTERM` exit 143; the runtime defaults recorded in 10.1.5 (`http.maxHeaderSize` 16 384 B, `keepAliveTimeout` 5 000 ms, `headersTimeout` 60 000 ms, `requestTimeout` 300 000 ms, `timeout` 0, `maxRequestsPerSocket` 0); `node --check helloworld.js` exit 0; and the digests in 10.1.2 recomputed for the source, the documented variant, the README, the response body and the banner.
- [local] Toolchain inventory — Node v22.23.5, npm 11.21.3, curl 8.5.0 (libcurl 8.5.0, OpenSSL 3.0.13, nghttp2 1.59.0), git 2.43.0, Ubuntu 24.04.5 LTS on x86_64; the versions recorded in 10.1.1 against which every measurement in this specification was taken.
- Sections of this specification consulted for consistency and to avoid duplication: §1.1–§1.3 (summary, overview, scope), §2.1–§2.6 (features, requirements, traceability, implementation considerations), §3.1–§3.7 (language, framework, dependencies, services, storage, development and deployment, stack conformance), §4.1 and §4.3 (workflows, state, error handling), §5.1, §5.3 and §5.4 (architecture, decisions, cross-cutting concerns), §6.5 (monitoring, metrics definitions and runbooks), §8.1 (deployment environment, resources, recovery). Every value repeated here is repeated only where consolidation across sections is the point of the sub-section.
- No external or web source was consulted; every statement in this appendix derives from the repository, from its git history, or from direct observation of the running process on the environment described in 10.1.1.


