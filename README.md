# Voice Memory

[![ci](https://github.com/charan-rathore/voice-memory/actions/workflows/ci.yml/badge.svg)](https://github.com/charan-rathore/voice-memory/actions/workflows/ci.yml)
[![canary](https://github.com/charan-rathore/voice-memory/actions/workflows/canary.yml/badge.svg)](https://github.com/charan-rathore/voice-memory/actions/workflows/canary.yml)

**Reports change after you read them. Voice Memory checks which version is right before it answers.**

Ask about a lab report, a contract or meeting notes. It tells you what the record says, whether it was corrected later, and opens the exact line on the original page.

[**Try it**](https://voice-memory-beige.vercel.app) · [See the memory graph](https://voice-memory-beige.vercel.app/graph)

![Why Voice Memory won't compare 1.2 mg/dL with 106 µmol/L](docs/media/units.gif)

## What it gets right

| You ask | It answers |
| --- | --- |
| What is SYN-0001's ferritin result? | 50 ng/mL. The first report said 5 and was corrected. It shows both lines. |
| Has creatinine gone up since September? | It won't compare them: the two reports use different units. |
| What is the TSH? | It asks which patient you mean. |
| Was the $42,000 revision finalized? | No. It's the latest proposal, and nobody approved it. |
| Did they agree on the payment split? | Not yet. 40/60 was proposed, 50/50 was discussed. |

Every patient, value and company in the demo is made up. This is a research prototype, not a medical product.

## How it works

1. You ask by typing. Voice calls run on [Bolna](https://bolna.ai) and are still experimental.
2. It works out what you mean: which record, which person, which date.
3. It finds the original line and checks its status: corrected, proposed, approved or missing.
4. It answers in one sentence and shows the line. The typed and spoken answers come from the same code, so they never differ.

If the record doesn't say, neither does it. [The full picture](docs/HOW-IT-WORKS.md)

## Run it

```sh
npm ci
npm run build
node scripts/site-dev.mjs     # open http://127.0.0.1:4500
npm run verify:fast           # the checks that run before every push
```

## Read more

| | |
| --- | --- |
| [How it works](docs/HOW-IT-WORKS.md) | The path of a question, your own documents, what each folder does |
| [Tests and benchmarks](docs/TESTS-AND-BENCHMARKS.md) | Including questions written by people who never saw it |
| [Use it from code or an agent](docs/USE-FROM-CODE.md) | No key needed. HTTP and MCP |
| [Hosting and settings](docs/HOSTING.md) | How it stays up on a free server |
| [Why it exists, and what is next](docs/WHY-AND-NEXT.md) | The numbers behind it, and the plan |
