# Parity checklist (Spec 0007, S05 / M9)

Which features of the old app (the frozen ASReview fork, snapshot of 2026-12-03) must work in remama **on the day of the cutover**, which can come **later**, and which are **dropped**.

How to fill it in: write `day one`, `later` or `drop` in the **Decision** column. The **Suggestion** column is Claude's proposal with a short reason; it decides nothing. **Writes** says whether the feature changes data: a feature that writes and is marked `later` means users can't do that thing for a while, while a read-only feature marked `later` only means they can't look at something.

Sources: 107 HTTP routes (`webapp/app.py`, `_api/auth.py`, `_api/admin.py`, `_api/team.py`, `_api/projects.py`), the React screens under `webapp/src`, the CLI entry points in `pyproject.toml`, and the background processes (`llm-worker`, `task-manager`, the Zotero sync thread).

## A. Accounts and sign-in

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| A1 | Sign in with email and password | – | `POST /signin`, AuthPage | **day one** | |
| A2 | Sign out | – | `DELETE /signout` | **day one** | |
| A3 | Forgot password / reset by email | yes | `/forgot_password`, `/reset_password` | **day one**: every user resets at cutover (D28) | |
| A4 | Send email (reset, confirmation) | – | `MAIL_*` config, `_authentication/utils.py` | **day one**: needed by A3 | |
| A5 | Self sign-up | yes | `POST /signup`, SignUpForm | later: administrators create users until then (B2) | |
| A6 | Email confirmation of new accounts | yes | `/confirm_account`, `EMAIL_VERIFICATION` | later, together with A5 | |
| A7 | Sign in with ORCID, GitHub or Google (OAuth) | yes | `/oauth_callback`, `oauth_handler.py` | later: ORCID is worth having for researchers | |
| A8 | View and edit own profile (name, email) | yes | `/get_profile`, `/update_profile`, ProfilePage | **day one**, name and email only | |
| A9 | Delete own account | yes | `DELETE /delete_account` | later; needed eventually for data-protection requests | |
| A10 | Privacy policy and terms links | – | HelpPrivacyTermsButton, OAuthTermsDialog | **day one**: a hosted service for research groups needs them | |

## B. Administration

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| B1 | List users, view a user | – | `GET /admin/users`, `GET /admin/users/<id>` | **day one** | |
| B2 | Create and edit users | yes | `POST /admin/users`, `PUT /admin/users/<id>`, UserFormDialog | **day one**: replaces self sign-up at first | |
| B3 | Bulk import users from CSV | yes | `/admin/users/bulk-import`, CSVImportDialog | later | |
| B4 | Delete users (single and batch) | yes | `DELETE /admin/users/<id>`, `/users/batch-delete` | later | |
| B5 | Overview of all projects | – | `GET /admin/projects` | later | |
| B6 | Batch delete projects | yes | `/admin/projects/batch-delete` | later | |
| B7 | Transfer project ownership | yes | `/admin/projects/<id>/transfer-ownership` | later | |
| B8 | Add a member to any project | yes | `/admin/projects/<id>/add-member` | later: invitation links (D2) cover it | |
| B9 | Training queue status and reset | yes | `/admin/task-queue-status`, `/task-queue-reset`, TrainingQueueComponent | drop: replaced by Postgres queues, systemd and ntfy alerts | |
| B10 | Enable the LLM for a project (administrators only) | yes | new (F16) | **day one**: replaces per-project keys (D5) | |
| B11 | Billing accounts (research groups) | yes | new (D6) | later: only the table on day one; nothing bills yet | |

## C. Projects

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| C1 | Project list (dashboard) | – | `GET /projects`, ProjectsOverview, ProjectCard | **day one** | |
| C2 | **Create a project from a Zotero group** | yes | new (F25) | **day one**: without it, no new projects can be created | |
| C3 | Create a project from a file (CSV, RIS, TSV, XLSX) | yes | `POST /projects/create`, `/dataset_readers`, DatasetFromFile | drop (F25); migrated projects keep their data | |
| C4 | Create a project from a URL | yes | `/resolve_uri`, DatasetFromURI | drop (F25) | |
| C5 | Create a project from an OpenAlex search | yes | DatasetFromSearch ("Search in OpenAlex") | drop (F25) | |
| C6 | Create a project from demo or benchmark datasets (Synergy) | yes | `GET /datasets`, DatasetFromEntryPoint | drop | |
| C7 | View and edit project info (name, description) | yes | `GET/PUT /projects/<id>/info`, ProjectRenameDialog | **day one** | |
| C8 | Delete a project | yes | `DELETE /projects/<id>/delete`, ProjectDeleteDialog | later | |
| C9 | Export the results as a dataset (CSV, TSV, RIS, XLSX, with labels) | – | `/export_dataset`, `/dataset_writer`, ExportDialog | **day one** as CSV and XLSX: users need their results | |
| C10 | Export a whole project as a file | – | `/export_project` | later (without secrets, D4) | |
| C11 | Import a project file | yes | `POST /projects/import`, ImportProject | later; old exports go through the built-in import | |
| C12 | Upgrade old projects | yes | `PUT /upgrade/projects` | drop: the built-in import replaces it | |
| C13 | Simulation projects and pages | yes | `/simulations` routes, `simulate` CLI | drop (non-goal) | |
| C14 | Project data view (the records table) | – | `GET /projects/<id>/data` | later | |
| C15 | Search records in a project | – | `GET /projects/<id>/search`, PriorSearch | later | |

## D. Team

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| D1 | List a project's members | – | `GET /projects/<id>/users`, TeamPage | **day one** | |
| D2 | Invitation link: create, revoke, preview, join | yes | `/invitation-link`, `/invitation-link/generate`, `/team/join/preview`, `/team/join`, JoinProject | **day one**: the way people get into projects | |
| D3 | Remove a member, leave a project | yes | `DELETE /projects/<id>/users/<user_id>` | **day one** | |

## E. Screening (review page)

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| E1 | Get the next record (checkout, assignment between reviewers) | yes | `GET /get_record`, ReviewPage | **day one** | |
| E2 | Heartbeat: keep a record assigned while it's open | yes | `POST /record/<id>/heartbeat` | **day one**: needed for E1 with several reviewers | |
| E3 | Label a record (relevant / not relevant) | yes | `POST/PUT /record/<id>`, RecordCardLabeler | **day one** | |
| E4 | Tags on a record (tag groups, free text) | yes | same route, TagsTable | **day one** | |
| E5 | Lists on a record | yes | same route | **day one** | |
| E6 | Notes on a record | yes | `PUT /record/<id>/note` | **day one** | |
| E7 | Conflict protection on every save (0003) | yes | new in remama | **day one** (S09) | |
| E8 | LLM pre-fill: show the result, apply it, reprocess | yes | `/record/<id>/llm`, `/apply_llm`, `/reprocess`, LlmResultCard, CriteriaPanel | **day one**: the fork's core feature | |
| E9 | View a record's PDF from Zotero | – | `GET /record/<id>/attachment` | **day one** | |
| E10 | Upload, replace or delete a record's PDF (writes to Zotero) | yes | `/upload_pdf`, `PUT/DELETE /record/<id>/pdf` | later: PDFs can be attached in Zotero meanwhile | |
| E11 | Keyword highlighting in titles and abstracts | yes | `GET/PUT /highlights`, HighlightCard | later | |
| E12 | Model training status on the review page | – | `/train`, `/status`, `/training_progress`, ReviewPageTraining | later: the ranker runs in the background | |
| E13 | Stopping suggestion and "stopping reached" dialog | yes | `/stopping`, StoppingSuggestion, StoppingReachedDialog | later | |

## F. Collection

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| F1 | Collection tabs (relevant, not relevant, all, unlabeled), filters, pagination | – | `/labeled`, `/labeled_stats`, LabeledRecord, Filter | **day one** | |
| F2 | Live snapshot: banner and cheap refresh (0001) | – | `/labeled/changes`, `/labeled/ids`, `/records`, collectionModel | **day one** (S10) | |
| F3 | Edit decisions, tags, lists and notes from the Collection | yes | RecordCardLabeler in the Collection | **day one** | |
| F4 | Prior-knowledge history | – | LabelHistoryPrior | later | |

## G. Analytics

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| G1 | Progress figures (counts per label) | – | `/progress`, `/labeled_stats`, ReviewProgress | **day one** | |
| G2 | Charts: recall, progress density, distance pattern, dataset, labelling history | – | `/progress_data`, `/metrics`, the chart components | later | |
| G3 | Time saved card | – | TimeSavedCard | drop | |
| G4 | Word counts of relevant records | – | `/wordcounts`, WordCounts | drop | |
| G5 | Share, cite and community dialogs | – | ShareFabAction, CiteDialog, CommunityDialog | drop: ASReview branding | |

## H. Project configuration

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| H1 | Tag groups editor | yes | `/tags` routes, TagCard | **day one** | |
| H2 | Lists editor | yes | `/lists` routes, ListCard | **day one** | |
| H3 | Zotero settings: group, key, validate, remove | yes | `/zotero` routes, ScreeningCard | **day one** | |
| H4 | LLM settings: model, criteria prompt (without keys, D5) | yes | `/llm_settings`, `/llm_models`, LlmSettingsCard | **day one** | |
| H5 | Model choice for the ranker | yes | `/learners`, `/learner`, ModelCard | later: the ranker's default model is used | |
| H6 | Prior knowledge: search and mark records before screening | yes | AddPriorKnowledge, PriorCard | later | |

## I. Background processes

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| I1 | LLM worker (full-text evaluation) | yes | `llm-worker` | **day one** (S13) | |
| I2 | Zotero attachment sync | yes | sync thread in the LLM worker | **day one**, in its efficient form (S12) | |
| I3 | Ranker: re-rank after new labels | yes | `task-manager`, training queue | **day one** (S15) | |

## J. Command line

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| J1 | `lab`: start the web app | – | entry point `lab` | drop: systemd starts services | |
| J2 | `auth-tool`: create the database, add users, reset passwords, list users | yes | entry point `auth-tool` | later: the admin pages cover it; a small CLI may still help | |
| J3 | `simulate` | yes | entry point `simulate` | drop (C13) | |
| J4 | `algorithms`: list models | – | entry point `algorithms` | drop | |
| J5 | `migrate`: legacy migrations | yes | entry point `migrate` | drop: the built-in import replaces it | |

## K. Interface and the rest

| ID | Feature | Writes | In the old app | Suggestion | Decision |
|---|---|---|---|---|---|
| K1 | Display settings: dark mode, font size, landscape view, expand abstracts, show model info | – | SettingsDialog | later | |
| K2 | Installable app and offline page (PWA): service worker, manifest | – | `/service-worker.js`, `/app.webmanifest`, `/offline.html` | later | |
| K3 | Favicons and social preview image | – | `/favicon*`, `/social-preview.png` | **day one** with the new brand | |
| K4 | Help pop-ups | – | HelpPopover | later | |
| K5 | The Elas game (easter egg) | – | ElasGame | drop: ASReview's mascot | |

## Totals of the suggestions

80 features: day one 37 · later 28 · drop 15. Your decisions will change these.
