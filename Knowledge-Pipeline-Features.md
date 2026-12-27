# Knowledge Pipeline
## Feature specification and engineering handoff

**Baseline** · 27 December 2026 · Source revision `4c1a9137221defa24b8d90f3366b4041ac1c45af`

**Purpose** · Turn a document into a traceable knowledge graph. A domain engineer defines the transformation, an operator diagnoses a run, and a steward decides which relationships appear in a versioned knowledge product. The current workflow handles one contract per run. The mesh concept is represented by domain ownership and separate product histories. Cross-domain discovery and consumption are future work.

## 1. Instructions for the coding harness

Use this block as the starting prompt when assigning work.

> Work in the included Next.js, Python SDK and FastAPI repository. Read this specification and README.md first. Open Knowledge-Pipeline.html as the interactive reference. Make changes in the source files and regenerate the HTML when needed. Preserve the Knowledge Pipeline name, knowledge product terminology, existing authentication boundaries, DVC history and sample workflows. Run the baseline tests before changing behavior. Implement only the milestone requested by the operator. If the request is to continue implementation without a named milestone, start with M1 in section 13. Report changed files, commands, verified outcomes and remaining gaps. Do not use real customer data or contact live providers during automated tests.

**How to read the package**

- The HTML is a self-contained build of the sandbox from the same React components. It requires a modern browser with JavaScript enabled. The preview blocks API connections. Open the downloaded file directly if a document preview suppresses scripts.
- The editable implementation is under `app/` and `sdk/` with the API in `server.py`. The Next.js export served at `http://127.0.0.1:8787` enables local integration controls. This requires the Python service.
- `openapi.json` lists the current request schemas and routes. Its bearer security declarations describe the two credential types. FastAPI currently leaves response bodies untyped. See section 9 before generating clients.
- Sections 2–11 describe the current implementation and its limits. Section 12 gives reproducible checks. Section 13 is the proposed engineering backlog. Earlier conceptual notes in PRODUCT.md and DESIGN.md describe intent. Resolve discrepancies against the code and tests for this revision.

## 2. What works where

| Capability | Standalone HTML | Local app and SDK |
|---|---|---|
| Workspace, pipeline configuration, diagrams, Python editor | Interactive, session state | Same interface |
| Text, basic Markdown and JSON parsing | Browser runs | Python runs |
| S3, Google Cloud Storage, SharePoint | Configure or use an exported sample file | Read a UTF-8 object with a caller-authorized client |
| Local embeddings | Word hashing or character trigrams | Same algorithm families |
| Custom embedding provider | Configure and export Python, preview skips vectors | SDK sends text batches to trusted endpoint |
| DAG | Edit dependencies and preview timing | Thread pool executes runnable tasks |
| Runs and observability | Six initial fixtures plus session runs | Fixtures plus lookup of registered runs with a key |
| Review and release | Session-only decisions and sample snapshots | SDK publication and local DVC history with authenticated access |
| API keys | Nonfunctional examples | Create, use, expire and revoke real local credentials |
| External graph targets | Destination selection | Metadata only. The graph is JSON on local disk |

A browser refresh discards samples, draft edits, demo keys and simulated releases. The local service retains registered runs, keys and DVC versions. Its console sessions change on restart. The local UI still uses simulated aggregate metrics. It does not poll the run database.

## 3. Walkthroughs and expected outcomes

### A. Build, inspect and release a knowledge product

1. Open **Pipeline Studio**. Keep Procurement and name the pipeline **Contract intelligence**. Choose Paste text. Load the matching example.
2. Select **Parse** and choose Plain text. For **Chunk**, choose Word window, 12 words, overlap 3. Choose **Embed** → Character trigrams → 128 dimensions. Leave Contract rules, Service roles and Distinct parties selected.
3. Leave the execution plan on Parallel. Select **Edit Python** to check the constructor. Apply to canvas. Select **Run sample**. On a fresh tab this creates run #1049.
4. In **Trace**, click Extract entities. Inspect Input and Output. Open **Documents**, select the fee and follow the node to **Graph**. The graph shows two organizations, one amount and two candidate links.
5. Select **Review relationship**. Check the highlighted excerpt and the payment direction. Choose Approve, then **View knowledge product** → **Publish sample version**. The history shows v1. Inspect it and download the snapshot.
6. Return to Studio and change the fee. Keep the product name and domain. Run again, reject the second link and publish v2. The released graph now has one link. Restore v1 and confirm. v3 becomes current with the original two links. v1 and v2 remain inspectable.

### B. Diagnose a failed run

1. Select the graph-write timeout in Command Centre or open #1046 from Runs. The inspector should select the failed write. It lasts 4.07 seconds in this fixture.
2. Filter to **Issues**, open Events and follow the rollback to the log. Use **Compare** with #1048. The write took 1.35 seconds there. The 2.72-second difference accounts for the total increase from 12.48 to 15.20 seconds.
3. Open the original failure and confirm **Replay run**. The browser creates a linked sample run and preserves the original. Replay does not reconnect to a provider. A failed run has no publishable graph.

### C. Verify a real run without external services

1. Follow section 11. Start the local service. Sign in under API keys with one printed console session. Issue a Run and read key.
2. Supply it through `KNOWLEDGE_PIPELINE_API_KEY` in the SDK process. Execute the local example in section 8. Keep the printed trace ID.
3. Under **Runs** enter the trace ID and a key for the same owner and domain. Confirm that the inspector identifies service timing. Look for the stage task and dependencies in Attributes.
4. Review the actual returned edges. Publish that exact trace with the SDK. In **Knowledge products**, select the matching Procurement product, provide the key and load DVC history. Open Inspect to see the recorded trace and saved graph summary.
5. Create a read-only key. Verify it can read the version but cannot publish, execute or restore. Revoke the run key and verify its next request fails.

## 4. Screen inventory and interaction contract

The app uses a single Next.js page with client-side navigation. Screen names below are UI labels. They are not individual URL routes.

| ID | Surface | Responsibilities and transitions |
|---|---|---|
| UI-01 | Command Centre | Filter by domain. Show total runs, success rate, failed runs and p95 duration. Filter history through the counts. Select a duration bar to open its run. Highlight failures and pending reviews. |
| UI-02 | Pipeline Studio | Edit name, drag nodes, zoom, fit, reset layout, choose stages, configure algorithms and preview results. Add optional dependencies. Switch between canvas and restricted Python definition. |
| UI-03 | Pipelines | Show latest session run per domain and name. Create, open in Studio, inspect latest trace or run a sample. A draft enters this run-derived list after execution. |
| UI-04 | Sources | Show the selected run's connector and document. Open its excerpt or configure the source in Studio. This screen is scoped to the selected run. |
| UI-05 | Runs | Search by sample number, name or outcome. Open a selected run. The local build also accepts a 32-character lowercase hexadecimal trace ID and an API key for recorded inspection. |
| UI-06 | Trace Studio | Switch run, copy ID, export sample trace JSON, replay and move among Trace, Logs, Graph, Documents and Compare. See section 7. |
| UI-07 | Documents | Inspect the parsed excerpt, select an extracted value and locate its graph node. The sample PDF labels and page references are illustrative. |
| UI-08 | Knowledge Explorer | Show graph nodes and directed relationships. Inspect evidence, lineage or ontology mapping. Jump to the producing span or open relationship review. |
| UI-09 | Review queue | Select a pending sample run. Inspect the candidate and highlighted source. Approve or reject. A decision can change until sample publication. Show no staged changes on failure. |
| UI-10 | Knowledge products | Choose a domain/product and run. Inspect release state, graph counts and history. Publish a reviewed run, inspect/download a snapshot or confirm a restore. |
| UI-11 | API keys | Choose a name, scope and expiry. Copy the one-time secret. Show masked ID, usage and revocation state. Confirm revocation. Never display a stored raw key. |
| UI-12 | Python SDK | Show local setup, generated constructor and run method for the selected configuration. Copy code or return to Studio. |

**Shared behavior** · The left rail groups workspace, inspection, governance and developer tools. The header preserves domain, screen and selected run. Ctrl/Cmd+K opens workspace search. Escape closes the active overlay. Preserve the selected run when moving from its graph to evidence or logs. Keep confirmation, empty, disabled and error states visible.

**Visual baseline** · Geist Variable, charcoal navigation, off-white workspace, white work surfaces and red primary actions. Main tokens are `#DB0011`, `#161616`, `#F6F6F5`, `#DEDEDC` and `#FFF0F1`. Preserve keyboard focus rings, accessible names for icon buttons, text alongside status colors and approximately 44 px action targets. Use the prerequisites control as a keyboard alternative to dragging. At narrow widths stack the inspector below the timeline and expose a stage picker. Test at 390, 768 and 1440 px.

## 5. Pipeline specification

### 5.1 Valid request fixture

This JSON is a complete body for `POST /v1/runs`. The package includes a copy in `fixtures/run.json`.

```json
{
  "name": "Contract intelligence",
  "domain": "Procurement",
  "source": "Paste text",
  "schema": "Contract v2.1",
  "target": "Local snapshot",
  "parser": "Plain text",
  "chunker": "Word window",
  "chunk_size": 12,
  "overlap": 3,
  "embedding": "Character trigrams",
  "dimensions": 128,
  "extractor": "Contract rules",
  "relations": "Service roles",
  "validation": "Distinct parties",
  "extra_edges": "",
  "text": "Under this agreement, Northstar Inc. shall provide managed services to Atlas Systems for an annual fee of $240,000."
}
```

The server requires name, domain, source, schema, target and text. Unknown top-level keys are rejected. The API permits up to 200,000 characters. Browser paste is capped at 16,000 characters and the file picker at 16,000 bytes. A name is 1–65 characters and cannot be all whitespace. The Studio domain choices are Procurement, Legal and Finance. Development identities belong to Procurement. Do not use a browser domain selection as an authorization check.

### 5.2 Stage configuration

| Task ID | Choices and defaults | What the stage does |
|---|---|---|
| `source` | Paste text, Local file, Amazon S3, Google Cloud Storage, SharePoint | Obtain one document. The Python runtime hashes the submitted UTF-8 bytes. Cloud downloads occur in the SDK before the runtime's read span. |
| `parse` | Plain text by default, Markdown, JSON field | Preserve plain text, strip basic heading/emphasis markers or read a top-level string named `text`. Reject malformed JSON or a missing string. |
| `chunk` | Word window, 64 words, 8 overlap, or Paragraphs | Word windows use non-whitespace tokens. Accept 4–512 words and overlap from zero to size minus one. Paragraphs split at blank lines. Require 1–1,000 chunks. |
| `embed` | Word hashing at 64 dimensions by default, Character trigrams or OpenAI-compatible | Produce one ordered vector per chunk. Local vector widths are 32, 64, 128 or 256. Local methods are lexical. Section 8 covers remote options. |
| `extract` | Contract rules or Labelled fields | Find the first supported match in the whole parsed document. Preserve matched offsets. Chunk boundaries do not change the matched clause. |
| `relations` | Service roles or Co-occurrence | Connect node 1 to 2 and 2 to 3. Use PROVIDES_TO and PAYS, or CO_OCCURS_WITH for both. |
| `validate` | Distinct parties or Positive fee | Disallow identical normalized organization names in both modes. Positive fee also requires an amount above zero. |
| `stage` | Local snapshot, FalkorDB, Neo4j, RDF store | Wait for both branches. Store the local JSON graph. The other selections describe intended destinations only. |

The two schema labels are Contract v2.1 and Agreement v1.0. They are configuration metadata. No ontology reasoner or SHACL validator runs. For Labelled fields, try `Provider: Northstar Inc.; Customer: Atlas Systems; Fee: $240,000`. Other document families need additional extraction adapters.

**Graph result for the fixture**

| Node | Type | Label | Role |
|---|---|---|---|
| 1 | Organization | Northstar Inc. | Provider |
| 2 | Organization | Atlas Systems | Customer |
| 3 | Money | $240,000 | Annual fee |

The fee is a string, including punctuation. Edge 1 is a candidate. Edge 2 needs review. Use half-open offsets into the parsed text. Python uses Unicode code points and browser regex indices use UTF-16 units. Preserve the original offset system or convert explicitly when mixing them. The current parser does not provide a reversible mapping to original PDF coordinates.

## 6. DAG execution and failure semantics

```mermaid
flowchart TD
    A[Read source] --> B[Parse]
    B --> C[Chunk]
    C --> D[Embed]
    B --> E[Extract entities]
    E --> F[Link relations]
    F --> G[Validate]
    G --> H[Stage graph]
    D --> H
    H --> I[Review relationship]
    I --> J[Publish version]
```

The first eight nodes form the built-in DAG. Review and publication are separate user actions. Staging is the join. The preview can draw an explicit join span to explain the wait.

- **Parallel** uses only mandatory edges. **Sequential** adds `embed>extract`. In custom mode a user connects ports or selects a destination and adds a prerequisite. Added edges can be removed. Reset layout repositions nodes without changing their dependencies.
- Serialize extra edges as a comma-delimited string of stable IDs, such as `chunk>extract,embed>validate`. The API limit is 512 characters. An empty string means no additions. Changing node positions never changes execution order.
- Reject unknown IDs, self-loops and cycles. Example of an invalid pair of edges is `embed>extract,validate>chunk`. The existing path from extraction to validation closes the loop through chunking and embedding.
- Python uses a topological sorter and a bounded thread pool. A task starts only after its prerequisites finish. A failure prevents execution of its dependents. Running siblings may finish. Do not infer task order from the order of dictionary keys or the location of nodes.
- The SDK's generic DAG supports arbitrary local Python callables. Each receives a dictionary of direct parent results. Workers default to four and must be between 1 and 32. The outer DAG is not registered as a single platform run. Published versions remain explicit.

```python
from knowledge_pipeline import DAG

workflow = DAG(workers=3)
workflow.add("read", lambda _: "Northstar Inc.")
workflow.add("count", lambda inputs: len(inputs["read"]), after=["read"])
workflow.add("normalize", lambda inputs: inputs["read"].lower(), after=["read"])
workflow.add("join", lambda inputs: dict(inputs), after=["count", "normalize"])
assert workflow.run()["join"] == {"count": 14, "normalize": "northstar inc."}
```

**Python editor** · The browser generates a known constructor and run call. Its parser accepts the supported literal fields, validates the result and applies settings to Studio. Arbitrary Python is never evaluated in the browser. A generic DAG belongs in SDK source. The editor cannot round-trip arbitrary callables.

## 7. Trace Studio, monitoring and logs

### 7.1 Investigation model

The core question is which stage produced an assertion, how long it took and whether the user should trust it. Preserve the selected run, span, evidence and review decision across linked views where possible.

| Interaction | Expected behavior |
|---|---|
| Waterfall | Draw each span relative to the start of the same run. Use one elapsed-time axis. Show the span name, status cues and duration. Overlaps represent concurrent work. |
| Tree | Hide the time bars, retain span hierarchy and allocate more space to the inspector. A parent represents containment. Dependency links represent scheduling. |
| Search | Match name, ID, kind, event message, status and displayed input/output summaries. Include matching descendants even inside collapsed branches. Enter selects the first match. |
| All spans / Issues / Slowest | Issues includes errors, warnings and skipped stages. Prefer a failed child over its root. Slowest excludes the root, grouped parents and skipped work. Preserve an explicit reset when empty. |
| Span inspector | Show status, start offset, duration and run share. Expand Input and Output, toggle JSON and copy a block. Show upstream/downstream links. Expose graph and evidence actions on supported sample runs. |
| Attributes / Events | Inspect configuration and span identifiers. Events displays the timing-derived start and completion. Sample logs include a link back to the span. |
| Focus mode | Expand the workspace. Escape restores it. Span rows support arrow navigation. Previous and next buttons follow visible order. |
| Logs | Filter by Info, Warn or Error, search title/message and click to inspect the related span. Browser events are synthetic. |
| Compare | Choose another sample run, inspect total and per-stage deltas and jump back to a span. The current sample comparison aligns by stage index. Compare like configurations. |
| Export / replay | Export JSON with run context, events and span timing. Replay requires confirmation and creates a new sample ID linked to the previous run. |

### 7.2 Timing and observability data

For each recorded span, keep `span_id`, `parent_span_id`, `name`, `status`, `start_ns` and `end_ns`. Child spans also carry `task` and `depends_on`. The root covers the pipeline. A failed runtime span may include `error_type`. Provider execution may supply `sdk_start_ns` and `sdk_end_ns`.

- Use SDK time only if all child tasks supply valid SDK intervals. Otherwise use service time for the entire display. Derive the visible root extent from the chosen clock. Do not combine clocks within a waterfall.
- Compute duration as end minus start. Divide nanoseconds by one billion for seconds. Position each bar using its start offset divided by total time. Width is duration divided by total time. Keep a minimum visible width for very short spans.
- The same interval can appear in more than one branch. Never sum spans to estimate wall-clock time. For the dashboard, p95 is the element at zero-based index `ceil(0.95 × n) - 1` in sorted run durations. An empty population has no p95.
- The service reconstructs inspector payloads from saved graph and manifest fields. It previews the first six values of a vector. JSON represents the displayed summary. Raw provider HTTP traffic, model token costs and complete per-stage payload archives are unavailable.
- The sample metrics and confidence values are fixtures. The API registers completed runs only. Failed processing can leave a local trace file without a registered lookup. Failures before submission, including provider failures, have no platform trace ID.

## 8. SDK, connectors and credentials

### 8.1 Credential separation

| Credential | Consumer | Scope |
|---|---|---|
| Console session | Key-management endpoints | Simulated local identity for one owner in Procurement |
| `KNOWLEDGE_PIPELINE_API_KEY` | SDK or same-origin local inspection form | Platform execution, read and version operations according to scope |
| `GOOGLE_APPLICATION_CREDENTIALS` or Google credentials object | Google client in the SDK process | Read the intended storage object |
| `EMBEDDING_API_KEY` | Embedding endpoint only | Provider-specific model access |
| `EMBEDDING_BASE_URL` | SDK endpoint check | Must match the trusted configured base after removing trailing slashes |

Set values in the process environment or a secret manager. Keep key files outside the checkout. Do not include secrets in a URI, manifest, trace, export, browser sample or Git history. Object names, endpoint hostnames, raw text, graph labels, embeddings and trace IDs can still be sensitive. Use synthetic inputs for this development system.

### 8.2 Local example

Run this in the repository root after installing the SDK and setting the platform key. Publication is an explicit decision.

```python
from knowledge_pipeline import Pipeline

pipeline = Pipeline(
    name="Contract intelligence", domain="Procurement",
    source="Local file", schema="Contract v2.1", target="Local snapshot",
    chunk_size=12, overlap=3, embedding="Character trigrams", dimensions=128
)
run = pipeline.run("sdk/contract.txt")
print(run.trace_id)
print(pipeline.get_run(run.trace_id).graph["edges"])
# After reviewing the second relationship, choose Approved or Rejected.
# release = pipeline.publish(run.trace_id, "Approved")
# print(pipeline.versions())
# print(pipeline.version(release["version"]))
# restored = pipeline.restore(1)
```

### 8.3 Provider-backed example

```python
from knowledge_pipeline import Pipeline

pipeline = Pipeline(
    name="Contract intelligence", domain="Procurement",
    source="Google Cloud Storage", schema="Contract v2.1",
    target="Local snapshot", gcs_uri="gs://example-bucket/contracts/demo.txt",
    embedding="OpenAI-compatible", embedding_url="https://api.openai.com/v1",
    model="text-embedding-3-small", dimensions=0, batch_size=16, timeout=30
)
# Requires authorized data, configured credentials and a trusted endpoint.
run = pipeline.run_gcs()
print(run.trace_id)
```

**GCS** · `run_gcs()` accepts a URI override, optional project, and either `service_account_file` or `credentials`. Omit both to use Application Default Credentials. The method validates the source and URI, checks platform access, downloads a single object and decodes UTF-8. Do not point it at a directory or a signed URL.

**Other connectors** · Pass an already authenticated client to `run_object(client, container, key)`. Use the exact source label. Amazon S3 accepts a boto3 client plus bucket and key. Google Cloud Storage accepts a storage client plus bucket and object. SharePoint accepts a Microsoft Graph HTTP client based at `https://graph.microsoft.com/v1.0/` plus drive ID and item ID. Install optional client libraries as needed. Direct `run_object` reads before `run_text` submits to the platform. It does not perform the dedicated GCS preflight first.

**Embedding contract** · The SDK calls `POST {embedding_url}/embeddings` over HTTPS with a separate bearer token, model ID, an array of chunk strings and `encoding_format="float"`. The default model is `text-embedding-3-small`. Choose a listed model or type a compatible model ID. The Studio accepts 1–128 chunks per batch and 1–300 seconds per HTTP operation. Use 0 to omit dimensions and accept native width, or request 1–8,192 if supported. The default Python pipeline is lexical with 64 dimensions. Explicitly supply 0 when switching to a provider's default width.

Each response must contain one row per input with a unique integer index. Sort within each batch by index and verify the complete range. Reject missing, duplicate, invalid, non-finite or inconsistent vectors. Never replace a failed remote call with synthetic vectors. Remote requests may incur charges and send source content outside the platform.

**Execution sequence** · The SDK validates and preflights a remote embedding job, runs the DAG using the provider, then sends text, vectors and task timing pairs to the service. The service reruns deterministic transformations and validates the supplied vectors. It does not attest which model produced them. Local lexical jobs normally send text and let the service perform the work.

## 9. API contract

Base URL is `http://127.0.0.1:8787`. The SDK accepts `KNOWLEDGE_PIPELINE_URL` and requires HTTPS away from the exact loopback demo URL. Send `Authorization: Bearer <credential>` and use JSON bodies. All routes below have the prefix `/v1`.

| Method and path | Credential | Request and result |
|---|---|---|
| GET `/keys` | Session | Owner, domain and key metadata. Never reveal secrets here. |
| POST `/keys` | Session | Name 1–64 characters, `scope` of `run` or `read` and `days` of 1, 7, 30 or 90. Returns `id` and one-time `key`. |
| DELETE `/keys/{kid}` | Session | Revoke an owned key. Returns `revoked: true`. |
| POST `/runs/check` | Run | Body contains `domain`. Returns `authorized: true` on success. |
| POST `/runs` | Run | The section 5 fixture plus optional provider configuration, `vectors` and `client_times`. Returns a run synchronously. |
| GET `/runs/{trace}` | Read or run | Return `trace_id`, `key_id`, `spans` and `graph` for an owned trace. |
| GET `/runs/{trace}/inspection` | Read or run | Same result plus the saved `manifest`. |
| POST `/knowledge-products` | Run | Body contains `trace_id` and `decision` equal to `Approved` or `Rejected`. Returns version metadata. |
| GET `/knowledge-products?name=…` | Read or run | Exact, URL-encoded name. Return version metadata newest first, or an empty array. |
| GET `/knowledge-products/{revision}?name=…` | Read or run | Fetch snapshot by integer revision without moving Git HEAD. |
| POST `/knowledge-products/{revision}/restore?name=…` | Run | Append a restored version and return its metadata. |

Read scope cannot execute, publish or restore. A run key includes read rights. Keys are bound to an owner and domain. Owner comes from authentication. A read key for the same principal may inspect runs created with another key. Rotation means issue, switch, verify, then revoke. Revocation affects future requests.

**Expected errors** · 401 for missing, invalid, revoked or expired credentials. 403 for scope or domain mismatch. 404 for inaccessible traces or absent versions. 409 for changing a committed decision on the same trace. 422 for invalid input or processing validation. Network, provider and storage errors may propagate separately. Never present a success notification after a failed publish.

**Stored objects**

- Run manifest contains configuration. The service removes text, vectors and client timing dictionaries from this object before persistence. It keeps the parsed text and vectors in the graph.
- Graph contains `document_sha256`, `parsed_text`, `evidence`, `chunks`, `nodes` and `edges`. Chunks hold `start`, `end`, `text` and `vector`. Nodes hold `id`, `label`, `type` and `offsets`. Edges hold `subject`, `predicate`, `object` and `state`.
- Version metadata contains `version`, Unix-seconds `created`, `trace_id`, `decision`, nullable `restored_from`, numeric `edges` and Git `commit`. A snapshot contains the manifest, graph, spans and release metadata. The Git commit is available in history after the snapshot has been committed.

## 10. Review, version control and storage

A run describes an execution. A version describes a release. The current identity of a knowledge product is the tuple of authenticated owner, domain and exact pipeline name. Renaming a pipeline starts a separate history. Two owners with the same name and domain have separate repositories. The standalone preview uses domain and name within one browser session.

| State or action | Consequence |
|---|---|
| Failed | No staged release. Investigate and create another run. |
| Staged | The demo's second relation has 84% confidence against a 90% threshold. These values are synthetic. |
| Approved | Include both edges. |
| Rejected | Exclude only edge 2. Keep edge 1 and the nodes, including the fee node. Rejection still permits publication. |
| Publish | Resolve the owned trace. Mark retained edges approved, capture its manifest, graph, spans and decision, and commit a new version. |
| Same trace and decision | Return the first matching publication without adding a version. |
| Same trace, different decision | Reject with 409. Submit a new run to change the release. |
| Restore revision N | Read the historical DVC object at its commit and append a version marked `restored_from=N`. Keep earlier commits. |

The local API takes the caller's decision in the publication request. There is no independently authenticated reviewer or approval ledger yet. The selected source and graph target do not grant the service credentials. For GCS and remote embedding runs, use the SDK to publish. For supported local samples the local UI processes the sample again before publishing. A new processing request gets a new trace ID. Idempotency is scoped to a given trace.

**Persistence map**

| Location | Purpose |
|---|---|
| `.kp-data/keys.db` | SQLite key digests, scope, owner, domain, expiry, last use, revocation and the trace ownership index |
| `.kp-data/runs/<trace>/trace.json` | Saved configuration and span records |
| `.kp-data/runs/<trace>/graph.json` | Parsed input, evidence, node and edge records, chunk text and vectors |
| `.kp-data/products/<hash>/` | Product-specific Git repo, DVC cache, snapshot.json working copy and snapshot.json.dvc pointer |

A product lock serializes version operations. Git history carries commit metadata and DVC tracks the content. Back up both the Git repository and DVC cache including hidden directories. The prototype has no configured DVC remote, automatic retention, or managed disaster recovery. Do not prune cache objects needed by historical versions. Do not place local runtime state in a source archive.

## 11. Source map, setup and rebuild

| Path | Responsibility |
|---|---|
| `app/page.jsx` | Shell, navigation, sample runs, trace tabs, log events, review state, product history and search |
| `app/Studios.jsx` | Command Centre, React Flow DAG canvas, settings, Python view, comparisons, document evidence and graph explorer |
| `app/model.mjs` | Browser defaults, manifest, input handling, examples, code round-trip, timing, metrics and dependency planning |
| `app/Trace.jsx` and `app/traces.mjs` | Trace navigation, span details, payload projection, filters and authenticated trace lookup |
| `app/Keys.jsx` and `app/Products.jsx` | Key lifecycle, version inspection, publication and restore |
| `app/layout.jsx` and three CSS files | Fonts, metadata, responsive layout, visual tokens and trace styles |
| `sdk/knowledge_pipeline.py` | Public client, authentication, object adapters, provider calls and version methods |
| `sdk/kp_dag.py` | Generic topological executor and built-in dependencies |
| `sdk/kp_processing.py` and `sdk/kp_runtime.py` | Parsing, chunking, vectors, graph generation, processing checks and timing |
| `server.py` and `engine.py` | FastAPI schemas, access checks, SQLite, artifact storage, runtime entry point and static serving |
| `versioning.py` | Product identity, locking, Git and DVC command execution, read and restore |
| `test_*.py` and `test_studios.mjs` | Python integration and JavaScript model tests |
| `tools/export.cjs` and `tools/check_fixture.py` | Offline HTML build and isolated publication walkthrough added for this handoff |

Use Git, Node 22 or 24 and Python 3.12. From the extracted repository root on macOS or Linux, run the following commands. Installation requires access to the package registries.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt './sdk[gcs]'
npm ci
npm run build
node --test test_studios.mjs
python -B -m unittest -v
python -B -m tools.check_fixture
python server.py
```

Run tests before starting the server. The SDK integration test binds loopback port 8787. If a previous server is running, stop it first. Open `http://127.0.0.1:8787` exactly. The local UI checks that origin. Keep the development server on loopback. The Next.js development server alone uses sandbox mode.

**Rebuild the offline file**

```bash
npm ci
npm install --prefix tools esbuild@0.28.2
node tools/export.cjs
```

The exporter bundles the React app into one HTML file including CSS, font data and notices. It forces sandbox mode and disables network connections by content security policy. Its output is for inspection and demos. Edit the source and rebuild instead of modifying minified JavaScript. The production Next.js build remains a separate static export.

## 12. Acceptance tests for the baseline

The package contains eight JavaScript model tests and eight Python tests. The additional fixture script uses isolated temporary storage and no live provider credentials. The scenarios below include manual checks that go beyond the automated suite.

| ID | Exercise | Pass condition |
|---|---|---|
| A01 | Open the HTML in a fresh tab | Six initial runs, one failure, 83.3% success, p95 15.2 s, five pending reviews |
| A02 | Run the section 5 fixture in the local service | Two chunks with 128 values each, three nodes, two edges and a retrievable trace |
| A03 | Choose a 12-word window with overlap 12 in a direct request | Validation fails. No successful run is registered. |
| A04 | Choose JSON field and submit an object without a string named text | Actionable error and no staged graph |
| A05 | Connect a dependency that closes a cycle | Reject the change and preserve the last valid diagram |
| A06 | Execute two independent tasks with a synchronization barrier, then join | Both reach the barrier and the join sees both results |
| A07 | Force one branch to raise | Its downstream join does not execute |
| A08 | Export the GCS configuration and apply the generated Python | Preserve the URI, provider model, numeric options and extra edges. No secret appears in the code. |
| A09 | Return embedding rows in reversed order | The SDK restores input order. Invalid counts, widths and non-finite values fail. |
| A10 | Search for Northstar inside a collapsed trace | Matching payload rows are discoverable. Tree and Waterfall inspect the same selected span. |
| A11 | Open #1046 and select Issues | Failed write is selected. Error indicates rollback. Logs link back to the affected span. |
| A12 | Approve, publish, repeat publication of the same trace, reject on a second run, restore v1 | Release numbers are 1, 1, 2, 3. Edge counts are 2, 2, 1, 2. |
| A13 | Read another owner's trace, publish with a read key and use a revoked key | Expect 404, 403 and 401 respectively |
| A14 | Inspect a published version with complete SDK timestamps and one missing a timestamp | Use the SDK axis for the complete set and the service axis for the incomplete set |
| A15 | Reload the HTML after generating a key and a release | Local demo edits disappear. The server's repositories remain untouched. |
| A16 | Keyboard-only trace inspection and stage selection | Visible focus, arrow navigation, editable prerequisite dropdown, Escape from focus mode and readable status labels |

## 13. Proposed engineering backlog

These milestones specify future work. They are deliberately separate from the runnable baseline. Implement them incrementally and keep sandbox and connected behavior clearly labelled.

### M1 · Persist real run history and failures

**Goal** · Diagnose an unsuccessful SDK execution from the UI even if it failed before graph staging.

1. Register an owned run before provider work. Persist a client request ID, pipeline identity, configuration hash, state, attempt, timestamps and optional parent run. Store credentials separately.
2. Introduce an authenticated run listing with cursor pagination and filters for domain, state, pipeline and time. Offer a distinct connected view in Command Centre. Do not mix live and synthetic denominators.
3. Record stage start, success, failure, cancellation and skip events with a stable span and parent ID, dependency IDs, attempt, sequence and redacted error code. Treat SDK timings as client-reported. Keep an append-only event history.
4. Expose a redacted error summary and valid completed sibling spans when execution fails. Retain links to prior attempts. Provide bounded retries only for idempotent work.
5. Add explicit loading, disconnected, empty, partial and denied views. Persist the selection in a URL containing run and span identifiers only.

**Exit test** · A mocked provider timeout appears after refresh for its owner. The join is skipped, the original failure remains inspectable after retry, and no version was created. A second owner cannot read the run or its events.

### M2 · Expand the visual DAG and processing adapters

Introduce versioned stage definitions with stable IDs, typed input/output ports, configuration schemas, credential references and execution limits. Persist the graph separately from layout coordinates. Allow multiple nodes of the same type, branch-specific models and explicit merge strategies. Validate port compatibility, connectivity and acyclicity before execution. Keep a migration path from the current eight-stage manifest. Use trusted registered executors for server-side work.

Extend ingestion with object generations, file-size limits, immutable source references, deduplication and content-type checks. Add PDF/OCR and richer parsing behind dedicated adapters. Preserve mappings from source page and coordinates to normalized text. Add ontology-backed entity extraction, identity resolution and shape validation only when those adapters have fixtures and versioned contracts.

**Exit test** · Two parallel extraction branches produce different typed results. A configured merge resolves duplicates and preserves both pieces of evidence. Export, import and rerun the saved graph without losing topology or parameter values.

### M3 · Govern and publish knowledge products

Introduce a stable product ID independent of display name and creator. Migrate existing histories with an explicit owner/domain/name mapping. Separate builder, reviewer, publisher and consumer privileges. Persist assertion-level decisions with actor, time, rationale and evidence references. Enforce review requirements on the server. Support authorized discovery by domain, access requests and version-pinned consumption.

Add a DVC remote and test recovery from a clean environment. Implement one real destination first. Use idempotent graph writes, pre-publication checks and a recorded release state. Handle a partially completed graph or DVC operation without advertising a broken version. Provide diffs of node, link, configuration and schema changes.

**Exit test** · A consumer resolves a pinned release after the product is renamed and after another version is restored. A rejected edge never appears in that release. A failed sink write cannot advance the current version.

### M4 · Operational readiness

Replace console sessions with organizational identity. Enforce workspace and domain isolation, separate permissions for sensitive content and exports, secret references, short-lived provider credentials, audit records, data retention and deletion policy. Add rate and size limits, tenant quotas, timeouts, cancellation, model-usage budgets, masked trace payloads, protected artifact storage, backups and tested recovery. Instrument queue time, processing time, freshness, failure rate and extraction quality against labelled samples.

**Exit test** · Run a redaction test with synthetic markers, a cross-tenant authorization suite, a retention drill and a clean recovery drill. Record measured results and explicitly identify any untested external provider.

## 14. Completion checklist for each change

- Map the change to an existing UI or acceptance ID, or introduce a new one.
- Specify input, output, permissions, invalid states and persistence boundaries.
- Update the browser and Python representations together when fields change. Include migration and compatibility tests.
- Keep the new feature usable by keyboard and distinguish sample values from recorded values.
- Run the relevant automated tests, production build and affected browser flow. Give the operator exact reproduction steps.
- Update the API contract, feature document and standalone reference when behavior changes. Never distribute local credentials, service-account JSON, customer documents or runtime repositories.

