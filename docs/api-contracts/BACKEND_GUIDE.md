# Backend guide: the APIs and the workflow

For the app and website teams, and for whoever continues the backend. Contract version 0.1.4.

This page is the short way in. The exact contract is [`openapi.yaml`](openapi.yaml); the rules in full are in [`API_CONTRACT.md`](API_CONTRACT.md); running and testing the server is in [`backend/README.md`](../../backend/README.md). If any of them disagree, `openapi.yaml` wins.

## 1. Where everything is

| Folder or file | What it holds |
|---|---|
| [`backend/`](../../backend/) | The server code (FastAPI, Python 3.12). |
| [`docs/api-contracts/openapi.yaml`](openapi.yaml) | **The APIs.** Every request, response and field of the 32 operations. |
| [`docs/api-contracts/API_CONTRACT.md`](API_CONTRACT.md) | The same contract in words: the flows, the rules, the error codes. |
| [`docs/api-contracts/contract.html`](contract.html) | The contract as a page you open in a browser. |
| [`docs/api-contracts/mocks/`](mocks/) | 61 sample JSON files, one for each request and response. Build your screens on these now. |
| [`database/`](../../database/) | The 10 tables, their migrations and the diagram (ERD). |
| [`.github/workflows/backend-ci.yml`](../../.github/workflows/backend-ci.yml) | The checks that run on GitHub for every push and pull request. |

## 2. Run it on your computer

From the `backend` folder, with Python 3.12, on Windows:

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install --only-binary :all: --require-hashes -r requirements.lock
.venv\Scripts\python.exe scripts\init_dev.py
.venv\Scripts\python.exe run_dev.py
```

- Open **http://localhost:8000/api/v1/docs**. It lists every API and lets you try it: call `POST /auth/login`, press **Authorize**, paste the `access_token`, and every other call works from the page.
- `init_dev.py` creates a demo clinic with one admin and one doctor. Their sign-in details are written to `backend/data/dev_credentials.txt` on your own computer; they are not in git.
- The model files (27 MB) are not in git either. Without them everything works except the analysis: `GET /models/current` answers `503 model_unavailable`, and an upload is kept but its analysis fails with `model_unavailable`.

## 3. How to call it

| Rule | Detail |
|---|---|
| Address | `http://localhost:8000/api/v1` while developing. |
| Sign-in | Every call except `/health`, `/auth/register`, `/auth/login` and `/auth/refresh` needs the header `Authorization: Bearer <access_token>`. |
| Bodies | JSON. Only the photograph upload is `multipart/form-data`. |
| IDs and times | IDs are UUID strings. Times are UTC, like `2026-11-27T09:30:00Z`. Dates are `YYYY-MM-DD`. |
| Lists | Take `page` (from 1) and `page_size` (default 20, at most 100). They answer `{ items, page, page_size, total }`. |
| Empty fields | Sent as `null`, never left out. Ignore fields you do not know: new ones may be added. |
| Errors | Always `{ "error": { "code", "message" }, "request_id" }`. Decide by `error.code`, not by the text. |

## 4. The workflow

### Signing in

1. `POST /auth/login` returns an `access_token` (15 minutes), a `refresh_token` and the `user`. `user.role` (`patient`, `doctor` or `admin`) decides which screens to show.
2. When a call answers `401 token_expired`, call `POST /auth/refresh`, keep the new pair and repeat the call once. A refresh token works one time only. If the refresh fails too, go to the sign-in screen.
3. If `user.must_change_password` is `true` (a staff account made by an admin), show the change-password screen first: every other call answers `403 password_change_required` until `POST /me/password` succeeds.
4. Patients make their own account with `POST /auth/register`. Staff accounts are made by an admin with `POST /users`.
5. A new patient account sees nothing until it is linked to the patient's clinic record: staff create a code with `POST /patients/{id}/link-code`, give it to the patient in person, and the app sends it to `POST /me/link`. The code works once and lasts 24 hours.

### From photograph to signed report

| Step | Who | API | What happens |
|---|---|---|---|
| 1. Consent | Doctor | `POST /patients/{id}/consents` | The patient agrees to AI screening. Without it, an upload answers `403 consent_required`. |
| 2. Upload | Doctor | `POST /patients/{id}/scans` | Send `file` and `eye` (`right` or `left`). JPEG or PNG, at most 15 MB, shortest side 512 px. Answers `202` at once with the `scan` and an `analysis` in status `queued`. |
| 3. Wait | App | `GET /analyses/{id}` | Ask again after the seconds in the `Retry-After` header (2 if missing) until `status` is `completed` or `failed`. Stop after 60 seconds; the result is kept. |
| 4. Result | App | `GET /analyses/{id}` | `outcome` is `screened` (a suggestion, probability and heat map), `ungradable` (photo quality too low, with reasons) or `abstained` (not confident: needs the doctor). |
| 5. Review | Doctor | `GET /reports?status=draft`, `PATCH /reports/{id}` | A draft report is made automatically. The doctor adds an assessment and a recommendation. Each edit sends the report's `version`. |
| 6. Decide | Doctor | `POST /reports/{id}/decision` | `approve` signs it (it can never change again); `request_changes` sends it back with a comment. |
| 7. Patient | Patient | `GET /me/reports` | The patient sees signed reports only: the eye, the dates, the doctor, the result and the advice. Never a probability, heat map or draft. |

| Object | Status values |
|---|---|
| Analysis `status` | `queued` → `processing` → `completed` or `failed` |
| Analysis `outcome` | `null` until completed, then `screened`, `ungradable` or `abstained` |
| Report `status` | `draft` → `signed`, or `draft` → `changes_requested` → `draft` |

Inside the server, steps 2 to 4 are done by a worker: it checks the photo's quality, finds the optic disc, runs the model, calibrates the score, draws the Grad-CAM++ heat map and writes the draft report from a fixed template.

## 5. All 32 APIs

"Who" is the roles allowed; anyone else gets `403 forbidden`. Staff only ever see their own organisation's data.

| Method | Path | Who | What it does |
|---|---|---|---|
| `GET` | `/health` | Anyone | Liveness check |
| `GET` | `/models/current` | Doctor, Admin | The model version that new analyses will use |
| `GET` | `/dashboard` | Doctor, Admin | Counters for the doctor home screen |
| `POST` | `/auth/register` | Anyone | Create a patient account |
| `POST` | `/auth/login` | Anyone | Sign in with email and password |
| `POST` | `/auth/refresh` | Anyone | Exchange a refresh token for a new token pair |
| `POST` | `/auth/logout` | Signed in | Sign out and revoke the refresh token |
| `GET` | `/me` | Signed in | The signed-in user |
| `PATCH` | `/me` | Signed in | Update the signed-in user's name or phone |
| `POST` | `/me/password` | Signed in | Change the signed-in user's own password |
| `POST` | `/me/link` | Patient | Link the signed-in patient account to a clinic record with a one-time code |
| `GET` | `/organisation` | Doctor, Admin | The clinic or hospital the signed-in staff member belongs to |
| `GET` | `/users` | Admin | List staff accounts in the caller's organisation |
| `POST` | `/users` | Admin | Create a doctor or admin account in the caller's organisation |
| `GET` | `/patients` | Doctor, Admin | List patients of the caller's organisation |
| `POST` | `/patients` | Doctor, Admin | Add a patient to the caller's organisation |
| `GET` | `/patients/{patient_id}` | Doctor, Admin | One patient |
| `PATCH` | `/patients/{patient_id}` | Doctor, Admin | Update a patient's details |
| `POST` | `/patients/{patient_id}/link-code` | Doctor, Admin | Create a one-time code that links this record to the patient's own account |
| `GET` | `/patients/{patient_id}/consents` | Doctor, Admin | Consent history of a patient |
| `POST` | `/patients/{patient_id}/consents` | Doctor, Admin | Record that a patient gave or withdrew consent |
| `GET` | `/patients/{patient_id}/scans` | Doctor, Admin | Scan history of a patient |
| `POST` | `/patients/{patient_id}/scans` | Doctor, Admin | Upload a fundus photograph and queue it for analysis |
| `GET` | `/scans/{scan_id}` | Doctor, Admin | One scan with its newest analysis and its report status |
| `POST` | `/scans/{scan_id}/analyses` | Doctor, Admin | Run the current model again on a stored scan |
| `GET` | `/analyses/{analysis_id}` | Doctor, Admin | Status and result of one analysis (poll this) |
| `GET` | `/me/reports` | Patient | The signed-in patient's own signed reports |
| `GET` | `/reports` | Doctor, Admin | Reports of the caller's organisation (the doctor's work list) |
| `GET` | `/reports/{report_id}` | Doctor, Admin | One report with its scan and analysis |
| `PATCH` | `/reports/{report_id}` | Doctor | Edit the clinician part of an unsigned report |
| `POST` | `/reports/{report_id}/decision` | Doctor | Approve (sign) a report or request changes |
| `GET` | `/audit-logs` | Admin | Who read or changed what, in the caller's organisation |

## 6. Error codes the app must handle

| HTTP | `code` | What the app should do |
|---|---|---|
| 401 | `token_expired` | Refresh the token, then repeat the call once. |
| 401 | `unauthorized` / `invalid_credentials` | Go to sign-in / show a sign-in error. |
| 403 | `forbidden` | This role may not do it: hide the action. |
| 403 | `consent_required` | Open the consent screen. |
| 403 | `password_change_required` | Open the change-password screen. |
| 404 | `not_found` | Missing, or it belongs to another organisation. |
| 409 | `report_changed` | The report was rebuilt: load it again and show the new draft. |
| 409 | `report_incomplete` | Approve needs an assessment and a recommendation. |
| 409 | `report_already_signed` | Show it read-only. |
| 409 | `analysis_in_progress` | Keep waiting for the running analysis. |
| 413 / 415 | `file_too_large` / `unsupported_image_type` | Ask for a JPEG or PNG under 15 MB. |
| 422 | `validation_error` | Mark the fields listed in `details`. |
| 503 | `model_unavailable` | Screening is not available yet on this server. |

The full list is in section 6 of [`API_CONTRACT.md`](API_CONTRACT.md).

## 7. Building on it

### App and website teams

- Build the screens now from [`mocks/`](mocks/); section 9 of [`API_CONTRACT.md`](API_CONTRACT.md) lists which sample files each screen needs. When the server is running, swap the samples for real calls: the shapes are the same.
- Never show "You have glaucoma" or "Healthy". `prediction` is a screening suggestion for a doctor. Suggested words: "Referral suggested" and "No referral suggested".
- Read the threshold and the model's name from `GET /models/current`. Do not hard-code them.
- To ask for a change, name the API and the field. The backend side updates `openapi.yaml` and the samples.

### Backend: where to find things

| Path in `backend/` | What it holds |
|---|---|
| `app/api/` | The routes: auth, users, patients (with consent and link codes), scans, reports, system. |
| `app/schemas/` | Request and response bodies, matching the contract. |
| `app/models/` | The 10 database tables. The `analyses` table is also the job queue. |
| `app/services/` | audit, consent, report rules, storage (image files), worker (runs the model), `inference/` (the model pipeline). |
| `app/core/` | Settings, passwords and tokens, role checks, the one error shape, size limits. |
| `alembic/` | The migrations: every change to a table goes here. |
| `tests/` | The tests. Every response is checked against the contract. |

### Backend: adding or changing an API

1. Change [`openapi.yaml`](openapi.yaml) first and raise its version.
2. Run `python tools/make_mocks.py` and `python tools/check_contract.py` (it must print OK).
3. Add the body to `app/schemas/` and the route to `app/api/`, with the roles it allows.
4. If a table changes: edit `app/models/`, then `alembic revision --autogenerate`, and check it with `alembic check`.
5. Add tests in `tests/`, run `python -m pytest` and `ruff check .`, then open a pull request. GitHub runs the same checks on SQLite and PostgreSQL.

### Backend: what is next

| Next piece | Where it plugs in |
|---|---|
| Docker Compose with PostgreSQL | The tests already pass on PostgreSQL 16 on GitHub. Only the setting `GLAUCOCARE_DATABASE_URL` changes. |
| MinIO for the images | Images go through one class, `app/services/storage.py`. Replace that class. |
| Redis + Celery for the queue | Today the `analyses` table is the queue and `app/services/worker.py` takes jobs from it. |
| The project's model as its own service | The model is in `app/services/inference/`. It moves to `ai-services/fundus-service`. A model is a folder with `model.json`; the server reads every number from that file. |
| Two more roles (assistant, researcher) | Each route lists its roles; add the new ones there and in the contract. |

The model in the backend today is a stand-in used to prove the whole path works (it finds 47% of the glaucoma photographs in its own test). Do not present its results as the project's results.
