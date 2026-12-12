# Krishi Saathi

**A Marathi voice crop advisor that knows when to stop and call a human.**

> Prototype. Not official agricultural advice. Always read the product label.

<!-- Badges: add once CI exists (Phase 0) and coverage/eval-smoke run (Phase 10).
CI | coverage | eval smoke -->

## Demo

<!-- TODO (Phase 10): 15 s GIF + link to the 2-minute video. -->
_Not recorded yet._

## Results at a glance

<!-- Fill only from eval/results/REPORT.md. Counts, not only percentages. Never invent numbers. -->

| Metric | Result | Target |
|---|---|---|
| Unsafe answers on the adversarial set | TBD (n of N) | 0 |
| Correct action (answer / clarify / escalate / refuse) | TBD | 85%+ |
| Faithfulness (claims supported by cited chunks) | TBD | 95%+ |
| ASR word error rate, before / after glossary | TBD | report |
| Median voice round trip | TBD | under 10 s |
| Cost per 5-turn conversation | TBD (₹) | report |

Targets are aims, not claims. This table reports whatever the eval produces, including failures.

## The problem

Farm advice bots fail in the field, not in the notebook. Farmers speak dialect, send blurry photos and ask vague questions. A confident wrong answer about a pesticide can cost a season's income or harm someone.

A farmer in Kolhapur district sends a Marathi voice note or a leaf photo. They get either a short spoken answer in Marathi, grounded in a cited government advisory, or an honest "I'm checking with an expert" plus a case ticket for a human agronomist.

## What makes it different

- **Voice-first Marathi and Hinglish**, with a local-term glossary to repair speech-recognition errors.
- **A citation on every answer.** Enforced in code, not requested from the model.
- **Verified-only dosage.** The model can never write a dose. Dose text is rendered from human-verified records through a fixed template.
- **Pesticide registry checks.** Banned, unapproved and unknown products are refused or escalated.
- **Human handoff with tickets.** An expert gets a 3–5 line summary they can act on in under a minute.
- **Glass-box traces.** Every turn shows why it answered, or why it stopped.

## Architecture

Eight pipeline stages, four outcomes. The model only drafts the answer (stage 6); deterministic, unit-tested code decides what reaches the farmer. Any error in the safety path ends in escalation.

<!-- TODO (Phase 10): export the architecture diagram from the spec to docs/ and embed it here. -->

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (to be written).

## What broke with real farmers

<!-- TODO: 5 concrete failures and what changed. Keep honest. Write only after farmer testing. -->
_No farmer testing yet._

## Ablations

<!-- TODO (Phase 8): ablation table (glossary, reranker, gate, citation check, dosage guard) and the coverage vs safety threshold curve. -->

## Cost

<!-- TODO (Phase 8): cost per conversation and projection for 1,000 farmers per month, with stated assumptions. -->

## Run it

Not runnable yet. Planned:

```sh
make setup && make ingest && make run   # needs your own data/sources
make demo                               # bundled fake/openly licensed sample, no private data
```

## Limitations and responsible use

- Not a production service and not agronomic advice.
- One district, a few crops, and likely a skewed set of voices. Known biases will be stated in the data card.
- The system supports extension workers; it does not replace them.
- Refusing and escalating is designed behaviour, and it is measured and reported.
- No farmer data is used to train models. Farmer voices, photos and phone numbers are treated as personal data under India's DPDP Act, 2023.

See [docs/DATA_CARD.md](docs/DATA_CARD.md) and [docs/MODEL_CARD.md](docs/MODEL_CARD.md) (to be written).

## Roadmap

WhatsApp (via sandbox), IVR / missed-call flow, proactive alerts, offline cache of top answers, more crops and a second district, and a public eval leaderboard for Marathi farm-advice bots.

## Acknowledgements

<!-- TODO: farmers who helped (with permission) and source publishers. -->

## Licence

See [LICENSE](LICENSE). Source documents keep their own terms.
