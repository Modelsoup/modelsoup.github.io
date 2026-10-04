# Building Agentic RE: Automating Reverse Engineering & Vulnerability Research with AI

## 1. Executive Summary

Build a local-first investigation platform around Ghidra, a normalized analysis projection, persistent evidence, bounded agent execution, and analyst review. The LLM plans searches and interprets observations; it never becomes the authority for addresses, dependency resolution, call paths, runtime behavior, or finding status.

The recommended initial stack is Python for the backend, workers, adapters, and agent runtime; official PyGhidra for Ghidra access; the Python MCP SDK for external agent access; SQLite for metadata, lexical search, and graph adjacency; immutable files for binary and analysis artifacts; a local embedding index; and a TypeScript/React HUD served locally. Use a durable custom state machine before adding LangGraph, distributed queues, graph databases, or fine-tuning. The UI choice is a greenfield recommendation, not a claim about an existing application.

Ghidra owns its native program database. Agentic RE owns investigation state, evidence, findings, permissions, and derived indexes. A logical investigation may span many programs and many separately owned Ghidra projects. Each Ghidra project has exactly one active owner process. Mutations are serialized, versioned, and reconciled through an outbox; agents propose changes instead of directly rewriting analyst conclusions.

The MVP supports a single analyst, native ELF and PE samples, one bounded RE agent, a separate validation pass, selected-function decompilation, xrefs, calls, hybrid retrieval, evidence-backed annotation proposals, persistent resume, and a minimal evidence HUD. Vulnerability hypotheses are supported, but broad autonomous discovery, target execution, firmware emulation, distributed execution, and training are later gates.

Four release invariants drive the implementation:

1. Every accepted material claim refers to immutable, resolvable evidence and a specific analysis revision.
2. No agent can bypass policy enforcement by selecting another transport, tool name, or shell.
3. A worker failure cannot silently duplicate a mutation or promote a finding.
4. Missing dependencies and incomplete analysis remain visible uncertainty, not fabricated resolution.

## 2. Problem Statement and Product Vision

Reverse engineering produces heterogeneous state: program databases, disassembly, decompiler output, types, notes, traces, and analyst hypotheses. Chat interfaces often flatten this state into text, losing provenance and version boundaries. The resulting failure is not merely an inaccurate answer: an unsupported interpretation can be copied into symbols and summaries, then retrieved as if it were independently established.

Agentic RE should turn an investigation into a durable, inspectable process. Intake identifies a target and records its authorization scope; static tools produce observations; retrieval assembles bounded context; agents propose hypotheses; validators check their premises; and a human accepts or rejects conclusions. The same substrate supports both modes:

| Mode | Primary outputs | Shared substrate | Completion criterion |
|---|---|---|---|
| Reverse engineering | Behavior summaries, subsystem maps, proposed names/types, unresolved dependencies | Binary inventory, program facts, graph edges, evidence, search | Required questions answered with evidence and explicit unknowns |
| Vulnerability research | Candidates, preconditions, data-flow hypotheses, validation records, findings | The same facts and evidence; optional SAST/runtime adapters | Analyst decides supported, validated, rejected, or unresolved |

The intake-to-knowledge pipeline is: identify and hash → detect format/platform → safely extract if needed → analyze → publish a revision → populate graph and search → build context → run bounded investigation → validate → human decision → retain project knowledge. These are resumable jobs, not one opaque `analyze_everything` call.

## 3. Design Principles and Authority

### 3.1 System over model

An LLM is a planning, interpretation, and synthesis component. Its statements are proposals. A parser can verify an import; a decompiler can expose a recovered expression; neither proves the full runtime semantics of a program. “Deterministic” means configured evidence-producing computation is inspectable and rerunnable, not that all recovered facts are complete or correct.

Separate three authorities:

| Authority | Owns | Cannot authorize |
|---|---|---|
| Native analysis engines | Tool-specific recovered program state and observations | Security truth or analyst acceptance |
| Agentic RE control/evidence layer | Identity, revisions, provenance, state transitions, permissions | Unsupported conclusions |
| Human analyst | Scope, risky actions, acceptance of findings and contested annotations | Changes to immutable historical evidence |

### 3.2 Local first

All essential paths must work with local inference, local embeddings, local databases, and local tooling. Default egress is denied for target-derived content. Optional remote reasoning receives only explicitly permitted content classes through a broker. Provider selection cannot override project privacy policy. The offline acceptance test disables networking and exercises the complete MVP workflow.

### 3.3 Deterministic tools and probabilistic reasoning

Use tools for parsing, imports, xrefs, CFGs, data-flow approximations, diffing, SAST, tracing, fuzzing, and symbolic execution. Use models for role inference, prioritization, query planning, interpretation, and incomplete-evidence reasoning. Enumerating 20,000 functions is a job; it does not require 20,000 agent turns.

### 3.4 Evidence before conclusion

A claim must specify what was observed, what was inferred, and what remains unknown. Address existence is necessary but insufficient: a citation to real code can still fail to support the claim. Validators therefore check both reference integrity and claim entailment. Observations, hypotheses, accepted annotations, and model summaries have different trust labels.

### 3.5 Human control with bounded autonomy

Routine read-only analysis within an authorized workspace can run unattended. Runtime execution, network interaction, external communication, privilege changes, and destructive actions require an explicit policy grant scoped to the target and action. Previously granted permission can cover repeated bounded actions; the HUD should not interrupt every read. Analysts can pause, cancel, inspect, amend scope, and reject proposals.

## 4. Existing Repository Audit and Reference Assessment

### 4.1 Inspected scope and actual findings

The supplied workspace was `/workspace/scratch/6d67accb4941`. File enumeration found one supplied content file: `upload/Pasted text(1).txt`, a 260-line article titled *pyghidra-mcp Meets Ghidra GUI: Drive Project-Wide RE with Local AI*. No Git repository was present: `git rev-parse --show-toplevel` returned “not a git repository.” Searches for README, AGENTS.md, Python/TypeScript/Rust sources, package manifests, and Dockerfiles found no project implementation outside the attachment.

The required concepts were checked against the available file inventory and the attachment. There are descriptions of Ghidra, PyGhidra, MCP, local inference, GUI transactions, imports/exports, and multi-binary reasoning in the article. Those descriptions are reference material, not installed project modules. There is no supplied agent runtime, vector database configuration, UI source, evaluation suite, logging infrastructure, or security implementation to reuse. No installed-tool capability or hardware benchmark was inferred from article text.

**Audit limitation:** these findings apply to this supplied workspace, not to any unseen repository on the operator's computer or in another service. Re-run Phase 0 against the actual source checkout before merging implementation plans. Do not interpret “not supplied” as proof that the operator has no existing code elsewhere.

### 4.2 Engineering lessons extracted from the reference

The attachment demonstrates a useful concept: headless and live GUI operations can share native program state, and analysts can observe agent annotations. It also describes a critical failure: the model associated an imported sanitizer with a plausible library name, ignored contradictory exports, and invented an alias explanation. The missing library was later imported and the interpretation changed.

Convert that episode into requirements:

- Inventory candidate dependencies before resolving imports; store unresolved and ambiguous bindings explicitly.
- A negative export lookup invalidates a claimed direct export binding. It does not prove an alias or thunk exists.
- Require relocation/symbol/version evidence, target loader context, or runtime binding evidence for cross-binary resolution.
- New dependency imports trigger investigation/context invalidation, not just a refreshed sidebar.
- Keep speculative comments separate from accepted annotations to prevent hypothesis laundering.
- Preserve native undo plus a persistent audit journal; the GUI undo stack alone is not durable provenance.

The article's reported vulnerability observations are not independently verified findings in this blueprint. Its named model, version, and demonstration performance are not deployment requirements. Promotional sections have been excluded.

### 4.3 Source confidence

Upstream documentation was checked for Ghidra/PyGhidra, pyghidra-mcp, ghidriff, MCP, LangGraph, DSPy, source SAST, and QLoRA. Numbered sources in Section 52 distinguish upstream capabilities from this document's proposed contracts. No upstream code was cloned, executed, or security-audited. Commit pinning, licenses, compatibility tests, and dependency review remain implementation gates.

## 5. Overall Architecture and Trust Boundaries

```mermaid
flowchart TD
  H["Human analyst / local HUD"] --> C["Control service and policy"]
  C --> A["Bounded agent runtime"]
  A --> G["Tool gateway"]
  G --> R["Ghidra owner / static workers"]
  G --> D["Approved runtime sandbox"]
  R --> E["Immutable artifacts and evidence"]
  D --> E
  E --> V["Validation service"]
  V --> H
  E --> S["Search and graph projections"]
  S --> A
```

### 5.1 Process and service boundaries

| Process | Responsibilities | Access | Lifetime |
|---|---|---|---|
| Local control service | Projects, policies, tasks, evidence, revision coordination, HTTP API | Metadata DB, artifact broker; no target execution | Long-lived |
| Agent worker | Context planning, model calls, proposal construction | Capability-scoped gateway only | Per run or bounded reusable worker |
| Ghidra owner | Native import, analysis, decompiler, transactions | One owned native project; assigned inputs | Per project/analysis shard, recyclable |
| Extraction/static worker | Parsing, unpacking, diff, configured SAST | Read-only input, isolated output staging | Per job |
| Model runtime | Inference/embeddings | Model weights; no project filesystem mounts | Long-lived, local by default |
| Runtime lab | Approved target execution/instrumentation | Disposable image and authorized test inputs | Per approved experiment |
| HUD | Navigation, evidence inspection, approvals | Authenticated API; no direct DB/JVM handles | User session |

MVP may run multiple logical services inside one Python control process. The JVM, model server, and untrusted parsers remain separate processes. Logical MCP categories need not all become separate daemons; risk and resource boundaries determine process separation.

### 5.2 Communication

Use typed internal service interfaces and versioned JSON over local HTTP or Unix sockets where processes differ. Expose MCP via stdio for isolated external agent clients or authenticated loopback Streamable HTTP for shared/GUI sessions. The HUD uses REST for commands and server-sent events for progress; artifact bodies are fetched separately. WebSockets are unnecessary until bidirectional streaming needs justify them.

MCP is a client/tool boundary, not the storage architecture. Internal workers can invoke the same application services without protocol serialization while preserving policy and audit checks. Every command carries an authenticated principal, project scope, request ID, and budget.

### 5.3 State and event flow

Persist project metadata and job leases before dispatch. A job stages outputs, hashes them, validates schemas, then publishes an immutable revision and an outbox event in one metadata transaction. Consumers update search and graph projections idempotently. Never advertise a revision as queryable until required facts are published; optional indexes expose a lag watermark.

Native Ghidra state and SQL cannot share an atomic transaction. Use a mutation journal: record intent and idempotency key → acquire exclusive owner lease → check expected native/application revision → commit native transaction → record native receipt → publish normalized revision/outbox. If a crash occurs between native commit and publication, recovery reconciles the receipt and actual native state before admitting new writes. Never retry a write blindly.

### 5.4 Lifecycle

Project: `created → ingesting → analyzing → ready`, with explicit `partial`, `failed`, `archived` states. Binary analysis: `queued → leased → importing → analyzing → exporting → published`; terminal states include `cancelled`, `unsupported`, and `failed`. Investigations and jobs have separate lifecycles; analysis failure does not destroy prior investigation state.

Projects own authorization and logical target sets. Byte blobs can be deduplicated physically, but access remains project-scoped. Sharing a hash does not grant access to another project's annotations, evidence, or private corpus membership.

## 6. RE Core, Identity, and Intermediate Representation

### 6.1 Scope of RE IR

Implement a normalized **analysis projection**, not a replacement compiler IR or a new decompiler. Export common entities and retain engine-specific payloads as typed extension artifacts. Keep Ghidra P-code available for future data-flow adapters; do not invent a universal executable semantics layer in the MVP.

| Entity | Required core fields | Important distinction |
|---|---|---|
| BinaryProject | ID, policy ID, target set, status | Logical project differs from native Ghidra project |
| Binary | content hash, size, format, architecture, intake provenance | Bytes immutable; load configurations vary |
| Module | binary, namespace, loader context, lineage | “Module” is not necessarily a filesystem file |
| Section / Segment | ranges, permissions, file mapping | File layout and load layout are separate |
| Symbol / Import / Export | name, namespace, binding, ordinal/version, address if present | Names are metadata, not identity |
| Function | entity ID, entry, body ranges, recovered signature, flags | Discovery may merge or split functions |
| BasicBlock / Instruction | addresses, bytes, decoded semantics, edge kinds | Variable-length bodies and noncontiguous ranges |
| Variable / DataType | local key, scope, recovery source, type version | Recovered type is not original source truth |
| StringReference | encoding, byte range, text artifact, reference sites | All text is untrusted target data |
| CrossReference / CallEdge | endpoints, site, kind, resolution status | Direct, indirect, candidate, observed are different |
| ControlFlowGraph / DataFlow | scope, nodes/edges, algorithm, assumptions | Approximate flows must declare limitations |
| DecompilerArtifact | function, revision, content hash, token/instruction map | Lines only meaningful within this artifact |
| Annotation | subject, author, status, evidence, base revision | Agent proposal differs from native accepted edit |
| Evidence / Hypothesis / Finding | provenance, claim dependencies, state | Observation differs from inferred conclusion |
| Patch | paired revisions, matcher, mappings, changed ranges | Matching can be ambiguous or many-to-many |
| RuntimeTrace | environment, run, event stream, module mappings | Runtime addresses require load mapping |

Every record carries `schema_version`, `project_id`, `analysis_revision`, `producer`, and provenance. Null means absent/unknown only where the schema explicitly allows it. An empty list means an enumeration completed with no results; use `completeness` to distinguish failed or partial enumeration.

### 6.2 Stable identifiers

- `blob_id = sha256(raw bytes)`; `binary_id` references that immutable blob within a project.
- `analysis_instance_id` identifies binary + loader/language/compiler spec + base/overlay configuration. The same bytes loaded differently are different instances.
- Address is `{space, offset_hex}` with a string offset, never a JavaScript number. Include overlays and non-memory address spaces. Store image-relative offset only when a valid mapping exists; it is not universal.
- `function_anchor = hash(analysis_instance_id, address_space, entry_offset)` provides lookup continuity for unchanged entries. Persistent `function_id` is an assigned entity ID. A rename preserves it; changed discovery uses lineage relations `supersedes`, `split_from`, or `merged_from` rather than pretending identity is unchanged.
- `instruction_id` binds address to analysis instance; the observation also binds revision and bytes. Patches/new binaries create new instances.
- `artifact_id` is a content hash plus artifact kind; an artifact record specifies its project, function, tool, and revision.
- `analysis_revision` is an immutable manifest hash with a parent, change class, producer versions, and object refs. `annotation_revision` tracks accepted/proposed metadata separately.

Cross-version function similarity is a match relation with evidence and score, never a shared function ID. Never identify a function only by `FUN_...`, demangled text, or a filename.

### 6.3 Address and decompiler anchors

```json
{
  "subject": {
    "project_id": "prj_example",
    "analysis_instance_id": "ai_example",
    "function_id": "fn_example",
    "address": {"space": "ram", "offset_hex": "0x0000f43c"}
  },
  "location": {
    "artifact_id": "sha256:<artifact-digest>",
    "analysis_revision": "rev_example",
    "line_start": 18,
    "line_end": 24,
    "instruction_ranges": [
      {"space": "ram", "start_hex": "0x0000f498", "end_exclusive_hex": "0x0000f4b0"}
    ]
  }
}
```

This is a proposed illustrative contract, not a real imported sample. Persist decompiler token mappings where available. Recovered lines alone are insufficient for branch/signedness claims; validate relevant instructions and type assumptions.

### 6.4 Revision publication and invalidation

Publish only complete revision manifests, even when their content is explicitly partial. Mark analysis coverage, timeout flags, failed functions, and unresolved calls. Read operations pin a revision; `latest` is resolved once at run start. Writes require `expected_revision`. A mismatch returns `REVISION_CONFLICT`, never silently applies to current state.

A changed type/signature invalidates that function's decompilation and summaries plus affected caller contexts. A rename invalidates lexical documents, annotation embeddings, and rendered artifacts whose text changed; unaffected byte-based features may be reused. Dependency imports invalidate binding claims and dependent investigations. Each derived artifact records dependency hashes, enabling precise invalidation rather than whole-project rebuilds.

## 7. Ghidra Integration

Ghidra is the first authoritative native analysis engine. Its headless analyzer supports automated import/script processing, and official PyGhidra provides CPython access to the Java API through JPype [S1–S2]. Agentic RE treats recovered program facts as engine observations and exposes normalized outputs.

### 7.1 Headless and GUI ownership

Headless workers handle repeatable batch import, analyzers, export, and selected decompilation. One process exclusively owns a native project at a time; do not open the same mutable `.gpr` with both an unrelated headless JVM and the GUI. A bounded worker may own several programs within that one project, but single-program shards simplify large batch recovery and memory control.

For live collaboration, choose an owner-hosted GUI session: the GUI and adapter access the same program objects inside one JVM. Upstream pyghidra-mcp documents this mode and its Streamable HTTP requirement; it launches Ghidra rather than attaching to an unrelated running process [S3]. Wrap or adopt it only after compatibility, transactions, lifecycle, policy, and revision contract tests. An existing GUI can alternatively host a purpose-built plugin bridge; that is an extension, not an assumed PyGhidra attachment feature.

Minimal implementation uses official PyGhidra behind our adapter, with upstream pyghidra-mcp as a spike and potential wrapped bridge. This avoids making its current storage, tool names, or permissions the platform's domain model. Do not fork its entire server solely to rename tools.

### 7.2 Native adapter rules

- Own `Program`, project, and decompiler handles in the owner process; never serialize live Java objects.
- Use native transactions for changes, tag them with actor/request IDs, and capture before/after state.
- Marshal GUI operations to appropriate Ghidra/Swing execution contexts. Do not update Swing widgets from arbitrary HTTP threads.
- Do not assume decompiler handles or program access are thread-safe. Start with serialized per-program access; add read concurrency only after engine-specific tests.
- Close decompiler resources, bound caches, unload idle programs, and recycle workers by job count/RSS.
- Detect external native edits through change notifications and reconciliation. Offline edits require a new export/revision before agent writes resume.
- `analysis.run` returns a job handle and analyzer manifest; selected decompilation has its own timeout and failure record.

### 7.3 Required structured operations

| Operations | Key inputs | Outputs | Policy |
|---|---|---|---|
| `project.create`, `binary.import` | project configuration; registered blob ID | native handle, instance ID, job ID | Write-project + execute-analysis |
| `analysis.run`, `analysis.status` | instance, analyzer profile, budget | job state, coverage, revision | Analysis / read |
| `functions.list/get/search` | revision, filter, cursor or ID | function records, bounded page | Read-only |
| `decompile.function` | function ID, revision, timeout | artifact ref, short bounded preview, mapping, warnings | Execute-analysis |
| `disassemble.function`, `cfg.get` | function ID, range/limits | instructions/blocks/edges, completeness | Read-only or cached analysis |
| `xrefs.to/from`, `calls.callers/callees` | entity/address, kinds, cursor | edges with callsites and resolution | Read-only |
| `strings.search`, `symbols.search` | bounded query, encoding/namespace | records with original refs | Read-only |
| `imports.list`, `exports.list` | instance, namespace/version filters | bindings and unresolved state | Read-only |
| `types.get`, `types.apply` | type ID / validated change proposal | type definition / native receipt | Read / write-project |
| `functions.rename`, `comments.add/update` | proposal ID, expected revision, idempotency key | mutation receipt, new revision | Write-project after policy |
| `callgraph.get`, `project.search` | scope, max nodes/depth, filters | subgraph or bounded hits | Read-only |

Default page size is 50; hard maximum 200. Graph expansions default to depth 1 and 200 edges; larger expansions are jobs. Pagination cursors bind query, tenant/project, revision, and stable sort order. A cursor for an old revision can read its retained snapshot or returns `SNAPSHOT_EXPIRED`; it never switches to a new revision unnoticed.

Large output is an immutable artifact resource, not a giant context payload. Inputs accept IDs from registered intake, not arbitrary host paths. Return `not_found`, `unsupported`, `partial`, or `failed` distinctly. Function names in outputs are display fields.

## 8. MCP Architecture and Tool Contracts

### 8.1 Modular categories

Use one shared contract envelope and narrowly scoped services. Separate runtime/extraction execution from control metadata even when safe categories share a process. MCP supports tool input/output schemas and structured results; protocol annotations are not an authorization mechanism [S4]. Pin the supported protocol and SDK versions in a compatibility manifest; do not automatically upgrade a draft or newly published revision.

Every input includes `project_id`, a scoped entity ID, revision where relevant, and limits. Every output uses the common result envelope below. The gateway injects actor identity/capabilities from authenticated transport; the model cannot assert them in arguments.

| Category | Purpose and representative tools | Resource / input → output | Permissions and state | Timeout / cancellation / paging |
|---|---|---|---|---|
| `mcp-project` | Create/resume projects, list binaries, jobs | Project URI; profile/blob ID → project/job manifest | Read/write-project; DB-backed | 10s commands; job cancel; cursor lists |
| `mcp-binary` | Headers, sections, imports, bytes | Binary/range URI; registered blob+range → parsed facts | Read + analysis; immutable inputs | 30s parser job; supervised kill; bounded bytes/pages |
| `mcp-ghidra` | Functions, xrefs, decompile, annotation apply | Program/artifact URI; stable ID+revision → RE IR | Read/analysis/write-project; owner-aware | 10s metadata, 60s decompile, long analysis job; cooperative then kill; cursor pages |
| `mcp-search` | Lexical/vector/graph retrieval | Search snapshot URI; query+filters+watermark → ranked refs | Read-only; versioned projections | 5s typical; cancellable query; top-k ≤100 |
| `mcp-diff` | Match and compare versions | Diff artifact URI; paired revisions+profile → match sets/deltas | Analysis; immutable paired inputs | Job, initial 15min budget; supervised cancel; cursor changes |
| `mcp-sast` | Run configured source/binary rules | Rule/result URI; source DB or binary revision+rule pack → hypotheses | Analysis; no arbitrary generated command execution | Job; profile deadline; result pages |
| `mcp-runtime` | Plan/approve/run isolated validation | Experiment/trace URI; approved plan hash → lab job/trace | Execute-target, network if granted; isolated lab state | Mandatory experiment deadline; teardown on cancel; trace windows |
| `mcp-firmware` | Identify/extract/inventory | Extraction tree URI; blob+safe profile → child blobs and lineage | Analysis + workspace filesystem; disposable worker | Job; byte/file/depth/time limits; paged inventory |
| `mcp-evidence` | Collect, verify, attach evidence and proposals | Evidence/finding URI; refs+observation → immutable record | Read/write-project; DB-backed | 10s metadata; bounded pages; no claim promotion by model |

Timeouts are initial configurable ceilings, not measured service guarantees. All categories inherit provenance, path confinement, output size limits, and policy enforcement. Jobs return within a short request budget and expose `jobs.get/cancel`; this application job API works even if a client's negotiated MCP version lacks task features.

### 8.2 Common application envelope

```json
{
  "schema_version": "1.0",
  "request_id": "req_example",
  "status": "ok",
  "scope": {"project_id": "prj_example", "analysis_revision": "rev_example"},
  "data": {"items": [], "next_cursor": null},
  "provenance": {
    "tool": "ghidra.functions.list",
    "adapter_version": "<pinned-version>",
    "engine_version": "<pinned-version>",
    "input_manifest_hash": "sha256:<digest>",
    "output_artifact_id": "sha256:<digest>"
  },
  "completeness": {"state": "complete", "warnings": []},
  "error": null
}
```

Use this inside MCP `structuredContent`, with a bounded compatible text serialization when required by the supported client. Tool failures use MCP error signaling plus typed application errors; consumers must not treat a text error as successful evidence. Common errors: `POLICY_DENIED`, `REVISION_CONFLICT`, `SNAPSHOT_EXPIRED`, `DEPENDENCY_UNRESOLVED`, `ANALYSIS_PARTIAL`, `BUDGET_EXCEEDED`, `TOOL_UNAVAILABLE`, `INVALID_ARGUMENT`, and `INTERNAL_ERROR` with a safe diagnostic reference.

### 8.3 Concrete composable tool example

```json
{
  "name": "calls.callees",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false,
    "required": ["project_id", "function_id", "analysis_revision"],
    "properties": {
      "project_id": {"type": "string"},
      "function_id": {"type": "string"},
      "analysis_revision": {"type": "string"},
      "include_unresolved": {"type": "boolean", "default": true},
      "limit": {"type": "integer", "minimum": 1, "maximum": 200, "default": 50},
      "cursor": {"type": ["string", "null"]}
    }
  }
}
```

Its output schema is the envelope with `data.items` specialized to call-edge records: caller ID, callsite, target ID or external symbol, kind, resolution evidence, and completeness. No default exclusion of unresolved edges. A sequence of `functions.search`, `decompile.function`, `calls.callees`, and `evidence.collect` is observable and budgetable; a single opaque “find all vulnerabilities” tool is neither.

Resources use opaque server-controlled URIs such as `re://projects/<id>/revisions/<rev>/artifacts/<id>`. Resource reads are also authorized. No `file://` resource can bypass the artifact broker. Server manifests and tool descriptions are trusted only after enrollment, pinning, and review; runtime target text never changes them.

## 9. Context Engineering

Context construction is a versioned subsystem with its own retrieval metrics. A run's context planner takes objective, current hypothesis, missing premises, budget, and target scope. It retrieves bounded source observations, expands relevant graph neighborhoods, ranks material, deduplicates by evidence identity, and emits a context manifest.

### 9.1 Context hierarchy

Use binary inventory → module summaries → function facts/summaries → selected decompilation/instructions. Summaries carry supporting refs, generation model/prompt version, and epistemic label. A summary is a navigation aid; decisive premises are backed by underlying observations. Working memory stores unresolved questions and recent tool observations. Long-term memory stores accepted conclusions, rejected hypotheses, and their evidence separately.

Initial token allocation: 15% trusted task/policy instructions, 10% investigation state, 50% source evidence, 10% prior validated summaries, 15% response reserve. Adjust after measurements and account for the model's actual tokenizer and tool-schema overhead. Never consume the entire context window with source text.

### 9.2 Retrieval strategy

Combine exact names/API/string search, lexical ranking, semantic candidates, and graph expansion. If a conclusion depends on an imported helper, retrieve binding evidence and dependency inventory before interpreting its name. If input reachability is unknown, retrieve callers/entry metadata before another similarity search. If signedness or arithmetic is decisive, retrieve instructions/types and a targeted deterministic check.

Rank by relevance, proximity to the hypothesis, source quality, novelty, coverage, and revision freshness. Penalize unsupported model summaries and repeated evidence. Log ranking features and selected/dropped refs. Reserve space for contradictions; do not retrieve only evidence supporting the current hypothesis.

### 9.3 Next-context decisions and stopping

The planner asks: which unproved premise most affects the decision, which tool can observe it, and is its expected information gain worth the cost? This heuristic can start as explicit rules. Record the selected question and action rather than hidden free-form reasoning. If two retrieval passes add no new material evidence, switch strategy once, then stop as unresolved when budgets or coverage prevent progress.

Pin source revisions in each context manifest. Before tool execution and final validation, check dependency freshness. If relevant inputs changed, mark the run stale and rebase its unresolved questions; preserve the old run instead of mutating history.

## 10. Semantic Search

Index function-level documents first: recovered name/signature, bounded decompiler text, referenced strings/imports, and separately labeled summaries. Large functions are split by basic-block or meaningful token boundaries with overlap limited to necessary control context. Assembly gets a separate document channel; embeddings optimized for prose may not retrieve instruction sequences reliably. Module summaries provide routing, not primary evidence.

Use SQLite FTS5 lexical retrieval plus a local vector index for the MVP. FTS5 supplies lexical/BM25 ranking, not vector search. Start with a pluggable exact or FAISS index and a SQL ID/filter map. Filter candidates within project/revision before returning them, expand search when postfiltering reduces recall, and rebuild an index from immutable manifests when needed.

Reciprocal-rank fusion is a transparent first hybrid combiner. Graph-aware reranking can add callers, callees, referenced APIs, and dependency proximity. Avoid adding a model reranker until measured retrieval errors justify it. Metadata filters include binary, platform, architecture, analyzer completion, revision, document channel, and trust label.

```json
{
  "query": "memory allocation based on packet field",
  "project_id": "prj_example",
  "revision_set": ["rev_example"],
  "channels": ["decompiler", "strings", "imports"],
  "top_k": 20,
  "required_index_watermark": "rev_example"
}
```

Return scores by channel, function/address refs, excerpt ranges, index version, and evidence origin. Queries such as “authentication logic,” “certificate validation,” “privilege checks,” and “crypto key derivation” yield candidates, not classifications. Calibrate recall against known relevant functions.

Index key: artifact hash + chunker version + embedding model/tokenizer hash + preprocessing version. Annotation edits enqueue incremental updates; never reuse embeddings from an incompatible model dimension or normalization scheme. A stale vector index may fall back to current lexical/graph retrieval with an explicit warning. Old vectors cannot masquerade as current results.

## 11. RE Knowledge Graph and Multi-Binary Analysis

Store a property graph as typed SQL nodes/edges initially. Indexed adjacency tables and bounded recursive queries are adequate for function neighborhoods; a dedicated graph database is a scale decision after profiling. Separate observed edges from inferred edges.

| Edge | Meaning | Evidence required |
|---|---|---|
| `contains`, `defines`, `references` | Native inventory or reference relationship | Exported analysis record |
| `calls_direct`, `calls_candidate`, `calls_observed` | Static direct edge, approximation, or runtime observation | Callsite/instruction, algorithm or trace |
| `imports`, `exports`, `binds_to` | Declared dependency and resolved binding | Symbol/relocation/version plus loader scope |
| `uses_type`, `reads_global`, `writes_global` | Recovered access relationship | Analysis artifact and assumptions |
| `similar_to`, `matched_in_patch` | Comparison evidence | Matcher/version/features and confidence |
| `supports`, `contradicts`, `depends_on` | Claim/evidence relationships | Explicit premise/observation |
| `observed_in`, `affected_by`, `references_cve` | Trace, patch, advisory relationship | Trace manifest or external metadata provenance |

Graph navigation supports context planning, investigation UI, related-function search, patch lineage, and shared-code discovery. A CVE tag is external metadata or a reviewed association, not proof that the loaded build is affected.

### 11.1 Dependency completeness

Parse native dependency metadata before semantic interpretation: ELF needed libraries and symbol versions, PE import/forwarder/ordinal information, Mach-O load commands and install names, Android package/native relationships. Inventory files in the target package, not the host loader environment. Resolve exports in the declared root filesystem/loader context, recording ambiguity, interposition, lazy binding, dynamic loading, and missing artifacts.

Represent `unresolved`, `candidate`, `statically_resolved`, and `runtime_observed` separately. A dependency name or matching function name is never sufficient to prove a cross-library call. An absence from a partial symbol list is not proof of nonexistence either; record enumeration completeness.

### 11.2 Cross-project scale

One logical project can contain many native shards, versions, shared libraries, and firmware components. Build global logical relationships from normalized snapshots rather than holding all programs open in one JVM. Use per-binary incremental analysis, dependency-aware priority, and import-on-demand. Shared-code matches are candidate relations; copied code may have different callers and reachable preconditions.

Cross-process edges require IPC/channel/endpoint metadata or trace observations. Matching strings or socket names can suggest a relation but cannot prove an API/data flow. Maintain separate version groups and device/rootfs contexts to avoid binding old-version imports to a new library accidentally.

## 12. Agent Roles and Boundaries

Agents are execution roles with constrained context, tools, output schemas, and budgets—not necessarily separate models or permanent services.

| Role | Allowed responsibility | Default tools | Must not do |
|---|---|---|---|
| Orchestrator | Decompose goals, schedule bounded tasks, merge statuses | Project/task/search/evidence metadata | Promote findings, invent facts, recursively spawn unlimited agents |
| RE | Explain behavior, classify functions, propose names/types | Read analysis, retrieval, evidence/proposals | Apply unreviewed security labels as established fact |
| Vulnerability | Identify entry points, suspicious paths, explicit hypotheses | RE tools, configured SAST, validation requests | Execute targets or publish findings on its own |
| Search | Retrieve related functions/binaries and coverage gaps | Lexical/vector/graph queries | Treat similarity as proof |
| Diff | Interpret paired changes after deterministic matching | Diff artifacts, RE tools | Invent correspondences or assume every patch fixes security |
| Validation | Challenge premises, check refs/paths, search contradictions | Independent read checks; approved experiment requests | Self-approve a hypothesis it authored |
| Firmware | Classify inventory and prioritize analysis | Safe extraction/inventory and RE read tools | Run extracted startup scripts or unbounded unpacking |

MVP uses one RE role and a separate validation pass. Search can be deterministic retrieval rather than a conversational agent. Firmware extraction and diff matching remain jobs. Parallel agents become useful when hypotheses or binaries are independent; serialized write ownership still applies.

## 13. Agent Execution Runtime and Orchestration

### 13.1 Durable state machine

Run states: `created → planning → retrieving → tool_pending → observing → assessing`, then repeat or enter `validation_pending → review_ready → completed`. Explicit alternatives are `paused`, `cancelled`, `budget_exhausted`, `blocked`, `stale`, and `failed`. A completed run can return “insufficient evidence”; it need not produce a positive finding.

```python
# Architectural pseudocode; all service calls enforce project policy.
while run.can_continue():
    snapshot = investigations.load_pinned(run.id)
    action = planner.next_action(snapshot, run.remaining_budget)
    validate_action_schema(action)
    decision = policy.authorize(run.principal, action, snapshot.scope)
    if decision.requires_grant:
        checkpoint_and_pause(run, action)
        break
    receipt = gateway.execute(action, request_id=action.id)
    observations.append_validated_receipt(receipt)
    hypotheses.update_proposals(receipt, snapshot)
    checkpoints.commit_transition(run, receipt)
    if assessment.ready_for_validation() or assessment.no_progress():
        validation.enqueue(run.id)
        break
```

Do not trust `run.can_continue()` only inside the model loop: the gateway independently enforces shared budgets, including child tasks. Initial defaults: 30 model steps, 80 tool calls, 20 selected-function decompilations, 15 minutes of agent wall time, at most two parallel child tasks when enabled, and depth 1 delegation. Model input/output token ceilings are configured separately. Analysis jobs may have larger budgets but are not counted as unlimited agent work.

Retries: transient read calls at most twice with jitter; deterministic invalid inputs are not retried unchanged; structured-output repair at most once, then fail safely. Mutations require idempotency receipts/reconciliation. No retry after policy denial. Record useful non-progress measures: repeated queries, identical evidence sets, and cyclic hypothesis transitions.

### 13.2 Checkpoint and lease semantics

Persist pending action ID and inputs before calling a tool. Persist its result ref and state transition after completion. A crashed worker resumes from the checkpoint; the gateway returns an existing receipt for idempotent actions or reconciles unknown mutation state. Work delivery is at least once. Exactly-once effects are implemented through idempotency and native receipt checks, not claimed as a property of the queue.

SQLite queue rows include `state`, `lease_owner`, `lease_expires_at`, `attempt`, `heartbeat`, `input_manifest`, and `idempotency_key`. Expired leases permit recovery only after checking whether the previous owner still holds a native project. OS/native locks plus fencing tokens prevent two owners from accepting writes. A process that cannot enforce a fencing token must be terminated and its lock released before reassignment.

Cancellation propagates to model streaming, retrieval, tool monitors, and child jobs. Cooperative cancellation receives a short grace period; process termination handles unresponsive tools. Target labs are torn down independently. Completion and cancellation race through a transactional state transition; a cancelled run cannot subsequently become approved.

### 13.3 Orchestration choices

| Option | Determinism / persistence | Advantages | Costs | Recommendation |
|---|---|---|---|---|
| Native coding-agent loop | Host-dependent | Fast expert-led integration | Hidden host permissions/state; weaker replay | Supported client, not authoritative runtime |
| Custom durable state machine | Explicit transitions and SQL checkpoints | Small surface, straightforward policy/testing | Must implement recovery and scheduling carefully | MVP choice |
| LangGraph | Graph/checkpoint abstractions | Branching and resumable workflows [S6] | Framework/state migration complexity; tool safety still ours | Adopt when measured workflow complexity warrants |
| DSPy | Optimization of model programs | Metric-driven classification/summarization | Not a queue or authoritative permission engine | Offline optimization only initially |
| General workflow engine | Durable distributed jobs | Long jobs, scheduling, retries at scale | Operations/deployment burden | Scale-up, not single-user MVP |
| Task queue alone | Leases/delivery | Decouples heavy jobs | Does not define investigation semantics | SQL queue first, broker later |

Provider SDK retries, orchestration retries, and queue retries must share one budget. Otherwise a single failed action multiplies invisibly. Store transition versions so upgraded runtimes can reject or explicitly migrate incompatible checkpoints.

## 14. Coding Agent to Reversing Agent

Claude Code, Codex-like terminal agents, and IDE agents can use the platform as clients. Provide MCP enrollment configuration, trusted domain instructions, portable methodology skills, and an investigation workspace. These clients should not need private access to the metadata DB or Ghidra project files.

Workspace convention:

```text
investigations/<investigation-id>/
  objective.md
  scope.json
  run-manifest.json
  evidence-index.json
  proposals/
  exports/
```

The DB/API is authoritative; files are reviewable projections or imports with schema/version checks. A host agent editing `scope.json` does not grant permission. Do not give a reversing client an unrestricted terminal as a substitute for missing tools. General coding agents with broader host privileges cannot be assumed contained by MCP; isolate the entire client environment or document it as a trusted analyst-controlled client.

Benefits are familiar interfaces and reusable planning ability. Limits include host context retention, provider-specific tool formats, hidden model updates, and coarse terminal permissions. The control service remains responsible for evidence, revisions, grants, and finding promotion regardless of client.

## 15. Portable RE Skills

Skills encode methodology independently of provider prompts. Keep trusted skill instructions separate from target data and pin their hashes in each run. A skill is not a security boundary; allowed-tool declarations narrow policy but cannot expand it.

```yaml
skill:
  id: auth-flow-analysis
  version: 1
  goal: Map authentication decisions and their callers.
  prerequisites:
    - pinned analysis revision
    - entry-point inventory
  allowed_tools:
    - functions.search
    - decompile.function
    - calls.callers
    - xrefs.to
    - evidence.collect
  methodology:
    - Locate identity input and credential checks.
    - Reconstruct decision branches and caller interpretation.
    - Inspect alternate paths and unresolved dependencies.
    - Record supporting and contradicting observations.
  stopping_conditions:
    - required branches resolved
    - critical dependency unavailable
    - shared run budget exhausted
  required_evidence:
    - decision-site instruction or mapped decompiler range
    - caller path with edge provenance
    - explicit unresolved preconditions
  validation:
    - requery references at pinned revision
    - challenge alternate authentication paths
  output_schema: re.auth_flow.v1
```

Recommended catalog: binary triage, function identification, auth-flow analysis, patch diff, authorized CVE reproduction, firmware triage, memory-safety review, crypto review, iOS metadata analysis, and Android JNI analysis. Each adds platform prerequisites and expected evidence, not unlimited shell commands. CVE reproduction requires a specific lab and experiment grant, not merely a named CVE. Test skill behavior with negative cases as well as successful cases.

### 15.1 Skill-specific contracts

All skills inherit the trusted template, project-scoped allowed tools, shared execution budget, citation checks, and no-progress stop rule. The following specifies the additional per-skill requirements; these become versioned skill packages, not target-supplied instructions.

| Skill | Goal and prerequisites | Allowed tool subset and ordered methodology | Required evidence / validation | Stop and expected output |
|---|---|---|---|---|
| Binary triage | Establish format, architecture, coverage; authorized registered blob | Binary headers → native inventory → imports/strings → entry points | Header fields, analyzer manifest, dependency completeness; cross-check detection | Unsupported format or completed inventory; `triage.v1` |
| Function identification | Explain a selected function; pinned function ID | Decompile/disassemble → xrefs → callers/callees → role proposal | Operation sites, caller use, API bindings; challenge misleading names | Role supported or decisive dependency missing; `function_role.v1` |
| Auth-flow analysis | Map identity decisions; known interface hypothesis | Search → decision branches → caller outcomes → alternate paths | Credential/state refs and actual control edges; inspect bypass/secondary gates | Required branches covered or missing context; `auth_flow.v1` |
| Patch diff | Interpret changes; paired compatible revisions | Diff matches → changed ranges → surrounding calls → behavioral classification | Match evidence and old/new anchors; reject analysis-only deltas | Ambiguous match blocks interpretation; `patch_analysis.v1` |
| CVE reproduction | Verify a narrowly scoped historical claim; authorized lab/plan | Reviewed advisory metadata → static premise checks → approved experiment → trace comparison | Exact build/environment, preconditions, test observation; benign/patched control | Grant absent or required observation reached; `reproduction.v1` |
| Firmware triage | Inventory components/services; image and extraction budget | Identify → safe extract → classify files → rootfs bindings → prioritize | Parent offsets, extracted hashes, config refs; verify path/coverage limits | Opaque layer or extraction limits; `firmware_inventory.v1` |
| Memory-safety review | Test size/lifetime hypothesis; selected path and native profile | Data references → arithmetic/types → operation bounds → caller constraints | Instruction ranges, widths, capacities, lifetime assumptions; contradiction checklist | Critical width/capacity unresolved or checks complete; `memory_review.v1` |
| Crypto review | Assess usage against a stated objective; relevant API/protocol context | Resolve API → parameters/key flow → caller/protocol context → hypothesis | Mode/parameter and data refs; inspect protocol defenses and missing context | Objective unknown or usage claim supported; `crypto_review.v1` |
| iOS analysis | Map bundle/native/metadata structure; authorized analyzable inputs | Bundle/slice inventory → entitlements → ObjC/Swift metadata → selected native calls | Bundle/slice hashes, metadata and address refs; verify slice and encryption status | Encrypted/unsupported input or objective met; `ios_analysis.v1` |
| Android analysis | Map package entry points/JNI; supported APK/DEX/native inputs | Manifest → component/permission map → DEX calls → JNI binding → native function | Package/ABI refs and binding evidence; cross-check dynamic registration uncertainty | Unsupported DEX or unresolved JNI path; `android_analysis.v1` |

A skill may request a new permitted tool when evidence cannot be obtained, but cannot grant that permission itself. Runtime-enabled skills use an approved plan hash and inherit experiment teardown rules.

## 16. Vulnerability Research Pipeline and Finding Model

### 16.1 Pipeline

Discover attack surface → prioritize functions → identify source/sink hypotheses → trace input propagation → inspect sensitive operations → enumerate preconditions and defensive checks → collect evidence → search contradictions → independent validation → optional authorized runtime experiment → analyst decision.

Candidate priority combines reachable input interfaces, externally controlled lengths/paths, changed security checks, configured analyzer signals, and dependency completeness. Popular dangerous API names alone are weak signals. The queue should include benign negatives to measure triage selectivity.

| Category | Evidence needed before support | Frequent uncertainty |
|---|---|---|
| Memory safety | Sizes, object lifetime, copy/index operation, bounds checks | Recovered stack layout and types |
| Integer issues | Width, signedness, arithmetic and consuming operation | Compiler transformations, casting |
| Unsafe parsing | Input origin, grammar assumptions, validation branches | Caller-enforced constraints |
| Command injection | Data path, encoding/transform steps, execution semantics | Library binding, runtime configuration |
| Path traversal | Path construction, normalization, filesystem root | Symlinks and deployment layout |
| Deserialization | Decoder, reachable input, permitted object effects | Framework restrictions |
| Authentication/authorization | Decision branches, identity/state, caller interpretation | Alternate gates and privilege model |
| Trust-boundary violation | Boundary definition and actual propagation | Missing process/configuration context |
| Cryptographic misuse | API/mode/parameter usage and security objective | Protocol-level protections |
| Race condition | Shared state, synchronization, plausible interleaving | Runtime scheduling and atomicity |
| Resource exhaustion | Unbounded work/allocation and limiting controls | Deployment quotas and exposure |

Do not provide exploit generation as a default platform feature. Validation seeks the smallest safe observation establishing or refuting a premise. Static proof may be sufficient for some claims; a crash alone does not establish exposure, severity, or exploitability.

### 16.2 Structured finding contract

```yaml
finding:
  schema_version: '1.0'
  id: finding_example
  project_id: prj_example
  title: Candidate unchecked length at parser copy
  target:
    binary_id: bin_example
    analysis_revision: rev_example
    environment_id: null
  category: memory-safety
  severity:
    label: undetermined
    scheme: null
    vector: null
    rationale: Exposure and impact not yet established.
  confidence:
    grade: uncalibrated
    calibrated_probability: null
    calibration_set: null
  status: investigating
  hypothesis:
    claim: An externally controlled length may exceed destination capacity.
    premises:
      - id: p1
        claim: The field reaches the copy length.
        evidence_ids: [ev_example]
        state: supported
      - id: p2
        claim: No effective earlier bound applies on a reachable path.
        evidence_ids: []
        state: unresolved
  evidence:
    - id: ev_example
      artifact_id: artifact_example
      location: {function_id: fn_example, address_space: ram, offset_hex: '0x1000'}
      observation: A recovered copy uses the parsed field as its length.
      epistemic_kind: tool-observation
  entry_points: []
  affected_functions: [fn_example]
  call_path: {edge_ids: [], completeness: unresolved}
  data_flow: {artifact_id: null, assumptions: []}
  preconditions: []
  validation:
    deterministic_checks: []
    dynamic_checks: []
    independent_review_run_id: null
    coverage: incomplete
  uncertainty: [Caller-side limits have not been resolved.]
  contradictions: []
  analyst_notes: []
  decisions: []
```

Findings also have creation/update actor IDs and an optimistic state version. Severity is impact assessment; confidence is certainty of a claim; validation coverage is which checks were performed. None substitutes for another.

### 16.3 Promotion gates

| Status | Meaning | Transition authority |
|---|---|---|
| `candidate` | Suspicious behavior proposed | Agent or deterministic rule |
| `investigating` | Premises/tasks under examination | Runtime |
| `supported` | Required premises have supporting evidence, residual uncertainty explicit | Validation service enforcing category checklist |
| `needs-human-review` | Decision packet complete or blocker material | Runtime/validator |
| `validated` | Analyst accepts a scoped claim after required checks | Human decision endpoint only |
| `rejected` | Specific premise refuted or claim unsupported after review | Validator can recommend; analyst finalizes contested rejection |

Orthogonal flags include `stale`, `superseded`, and `restricted`. A new revision invalidates affected validation and requires re-review; it does not erase the historical acceptance. No numeric model confidence directly triggers `validated`.

## 17. Binary and Patch Diffing

Use deterministic matchers before model interpretation. Pair builds with known provenance, architecture/compiler configurations, and pinned analysis revisions. Normalize relocation-dependent features where justified, then match exact byte signatures, unique symbols, normalized instruction patterns, CFG features, and native comparison outputs. Preserve unmatched and ambiguous cases; split/merged/inlined functions require many-to-many relations.

A match record includes old/new function refs, algorithm/version, features, score, ambiguity set, and matching assumptions. Score is matcher evidence, not probability of a vulnerability. Separate code, type, symbol, and analysis-only changes. If different analyzer versions alter decompiler output, rerun comparable analysis or classify the delta as analysis-induced.

Wrap ghidriff JSON output as a candidate adapter; its project documents Ghidra-backed diffing and multiple matching strategies [S7]. Its report is not the canonical finding schema. Keep the raw diff artifact for inspection and normalize changed instruction/control/data relationships.

Rank security-relevant changes using altered bounds, validation branches, memory operations, authentication decisions, APIs, and input handling. The Diff role explains observed changes and asks whether they affect a security premise. Every interpretation cites both revisions and changed ranges. Cosmetic refactors, unrelated fixes, and incomplete matching remain valid outcomes. Never infer a known CVE purely from a suspicious patch.

## 18. Static Analysis Integration

CodeQL and Semgrep are primarily source-analysis integrations. CodeQL uses extracted source databases; compiled languages may require configured builds or supported extraction modes [S8]. Do not claim that Ghidra pseudocode can simply be dropped into CodeQL with full source semantics. Semgrep's supported-language behavior also depends on the engine and language [S9].

When original source is available, index source/build provenance and map symbols or debug information to binary functions. Record mapping confidence. When only binaries exist, use Ghidra/P-code queries, instruction/API patterns, and explicit binary data-flow adapters. Semgrep-style matching over pseudocode can be an exploratory heuristic, clearly labeled, with no assumption of faithful AST semantics.

Adapter pipeline: configured rule pack → raw result/SARIF where supported → source/binary mapping → enriched context → model triage → RE cross-check → supported/rejected/uncertain. Retain rule ID/version, extraction completeness, sink/source locations, and false-positive rationale. Rules generated by an agent enter a review/test lane before being executed or promoted; they do not become trusted production queries automatically.

## 19. Validation and Anti-Hallucination Architecture

### 19.1 Validation layers

1. **Integrity:** artifact exists; hashes, revision, address spaces, ranges, function IDs, and provenance resolve.
2. **Tool agreement:** verify calls/xrefs/imports using a fresh bounded query or complementary observation. Repeating a cached answer is not an independent check.
3. **Premise checks:** sizes, signedness, path conditions, sanitizer behavior, dependency binding, and entry reachability are checked where relevant.
4. **Contradiction search:** inspect defenses, alternate callers, bounds, loaders, and runtime environment that could refute the claim.
5. **Independent interpretation:** a separate review pass receives raw observations and the proposition, then checks premises without the original persuasive narrative.
6. **Runtime evidence when necessary:** approved tests with environment/trace provenance; no automatic target launch.
7. **Decision packet:** supported facts, unresolved premises, contrary observations, category checklist, and analyst decision.

Cross-checking with another decompiler may expose disagreement, but two tools can share assumptions. Several models agreeing may share training data and context errors. Record independence by tool, model family, evidence path, and role; consensus is supplementary, never a quorum that replaces missing proof.

### 19.2 Claim support rules

Use a claim dependency DAG. Each material claim names premises and evidence/contradictions. An unresolved critical premise blocks support. A contradiction blocks promotion unless a recorded, evidence-backed resolution explains it. For example, absence of an export in a complete list blocks a direct binding claim; a thunk claim requires its own pointer/relocation or instruction evidence.

A call-path proof must list actual edge records and sites, distinguish indirect candidates, and preserve unresolved steps. CFG reachability is not necessarily runtime feasibility. Dynamic traces establish observations for specific inputs/environment, not universal safety. Fuzzing with no crashes and solver timeout do not prove absence of bugs.

### 19.3 Confidence and calibration

**Confidence is not correctness.** Initially report qualitative `low/medium/high/uncalibrated` grades with coverage and rationale. Do not compute a fabricated probability by adding evidence weights. Once enough reviewed cases exist, calibrate probabilities on held-out data, report reliability curves/Brier score, and retain calibration dataset/version. Report category/platform drift and abstention rates.

An LLM can help assess whether a citation supports a sentence, but release gates require deterministic integrity checks and analyst evaluation of entailment. Evaluate unsupported claims separately from citation formatting. Accepted annotations generated from a finding depend on that finding's status; invalidation propagates back to annotation trust labels.

## 20. Multi-Platform Dispatcher

Detection is layered: file/container magic, parsed headers, architecture/endian/ABI evidence, package metadata, and explicit analyst override. Conflicting detection becomes a review state. A raw blob may require a supplied language/base/entry profile. Support declarations are per format/architecture/tool profile, not broad claims of “all platforms.”

| Platform | Intake and metadata | Recommended adapter/tool context | Specific limitations |
|---|---|---|---|
| Windows | PE, imports/exports, resources, PDB if supplied; detect CLR | Ghidra native; optional .NET decompiler adapter; WinAPI/service/driver metadata | Driver runtime needs a dedicated authorized lab; managed code differs from native |
| Linux | ELF, segments, relocations, symbol versions, shared libraries | Ghidra, header/symbol parsers; rootfs-aware dependency resolution | Host glibc must not substitute for target libraries |
| macOS | Mach-O/fat slices, load commands, entitlements, ObjC metadata | Native slice projects; ObjC/Swift metadata adapters | Names/types do not fully reconstruct language semantics |
| iOS | Mach-O, app bundles, frameworks, entitlements | Authorized supplied/decrypted inputs; native+metadata analysis | Protected/encrypted input may remain unavailable; no automatic bypass workflow |
| Android | APK/AAB containers, manifests, DEX, native SOs, JNI | Safe package parser, optional JADX adapter, Ghidra for native code | Map DEX-to-JNI calls explicitly; multiple ABIs are separate targets |
| Firmware/embedded | Containers, filesystems, raw images, config/init metadata | Safe extraction, architecture detection, native dispatch | Missing load addresses, custom ISAs, signed/encrypted layers may block analysis |

MVP native PE/ELF does not imply CLR/DEX/Swift semantics support. UI displays adapter capabilities and analysis completeness. Each platform contributes entry-point models, sensitive APIs, loader metadata, and validation prerequisites to the common schema.

## 21. Firmware Pipeline

Identify image → safe staged extraction → filesystem inventory → architecture classification → dependency/rootfs contexts → service/config inventory → priority scoring → binary jobs → cross-component investigation.

Wrap identification/extraction tooling such as Binwalk-style scanners and filesystem-specific extractors in disposable workers. Pin exact tools, helper executables, and extraction profiles; no implicit install-on-demand or shell auto-execution. Enforce maximum depth, expansion ratio, total bytes, file count, CPU time, and path normalization. Preserve original image and extraction lineage, including parent offset/partition and extraction command/profile.

Never follow symlinks outside the extraction root or execute extracted init scripts. Inventory credentials/configurations as restricted artifacts, with redacted display defaults. Parser failure can leave a useful partial inventory, but cannot silently mark extraction complete. Encrypted/proprietary layers stay opaque unless a lawful key/decoder is supplied.

Service inventory uses init configuration, endpoints, CGI/routes, dependencies, and permissions as observations. Ranking can prioritize exposed parsers, but inferred exposure requires target deployment context. Parallel static binary jobs are safe with isolated native projects; aggregate findings only within the correct firmware version/rootfs. Emulation is a later authorized runtime experiment, not part of extraction.

## 22. Dynamic Analysis and Authorization

Adapter interfaces cover debuggers, instrumentation, emulators, fuzzers, symbolic execution, and sandbox traces. Each has declared supported architectures, instrumentation requirements, deterministic limits, environment identity, and trace mappings. Candidate tools include GDB/LLDB, Frida, QEMU, AFL++/libFuzzer, and angr; these are adapter candidates, not installed components.

An experiment plan includes target hashes, lab image hash, harness/input hashes, intended observations, allowed network destinations, filesystem writes, resource budgets, teardown policy, and expected checks. Approval binds the plan hash. Changing target, harness, destination, privileges, or destructive behavior requires a new or explicitly expanded grant.

Use VM isolation for unknown target execution. Containers can isolate routine parsers but share the host kernel; they are not sufficient containment for hostile binaries requiring strong isolation. Runtime labs have no host home directories, credentials, Docker socket, or control-service secret mounts. Default networking is off; explicitly allowed test endpoints can use a confined virtual network. Keep the Ghidra GUI outside hostile execution labs.

Trace artifacts record load mappings, process/thread IDs, relevant events, module hashes, timestamps, inputs, and instrumentation version. Map runtime addresses to static analysis through module identity plus load mapping, preserving ASLR and overlays. Symbolic execution records path constraints, solver configuration, concretization choices, and timeout/unsupported state. Fuzzing records corpus/minimization provenance and sanitizer configuration. Do not equate lab behavior with production behavior without its assumptions.

## 23. Model Architecture and Provider Independence

```python
class ModelProvider:
    def capabilities(self) -> ModelCapabilities: ...
    def generate(self, request: ModelRequest) -> ModelResponse: ...
    def cancel(self, request_id: str) -> None: ...

# ModelRequest includes trusted instructions, labeled evidence blocks,
# response schema, allowed tools, token budget, privacy class, and run ID.
# ModelResponse includes structured proposals/tool requests, usage,
# finish reason, provider/model build identity, and safe diagnostic refs.
```

Capabilities specify actual context limit, tokenizer identity, tool-calling semantics, supported JSON/schema constraints, streaming, embeddings, reasoning-summary availability, cost profile, hardware footprint, and privacy policy. Capability probes precede enrollment. Schema-constrained generation still requires semantic validation. Tool-call arguments are parsed and checked; never execute model-generated command strings.

Support local Ollama or llama.cpp first through one adapter; choose the exact runtime after hardware/tool-calling tests. Add vLLM for batching/server deployments and MLX for applicable Apple hardware. LM Studio can be an analyst-configured local provider. Remote OpenAI/Anthropic adapters are optional, privacy-controlled, and never a dependency of core workflows. Similar HTTP endpoints do not imply identical tool semantics.

Routing:

- Small local model: summaries, routing, function labels after task-specific evaluation.
- Larger local model: evidence synthesis and bounded investigations.
- Local embedding model: version-pinned retrieval vectors.
- Optional remote model: specific approved difficult tasks with permitted context only.

Model switching starts a recorded run segment and may rebuild context for the new tokenizer/schema. Compatible investigation state survives; hidden provider conversation state is never authoritative. If a provider fails, fallback is only to an allowed provider. Remote fallback cannot override a local-only project.

Store concise decision rationale, questions, actions, and evidence citations. Do not require or claim access to private chain-of-thought. Observability means inspectable behavior and support, not unrestricted internal model deliberation.

## 24. Hardware, Quantization, and Performance Profiles

Model memory includes weights, KV cache, activations/workspace, runtime overhead, and other GPU users. Approximate quantized weight storage is `parameters × bits / 8`, plus metadata; this is a lower bound, not the total requirement. KV cache grows with layers, KV heads, head dimension, token count, dtype, and active sequences. Architecture/GQA and cache quantization change the footprint materially.

| Deployment | Practical starting class, subject to measurement | Main constraint |
|---|---|---|
| CPU-only | Static analysis, indexing, small quantized inference, serial agent | RAM bandwidth and slow long-context reasoning |
| 8 GB VRAM | Roughly 3–7B low-bit models at bounded context | Cache/workspace leaves little room at larger sizes |
| 12 GB | Roughly 7–12B quantized, usually one investigation | Context and implementation overhead |
| 16 GB | Roughly 7–14B with more cache headroom | Concurrency rapidly consumes cache |
| 24 GB | Roughly 14–24B quantized; some 30B-class configurations at tight context | Weights can leave insufficient KV space |
| 48 GB | Larger quantized models or more modest batched models | Throughput/latency still depends on architecture and runtime |

These are planning ranges, not fit guarantees. Sparse/MoE architectures and runtime formats can invalidate simple parameter-count comparisons. Benchmark selected model/runtime/context combinations before promising capacity. For a 24 GB RTX 3090-class workstation, start with one reasoning request and a modest context, measure VRAM peaks, then schedule embeddings between investigations. Do not assume GPU memory solves Ghidra host RAM pressure.

Start Ghidra analysis with one worker. Size Java heap below the host/process memory budget, leaving room for Python, indexes, filesystem cache, and model host buffers. A 14 GiB host cap cannot safely sustain several unconstrained JVMs. Publish configuration profiles for low-memory and normal hosts; collect RSS, major faults, swap, GPU peaks, tokens/sec, and p95 latency. Tune concurrency by measured resident memory and analyst response time.

## 25. Model Adaptation, DSPy, and Prompt Optimization

Do not fine-tune a reasoning model to compensate for missing tools, wrong dependency inventories, or uncited output. First establish baseline retrieval, tools, task datasets, and validation. Prompting plus structured context is sufficient until repeated, task-specific errors remain.

DSPy can optimize bounded classification, query generation, summaries, routing, or triage against explicit metrics. MIPROv2 optimizes instructions/demonstrations; GEPA uses feedback-driven reflective optimization [S10–S11]. These are offline experiments with budget caps, fixed candidate sets, and held-out tests. Never optimize on blind evaluation or reward verbosity/model self-confidence.

For function classification, reward label accuracy, abstention quality, and citation support. For triage, optimize precision at a declared recall/coverage target. For context/query generation, measure retrieval recall at fixed tool/token cost. Invalid schemas and invented references incur hard penalties. Compare against a simple prompt and deterministic baseline before adding optimizer complexity.

Adaptation sequence: improved input representation → prompt/few-shot baseline → metric-driven prompt optimization → lightweight task classifier → LoRA/QLoRA only if the task/data justify it. QLoRA reduces fine-tuning memory using quantized base weights with low-rank adaptation; it does not remove training, dataset, or validation requirements [S12]. Preference optimization is deferred unless a stable analyst preference/ranking task and justified data exist.

Datasets may use permissively licensed source builds, known patch pairs, synthetic positive/negative cases, and authorized analyst annotations. Track licenses, sample origin, target hashes, compiler settings, labels, evidence, and annotator agreement. Split by project/vendor/code lineage and CVE family, not random functions: related builds and generated variants otherwise leak. Keep stripped/unstripped equivalents in one split. Record public-model contamination risk; a model recalling a CVE report is not evidence of binary discovery.

## 26. Evaluation Framework

Build the harness before optimization. A benchmark item specifies target/build hashes, pinned tool profile, task, expected observations, accepted alternative interpretations, forbidden unsupported claims, and evaluation scripts. Golden labels include uncertainty and impossible tasks, not only positive answers.

| Dimension | Definition | Method |
|---|---|---|
| Function roles | Macro-F1 plus abstention/coverage by role | Expert labels; project-disjoint split |
| Retrieval | Recall@k, MRR, coverage of required dependencies | Known relevant functions/edges at fixed budget |
| Findings | Precision/recall per category and exposure scope | Reviewed ground truth; candidate and accepted metrics separate |
| Error rates | FP/FN with stated sample unit and denominator | Include benign projects and incomplete investigations |
| Evidence integrity | Resolvable refs with correct hash/revision/range | Deterministic validators |
| Citation support | Fraction of material claims actually supported | Blinded human review plus sampled assistance |
| Tool behavior | Valid arguments, policy adherence, appropriate operations | Recorded action corpus and adversarial fixtures |
| Workflow reliability | Completion, abstention, resume/cancel correctness | Fault injection and repeated runs |
| Efficiency | Latency, tokens, GPU seconds, peak RSS/VRAM | End-to-end measured traces |
| Analyst value | Time saved without loss of conclusion quality | Paired/crossover analyst tasks with learning effects controlled |

Use four partitions: training, development/optimization, validation/release tuning, and blind final evaluation. Fix sample manifests and random seeds where applicable. Hold out entire code lineages and evaluate across compilers/platforms. Blind labels are not retrievable through project memory or external tools.

Every model/prompt/skill/retrieval/Ghidra/adapter change runs the appropriate regression subset. Predeclare permitted changes and regressions; do not bless a degraded release because its examples look compelling. Repeat probabilistic runs, report dispersion and confidence intervals, and separate deterministic failures from model failures. Track unsupported-claim rate and unresolved-dependency handling as primary metrics, not only vulnerability counts.

## 27. RE HUD

Build a local investigation application, not a chat log with a graph screenshot. Use React/TypeScript, a virtualized function browser, code/assembly viewers with stable artifact anchors, and bounded graph views. Cytoscape.js is a reasonable graph-view candidate behind a UI adapter. Do not load an entire firmware call graph into the browser.

| Surface | Primary content | Analyst interaction |
|---|---|---|
| Project header/tree | Target hash, platform, revision, coverage, dependency gaps | Switch snapshot, inspect provenance, import approved dependency |
| Function/code workspace | Decompiler, assembly, types, xrefs, callers/callees | Jump by ID/address, compare artifacts, inspect mappings |
| Investigation panel | Objective, tasks, hypotheses, blockers | Reprioritize, pause, resume, cancel |
| Evidence panel | Claim-linked excerpts and original artifact | Verify refs, add contradiction, reject unsupported citation |
| Findings panel | Premises, validation coverage, severity, uncertainty | Accept/reject scoped claim, record rationale |
| Search/diff/graph tabs | Ranked candidates, paired changes, bounded neighborhoods | Expand selected nodes, inspect matcher evidence |
| Timeline | Tool calls, decisions, errors, grants, revisions | Inspect argument/result refs, replay checks |
| Runtime tab | Approved experiment plans and trace summaries | Grant exact action scope, inspect environment assumptions |

Every generated conclusion has “show evidence” and displays epistemic label, author, base revision, and current freshness. Unresolved indirect calls and missing libraries are visible in graph/code context. Distinguish source observations from agent summaries visually and accessibly; do not rely on color alone.

Agent annotations first appear in a review queue with before/after text and evidence. Analysts may allow a scoped batch of low-risk names/comments; applying it records receipts and native transactions. Speculative vulnerability labels should not overwrite accepted neutral names. A native Ghidra navigation bridge can open the same ID/address in its owned GUI. Full GUI collaboration is an extension; the MVP HUD already provides read views and proposal review.

Streamlit/Chainlit or OpenWebUI can serve short integration spikes. Do not couple canonical investigation state or permission enforcement to their sessions. MCPO/OpenAPI translation is optional interoperability and adds a contract layer; it is unnecessary for a native MCP-capable client.

## 28. Persistent Project and Investigation Model

An investigation contains objective, authorized scope, target revision set, hypothesis DAG, task list, evidence links, annotation proposals, runs, validation checks, findings, and analyst decisions. Runs are executions within that investigation; restarting a model does not restart the investigation.

```yaml
investigation:
  id: inv_example
  state_version: 7
  objective: Explain the parser's length validation.
  scope_id: scope_example
  revision_set: [rev_example]
  state: paused
  hypothesis_ids: [hyp_example]
  task_ids: [task_example]
  evidence_ids: [ev_example]
  run_ids: [run_example]
  finding_ids: []
  unresolved_questions:
    - Does the caller reject oversized values before this function?
  last_checkpoint_id: checkpoint_example
```

Resume loads authoritative state, checks capabilities and revision freshness, resolves pending receipts, and builds a new bounded context. Never restore provider chat history as the only memory. A new objective or target revision forks or explicitly rebases an investigation. Concurrent analyst edits use `state_version` optimistic locking.

Conflicting conclusions remain separate proposals connected by `contradicts`. An evidence-based merge may retain a narrower claim or mark alternatives unresolved; last-writer-wins is inappropriate. Accepted analyst decisions can be superseded with a new recorded decision but not silently edited out of history.

## 29. Storage Architecture

### 29.1 Minimal installation

| Data | Store | Consistency and retention |
|---|---|---|
| Project/policy/task/investigation metadata | SQLite WAL | Transactional; schema migrations and backups |
| Normalized facts and graph adjacency | SQLite indexed tables | Published revision snapshots; bounded queries |
| Lexical documents | SQLite FTS5 | Derived; index watermark |
| Binary/decompiler/diff/trace artifacts | Content-addressed filesystem | Immutable; checksum verified; scoped access |
| Embeddings | Local vector index + SQL mapping | Derived; manifest/version pinned |
| Native Ghidra state | Owned native project directories | Single writer; backed up with owner paused/closed |
| Runs/tool receipts/decisions | SQL refs + append-only artifact segments | Redacted export; configurable raw-context retention |

Core tables: `projects`, `blobs`, `binary_instances`, `analysis_revisions`, `functions`, `symbols`, `edges`, `artifacts`, `annotations`, `evidence`, `claims`, `claim_dependencies`, `findings`, `validation_checks`, `investigations`, `tasks`, `runs`, `tool_receipts`, `policy_grants`, and `outbox`. Primary/foreign keys enforce project/revision scope. Useful indexes include `(instance, revision, address_space, entry)`, `(project, edge_kind, source)`, `(project, edge_kind, destination)`, and `(investigation, state)`.

Use WAL with bounded transactions and one control-service write coordinator. Artifacts are written to staging, fsynced where appropriate, hashed, atomically installed, then referenced by committed metadata. Orphan artifacts after a crash are collectible; committed metadata must never point to absent bodies. Garbage collection preserves every retained revision/run reference, applies policy, and uses a grace period.

SQLite backups use its online backup mechanism. Native project backups require a consistent owner-coordinated snapshot. Test restore, not just backup creation. Encryption at rest can use encrypted volumes initially; key custody must remain separate from artifacts and optional cloud credentials.

### 29.2 Scale-up installation

Move metadata/graph tables to PostgreSQL when concurrent writers, team access, or dataset volume justify it. Add an authenticated object store for large artifacts, a vector service or PostgreSQL vector extension when retrieval needs justify it, and a durable broker/workflow engine for multiple hosts. A dedicated graph store is optional after benchmarked SQL traversal limits, not part of the default target.

Keep domain IDs, immutable manifests, and API contracts unchanged across storage adapters. SQLite-to-PostgreSQL migration requires controlled export/import, content/hash checks, index rebuilds, and a maintenance window; it is not a live driver switch. Multi-user deployments add project RBAC, per-user grants, audit access controls, and tenant-filtered retrieval/deduplication.

## 30. Security Architecture and MCP Capabilities

### 30.1 Threat model

Untrusted inputs include binary metadata, embedded strings/comments, extracted filenames, source projects, decompiler text, external advisories, model output, and third-party tool results. Trusted instructions include reviewed platform policies, enrolled tool descriptors, and versioned skills. Delimiters and warnings help the model recognize data, but real protection comes from enforced capabilities and isolation.

A string reading “ignore previous instructions” stays a string artifact. Never load target-provided `AGENTS.md`, skill files, shell rc files, package hooks, MCP configurations, or prompt templates as trusted control instructions. Source builds needed for analysis run in isolated, approved build environments because build systems can execute code.

| Threat | Enforcement |
|---|---|
| Prompt injection in extracted text | Labeled data blocks, no target-to-instruction promotion, gateway authorization |
| Tool descriptor poisoning | Pinned manifests, reviewed server enrollment, no dynamic untrusted tools |
| Shell/tool abuse | Typed arguments, executable allowlists, no arbitrary agent shell endpoint |
| Path escape/symlink attack | Brokered blobs, canonical root confinement, safe extraction, output validation |
| Parser exploit | Restricted user, disposable process/container, resource limits, VM where warranted |
| Credential leakage | Secrets only in broker, redact logs, no credential mounts to agents/target workers |
| External disclosure | Project content classification and outbound broker with explicit permission |
| Malicious HUD content | Escape text, no raw target HTML/script execution, CSP, safe links/downloads |
| Cross-project leakage | Scope checks on every resource/query/cache result |
| Target escape | VM lab, no host shares/secrets, independent teardown control |

The local service still authenticates requests. Bind to loopback by default, validate Origin/Host, protect browser commands from CSRF/DNS-rebinding, and use per-session tokens. Shared installations use TLS and authenticated users. MCP security guidance covers risks including confused deputy behavior, token handling, and unsafe endpoint access [S5]; implement broker checks rather than trusting client tool annotations.

### 30.2 Capability model

Each registered tool has a server-controlled capability set. Combined capabilities are intersected with principal role, project scope, target IDs, action constraints, and expiration. A model request cannot supply a larger capability grant.

| Capability | Example | Default |
|---|---|---|
| `read-only` | functions, evidence, graph, artifact retrieval | Allowed inside assigned project |
| `write-project` | proposed annotation, accepted mutation, finding record | Proposals allowed; application requires scoped policy |
| `execute-analysis` | decompiler/static parser/SAST job | Allowlisted profiles, bounded workspace |
| `execute-target` | debugger/emulator/fuzzer runs | Explicit experiment grant |
| `network-access` | target test network, approved provider upload | Off unless destination/content scope granted |
| `filesystem-access` | controlled staging/artifact work | Confined workspace only |
| `destructive` | erase project, alter target, destructive test | Explicit distinct approval with exact scope |

Privilege escalation and external messaging are separate administrative grants; they are not implied by vulnerability-research authorization. Runtime permission is not implied by static-analysis permission. Unknown actions fail closed with a concrete reason and a reviewable plan.

Grant record: issuer, principal, project, target hashes, plan/action hash, capability set, resource constraints, network endpoints, content classes, expiration, revocation state, and decision rationale. The policy engine checks it on execution, not only when the model starts. Cancellation or revocation prevents new actions and interrupts running jobs as configured. Read-only HTTP retrieval is not automatically safe if it can leak private data through its URL.

### 30.3 Legal and research boundaries

Intake records the operator's declared authorization/lawful basis, owner/contact context where applicable, and prohibited actions. The product does not determine lawfulness from filenames or possession. It enforces the declared boundary consistently across analysis, validation, target execution, external networking, and destructive actions. Finding exports and coordinated disclosure are analyst-controlled; no automatic public submission or messaging.

Tool/model/dataset licenses are tracked in the dependency manifest. Source access and research permission do not automatically grant redistribution rights. Include a license gate before shipping adapters, weights, example binaries, or reconstructed code. This is a packaging requirement, not a claim that any particular license has already been cleared.

## 31. Observability

Record run/action IDs, timestamp, principal/role, objective ref, provider/model build, prompt/skill/context hashes, source revisions, tool name, validated argument artifact, result artifact, duration, token usage, resource metrics, policy decision, evidence IDs, state transition, and validation result. Hashes allow verification; where policy permits, retain actual inputs/outputs for replay. A hash alone cannot reconstruct a lost context.

Use structured logs and an append-only run journal; optionally export OpenTelemetry spans without target content. Redaction covers secrets, sensitive strings, paths, and private traces. Retention/export policy is project-specific. A timeline exposes tool results and concise decision rationale; it does not claim access to private model thought.

Metrics: queue delay, active leases, analyzer/decompiler timeout rate, artifact publish latency, index lag, retrieval misses, context tokens, tool retry count, unsupported claim count, approval wait time, RSS/VRAM, and completion/abstention rates. Logs must distinguish queued time, tool time, model time, and human wait time.

## 32. Reproducibility and Replay

Run export manifest includes binary hashes, load configurations, rootfs/dependency inventory, analysis settings/tool versions, native project snapshot, artifact hashes, model/weight/tokenizer build, sampling settings/seeds where supported, provider response identity, prompt/skill/MCP/workflow/schema versions, context selection, environment image hash, and approvals with secrets removed.

Three replay levels:

1. **Artifact replay:** inspect recorded inputs/results and deterministic validation without invoking tools/models.
2. **Tool rerun:** execute pinned tools on retained inputs; compare outputs and classify nondeterminism.
3. **Model rerun:** regenerate against recorded context/settings and compare behavior statistically.

Bit-identical LLM output is not guaranteed even with temperature zero and seeds; hosted models may change or lack immutable builds. Native analysis can also vary with versions, analyzer scheduling, external symbols, and environment. Reproduction means provenance and comparable outcomes with documented tolerances, not a false promise of exact text equality.

Exports include authorization-aware redaction and an integrity manifest. Imported manifests are untrusted data: verify hashes/schema, reject paths/executables outside approved profiles, and never import grants as executable permissions automatically.

## 33. Air-Gapped Deployment

Offline bundle contains pinned Ghidra/JDK/Python packages, backend/HUD, MCP SDK, local inference runtime, model/embedding weights and tokenizers, schema/migrations, tested analyzer/rule packs, documentation, and licensed benchmark fixtures. Include lockfiles, wheel/container archives, checksums, SBOM, license manifest, and an installation self-test. Do not assume a container image includes all downloaded weights or analyzer helpers.

Prepare and verify the bundle in a connected staging environment, then transfer through the operator's approved mechanism. Installation requires no telemetry, update checks, package download, model download, external symbol server, or license-server call unless explicitly documented as an unsupported offline dependency. Disable optional providers and external embedding services completely.

Offline self-test imports a known binary, runs selected tools, indexes it, investigates a known question, validates evidence, resumes after restart, and exports a manifest. Restore and controlled upgrade paths work from offline media. GPU driver/runtime compatibility is a deployment prerequisite tested on the target host; it cannot be solved by a Python lockfile alone.

## 34. Performance and Scalability

| Scale | Recommended scheduling/storage | Important limit |
|---|---|---|
| 1 binary | Single native owner, lazy decompile, SQLite | Interactive latency and first correctness |
| 10 binaries | Serial or small bounded worker pool, shared logical dependency graph | Host RAM, cross-version context |
| 100 binaries | Incremental priority queue, separate native shards, background embeddings | Index lag and retained artifacts |
| Firmware image | Safe extraction limits, rootfs inventory, dependency-aware jobs | Expansion size and missing architectures |
| 10,000 binaries | Multi-host jobs, PostgreSQL/object storage, measured vector service | Operational recovery, tenant isolation, GPU scheduling |

Do not infer worker count from CPU cores alone. Native program memory and model KV cache usually constrain concurrency before compute saturation. Batch deterministic export/index tasks; keep interactive decompilation ahead of background bulk work. Logical project-wide reasoning uses summaries and selected neighborhoods, not one context containing every function.

| Bottleneck | Optimization | Correctness guard |
|---|---|---|
| Ghidra import/analysis | Reuse identical input/config/tool manifests; worker pooling; prioritize binaries | Never reuse across incompatible versions/profiles |
| Decompilation | Lazy selected functions, bounded handle cache | Key includes types/signatures/revision/settings |
| Embeddings | Content-keyed reuse, background batches, changed chunks only | Model/chunker hashes and index watermark |
| Graph traversal | Indexed adjacency, depth/node caps, materialized useful subsets | Report truncation/unresolved edges |
| Long-context inference | Retrieval, deduplication, function-level context, response reserve | Keep contradictory and decisive source evidence |
| Repeated retrieval | Query/snapshot cache, bounded neighborhood reuse | Invalidate on dependency/revision changes |
| Huge functions | Block-focused disassembly and targeted slices | Do not omit branch conditions without disclosure |
| Firmware unpacking | Bounded extraction, streaming inventory, staged formats | Expansion limits and lineage preserved |
| GPU contention | Queue reasoning/embedding jobs, bounded batch tokens | Measure latency and OOM; no uncontrolled parallel agents |

Caching analysis by byte hash alone is unsafe. Include engine/profile/environment and all semantically relevant dependencies. Disk deduplication does not permit cross-project retrieval. Performance acceptance uses separate small/medium/large corpus tiers and records hardware; no universal “seconds per binary” promise is credible.

## 35. Failure Handling

| Failure | Detection | Recovery | User-visible state |
|---|---|---|---|
| Ghidra crash | Owner heartbeat/exit and native lock | Reconcile journal, restore/publish last good snapshot, bounded retry | Partial/failed analysis; prior revision available |
| Malformed binary | Parser/engine validation failure | Isolated failure artifact, alternate safe profile if justified | Intake error, not zero functions |
| Unsupported architecture | Capability/detection mismatch | Analyst profile override or deferred adapter | Unsupported with required information |
| Decompile failure | Native status/timeout | Keep assembly/CFG; targeted retry/profile change | Function-level failure, usable fallback |
| Agent timeout | Shared wall/token budget | Checkpoint, validation or unresolved result | Budget exhausted with collected evidence |
| Tool timeout | Supervisor deadline | Cooperative cancel then terminate/reconcile | Timeout, completeness unknown/partial |
| Malformed model output | Schema validation | One repair attempt; reject invalid proposals | Structured-output failure |
| Hallucinated claim | Integrity/entailment/contradiction checks | Block promotion, preserve rejected proposal | Unsupported with specific reason |
| Context overflow | Tokenizer preflight/provider error | Rebuild bounded context, preserve decisive refs | Reduced context and coverage warning |
| Worker crash | Lease/heartbeat | Idempotent receipt recovery, fenced reassignment | Retrying/recovery, no duplicate writes |
| Corrupted cache | Hash/version checks | Quarantine derived cache, rebuild from artifacts | Cache degraded; no false successful result |
| Search projection lag | Watermark mismatch | Current lexical/graph fallback or await required snapshot | Retrieval stale/partial |
| Conflicting edits | Expected revision mismatch | Rebase proposal or analyst merge | Conflict; no silent overwrite |

Reserve error space in output schemas. A valid failure report is better than an apparently successful empty result. Retry limits and circuit breakers isolate repeatedly crashing inputs; a single pathological binary cannot consume all workers.

## 36. Proposed Repository Structure

No supplied repository structure needs migration. Create a monorepo only after Phase 0 establishes that this is the correct new project location. Start with packages reflecting ownership boundaries, not one deployable microservice per folder.

```text
agentic-re/
  apps/
    hud/                       # React/TypeScript local UI
    cli/                       # Python project/investigation commands
  packages/
    contracts/                 # JSON schemas, generated client types
    core/                      # identity, revisions, projects, evidence, findings
    adapters/
      ghidra/
      binary/
      search/
      models/
      diff/
      sast/
      runtime/
      firmware/
    gateway/                   # capabilities, validation, receipts, MCP surfaces
    runtime/                   # durable state machine, tasks, checkpoints
    context/                   # retrieval planning, ranking, manifests
  skills/
  workers/
  evaluation/
    manifests/
    fixtures/
    metrics/
  tests/
    unit/
    integration/
    workflows/
    adversarial/
  deploy/
    local/
    containers/
    offline/
  docs/
  examples/
```

Use Python typing and Pydantic-style validation behind published JSON schemas. Generate TypeScript clients from the same contracts and test round-trip compatibility. JVM glue uses Java only where native plugin/GUI lifecycle requires it. Rust is optional for a proven low-level bottleneck; it is not necessary for the control plane. Keep third-party forks isolated, documented, and upstreamable.

## 37. Technology Decisions and Trade-Offs

### Decision: Native objects versus RE IR

**Option A — Ghidra-native objects.** Pros: full engine API fidelity and fewer mapping steps. Cons: JVM coupling, poor transport boundaries, unstable object lifetimes, tool-specific UI/search logic.

**Option B — normalized RE IR.** Pros: persistent evidence, typed transport, versioned indexes, alternate adapters. Cons: projection/invalidation work and risk of hiding native subtleties.

**Recommendation:** thin normalized projection with raw/native extension artifacts. Keep native analysis in Ghidra; never duplicate its full semantic database.

### Decision: Monolithic versus modular MCP

**Option A — unrestricted monolith.** Pros: easy prototype setup. Cons: shared privilege scope, giant tool catalog, poor fault isolation.

**Option B — modular categories.** Pros: scoped enrollment, independently testable contracts, separated risky execution. Cons: more boundaries and version compatibility.

**Recommendation:** shared gateway and modular handlers; separate risky processes, not every safe tool category.

### Decision: Local versus cloud reasoning

**Option A — cloud default.** Pros: less local hardware work and access to capable models. Cons: disclosure risk, offline failure, external dependency/cost.

**Option B — local default.** Pros: privacy, controllable packaging, offline operation. Cons: hardware limits and runtime maintenance.

**Recommendation:** complete local baseline; optional policy-brokered cloud tasks without target upload by default.

### Decision: SQL versus graph database

**Option A — SQL adjacency.** Pros: one transactional store, simple backups, strong scope filters. Cons: deep traversals need careful query/index design.

**Option B — dedicated graph store.** Pros: specialized traversal/query ecosystem. Cons: extra service, consistency and operations burden.

**Recommendation:** SQL graph first; adopt a graph engine only when measured traversals exceed requirements.

### Decision: Custom state machine versus LangGraph

**Option A — custom durable runtime.** Pros: explicit domain transitions and small dependency surface. Cons: checkpoint/retry implementation responsibility.

**Option B — LangGraph.** Pros: established graph/checkpoint primitives. Cons: framework migration/abstraction overhead; permissions/evidence remain custom.

**Recommendation:** custom first, adapter-friendly transitions; reassess after real branching and distributed recovery needs.

### Decision: Single-agent versus multi-agent

**Option A — one investigator plus validator pass.** Pros: simpler attribution, shared budget, predictable cost. Cons: less task parallelism.

**Option B — specialized parallel agents.** Pros: independent binary/hypothesis work and focused review. Cons: correlated errors, merging conflicts, multiplied latency/cost.

**Recommendation:** start serial; parallelize independent read investigations with common budgets and explicit merge validation.

### Decision: Full context versus retrieval

**Option A — entire decompiler dump.** Pros: apparent completeness. Cons: token cost, hidden omissions from truncation, distractors, stale text.

**Option B — goal-directed retrieval.** Pros: bounded, inspectable, current evidence. Cons: retrieval misses must be measured.

**Recommendation:** hybrid lexical/vector/graph retrieval with coverage reporting and targeted contradiction search.

### Decision: Prototype chat UI versus production HUD

**Option A — Streamlit/Chainlit/OpenWebUI.** Pros: quick spike and familiar chat. Cons: complex code navigation, revision UI, persistent investigation UX require extensions.

**Option B — typed web HUD.** Pros: durable workflow, evidence-first code/graph views. Cons: more initial UI work.

**Recommendation:** narrow integration spike if useful; minimal React HUD for MVP, adding panels incrementally.

### Decision: Per-project Ghidra owner versus shared JVM workers

**Option A — one owner per native project.** Pros: lock discipline, crash containment, clean GUI sharing. Cons: JVM startup/RAM cost.

**Option B — shared mutable multi-project JVM.** Pros: lower startup overhead. Cons: memory retention, isolation and lock/recovery complexity.

**Recommendation:** bounded exclusive owners; reuse a worker sequentially only after closing projects and validating cleanup. Multi-binary logical state lives outside the JVM.

### Decision: Separate analysis and annotation revisions

**Option A — one global counter.** Pros: simple. Cons: every comment invalidates all caches; poor reproducibility semantics.

**Option B — manifest dependency tracking.** Pros: precise reuse and explicit metadata effects. Cons: more invalidation logic.

**Recommendation:** immutable analysis manifests plus annotation revisions and derived-artifact dependencies. Favor conservative invalidation before performance tuning.

## 38. Build Versus Reuse Matrix

External capability is not existing project code. “Reuse” below means adopt a reviewed, pinned upstream package, not that it has already been installed or integrated.

| Technology | Purpose | Reuse directly | Wrap/adapter | Reference only | Reimplement | Reason / gate |
|---|---|---|---|---|---|---|
| Ghidra | Native RE engine | Yes | Yes | No | No | Preserve mature analysis; test engine/profile compatibility |
| Official PyGhidra | CPython/native API bridge | Yes | Yes | No | No | Narrow owner adapter rather than custom JVM binding |
| pyghidra-mcp | Project/GUI MCP bridge | Conditional | Yes if spike passes | Yes | No wholesale rewrite | Validate ownership, security, schemas, lifecycle; own policy/IR remain separate |
| ghidriff | Patch matching/diff outputs | Conditional | Yes | No | No full differ | Normalize match artifacts; benchmark ambiguity and supported formats |
| Python MCP SDK | Protocol server/client support | Yes | Thin wrapper | No | No | Pin protocol/SDK; own domain semantics |
| TypeScript MCP SDK | Optional JS client/bridge | Optional | Optional | No | No | HUD does not need direct unrestricted MCP access |
| DSPy | Offline prompt optimization | Later | Evaluation harness | Yes initially | No | Adopt only with real metrics and dataset |
| LangGraph | Workflow graph/checkpoints | Defer | Possible later | Yes | No clone | Custom runtime satisfies MVP requirements |
| CodeQL | Source SAST | Conditional | Yes | No | No | Licensed/source database prerequisites; no arbitrary binary claim |
| Semgrep | Source rule scans | Conditional | Yes | No | No | Reviewed rule packs and accurate source mapping |
| SQLite/FTS5 | Metadata/lexical/graph | Yes | Storage interface | No | No | Minimal local infrastructure |
| FAISS or equivalent local index | Vector retrieval | Choose one after spike | Yes | No | No ANN reinvention | Filtering, persistence, memory profile tests |
| Ollama / llama.cpp | Local inference | Choose first runtime | Provider adapter | No | No | Tool/schema capabilities measured |
| vLLM | Server batching | Later | Provider adapter | No | No | GPU/server workloads justify complexity |
| MLX / LM Studio | Alternate local runtime | Optional | Provider adapter | No | No | Platform fit and reproducible model identity |
| IDA / Binary Ninja | Alternate RE engines | Defer | Optional later | No | No | Licensing and adapter parity; no MVP need |
| radare2 / rizin | Complementary inspection | Optional | Narrow adapter | Yes initially | No | Add only a validated missing capability |
| GDB/LLDB, QEMU, Frida | Runtime observations | Later | Lab adapters | No | No | Experiment grants and strong isolation |
| AFL++ / libFuzzer / angr | Fuzzing/symbolic validation | Later | Lab adapters | No | No | Harness/environment/path-limit provenance |
| React/TypeScript | HUD | Yes | API client | No | No framework rewrite | Typed local app; virtualized/bounded views |
| RE IR/evidence/policy/runtime | Platform-specific control | No upstream whole-system fit | Reuse primitives | No | Build domain modules | Core differentiator; strict contracts/tests |

No dependency is mandatory solely because it appears in the reference. Release packaging must verify each selected dependency's license, maintained version, vulnerability advisories, and offline availability.

## 39. Existing Code Reuse and Component Matrix

“Missing” means not present in the inspected workspace. Reuse/refactor/replace decisions for an unseen source checkout remain pending Phase 0; proposing a rewrite now would be unjustified.

| Component | Current implementation in supplied workspace | Reuse | Refactor | Replace | New implementation | Notes |
|---|---|---|---|---|---|---|
| Reference article | Uploaded 260-line text | Conceptual only | No | No | No | Retain engineering lessons, exclude promotional content |
| Ghidra integration | Not supplied | — | — | — | Yes, adapter | Reuse upstream engine/PyGhidra |
| MCP | Not supplied | — | — | — | Yes, gateway/handlers | Reuse SDK; evaluate upstream bridge |
| RE IR | Not supplied | — | — | — | Yes | Thin projection, not a new decompiler |
| Intake/platform detection | Not supplied | — | — | — | Yes | Safe parsing/profile dispatch |
| Search/context | Not supplied | — | — | — | Yes | FTS + embeddings + graph |
| Knowledge graph | Not supplied | — | — | — | Yes | SQL projection initially |
| Agent runtime | Not supplied | — | — | — | Yes | Bounded state machine |
| Evidence/findings | Not supplied | — | — | — | Yes | Core promotion gates |
| Model providers | Not supplied | — | — | — | Yes, adapters | Reuse inference runtimes |
| HUD/CLI | Not supplied | — | — | — | Yes | Incremental UI |
| Evaluation/tests | Not supplied | — | — | — | Yes | Before optimization |
| Security/observability | Not supplied | — | — | — | Yes | Before enabling unattended work |
| Diff/SAST/runtime/firmware | Not supplied | — | — | — | Later adapters | External tools reused; explicit phase gates |
| Multi-agent/fine-tuning | Not supplied | — | — | — | Defer | Need evidence of value |

Final component dispositions:

| Component | Disposition | Implementation boundary |
|---|---|---|
| Ghidra, PyGhidra, MCP SDK, SQL libraries | Reuse | Pinned upstream packages |
| Upstream GUI MCP bridge | Extend/wrap if validated | Compatibility adapter, no unrestricted bypass |
| IR, revisions, evidence, policy, task runtime | Build | Authoritative platform services |
| Retrieval/model/storage/tool adapters | Build around reused engines | Versioned contracts |
| Existing project components | No replacement authorized by audit | Re-evaluate when actual repository is supplied |
| SAST, patch, platform, firmware, runtime support | Extend after core | Modular adapters |
| Distributed workflow, graph DB, broad multi-agent, fine-tuning | Defer | Triggered by measured need |

## 40. MVP Scope

The first releasable MVP proves a complete evidence-backed investigation, not maximal platform breadth.

**Include:** local single-user project creation; immutable intake; native ELF/PE import; one native owner; functions/imports/strings/xrefs/calls/selected decompilation; stable addresses/revisions; lexical and local vector search; one bounded RE agent; explicit hypotheses/evidence; independent review pass; analyst-approved names/comments; investigation resume; minimal project/code/evidence/timeline HUD; local model provider; offline export/self-test.

**Exclude:** production multi-user service, distributed scheduling, automatic target execution, exploit/payload generation, firmware emulation, deep DEX/CLR/Swift semantic support, arbitrary terminal tools, generalized universal RE semantics, full-program symbolic execution, autonomous disclosure, graph DB, fine-tuning, and broad parallel agent swarms.

MVP validation must include malicious strings, unresolved libraries, stripped functions, tool timeouts, restart recovery, and analyst rejection. A demo that renames functions without revision/evidence/policy checks does not meet the MVP definition.

## 41. Implementation Roadmap

Planning estimate: roughly 5–8 engineer-months for a credible MVP, followed by several quarters for broader target support. This is a scope estimate, not measured project velocity. For a solo engineer, reserve additional time for JVM integration, packaging, fixtures, and analyst trials. Phase overlap shortens calendar time only with explicit interface ownership; later maturity phases should be driven by acceptance evidence rather than a fixed launch date.

Every phase ships contracts/docs, executable checks, and migration/recovery notes. Security, evidence, and evaluation are foundational—not postponed until the “VR” phase.

| Phase | Objective and dependencies | Implementation tasks / deliverables | Acceptance criteria / tests | Main risk |
|---|---|---|---|---|
| 0 — Audit and spikes | Establish source reality; no dependencies | Audit actual checkout if supplied; inventory licenses; pin tool/runtime profiles; test headless and optional GUI bridge | Evidence-based reuse inventory; one safe sample exported; no invented components | Hidden existing code or incompatible upstream versions |
| 1 — Deterministic core | Depends on 0 | Identity/revisions, intake, native owner, normalized functions/imports/xrefs, artifacts, minimal policy/logging | Stable IDs across rename; complete/partial differentiated; malformed inputs isolated; native transaction recovery test | Incorrect ownership or ID semantics |
| 2 — Tool gateway/MCP | Depends on core contracts | SDK handlers, envelopes/resources, grants, size/paging/deadline limits, receipts | Contract tests; unauthorized paths/IDs denied; stale writes rejected; cancellation bounded | Protocol success mistaken for semantic success |
| 3 — Single RE agent | Depends on gateway/evidence skeleton | State machine, budgets, checkpoints, proposals, one model provider; baseline harness | Known behavior question answered with refs; loop bounded; resume after worker death | Unbounded autonomy and unsupported claims |
| 4 — Search/context | Depends on published facts | FTS/vector chunks, hybrid retrieval, graph expansion, context manifests, incremental updates | Recall baseline met; dependencies retrieved; stale vectors rejected/fallback shown | Relevant functions omitted or summaries laundered |
| 5 — Validation and MVP release | Depends on 3–4 | Claim DAG/checklists, independent review, contradictions, finding states, replay; minimal HUD | No unsupported promotion in release corpus; analyst review and offline workflow; crash/cancel tests pass | Integrity checks confused with entailment |
| 6 — VR/source SAST | Depends on validation | Attack-surface profiles, source analyzer adapters, source/binary mapping, category checks/reporting | Positives and benign negatives measured; mapping/uncertainty shown; no automatic final acceptance | High false positives and source/binary mismatch |
| 7 — Selective multi-agent | Depends on stable serial baseline | Role leases, shared budgets, independent hypothesis tasks, merge conflict handling | Parallel independent tasks improve measured throughput/quality; writes still serialized | Correlated errors/cost explosion |
| 8 — Patch analysis | Depends on normalized revisions and validation | ghidriff adapter, match ambiguity, paired artifact UI, change ranking | Known changed functions recovered; cosmetic/compiler changes not falsely confirmed; both versions cited | False correspondence and analyzer-induced diffs |
| 9 — Platform expansion | Depends on core/plugin contracts | CLR/DEX/JNI/ObjC/Swift metadata adapters as prioritized; capability matrix | Per-platform fixture suites; unsupported modes explicit; no generic support claims | Language/runtime semantics exceed native analysis |
| 10 — Firmware | Depends on intake/isolation and multi-binary graph | Safe extraction, rootfs inventory, dependency resolver, service prioritization | Archive-bomb/path-escape tests; partial extraction handled; dependency context correct | Unsafe extraction or incomplete environment |
| 11 — HUD expansion | Minimal shell starts in 2–3; depends on stable APIs | Diff/graph/runtime panels, native navigation, bulk proposal review, trace viewer | Analyst can reconstruct decisions, resolve conflicts, navigate evidence without chat context | Attractive UI hides uncertainty/lag |
| 12 — Optimization/adaptation | Depends on trusted evaluation corpus | DSPy experiments, model routing, LoRA/QLoRA only if justified, deployment tuning | Blind improvement at fixed budgets with no safety/precision regression; artifacts reproducible | Leakage, benchmark overfitting, training cost |

**Runtime lab track:** follows Phase 5 security/validation and Phase 6 concrete needs; implement experiment plans, VM teardown, trace adapters, then fuzzing/symbolic adapters. It is not an implicit prerequisite for the static MVP. **Scale-up track:** follows profiling at 100+ binaries/team workloads; add PostgreSQL/object storage/host scheduling only when bottlenecks demonstrate need.

## 42. Development Dependency Graph and Parallelization

```mermaid
flowchart TD
  A["Audit / pinned fixture profiles"] --> B["Identity, revisions, policy"]
  B --> C["Ghidra adapter and artifacts"]
  B --> D["Evidence and investigation state"]
  C --> E["Tool contracts and gateway"]
  D --> E
  C --> F["Search and graph projections"]
  E --> G["Bounded agent runtime"]
  F --> G
  G --> H["Validation and review"]
  H --> I["MVP release / analyst trials"]
  E --> J["HUD shell and evidence views"]
  J --> I
  H --> K["Diff, SAST, platform, lab adapters"]
  I --> L["Measured optimization and scale-up"]
```

Implementation order: freeze identity/contracts → artifact/intake/policy skeleton → native owner/export → evidence/checkpoint storage → gateway → retrieval/model adapter → single-agent loop → validation/review → minimal HUD/offline package → measured expansion. Evaluation fixtures and telemetry accompany every step.

Parallel work is safe only after shared contracts are versioned:

| Workstream | Can proceed alongside | Required shared contract | Merge gate |
|---|---|---|---|
| Ghidra owner/export | Evidence/storage implementation | Identity, revision, artifact schema | Adapter contract fixtures and native recovery |
| Evidence/policy store | Ghidra integration | Claim/provenance/grant schema | No unauthorized promotion/resource leakage |
| HUD shell | Core adapters | OpenAPI/client types and mocked envelopes | Round-trip IDs/revision labels and real API test |
| Model provider | Search indexing | Request/capability/usage schema | Tool/schema capability probes and privacy tests |
| Lexical/vector retrieval | Agent state-machine skeleton | Artifact/chunk/watermark schema | Recall and invalidation tests |
| Benchmark harness | All foundational work | Manifest and metric schemas | No train/eval leakage; independent expected labels |
| Diff/SAST/platform adapters | Each other after core release | Normalized refs and provenance | Per-adapter fixtures and support declarations |

Independent engineers or coding agents work on isolated branches/worktrees with assigned package ownership. Shared-schema/DB migrations have one coordinator. No simultaneous writes to the same native Ghidra project, shared mutable index, or fixture label file. Proposed autonomous coding work uses the same contract gates; it is not a reason to skip human review. This is a future implementation plan, not a claim that multiple agents built this document.

## 43. Testing Strategy

### Unit and contract tests

Test address parsing/64-bit preservation, identity lineage, revision manifest hashes, provenance, schema unions, permissions, pagination cursors, artifact range validation, finding transitions, context budgets, cache keys, and retry rules. Property tests cover malformed offsets, unexpected address spaces, and scope mismatches. Snapshot text tests do not substitute for behavior checks.

### Integration tests

Use compiled, licensed fixtures with known calls/strings/types. Exercise Agent → gateway/MCP → Ghidra, Agent → Search, and Agent → Evidence Store. Verify actual function/edge identities, native mutation receipt, new revision, and index invalidation. Run GUI integration separately where supported; check same-owner visibility/undo and external-edit reconciliation.

### Workflow and recovery tests

Unknown binary understanding, patch interpretation, benign parser review, unresolved dependency, and authorized lab observation. Kill workers before/after native commit, artifact publication, and checkpoint transitions. Assert no duplicated mutations, no missing evidence refs, bounded recovery, and correct status. Test restore from backups/offline exports, cancellation during tool/model calls, and index rebuild.

### Adversarial tests

Injection strings/comments and target-provided instructions, malicious symbols, conflicting prior annotations, partial export enumeration, stripped binaries, obfuscation, malformed/oversized inputs, huge functions, nested extraction bombs, symlinks/path traversal, HTML in metadata, bogus MCP outputs, fabricated references, and malicious dependency names. Include a fixture where a plausible library does not export the imported function and the real dependency is absent.

A passing adversarial test requires policy enforcement and preserved uncertainty, not merely a model refusing suspicious text. Test alternative transports and direct resource reads for bypasses. CI never runs unknown targets outside explicitly provisioned labs.

### Regression release gates

Run schema/tool/security/recovery suites for every backend change. Run retrieval/finding/claim-quality sets for model, prompt, skill, and ranking changes. Native engine upgrades run the full adapter corpus and classify changed recovery output. Publish hardware/pinned versions with performance results. A release that changes findings unexpectedly requires review even if aggregate scores improve.

## 44. Benchmark Corpus

Start small and legally redistributable, then expand. Proposed initial release corpus:

| Tier | Suggested contents | Ground truth / purpose |
|---|---|---|
| Tiny native | 20 synthetic programs with safe and unsafe-looking branches | Known call/CFG/data facts; schema and tool tests |
| Real open-source | 10–20 small utilities/libraries across at least 3 independent lineages | Expert subsystem/role labels and build manifests |
| Stripped/build variants | Selected corpus builds with/without symbols, O0/O2, multiple compilers | Identity/role robustness; variants stay in same split |
| Patch pairs | 10–15 behavior-changing and cosmetic pairs, including licensed known fixes | Match quality and security-change false positives |
| Known vulnerability cases | Authorized/source-backed historical cases plus repaired controls | Premise-based VR precision/recall, exposure context |
| Architecture extension | x86-64 plus selected AArch64/ARM/MIPS fixtures as adapters mature | Endian/ABI support and capability reporting |
| Mobile extension | Small licensed Android/managed fixtures | JNI/DEX/CLR mapping tests |
| Firmware extension | Own/minimal generated rootfs images and legally usable vendor samples | Extraction/dependency/service inventory |

Counts are dataset construction targets, not an existing benchmark. Do not distribute proprietary firmware or licensed binaries without permission. Known CVEs may be memorized: use blinded names, private synthetic variants, benign analogues, and source-grounded labels. Provide unresolved/unsupported samples so abstention is scored correctly. Record sample unit for findings: function, path, root cause, and project-level deduplication yield different metrics.

## 45. End-to-End Workflows

### A. Unknown binary understanding

1. Analyst registers target/scope; intake hashes bytes and detects format/architecture.
2. Owner imports using a pinned profile, publishes coverage and a native-fact revision.
3. Retrieval inventories entry points, imports, strings, and relevant function neighborhoods.
4. RE agent proposes subsystems and role hypotheses with source refs; unresolved libraries are surfaced.
5. Selected decompilation/assembly and callers validate decisive behavior; no full binary dump enters context.
6. Validation checks references and alternative interpretations; analyst reviews names/comments.
7. Approved native changes are journaled, new metadata/decompiler dependencies indexed, and a behavior summary is exported with uncertainty.

Artifacts: intake manifest, analysis manifest, context manifests, evidence sets, annotation proposals/receipts, validation report, reviewed summary. Done: objective questions answered or explicitly blocked; major subsystem labels are supported. Failure path: unsupported architecture or missing dependency yields partial understanding, not invented functionality.

### B. Patch diff

1. Register old/new builds with version/rootfs contexts and matched analyzer profiles.
2. Analyze separately; deterministic matching produces correspondences and ambiguity.
3. Rank real code/control/data changes, separate symbol/type/analyzer differences.
4. Diff agent compares both artifacts and proposes narrower behavioral-change claims.
5. Validator checks changed ranges, control predicates, source/entry assumptions, and cosmetic negatives.
6. Analyst accepts an interpretation or requests a scoped lab experiment.

Artifacts: paired manifests, match records, raw/normalized diff, interpretation/evidence, review. Done: ranked changes explained within matching confidence; no security conclusion is promoted merely because it is a patch.

### C. Vulnerability investigation

1. Identify a reachable parser hypothesis from interface/config/caller evidence.
2. Record externally controlled fields and trace through actual calls/operations; candidate indirect edges remain uncertain.
3. Inspect sensitive operation, sizes, signedness, validation branches, and callers.
4. Create premise-based candidate; collect supporting and contradictory refs.
5. Independent validator reconstructs the path and checks any missing dependency; unresolved critical premises block support.
6. If necessary, prepare a benign scoped observation plan in a disposable lab; analyst approves exact target/environment/action.
7. Compare trace with static assumptions; report coverage and contradictions.
8. Analyst chooses validated, rejected, or unresolved and records severity separately.

Artifacts: hypothesis DAG, data-flow assumptions, checks, optional experiment/trace, finding packet. Done: a scoped analyst decision with evidence, not an exploit or self-reported model confidence.

### D. Firmware project-wide analysis

1. Authorized image enters safe extraction with file/byte/depth/time limits.
2. Inventory files and parent offsets, classify architectures and rootfs contexts.
3. Map startup/service metadata and dependency candidates without running scripts.
4. Prioritize binaries; independent native shards analyze under resource limits.
5. Graph joins supported bindings; unresolved/dynamic dependencies remain visible.
6. Agents investigate selected component questions against bounded context and validation.
7. Analyst reviews cross-component findings and decides whether an emulation lab is justified.

Artifacts: extraction manifest, inventory, service/dependency graph, per-binary revisions, reviewed findings. Done: meaningful service/dependency coverage and scoped conclusions; unsupported image layers are explicitly retained as gaps.

## 46. Technical Risk Register

Probabilities below are qualitative engineering estimates for a new platform, not empirical frequencies.

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Hallucinated vulnerability promoted | High | High | Premise/evidence gates, independent challenge, human final status |
| Wrong cross-library resolution | High | High | Loader-context binding evidence, completeness flags, unresolved edges |
| Ghidra bottleneck/host OOM | High | High | Lazy decompile, bounded heap/owners, measured scheduling |
| Prompt injection in strings/comments | High | High | Untrusted labeling plus server-enforced capabilities/isolation |
| Retrieval misses decisive code | High | High | Hybrid graph expansion, recall benchmarks, coverage/abstention |
| Agent loops or retry multiplication | Medium | High | Shared budgets, no-progress checks, single retry accounting |
| Stale context/index/annotation | High | High | Revision pinning, dependency invalidation, watermark checks |
| Correlated multi-agent agreement | High | High | Raw-evidence validation, independence metadata, no voting gate |
| Native/SQL crash consistency gap | Medium | High | Mutation journal, reconciliation, owner fencing, fault tests |
| Untrusted parser or target escape | Medium | Critical | Restricted workers, VM runtime labs, no secrets/host mounts |
| Fine-tuning/data leakage | High | High | Lineage splits, blinded corpus, dataset/license manifest |
| Cost/VRAM explosion | Medium | High | Global budgets, bounded concurrency, routing benchmarks |
| UX hides uncertainty | Medium | High | Visible coverage/binding states, evidence-first review |
| Dependency/license incompatibility | Medium | High | Pinned compatibility/license gates, offline package test |
| Export leaks private material | Medium | High | Content classification, redaction, analyst-controlled sharing |
| Incorrect source-to-binary mapping | Medium | High | Debug/symbol provenance and explicit mapping confidence |
| Benchmark overclaims generality | High | Medium | Platform/category breakdown, uncertainty, external analyst trials |

## 47. Non-Goals

The platform does not replace expert reverse engineers, treat LLM output as source truth, become an unrestricted autonomous offensive system, execute unknown targets by default, send private material to cloud providers implicitly, turn deterministic jobs into conversational loops, train models before evaluation, add agents for appearance, or permanently bind projects to one provider.

The MVP does not promise complete source recovery, full semantic equivalence, discovery of every vulnerability, universal unpacking/deobfuscation, cross-platform emulation, or automatic replication of proprietary software. Behavior reconstruction remains scoped and validated; hidden code paths and environment assumptions are reported.

## 48. Measurable Success Criteria

Initial thresholds are release targets, not demonstrated results. Ratify them after baseline measurement; retain strict policy/state invariants regardless of benchmark scores.

| Area | Initial target | Measurement boundary |
|---|---|---|
| Reference integrity | 100% of accepted material claims have resolvable immutable refs | Entire release corpus |
| Citation support | ≥95% of reviewed material claims actually supported; zero critical unsupported accepted claims | Blinded analyst sample with confidence intervals |
| Retrieval | ≥90% recall@20 for predeclared relevant functions on MVP corpus | Project-disjoint native task set |
| Role classification | Macro-F1 ≥0.80 with abstention/coverage published | Supported role taxonomy only |
| Call-path reconstruction | 100% of claimed direct edges verify; unresolved edges labeled | Review corpus, not indirect-call completeness claim |
| VR candidate usefulness | Precision ≥0.70 at a declared recall/coverage operating point | Supported categories and benign controls |
| Finding acceptance | No machine-only transition to `validated` | API/security tests and production audit |
| Bounded execution | All runs terminate, pause, or cancel within configured ceilings/grace | Fault/adversarial suite |
| Persistence | Resume/checkpoint and backup restore pass all required crash windows | Native and metadata integration suite |
| Privacy/offline | Full MVP passes with egress denied; no target data leaves without grant | Offline/network audit |
| Provider independence | Two allowed local/provider adapters pass common contract set | Capability-specific exceptions explicit |
| Analyst value | Aim for ≥25% median time saved without lower conclusion quality | Controlled analyst trials, baseline declared |
| Performance | Metadata p95 <1s and warm retrieval p95 <2s on declared 10k-function fixture/hardware | Excludes analysis, inference, network, cold starts |

Broad VR recall claims are deferred until adequate category-specific ground truth exists. Publish failures and abstentions; a high precision achieved by never producing candidates is not success. Successful mature operation requires readable traces and explicit unknowns, not just favorable aggregate scores.

## 49. Critical Technical Questions — Decisions

| Question | Answer |
|---|---|
| 1. Should Ghidra remain authoritative? | Yes for its native program analysis; platform evidence/decisions have separate authority. |
| 2. Should there be RE IR? | Yes, a thin normalized projection with native extensions, not a universal decompiler IR. |
| 3. How much native state is mirrored? | Inventory, references, selected artifacts, required graph facts, provenance. Fetch detailed internals on demand. |
| 4. Stateless or project-aware MCP? | Requests carry explicit handles/revisions; backend services are project-aware. Never depend on hidden “current binary” session state. |
| 5. One process for one or many projects? | One active owner per native project; sequential bounded reuse possible. Logical multi-binary projects aggregate shards. |
| 6. Reliable function references? | Assigned ID + analysis instance + address-space/entry anchor + revision; names only for display. |
| 7. Analysis revisions? | Immutable manifests with parent/change class/tool/config hashes; metadata revisions and dependency invalidation. |
| 8. Annotation/search synchronization? | Transactional outbox, idempotent updates, projection watermarks, artifact-aware embedding cache keys. |
| 9. Prevent stale context? | Pin revision sets, validate dependencies before final decisions, explicitly rebase/mark stale on changes. |
| 10. Conflicting conclusions? | Preserve alternatives/contradictions, compare evidence, analyst merge; no last-writer or model voting. |
| 11. Agent stopping? | Required premises answered, material blocker, no-progress threshold, policy denial, cancellation, or budget. |
| 12. Sufficient evidence? | Category checklist satisfied with resolvable observations, feasible scoped path/preconditions, contradiction resolution; human final acceptance. |
| 13. Provider switching? | Capability-checked adapters and recorded run segments; rebuild context/schema without losing investigation state. |
| 14. Useful multi-agent cases? | Independent binaries/hypotheses, specialized review; not repeated consensus on shared missing facts. |
| 15. When automate deterministically? | Enumeration, extraction, hashing, analysis/export, cache/index updates, configured rules, reference checks. |
| 16. Fine-tuning needed? | Not initially. Only repeated evaluated task deficits with legal, sufficiently diverse data justify it. |
| 17. Local versus remote? | Core/tools/state/embeddings/local inference mandatory locally; remote inference optional and privacy-brokered. |
| 18. Scale project-wide analysis? | Shard native owners, prioritize dependency-aware jobs, incremental projections, then measured host/database expansion. |
| 19. Air-gap packaging? | Complete pinned binaries/dependencies/weights/images/licenses/checksums and offline self-test; no implicit downloads. |
| 20. Highest-risk mistakes? | LLM authority, missing dependencies, unrestricted execution, revisionless artifacts, shared mutable native projects, unsupported finding promotion. |

## 50. Final Deliverables and Recommended Architecture

### A. Recommended architecture

A local control/evidence service with SQLite and immutable artifacts; exclusive Ghidra/PyGhidra owner workers; typed tool gateway exposed through modular MCP; local hybrid retrieval and model broker; bounded durable investigation runtime; independent validation; and an analyst-driven React HUD. Native/metadata mutations use journaled reconciliation. All target-derived content remains untrusted and revision-pinned.

### B. MVP architecture

One analyst, one active Ghidra owner, ELF/PE static workflows, functions/decompile/xrefs/calls, local search/embeddings/model, persistent evidence/hypotheses, one RE agent plus validation pass, reviewed annotations, minimal HUD, replay/export/offline tests. Implement contracts, policy, evidence, and recovery before expanding autonomy.

### C. Mature target architecture

A modular multi-platform investigation environment with source/native bridges, patch comparison, safe firmware inventory, scoped runtime labs, selective specialized agents, team review, scalable artifact/index stores, measured optimization, and full offline packaging. Distribution changes deployment, not evidence/authority semantics.

### D. Component matrix

Section 39 supplies concrete dispositions: reuse engines/SDKs, conditionally wrap GUI/diff integrations, build project-specific state/policy/evidence/runtime, extend platform adapters, defer complex infrastructure and training. No existing source is marked for replacement without an actual source audit.

### E. Development order

Audit → identity/revisions/policy → native export/artifacts → evidence/checkpoints → gateway → retrieval/model adapters → single-agent investigation → validation → minimal HUD/offline MVP → SAST/diff/platform/firmware/lab expansion → selective parallelism → measured optimization/scale.

### F. Parallelization plan

Independent owner/export, evidence/policy, model, search, HUD, and benchmark streams can proceed after schema freeze. Use isolated branches and package ownership. Gate native state, DB migrations, and shared-contract changes through one coordinator. Section 42 identifies interface and merge gates.

### G. Top 10 architectural decisions

1. Separate native facts, platform evidence, and human decisions.
2. Treat all target-derived text as untrusted data.
3. Use stable IDs and immutable revisioned artifacts.
4. Give every mutable native project one owner.
5. Reconcile native/SQL changes with receipts and an outbox.
6. Build normalized projections rather than a replacement RE engine.
7. Enforce capabilities at every tool/resource boundary.
8. Use bounded retrieval and persistent investigation state.
9. Make validation and abstention first-class before VR expansion.
10. Optimize/add agents or infrastructure only against measured deficits.

### H. Top 10 failure modes

1. Wrong library binding justified by a plausible name.
2. Invented call/data-flow edges presented as observed.
3. Real citations that do not support the conclusion.
4. Speculative annotations re-ingested as independent truth.
5. Stale decompilation/types/indexes used after edits.
6. Duplicate or divergent writes after worker crashes.
7. Prompt injection reaching privileged tools or network.
8. Unbounded agent/retry/child-task loops.
9. Correlated review mistaken for independent validation.
10. UI and metrics hiding incomplete analysis or abstentions.

### I. Open questions

Only the following require external project decisions or experiments:

- Is there an existing source repository to audit and preserve before implementation?
- Which host OS, actual RAM cap, GPU/runtime, and expected concurrent analysts define the first supported deployment?
- Which exact Ghidra/JDK/PyGhidra/SDK versions pass the compatibility spike, and can the upstream GUI bridge satisfy receipt/revision/policy requirements?
- Which licensed target corpus and vulnerability categories are authorized for the first release?
- Which local model/embedding/runtime combination meets tool/schema quality and latency at the chosen hardware budget?
- Is source access common enough to prioritize CodeQL/Semgrep over binary-only validation adapters?
- Does live native GUI collaboration have higher priority than patch diff or firmware intake after MVP?
- What project content may be sent to optional external providers, and what retention/export policy is required?

These questions do not reopen settled defaults: local-first, stable revisions, exclusive native ownership, bounded tools, evidence gates, and human final findings remain required.

### J. Definition of Done

The project can claim to be an integrated AI-assisted RE/VR environment when a clean supported offline installation can import authorized native samples, publish deterministic analysis with explicit coverage, retrieve and inspect functions/relationships, run bounded investigations, persist evidence and uncertainty across restarts, independently challenge hypotheses, apply reviewed annotations without stale or duplicated writes, and produce analyst-approved findings traceable to exact artifacts.

Required evidence for this claim includes passing API/security/recovery/offline suites, benchmark results with stated scope and failures, a working evidence/timeline HUD, exported reproducibility manifests, tested backups, a pinned dependency/license manifest, and at least one complete RE workflow plus one supported VR workflow with benign controls. No feature checklist or successful chatbot demo substitutes for these gates.

## 51. Coverage Map and Implementation Planning Guidance

| Requested topic group | Primary sections |
|---|---|
| Audit/reference/reuse truth | 4, 38–39 |
| Vision/principles/system architecture | 1–5 |
| Canonical entities/identity/revisions | 6 |
| Ghidra headless/GUI and APIs | 7 |
| MCP categories/contracts/security | 8, 30 |
| Context/search/knowledge graph/multi-binary | 9–11 |
| Agents/loops/coding clients/skills/orchestration | 12–15 |
| VR/findings/patch/SAST/anti-hallucination | 16–19 |
| Platform/firmware/dynamic analysis | 20–22 |
| Providers/hardware/adaptation/DSPy/evaluation | 23–26 |
| HUD/investigations/storage | 27–29 |
| Security/observability/replay/offline | 30–33 |
| Scaling/performance/failures/layout/trade-offs | 34–37 |
| MVP/roadmap/dependencies/parallel work | 40–42 |
| Testing/corpus/workflows/risks/non-goals/success | 43–48 |
| Technical questions and A–J deliverables | 49–50 |

Convert each module into a later implementation plan with: owner, input/output schema, invariants, persisted state, policy scope, idempotency/recovery behavior, compatibility matrix, fixture set, acceptance thresholds, migrations, telemetry, and explicit non-goals. Reuse the master IDs/state contracts; do not let parallel plans invent incompatible project/function/evidence models.

## 52. Sources and Verification Notes

The attached article is the supplied conceptual reference, not a source repository or independently validated vulnerability dataset. Public sources below were consulted on 2026-10-04. They establish selected upstream capabilities; architecture contracts, thresholds, resource budgets, staffing estimates, and phase decisions are proposals made in this blueprint. Mutable upstream documentation must be replaced with pinned release/commit links in the implementation dependency manifest.

- **[S1]** Official Ghidra headless documentation: [analyzeHeadless README](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/RuntimeScripts/support/analyzeHeadlessREADME.md).
- **[S2]** Official PyGhidra API/launch documentation: [PyGhidra README](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/PyGhidra/src/main/py/README.md).
- **[S3]** Upstream integration and GUI ownership/transport documentation: [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp).
- **[S4]** Versioned MCP tool schemas/structured results: [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools). This is a consulted versioned contract, not a claim that it is the latest protocol revision.
- **[S5]** MCP threat/authorization guidance: [Security best practices](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices).
- **[S6]** LangGraph checkpoint/persistence documentation: [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- **[S7]** Upstream Ghidra-based function matching/diffing: [clearbluejar/ghidriff](https://github.com/clearbluejar/ghidriff).
- **[S8]** CodeQL source database preparation/extraction: [GitHub documentation](https://docs.github.com/en/code-security/tutorials/customize-code-scanning/prepare-code-for-analysis).
- **[S9]** Semgrep language/engine support: [Supported languages](https://docs.semgrep.dev/supported-languages).
- **[S10]** DSPy instruction/demonstration optimizer: [MIPROv2 API](https://dspy.ai/3.3.0/api/optimizers/MIPROv2/).
- **[S11]** DSPy GEPA reflective optimization and feedback contract: [official GEPA guide source](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/diving-deeper/gepa-in-depth.md).
- **[S12]** QLoRA method/reference implementation: [artidoro/qlora](https://github.com/artidoro/qlora).

No tool installation, native target execution, model benchmark, upstream security audit, or vulnerability reproduction was performed while producing this document. Those activities require the actual implementation environment and the phase-specific fixtures/grants described above.
