# How it works

[Back to the front page](../README.md)

Voice Memory is a voice agent on [Bolna](https://bolna.ai) that answers questions about changing records and checks the original source before it speaks: which report was amended, which value is only proposed, which patient, which unit, and whether an approval was ever recorded. Every sentence is built from the record.

An optional, capped Gemini layer can help read the question and explain general terms. Anything it proposes about the documents is checked claim by claim (quote, values, units, status and subject) against the exact quoted span before it is used. See [SEMANTIC.md](SEMANTIC.md).

| | |
| --- | --- |
| Engine and API | https://voice-memory.onrender.com (Render, free tier) |
| For agents | [`llms.txt`](https://voice-memory-beige.vercel.app/llms.txt), [OpenAPI](https://voice-memory-beige.vercel.app/openapi.json) |
| Architecture | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Voice, languages, charts | [COMPANION.md](COMPANION.md) |
| Who owns each step of an answer | [OWNER-EXPLAINER.md](OWNER-EXPLAINER.md) |

The units animation on the front page is drawn with [Manim](https://github.com/ManimCommunity/manim) from [`explainer/units.py`](explainer/units.py) in CI.

## How it works

```mermaid
flowchart LR
    V["Visitor (browser)"] -->|types| L["Landing page · Vercel"]
    V -->|speaks| B["Bolna web call<br/>ASR · turn-taking · TTS"]
    L -->|/api/public/* rewrite| API["Public API · Render"]
    B -->|OpenAI-compatible SSE<br/>/v1/chat/completions| VA["Voice adapter"]
    subgraph Engine["Evidence engine (one Node process)"]
      API --> R["resolveAnswer"]
      VA --> R
      R --> S["Spoken layer: normaliser, claim graph"]
      R --> CL["Clinical: patients, units, amendments"]
      R --> E["Retrieval + exact-span evidence gate"]
      E --> ING["Ingested PDFs / DOCX / OCR, page-anchored"]
    end
    R -->|one sentence + located citations| L
    VA -->|same sentence| B
```

1. **Bolna** handles the call: speech recognition, turn-taking and the voice.
2. **Voice Memory** resolves the question ("forty two thousand" → $42,000,
   "it" → the field just asked about).
3. **The evidence engine** finds the original passage and checks its status —
   amended / preliminary, proposed / approved, patient, unit.
4. One short sentence goes back to Bolna to speak; the same sentence and its
   cited line appear on screen. The typed answer and the spoken answer are the
   same function (`resolveAnswer` / `leadFor`), so screen and voice never differ.

The **memory graph** (`/graph`) draws the same structure the engine answers
from: patients → reports → values → tests, with `corrects`, `supersedes`,
`competes with` and `not comparable` edges, each value linked to its exact
source sentence. It is a faithful projection rebuilt from the current
documents and interaction history on every request - clinical observations
are keyed by patient identity, so one person's records never share a node
with another's. It is not (yet) a versioned claim store: corrections are
derived from the current documents, not recorded as stored amendment events.

## Bring your own documents

On the landing page, **Your documents** opens a private, short-lived workspace
(`w_` + 128-bit id, kept only in that browser tab). Upload up to 5 files
(PDF with or without a text layer, Word `.docx`, PNG/JPEG scans, text,
Markdown; 4 MB each) and ask anything, typed or on a live call:

- **Offline pipeline (per upload):** type check → parse in a memory- and
  time-limited worker (pdf.js text layer, DOCX XML, Tesseract OCR for scans)
  → a canonical document of page-anchored elements (headings, paragraphs,
  table rows with bounding boxes) → sentence/row-level chunks → BM25 index
  plus MiniLM sentence embeddings (guarded: keyword-only until warm) →
  lab-table observations (patient, unit, status) and claim extraction
  (proposed / approved / superseded / open).
- **Online pipeline (per question):** speech-notation normalisation and
  recogniser repair → hybrid retrieval (BM25 + dense rerank) → exact-span
  evidence gate → claim / clinical verdicts → one short sentence plus located
  citations; the same sentence is spoken on a call.
- **Memory graph:** the workspace gets its own graph (`/graph` → Your
  documents): lab values with corrections and comparability, and the claims
  and sentences of text documents.
- **Voice:** a call started from the Your documents tab passes the workspace
  id to Bolna as a prompt variable (`vm_ws`), so the agent answers from your
  files. Workspaces are deleted after 30 idle minutes; 12 at most at once.

## Repository

| Path                                  | Role                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| `src/public-api.mjs`                  | Key-free landing API: cases, ask, documents, graphs, capped call minting      |
| `server.mjs` / `src/server.mjs`       | Stable entry point / HTTP server, workspace API, Bolna routes, case loading   |
| `src/engine.ts`, `src/claim-check.ts` | Evidence engine and claim vocabulary                                          |
| `src/spoken*.mjs`                     | Spoken layer: intent, verdicts, normalisation                                 |
| `clinical/`                           | Lab observations, comparability, explanations (en/hi/Hinglish)                |
| `src/voice-adapter.mjs`               | OpenAI-compatible SSE endpoint for Bolna, per-call isolation                  |
| `ingest/`, `src/library.mjs`          | File ingestion and page-anchored documents                                    |
| `memory/`                             | Episodic memory and the knowledge-graph view                                  |
| `site/`                               | Landing page, memory graph page, engine snapshot (Vercel)                     |
| `public/`                             | Local owner workspace (uploads, voice notes, voice lab)                       |
| `film/`                               | The submission film (Remotion source)                                         |
| `mcp/server.mjs`                      | MCP server (stdio and Streamable HTTP, zero dependencies) over the public API |
| `src/paraphrase.mjs`                  | Sentence units, dense + BM25 fusion, calibrated gate, closest-line discovery  |
| `evaluation/`, `tests/`               | Tests and benchmarks (`evaluation/outside-bench.mjs`: QMSum + CUAD)           |
| `docs/MARKET.md`                      | Market, position, pricing hypothesis and 90-day falsifiable plan              |

## Requested-field fallback scope

For recognized tracking, receiver, weight and count questions, fallback evidence
is the exact supported field clause, not the enclosing mixed-record chunk.
Explicit Order, Parcel, Shipment and Record labels bound the narrow textual
record path. Disjoint clauses retain separate offsets and source hashes; the
original source remains unchanged. The extractive spoken consumer quotes those
same clauses, including explicitly recorded absence. Missing fields refuse and
keep the closest passages for review.

This does not derive arbitrary physical record ownership, resolve issuer or
namespace ambiguity, or qualify every paraphrase, multi-field question, layout,
PDF/OCR source or long answer for speech. A passing literal-field regression is
not a general ingestion, relation-extraction or production-resource clearance.

Negated/excluded requested relations and mixed same-kind counts in one clause
are not inferred: they refuse for review. Explicit carrier-reference and tracking
labels are kept distinct rather than assumed interchangeable. This stricter
subtype rule can refuse documents that print only a different identifier label.
