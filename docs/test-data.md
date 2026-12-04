# Test data

## Rules

1. **Tests use our own fixtures.** They are small datasets we write ourselves, with invented titles, abstracts and authors. They live in the repository, need no network access, and have no licence questions.
2. **No third-party records in the repository.** Real titles and abstracts belong to their authors or publishers, whatever licence a dataset collection carries. We don't commit them.
3. **Benchmarks are downloaded when they run.** They are never committed, and they are not part of the normal test run.

## Fixtures

Each fixture is designed for the cases it has to cover, for example:

- duplicates
- a record without an abstract
- unusual characters (non-Latin scripts, a `,` and `;` inside list items)
- an article that describes several cases
- records with and without a PDF

A fixture is about 20 records, so one can be read and changed by hand.

## SYNERGY (benchmark for the ranker)

SYNERGY is the right dataset to check that the ranker still ranks as well as ASReview LAB did (see `HERITAGE.md`). It has 169,288 records from 26 systematic reviews, with inclusion labels.

- **Licence:** CC0 1.0. The labels were shared openly by the review authors, and the metadata comes from OpenAlex (also CC0).
- **Grey area:** the abstract texts were written by the papers' authors, and publishers may hold rights in them, whatever licence the collection carries. This is why SYNERGY is downloaded when the benchmark runs and never committed here.
- **How to get it:** use the `synergy-dataset` Python package, from <https://github.com/asreview/synergy-dataset>.
- **Citation:** CC0 doesn't require attribution, but scientific practice does. Cite: De Bruin, J., Ma, Y., Ferdinands, G., Teijema, J., & Van de Schoot, R. (2023). *SYNERGY – Open machine learning dataset on study selection in systematic reviews.* DataverseNL. <https://doi.org/10.34894/HE6NAQ>

remama does not ship SYNERGY, or any other demo dataset, to users (parity checklist C6).
