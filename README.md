# rag-abstain-secure

A security-hardened RAG **abstention API**: it answers a question only when the caller's own documents
support it, and otherwise says *"I can't find this in the available documents."*

Pure Python standard library: **zero dependencies**, runs on a phone (Termux) or a server. Two modes:
**extractive** (default: no model, no outbound traffic) and an opt-in **LLM generation** mode that treats the
model as untrusted and verifies everything it says.

```
client ──Bearer key──▶ [auth] ▶ [scope] ▶ [rate limit] ▶ [validate] ▶ [injection/secret screen]
                                                                         │
                                     tenant-partitioned index ◀──────────┘
                                                │
                          supported?  ── yes ──▶ verbatim cited passage (sanitised)
                                      │            │  opt-in "generate": true (needs `generate` scope)
                                      │            ▼
                                      │      best passage only ─▶ LLM ─▶ verify (JSON, verbatim quotes,
                                      │      numbers, negation, no URLs/markup/secrets/canary)
                                      │            │ pass: short grounded answer   │ any failure: extractive answer
                                      └─ no ───▶ fixed refusal message (the model is never called)
```

* **Authenticated**: per-key scopes (`query`, `admin`, and `generate` for sending data to an LLM), hashed key storage, failed-attempt lockout.
* **Multi-tenant by construction**: a key belongs to one tenant; nothing it can send reaches another tenant's data.
* **Validated**: strict allow-lists, size limits, control-character and encoding checks.
* **Tested against OWASP**: 138 tests, one class per risk in the [API Top 10 (2023)] and [LLM Top 10 (2025)],
  plus 37 tests of the LLM layer against simulated hostile models (18 broken defences, 18 caught).
  Read **[SECURITY.md](SECURITY.md)** for the write-up, the measured abstention rates and the known gaps,
  including that LLM mode has **not** yet been checked against a real provider in this repo.

[API Top 10 (2023)]: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
[LLM Top 10 (2025)]: https://genai.owasp.org/llm-top-10/

## Quick start

Requires Python 3.10+ (developed and tested on 3.13; the CI matrix covers 3.10-3.13 once pushed). No installs.

```bash
# 1. create keys (plaintext is printed once; only the SHA-256 hash is stored, file is chmod 600)
python -m rag_abstain keygen --id admin1 --tenant acme --scopes admin,query --file keys.json
python -m rag_abstain keygen --id app1   --tenant acme --scopes query       --file keys.json

# 2. run (binds to 127.0.0.1 by default)
python -m rag_abstain serve --keys keys.json --port 8080
```

```bash
ADMIN=ra_...   # printed by the first keygen
QUERY=ra_...   # printed by the second

# add a document (admin scope)
curl -s -X POST localhost:8080/v1/documents -H "Authorization: Bearer $ADMIN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Refunds","text":"Customers may request a refund within 30 days of purchase.","source":"faq"}'

# ask something supported
curl -s -X POST localhost:8080/v1/query -H "Authorization: Bearer $QUERY" \
  -H 'Content-Type: application/json' -d '{"question":"How many days to request a refund?"}'
# → {"answered":true,"answer":"Customers may request a refund within 30 days of purchase.", "citations":[...], ...}

# ask something that is NOT in the documents
curl -s -X POST localhost:8080/v1/query -H "Authorization: Bearer $QUERY" \
  -H 'Content-Type: application/json' -d '{"question":"Who is the CEO?"}'
# → {"answered":false,"answer":null,"message":"I can't find this in the available documents.", ...}
```

### Optional: LLM generation

```bash
# a key that is allowed to send passages to the LLM provider
python -m rag_abstain keygen --id gen1 --tenant acme --scopes query,generate --file keys.json

export RAG_ABSTAIN_LLM_KEY=...        # provider API key: environment only, never a CLI flag
python -m rag_abstain serve --keys keys.json --llm-model <model-name>      # Groq by default
# DeepSeek: add  --llm-base-url https://api.deepseek.com
# a provider that rejects response_format: add  --llm-no-json-mode

curl -s -X POST localhost:8080/v1/query -H "Authorization: Bearer $GEN" \
  -H 'Content-Type: application/json' -d '{"question":"How many days to request a refund?","generate":true}'
# → "generation":"llm" (verified) or "generation":"extractive_fallback" (the model's output failed verification)
```

Only the question and the single best passage are sent to the provider, only to an allow-listed https host,
and only for keys holding the `generate` scope. Then check it against your real provider:
`python -m evaluation.live_smoke --model <model-name>` (about 25 calls).

## API

| Method & path | Scope | Purpose |
|---|---|---|
| `GET /healthz` | none | liveness |
| `POST /v1/query` | `query` (+ `generate` if `"generate": true`) | `{"question": str ≤500, "top_k": 1-5, "generate"?: bool}` → answer or abstention; response includes `generation`: `extractive`, `llm` or `extractive_fallback` |
| `POST /v1/documents` | `admin` | `{"title", "text" ≤20 000, "source"?}` → 201, or 409 duplicate / 413 quota / 422 unsafe content |
| `GET /v1/documents` | `admin` | list this tenant's documents |
| `GET /v1/documents/{id}` | `admin` | fetch one |
| `DELETE /v1/documents/{id}` | `admin` | delete (also removes it from the index) |

Errors are `{"error": {"code", "message", "request_id"}}`. Every response carries `X-Request-ID`.

## Tests and evaluation

```bash
python -m unittest discover -s tests -t .      # 138 tests, ~40 s
python -m evaluation.run_eval                  # abstention rates on a small FAQ set
```

| Suite | File | Tests |
|---|---|---:|
| OWASP API Top 10 (2023) | `tests/test_owasp_api.py` | 42 |
| OWASP LLM Top 10 (2025) | `tests/test_owasp_llm.py` | 42 |
| Core + primitives | `tests/test_core_units.py` | 17 |
| LLM generation defences (simulated hostile models, provider client) | `tests/test_llm_defences.py` | 37 |

Abstention on the bundled evaluation (8 docs, 20 answerable / 20 unanswerable questions, hand-written):

| | Unanswerable questions wrongly answered | Answerable questions correct |
|---|---:|---:|
| No abstention baseline | 6 / 20 | 19 / 20 |
| **rag-abstain-secure (threshold 0.4)** | **1 / 20** | **18 / 20** |

At 0.4 there are three misses: "What is the price of the pro plan?" is wrongly answered (it shares two of its
three content words with a real passage, the typical failure of lexical matching), "What payment methods are
accepted?" is answered from the wrong document, and "What encryption is used at rest?" is refused
("encrypted" in the text). A stricter threshold (0.6) refuses the first but also refuses 6 answerable
questions. The default was picked after looking at this same set, so the numbers are optimistic. The threshold is configurable (`serve --threshold`);
the full trade-off table is in [SECURITY.md](SECURITY.md#6-measured-abstention-behaviour-llm09).
It is a small synthetic set, so treat the numbers as a sanity check, not a benchmark.

## Layout

```
rag_abstain/
  core.py        tenant-partitioned store, retrieval, abstention rule
  security.py    keys, rate limiting, validation, injection/secret screening, sanitising, audit
  generation.py  LLM prompt construction, output verification, budgets, circuit breaker (no network)
  providers.py   the ONLY network module: allow-listed https client for OpenAI-compatible APIs
  server.py      HTTP routing, layered request pipeline, security headers
  __main__.py    `keygen` and `serve`
tests/           OWASP API + LLM suites (real HTTP), LLM-defence suite, unit tests
evaluation/      abstention evaluation; live_smoke.py checks a real provider
SECURITY.md     hardening write-up, results, known gaps
```

## Deploying for real

This is a portfolio-grade reference implementation. Before exposing it: put it behind a TLS-terminating
reverse proxy, keep it bound to loopback, add proxy-level rate limiting, run `evaluation.live_smoke` before
turning on LLM mode, and read the **Known gaps** in
[SECURITY.md](SECURITY.md#7-known-gaps-please-read).

## License

MIT
