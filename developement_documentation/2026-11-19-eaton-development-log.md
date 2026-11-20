# Eaton Auto-Ontology Development Log

**Date:** 2026-11-19  
**Coverage:** Work and findings after the 2026-11-18 development log.  
**Repository:** `NVIDIA/auto-ontology`, local Windows workspace

## Summary

This follow-up records the `gpt-oss` activation, clarification of the reasoning/embedding and ontology-retrieval path, investigation of the CAB760 point comparison, a standalone Parquet query script, and Windows/Docker Desktop restart guidance. No credentials or internal HPC hostname are recorded here.

## Reasoning and Embedding Roles

- Confirmed `gpt-oss:20b` is configured for both reasoning and non-reasoning tasks, while `maternion/nemotron-3.5-embed:8b` remains the embedding model at 2048 dimensions.
- Clarified that embeddings are vectors used to search the pgvector index. Matching semantic records are resolved to text, column mappings, and join-path context, which is supplied to `gpt-oss`; the vectors themselves are not fed into the reasoning model.
- Confirmed from the Auto-Ontology chat trace that a question retrieved five `ColumnAttribute` candidates and a subject `Term` from the CAB760 semantic index. The existing CAB760 model has four explicit component relationships. The trace did not prove that all four component relationships were needed for every particular question.
- Clarified that `*_PROVIDER=openai` selects the OpenAI-compatible client protocol for the self-hosted Ollama endpoint; it does not mean requests go to OpenAI's hosted service.

## CAB760 Point Comparison

The user's question compared `point_id` 313346 and 313405. Direct comparison against the supplied Parquet established:

- Both records exist in the source, which contains 216 columns.
- 115 columns have identical values and 101 differ.
- The Auto-Ontology result uses a `column_name` plus the two values and returns only differing fields. It is not a full list of all columns. The result labels `GUID` and `GUID_1` are duplicate output headings for the left/right values, not separate source GUID fields.
- Shared operating/module values include `GUID`, output current (240 A), power factor (0.97), coolant temperature (72.5 C), DC-link voltage (700 V), switching frequency (30,000 Hz), and `total_loss` (960.2605 W).
- Drive-level values differ: `total_losses` is approximately 972.79517 W vs 967.1171 W; efficiency is 99.50438% vs 99.50726%; total cost is $3,229.89 vs $4,870.4443; power density is 29.01154 vs 22.265438 in the source's recorded units.
- The loss difference is consistent with the separate capacitor and filter losses: `total_losses = total_loss + cap_power_loss_W + Losses_filter_W` within the verified source tolerance. Equal module `total_loss` does not mean equal drive `total_losses`.
- Direct Ollama prose was not grounded in the file and mislabeled fields. For example, `lcb_mm` is capacitor-bank length, `mcb_kg` is capacitor-bank mass, `lbb_mm` is busbar length, `hbb_mm` is busbar height, and `mbb_kg` is busbar mass. The dictionary says capacitor diameter and busbar plate spacing are identical for these points.
- Auto-Ontology's SQL-generation trace shows retries involving the hyphenated database identifier and an execution failure before a later retry returned the comparison result. Inspect the executed SQL and source rows when using the answer for decisions.

## Standalone Parquet Query

- Added root-level `read_parquet.py`. It locates the CAB760 Parquet relative to the script, queries only `point_id` and `total_losses` for points 313346 and 313405, requires both rows, and prints their difference.
- Verified command:

  ```powershell
  uv run --no-project --with duckdb python .\read_parquet.py
  ```

- The project-wide `uv run .\read_parquet.py` and `uv sync` attempts fail before running the script because `twofish==0.3.0` (a transitive `pyjks` dependency) needs Microsoft Visual C++ 14 or newer to build. The project-independent command supplies DuckDB in an isolated environment and avoids synchronizing the unrelated project dependencies.
- Verified output:

  ```text
  point_id=313346 total_losses=972.795166015625
  point_id=313405 total_losses=967.1171264648438
  difference (313405 - 313346)=-5.67803955078125
  ```

## Restart and Docker Desktop

- After a Windows restart, Docker Desktop showed the `auto-ontology` Compose project and its persistent containers running with `unless-stopped` restart policies. The project contains `postgres`, `auto-ontology`, `auto-ontology-ingestion-service`, and `auto-ontology-frontend`; migration containers are one-shot completed jobs.
- Documented Docker Desktop **Containers** view startup order: PostgreSQL, backend and ingestion, then frontend; leave successful migration jobs exited. The frontend remains loopback-only at `http://localhost:3000`.
- Documented that the SSH tunnel is a separate process: local Windows `127.0.0.1:11460` forwards to remote Ollama loopback `127.0.0.1:11462`. Keep its terminal open; starting the container project does not start the tunnel.

## README Update

Added the dedicated **Eaton repo documentation** section to `README.md`. It documents the current model-role split, vector retrieval and semantic-context handoff, the distinction between pgvector and the catalog relationships, and restart steps using Docker Desktop plus the independent SSH forward. The section avoids storing internal hostnames or credentials in the repository.

## Prompt for an External Diagram LLM

The following prompt was prepared for another LLM to render the architecture. It distinguishes user/browser traffic, local SQL/data, semantic retrieval, and the two Ollama model roles; it also guards against inventing cloud inference, direct browser-to-Ollama calls, or an external graph-database service.

```text
Create a polished, technically accurate architecture diagram for the local
Eaton Auto-Ontology setup described below. Use the existing architecture
context rather than inventing services. Return both a rendered 16:9 diagram
and its editable Mermaid source. Make labels readable at presentation size.

Use three clearly separated trust/deployment zones:
1. Windows workstation
2. Docker Desktop containers on Windows
3. Eaton-managed Linux HPC host (omit its private hostname, IP address, and
   usernames from the diagram)

WINDOWS WORKSTATION
- Browser opens the Auto-Ontology UI at http://localhost:3000.
- Docker Desktop runs the local container stack.
- A separate SSH client creates this local forward and stays running:
  Windows 127.0.0.1:11460 -> SSH -> HPC 127.0.0.1:11462.
- The Parquet source file, dictionary CSV, and prepared DuckDB file live on
  this machine and are mounted read-only into the application containers.

DOCKER DESKTOP / AUTO-ONTOLOGY COMPOSE PROJECT
- Next.js frontend and authenticated API gateway; only host-published service,
  bound to 127.0.0.1:3000.
- FastAPI backend (internal port 3001): chat orchestration, semantic retrieval,
  SQL generation/validation/execution, and answer formatting.
- Ingestion and semantic-compilation service (internal port 3002).
- PostgreSQL with pgvector (internal port 5432): application/catalog records,
  ontology terms, column attributes, semantic relationships, and embedding
  vectors. pgvector is an extension/index in PostgreSQL, not a separate graph
  database.
- DuckDB is embedded in the backend process, not a server container. It reads
  the local read-only DuckDB file and its CAB760 design-point/component views.

OLLAMA CONNECTION AND MODELS
- Both application services call the OpenAI-compatible Ollama endpoint at
  http://host.docker.internal:11460/v1.
- That Windows host port is the local end of the SSH tunnel to HPC loopback
  port 11462. Label the tunnel direction explicitly.
- gpt-oss:20b is configured for reasoning/non-reasoning chat tasks: interpret
  the question, plan or repair SQL, and formulate an answer.
- maternion/nemotron-3.5-embed:8b is the separate embedding model, configured
  for 2048-dimensional vectors. It embeds indexed text and search questions.
- The embedding model does NOT send its vectors to gpt-oss. Vectors are used
  to search pgvector; matching terms/attributes are resolved to readable text,
  schema mappings, and semantic join paths. That retrieved text context and
  the question are sent to gpt-oss.
- OpenAI-compatible describes the API protocol/client, not OpenAI cloud
  hosting. No NVIDIA-hosted inference is configured.
- Two H100 NVL GPUs exist on the HPC host. GPU 0 was selected in the Ollama
  configuration. A prior direct Nemotron Lightning test was 100% GPU-resident;
  placement of the currently configured gpt-oss:20b has not been verified.

SHOW THE DATA AND QUESTION FLOWS WITH LABELLED ARROWS
1. Ingestion reads source/catalog metadata from the local read-only files.
2. Ingestion requests text embeddings from Ollama and writes catalog,
   semantic-layer, and vector-index records into PostgreSQL/pgvector.
3. Browser question -> frontend/API gateway -> backend.
4. Backend sends question/entity text to the embedding endpoint; the returned
   query vector is used only for nearest-neighbor retrieval in pgvector.
5. Backend obtains matched term/column descriptions, catalog mappings, and
   applicable semantic join paths, then sends readable context to gpt-oss.
6. gpt-oss proposes SQL; backend validates it and executes it against the
  local DuckDB/Parquet views. The full source file stays local.
7. The backend may send selected query results with follow-up context to
  gpt-oss to formulate the answer, then returns the answer through the
  frontend to the browser.

Add a small privacy/network note: the full Parquet file remains local, but
questions, retrieved schema/sample context, and selected query results can be
sent to the internal HPC Ollama service. Only the frontend port is published
on the Windows host; backend, ingestion, and Postgres ports are internal to
Docker. Loopback-only binding is not a blanket outbound-network firewall.

Use different line styles/colors for browser/API traffic, SSH-tunneled model
requests, local SQL/data access, and PostgreSQL/vector retrieval. Include a
legend. Do not imply the browser calls Ollama, do not draw vectors flowing into
gpt-oss, and do not invent Kubernetes, cloud hosting, Redis, NVIDIA cloud
inference, or a dedicated graph-database container. Keep the diagram dense,
clear, and suitable for an engineering review rather than a marketing slide.
```

## Remaining Checks

- A full Auto-Ontology chat answer still needs validation against its displayed SQL and returned rows.
- GPU placement of `gpt-oss:20b` has not been measured in this follow-up; prior 100%-GPU evidence applied to the direct Nemotron Lightning test.
- Correlation results remain descriptive, not causal engineering evidence.