# Heritage

remama started as a fork of **ASReview LAB** (<https://github.com/asreview/asreview>), version 3.0.6, developed by the ASReview LAB developers at Utrecht University and released under the Apache License 2.0. Our fork added LLM-assisted full-text screening, Zotero integration, multi-user collaboration features, a central change-tracked Collection, and more.

In December 2026 we started remama as a **rewrite from scratch**, on a different stack: Gleam, Elm and PostgreSQL. The fork itself is frozen and will be switched off once remama has taken over. We are grateful to the ASReview authors: their work made ours possible, and their ideas about active learning for systematic reviews still shape how remama orders records.

remama is not affiliated with, or endorsed by, the ASReview project or Utrecht University. "ASReview" and its logos are theirs; remama does not use them.

## What remains from ASReview

Keep this list up to date whenever code derived from ASReview is added or removed.

| Part | Where | Origin | Status |
|---|---|---|---|
| Ranker service: feature extraction, classifier, query strategy, balancing | `ranker/` (planned, Spec 0007 S15) | `asreview/models/` of ASReview LAB 3.0.6, Apache-2.0 | Planned. Files taken from ASReview keep their original copyright notice and carry a note that they were changed. |
| User interface conventions: the screening flow, the record card with its labelling buttons, the Collection, tag groups and lists, project setup and team pages | `frontend/` (planned) | The ASReview LAB web app | remama's interface is written from scratch in Elm, but follows most of ASReview's conventions. |

All code in this repository is written for remama, except the files listed above as taken from ASReview.

## Where ASReview's name may still appear

- In this file and in the license notices of files derived from ASReview.
- In the names of dependencies the ranker installs.
- In a future export format compatible with ASReview LAB (files with the `.asreview` extension).

## License

remama is released under the Apache License 2.0 (see `LICENSE`), the same license as ASReview LAB.

- Copyright 2026 The remama authors.
- Portions derived from ASReview LAB: Copyright 2019 The ASReview Authors. All rights reserved. Licensed under the Apache License 2.0.
