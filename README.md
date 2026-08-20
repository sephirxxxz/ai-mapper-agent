# AI Mapper Agent

A local, harness-native research workflow for public AI sourcing signals.

AI Mapper Agent transforms an open-ended AI research task into a constrained, auditable, and locally persisted workflow. It is designed to run with Codex or Claude Code, with Exa providing search results and Context Mode serving as an external context and indexing dependency.

The project focuses on workflow integrity and evidence provenance. It does not claim automatic truth discovery or measured sourcing performance improvements.

## What It Solves

AI sourcing research commonly suffers from:

- non-reproducible free-form searches;
- duplicated candidates and URLs;
- claims that cannot be traced back to sources;
- partial failures being mistaken for successful completion.

AI Mapper Agent addresses these problems with:

- a fixed 40-query research plan;
- explicit run lifecycle and terminal states;
- candidate, claim, and evidence provenance;
- deterministic Final Guard validation;
- bounded public-page fetching;
- offline fixture-driven tests.

## Core Workflow

```text
Create run
   ↓
Context Mode preflight
   ↓
Load fixed 40-query plan
   ↓
Execute q01 ... q40
   ↓
Persist Exa responses and query states
   ↓
Index current-run results
   ↓
Fetch selected public pages
   ↓
Review candidates and claims
   ↓
Record claim-specific evidence
   ↓
Generate reports
   ↓
Run Final Guard
   ↓
Finalize run and update latest pointers
```

Execution is driven by saved `query_id` values. The Agent does not accept arbitrary free-form queries during a run.

## Fixed Research Plan

Each run contains exactly 40 logical queries:

| Research lane | Queries |
|---|---:|
| A-dev | 10 |
| B-content | 8 |
| C-funding | 14 |
| D-academic | 8 |
| **Total** | **40** |

Each query has a stable identifier such as `q01` or `q40`. The plan stores query metadata, result limits, and date-window information. A plan hash is persisted with the run so that later artifacts can be checked against the original plan.

A transient retry is an additional API request for the same logical query. The runtime records individual attempts separately from the query's final status.

## Evidence Provenance

The evidence pipeline keeps the relationship between a candidate and a claim explicit:

```text
candidate
  → claim
    → evidence
      → source URL
        → fetched page
          → content hash
            → verification match and excerpt
```

Evidence records may include:

- candidate ID;
- claim ID;
- canonical source URL;
- fetch timestamp;
- page excerpt;
- content hash;
- verification pattern;
- match offsets;
- verification status.

The regex verifier confirms that a textual pattern appears on a fetched page. It provides a consistency and provenance check, not complete semantic proof that a claim is true.

## Final Guard

Final Guard performs deterministic checks before finalization, including:

- run manifest and lifecycle state;
- Context Mode receipts;
- query-plan integrity;
- query terminal status;
- retry and final execution records;
- raw Exa response persistence;
- candidate and result linkage;
- duplicate URL linkage;
- candidate ratings;
- evidence-to-claim linkage;
- fetched-page existence and content hashes;
- regex verification records;
- report completeness;
- latest-pointer updates.

A run may finish as `complete`, `partial`, or `blocked`. If Final Guard fails, the successful-run pointer is not updated. A completed run requires non-empty reports and a passing Final Guard.

## Web Fetch Safety

The fetch layer:

- accepts only HTTP and HTTPS URLs;
- rejects credentials embedded in URLs;
- rejects localhost, private, internal, and metadata addresses;
- validates DNS results before connecting;
- revalidates every redirect target;
- pins connections to validated public IPs;
- preserves the original hostname for HTTPS SNI and Host handling;
- limits individual pages to 2 MiB;
- limits each run to 60 fetch slots;
- records page metadata and SHA-256 hashes.

These controls are intended to reduce common SSRF and resource-exhaustion risks in a local research workflow.

## Architecture

```text
Codex / Claude Code
        │
        │ Agent contract and lifecycle
        ▼
Local Python core
        ├── fixed query plan
        ├── run manifest and JSONL event log
        ├── Exa execution adapter
        ├── candidate and evidence pipeline
        ├── public-page fetch safety
        └── Final Guard
        │
        ├── Exa API
        ├── Context Mode / MCP
        └── Public web pages
```

Context Mode is intentionally treated as an external harness dependency. The local Python core records receipts and enforces lifecycle requirements, but does not implement the Context Mode service itself. A fresh run must pass `ctx_doctor` and record an isolated project purge before research begins.

## Repository Structure

```text
ai_mapper_agent/
├── contract.py       # Statuses, invariants, and artifact rules
├── plan.py           # Fixed 40-query plan
├── run.py            # Run lifecycle, manifests, and pointers
├── exa.py            # Planned Exa execution and retry handling
├── evidence.py       # Candidate, response, and evidence persistence
├── fetch.py          # Bounded public-page fetching
├── web.py            # URL and public-network validation
├── verification.py   # Page-level regex verification
├── guard.py          # Deterministic Final Guard
├── context_mode.py   # Context Mode receipt handling
└── cli.py            # Command-line interface

scripts/
├── install.sh
└── uninstall.sh

references/
└── Runtime contracts and run-schema documentation

tests/
└── Offline unittest and fixture-based validation
```

## Requirements

- Python 3;
- an Exa API credential for live search execution;
- Context Mode available through the supported external harness;
- Codex or Claude Code when using the bundled Agent contracts.

The runtime uses Python's standard library. Tests do not require a live Exa key, live Context Mode session, or real browser network access.

## Quick Start

Context Mode must be installed separately in the selected harness. Install the local harness integration with:

```bash
./scripts/install.sh --codex
./scripts/install.sh --claude
./scripts/install.sh --both
```

Inspect the CLI:

```bash
python3 -m ai_mapper_agent --help
```

Set `EXA_API_KEY` before a live run. The supported lifecycle commands include:

```text
create
context-record
execute-query
context-index-record
fetch
record-browser-fetch
review-candidate
record-evidence
guard
finalize
```

A normal run should:

1. create a run;
2. complete Context Mode preflight;
3. execute the saved query IDs;
4. record Context Mode indexing receipts;
5. fetch selected public pages;
6. review candidates;
7. record evidence;
8. generate the required reports;
9. run `guard` or `finalize`.

If Context Mode is unavailable or preflight fails, the workflow should stop with a `blocked` state rather than silently continuing.

## Uninstall Safety

Normal uninstall removes only local runtime helpers and preserves research data:

```bash
./scripts/uninstall.sh --root /absolute/agent/root --yes
```

Data removal additionally requires the explicit `--purge-data` flag and the exact canonical root confirmation. The command checks the project marker and `SKILL.md` identity before removing data.

## Testing

Run the complete offline suite from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The suite contains 80 tests. It uses fake transports and stored fixtures and intentionally avoids live Exa, MCP, and browser calls.

Validate the shell scripts:

```bash
bash -n scripts/install.sh scripts/uninstall.sh
```

The tests cover query planning, Exa retries, run lifecycle, Context Mode receipts, candidate and evidence persistence, regex verification, web safety, CLI behavior, installation scripts, and Final Guard.

## Trust Boundary

This project provides structural integrity within a trusted local environment. It does not provide cryptographic attestation.

A process with write access to the run directory could modify manifests, receipts, or artifacts. Therefore:

- receipts are harness records, not cryptographic proof;
- content hashes prove artifact consistency, not claim truth;
- regex matches prove textual presence, not complete semantic correctness;
- final reports still require human review before investment or sourcing decisions.

## Limitations

- Results depend on the coverage, freshness, and accessibility of public sources.
- The project does not claim measured improvements in sourcing precision, recall, or investment conversion.
- Offline tests validate contracts and failure handling, not a live Exa + Context Mode + browser deployment.
- The project is a research-workflow infrastructure prototype, not a production investment database.
- External structured-data integrations are outside the local core.

## Data and Redistribution

Do not commit credentials, private data, or generated run directories. Treat generated runs and Context Mode data as local research artifacts.

Review the repository's licensing and authorization status before reusing or redistributing the project.
