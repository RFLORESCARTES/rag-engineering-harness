# RAG Engineering Harness

[![CI](https://github.com/RFLORESCARTES/rag-engineering-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/RFLORESCARTES/rag-engineering-harness/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![Dependencies](https://img.shields.io/badge/dependencies-0%20(stdlib)-success)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

**Deterministic evaluation and CI/CD release gating for Retrieval-Augmented Generation (RAG) systems.**

Stop letting an LLM grade its own homework in CI. `rag-engineering-harness` evaluates exported RAG runs against frozen gold sets in pure Python—with **zero external dependencies, zero API calls, and zero network access**.

Works with any stack (LangChain, LlamaIndex, Haystack, Qdrant, pgvector, custom pipelines): export one canonical `.jsonl` file from your pipeline and gate deployments with deterministic exit codes.

---

## Why `rag-engineering-harness`?

Most RAG evaluation tools require API keys, third-party telemetry SDKs, or stochastic LLM judges just to run a regression check in CI. When a deployment breaks retrieval, leaks cross-tenant context, or silently drops queries, average scores hide the failure.

- **100% Offline & Deterministic:** Runs in `< 1s` on Python's standard library (`dependencies = []`). No API keys, embeddings, or paid models required.
- **Three-State CI Verdicts (`PASS` / `FAIL` / `BLOCKED`):** Separates quality regressions (`FAIL`) from broken, incomplete, or tampered evaluation inputs (`BLOCKED`).
- **Fail-Closed Security Gates:** Built-in risk profiles (`R0`–`R3`) enforce citation precision/recall, abstention on unanswerable queries, multi-tenant isolation, and forbidden-output checks. High averages never override a security failure.
- **Tamper-Evident Contracts:** Hashes evaluation inputs and recomputes gate decisions from source artifacts, optionally pinned to an external CI trust digest (`R1`–`R3`).

---

## 30-Second Quickstart

Requires **Python 3.10+**.

```bash
git clone https://github.com/RFLORESCARTES/rag-engineering-harness.git
cd rag-engineering-harness
python -m pip install -e .

# 1. Validate configuration
rag-harness validate-config rag_harness.yaml

# 2. Evaluate a RAG run against a gold benchmark
rag-harness evaluate \
  --gold tests/fixtures/gold.jsonl \
  --run tests/fixtures/run.jsonl \
  --config rag_harness.yaml \
  --out reports/latest

# 3. Run the release gate (writes reports/latest/gate.json)
rag-harness gate \
  --metrics reports/latest/metrics.json \
  --config rag_harness.yaml
```

Try the negative fixture to see a quality regression return `FAIL` (exit code `1`) rather than `BLOCKED`:

```bash
rag-harness evaluate --gold tests/fixtures/gold.jsonl --run tests/fixtures/run_fail.jsonl --out reports/failing
rag-harness gate --metrics reports/failing/metrics.json --config rag_harness.yaml
```

---

## Minimal Input Contract (`run.jsonl`)

Your RAG adapter exports one JSON object per query:

```json
{
  "query_id": "q1",
  "retrieved": [{"doc_id": "doc-7", "rank": 1, "score": 0.91}],
  "answer": "Example grounded answer.",
  "citations": ["doc-7"],
  "abstained": false,
  "latency_ms": 125,
  "cost_usd": 0.001,
  "provenance": {
    "system": "my-rag",
    "run_id": "build-482",
    "created_at": "2026-09-16T00:00:00Z"
  }
}
```

Full JSON Schemas for `gold`, `run`, `corpus_manifest`, and `metrics` are in [`schemas/`](schemas/).

---

## What Gets Measured & Gated

| Layer | Metrics & Controls |
|---|---|
| **Retrieval (`@K`)** | `Hit@K`, `Recall@K`, `Precision@K`, `MRR@K`, `nDCG@K` (binary or graded relevance), query coverage |
| **Grounding & Abstention** | Citation precision & recall (document or evidence-locator level), abstention accuracy on unanswerable queries |
| **Operations** | `p95` latency (`ms`), mean cost per query (`USD`) |
| **Enterprise (`R2`–`R3`)** | Authorization decisions, cross-tenant retrieval leakage, forbidden output markers, external audit corroboration |

> **Configuration note:** Policy files (such as `rag_harness.yaml` and `profiles/*.json`) use strict **JSON-compatible syntax** (no `#` comments) so the CLI remains 100% dependency-free.

---

## Risk Profiles & Exit Codes

| Profile | Target Environment | Gate Controls |
|---|---|---|
| **`R0`** | Public / synthetic benchmarks | Retrieval, citations, abstention, latency/cost, input integrity |
| **`R1`** | Internal non-confidential | `R0` + corpus access metadata + externally pinned trust digest |
| **`R2`** | Multi-tenant / confidential | `R1` + authorization accuracy, external audit log, zero leakage |
| **`R3`** | Regulated / high-impact | `R2` + corpus SHA-256 hashes, evidence-level citations, mandatory human sign-off (`BLOCKED` until approved) |

| Verdict | Meaning | CLI Exit Code |
|---|---|---:|
| **`PASS`** | Every configured quality, security, and integrity check passed | `0` |
| **`FAIL`** | Valid evaluation completed, but one or more thresholds/limits failed | `1` |
| **`BLOCKED`** | Evaluation cannot be trusted (missing inputs, schema error, contract mutation, or pending `R3` human sign-off) | `2` |

---

## Running Tests

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Scope & Boundaries

`rag-engineering-harness` is a deterministic contract and release-gating layer. A `PASS` confirms that your pipeline met the configured retrieval, citation, abstention, latency, cost, and tenant-isolation thresholds on the supplied benchmark—it does **not** replace domain-specific corpus curation or semantic faithfulness review where required.

## License

MIT © [Raúl Flores Cartes](https://github.com/RFLORESCARTES) — see [`LICENSE`](LICENSE).
