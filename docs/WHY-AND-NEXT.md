# Why it exists, and what is next

[Back to the front page](../README.md)

## Why

- **68.6%** of US adults with online records opened their test results before
  hearing from a clinician, and about **1 in 3** of them understood those results
  only fairly well or poorly ([Bather et al., _JAMA Network Open_, Aug 2026](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/10.1001/jamanetworkopen.2026.30698),
  HINTS 2024, n = 4,982; see also the [ASTP/ONC analysis](https://healthit.gov/blog/ai-ml/from-immediate-access-to-meaningful-delivery-a-patient-centered-approach-to-delivering-test-results/)).
- **40M+** people a day ask ChatGPT health questions, and ECRI ranks misuse of AI
  chatbots the **#1 health-technology hazard of 2026**
  ([ECRI, Jan 2026](https://home.ecri.org/blogs/ecri-news/misuse-of-ai-chatbots-tops-annual-list-of-health-technology-hazards)).
- Records change after they are first read: preliminary results are amended,
  labs switch units, proposals are revised. A fluent assistant that reads the
  newest line — or the wrong patient's — sounds confident either way.

## Next

- **Reworded questions.** A cross-encoder reranker over the top 10 lines,
  judged on the outside benchmark's precision-coverage curve; the closest-line
  pointer turns on only at 90% right:
  [docs/PARAPHRASE-RETRIEVAL.md](PARAPHRASE-RETRIEVAL.md).
- **Design-partner pilots** behind teams' own agents (MCP, Bolna, REST), with
  the falsifiable milestones in [docs/MARKET.md](MARKET.md).
- Clinician review of lab explanations before any patient pilot
- Phone-number calls and WhatsApp voice notes through Bolna
