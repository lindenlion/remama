# remama

**remama** turns unstructured reports into structured maps of evidence. It supports systematic and scoping reviews from the first search results to an exportable table of cases:

1. **AI title/abstract screening.** Several language models judge every record. A record is excluded only when every model excludes it. A ranker, trained on the decisions made so far, decides which records the models see next.
2. **Full-text evaluation** by humans, with an LLM reading the PDF and pre-filling the project's criteria.
3. **Data extraction.** Two independent methods extract every case an article describes into the project's form. Humans reconcile only where the methods disagree, and every value can be traced to a quote in the source.
4. **Quality control.** A gamified track lets reviewers try to replicate the AI's decisions, which measures how often its exclusions are wrong.

Zotero stays the reference manager: remama reads items, PDFs and annotations from Zotero groups.

The name: *mama* stands for source and center; the expansion is still being decided (Review Mapping Machine, Report Mapping Machine, or Review Making Machine).

## Status

**Early rewrite, not usable yet.** remama is being rebuilt from scratch. Its predecessor, a fork of ASReview LAB, stays in service until remama reaches parity and all projects move over in one cutover. See [HERITAGE.md](HERITAGE.md).

The plan is Spec 0007; the features that must work on the first day are decided in [docs/parity-checklist.md](docs/parity-checklist.md).

## Stack

| Part | Technology |
|---|---|
| Database | PostgreSQL 18, the single source of truth and the contract between all programs. Every rule more than one program relies on is enforced in the database. |
| Backend and workers | Gleam on the BEAM. Queries are plain `.sql` files, turned into typed functions by squirrel. |
| Frontend | Elm |
| Web components | Gleam, for the parts Elm needs help with (a PDF viewer with quote highlighting, a keyboard-first grid) |
| Ranker | A minimal Python service, the one part kept from ASReview |
| Deployment | NixOS, systemd services, Caddy |

## Development

Every code change goes back to a user-accepted spec (`docs/specs/`) through an implementation plan (`docs/plans/`). How we work, and why: [docs/principles.md](docs/principles.md).

The primary development branch is `mama`.

Setup instructions follow with the first code. Test data and benchmarks: [docs/test-data.md](docs/test-data.md).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [HERITAGE.md](HERITAGE.md).
