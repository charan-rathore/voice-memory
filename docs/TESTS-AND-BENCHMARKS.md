# Tests and benchmarks

[Back to the front page](../README.md)

## What is verified

`npm run verify` (set `CHROME_PATH` for the browser steps). The pre-push gate
`npm run verify:fast` runs format, typecheck, unit, boundary and evaluation suites.

| Suite                                   | Covers                                                                                                          |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `npm test`                              | unit, normaliser, retrieval core, memory guard                                                                  |
| `npm run test:boundaries`               | HTTP/session/voice boundaries, **public API** (`tests/public-api.test.mjs`)                                     |
| `npm run test:evaluation`               | spoken answers on 3 corpora, call isolation, longitudinal memory, **landing snapshot equals the live engine**   |
| `npm run test:ingest` / `test:clinical` | PDF/DOCX/OCR ingestion; lab comparisons incl. Hindi and Hinglish                                                |
| `npm run test:vault`                    | Bolna-shaped calls over HTTP                                                                                    |
| `evaluation/vernacular.test.mjs`        | English, Hindi and Hinglish asks, recogniser noise, advice declines (dev set complete, held-out at least 20/22) |

Spoken-answer evaluation (`npm run eval:spoken`): Northstar 23/23, Harbor 15/15,
Lumen 14/14 after fixes; Lumen's first, unseen run was 12/14. All three corpora
were written by the same author.

**Outside-authored benchmark** (`npm run bench:outside`): records and questions
written by people who never saw the engine. QMSum meeting transcripts (197
queries) and CUAD SEC contracts (184 answerable clause questions, 236 absent),
fetched at pinned commits. Top-1 (the answering line ranked first): keyword
40.6% and 44.0%, hybrid dense + BM25 42.1% and 50.0%, against chance of 5.3% and
1.2%. Run in the `bench` workflow and posted on pull requests, with the
closest-line gate's precision-coverage curve. Real-call replay: `node evaluation/call-replay.mjs`.
