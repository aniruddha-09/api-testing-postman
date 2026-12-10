# Restful-Booker API Test Suite

> A production-ready API testing portfolio project.

[![Newman API Tests](https://github.com/aniruddha-09/api-testing-postman/actions/workflows/newman.yml/badge.svg)](https://github.com/aniruddha-09/api-testing-postman/actions/workflows/newman.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![API: Restful-Booker](https://img.shields.io/badge/API-Restful--Booker-orange)](https://restful-booker.herokuapp.com)

---

## Overview

This repository demonstrates professional-grade API testing skills applied to the [Restful-Booker](https://restful-booker.herokuapp.com) practice API — a publicly available REST API for QA practice, maintained by [Mark Winteringham](https://www.mwtestconsultancy.co.uk/).

The test suite covers authentication, full CRUD operations, boundary conditions, negative scenarios, security edge cases, and chained request workflows — all structured for automated execution via **Newman** from the command line or in a **GitHub Actions** CI pipeline.

---

## What I Tested

### Endpoints

| Endpoint | Methods Covered |
|----------|----------------|
| `/ping` | GET |
| `/auth` | POST (valid, wrong password, empty body, missing username, missing password, unknown username) |
| `/booking` | GET (list, filtered), POST (valid, boundary, negative) |
| `/booking/:id` | GET, PUT, PATCH, DELETE |

### Test Types

| Type | Count | Description |
|------|-------|-------------|
| ✅ Positive | 10 | Happy-path scenarios from the API docs |
| ❌ Negative | 10 | Invalid inputs, missing fields, wrong types, `Accept: text/plain` |
| 🔐 Auth | 10 | Token creation, cookie auth, Basic Auth, Bearer rejection, invalid/missing auth |
| 📐 Boundary | 3 | Price = 0, price = 9999 in the CSV, very long strings |
| 🔍 Schema | 28 | JSON schema checks on the create and update responses |
| 🧪 Data-Driven | 8 rows | CSV-driven booking creation (see below) |
| 🔗 Chained | Yes | `token` → `bookingId` linked across folders end-to-end |
| ⏱ Response time | Every request | Collection test: under 3000 ms. The new requests repeat that check in the request script. |

**Total requests in collection: 33**

---

## Technologies

| Tool | Purpose |
|------|---------|
| [Postman](https://www.postman.com/) | Collection authoring and manual execution |
| [Newman](https://www.npmjs.com/package/newman) | CLI/headless test runner |
| [newman-reporter-htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra) | Rich HTML test reports |
| [GitHub Actions](https://docs.github.com/en/actions) | CI pipeline (push to `main` + manual dispatch) |
| Node.js / npm | Runtime and package manager |
| Git | Version control (one commit per step) |

---

## Repository Structure

```
api-testing-postman/
├── .github/
│   └── workflows/
│       └── newman.yml               # CI pipeline (push to main / manual)
├── collections/
│   └── restful-booker.postman_collection.json  # Postman v2.1 collection (33 requests)
├── data/
│   └── bookings.csv                 # 8-row CSV for data-driven testing
├── docs/
│   ├── api-test-plan.md             # Test plan, scope, risks, approach
│   ├── api-test-cases.md            # Full test case table (API-001 to API-028)
│   └── findings.md                  # Findings from the 10 December 2026 Newman run
├── environments/
│   └── restful-booker.postman_environment.json  # Env vars: baseUrl, token, bookingId
├── reports/
│   └── .gitkeep                     # Reports folder tracked in Git
│                                    # (newman-report.html added here after test run)
├── .gitignore
├── LICENSE                          # MIT
├── package.json                     # npm scripts and devDependencies
└── README.md                        # This file
```

---

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node.js)
- (Optional) [Postman Desktop](https://www.postman.com/downloads/) for manual exploration

### 1. Clone and Install

```bash
git clone https://github.com/aniruddha-09/api-testing-postman.git
cd api-testing-postman
npm install
```

### 2. Run All Tests (CLI output only)

```bash
npm test
```

### 3. Run Tests and Generate HTML Report

```bash
npm run test:report
```

Then open **`reports/newman-report.html`** in your browser for a visual, shareable test report.

### 4. Import into Postman (Manual Run)

1. Open Postman Desktop.
2. **Import** → select `collections/restful-booker.postman_collection.json`.
3. **Import** → select `environments/restful-booker.postman_environment.json`.
4. Select the **"Restful-Booker Environment"** from the environment picker.
5. Run the collection using **Collection Runner** in order (top to bottom).

> ⚠️ **Important:** Run requests top-to-bottom. The Auth folder sets `{{token}}`; the Create folder sets `{{bookingId}}`; both are required by later folders.

---

## Data-Driven Testing

The `data/bookings.csv` file contains **8 rows** of varied booking data:

| Names | Price range | Dates | Additional needs |
|-------|-------------|-------|-----------------|
| Mixed international names | 0, 1, 75, 89, 120, 250, 450, 9999 | 2025 various | Breakfast, Dinner, Spa, None… |

### Run with CSV data:

```bash
npm run test:data
```

This runs the full collection **once per CSV row** (8 iterations), substituting each row's values into the request body using `{{firstname}}`, `{{totalprice}}`, etc. variables. The generated report is saved to `reports/newman-data-report.html`.

> **Note on the data-driven approach:** The current collection uses `{{$randomFirstName}}` in the Create request for its main happy-path test. To fully use the CSV, import the CSV variables in the relevant request body or create a dedicated data-driven folder. See `docs/api-test-plan.md` for the approach explanation.

---

## Results

I ran `npm run test:report` on 10 December 2026 against https://restful-booker.herokuapp.com.

| Metric | Value |
|--------|-------|
| Iterations | 1 |
| Requests | 33 |
| Assertions | **136** |
| Failures | **0** |
| Total Duration | 887 ms |
| Avg Response Time | 7 ms |
| Min / Max Response | 5 ms / 50 ms |
| Data Received | 22.83 kB |

`GET /ping` was the slowest call, at 50 ms. The collection-level assertion still allows 3000 ms, because this host has no latency guarantee.

> 📄 **[View the HTML report: `reports/newman-report.html`](reports/newman-report.html)**
> Open the file locally in any browser after cloning the repo. The report leaves out `Cookie` and `Authorization` headers, and it hides the body of the successful auth call, so the saved file does not contain the token.

---

## Key Findings

The detail, with status codes and response bodies, is in [`docs/findings.md`](docs/findings.md). These are the points I would tell someone before they trust the status codes in the docs:

- `GET /ping` and a successful `DELETE /booking/:id` both returned **201** with the body `Created`. The apidoc examples say 201 for both. I then `GET` the deleted id and received **404**.
- Every failed `POST /auth` I sent in the suite returned **200** and exactly `{"reason":"Bad credentials"}`. Wrong password, empty body, missing username, missing password, and an unknown username all looked the same, and none of them returned a token.
- `POST /booking` with a missing `firstname`, with the wrong JSON types, or with `{}` returned **500** and the plain-text body `Internal Server Error`. There was no stack trace. The assertions allow that 500 so the suite stays green, and the report shows the 500.
- `GET /booking/796` with `Accept: text/plain` returned **418** and the body `I'm a Teapot`. The same booking with `Accept: application/json` returned **200**. `GET /booking` with `Accept: application/xml` still returned a JSON array.
- A valid token in `Authorization: Bearer` was rejected with **403** and the body `Forbidden`. The cookie token and Basic auth both updated booking 796.
- A 1006-character `firstname` was stored in full (booking 803, **200**). Names containing `<>&"';` and `!@#$%^*()` were stored as sent (booking 804, **200**). I deleted both after the run.
- On this run the created booking was **796** (Wilburn Hilpert, `totalprice` 150). Filter returned `[{"bookingid":796}]`. After delete, `GET /booking/796` returned **404**.

---

## What I Learned

I ran the collection from top to bottom and the chain held. `POST /auth` wrote `token`, `POST /booking` wrote `bookingId` 796, and the update, Bearer, and delete requests used that id. The `GET` after delete was a 404, which is the check I wanted on the cleanup step.

The schema assertions passed on the create response and on the cookie `PUT` response. They would have failed if `totalprice` had come back as a string or if `bookingdates` had been missing. They do not catch the 500s, because those responses are not JSON.

Reading the apidoc file changed how I label a result. Ping and delete really do document 201, so I treat those as the API's contract. The same file never mentions `{"reason":"Bad credentials"}`, 418, or 500. Those are things I measured. A test title can also drift away from the assertion: one of mine said the missing-field call was not a server error while the assertion allowed 500, and the call returned 500. I renamed it to the status codes the assertion actually accepts.

Newman runs collection-level tests on every request. One response-time check there covers the whole suite, and I still put an explicit under-3000 ms check on the new auth and 418 requests so the limit sits next to the scenario. 3000 ms is deliberately loose. This run's maximum was 50 ms, and I am not going to tighten it against a shared host that can stall.

The status badge has to point at `.github/workflows/newman.yml` on this repository. A shields.io badge that only says "Newman" stays green even when the workflow fails. The workflow runs on push to `main` and on manual dispatch, which matches the decision to avoid a schedule against a public API.

---

## A Note on Traffic and Shared API Ethics

This test suite interacts with a **free, shared public API**. I've taken the following steps to be a responsible API consumer:

- ✅ **No load or stress tests** — only a single sequential run.
- ✅ **No automated schedules** — CI triggers only on push to `main` or manual dispatch.
- ✅ **Data cleanup** — every test that creates a booking deletes it at the end of the run.
- ✅ **No scraping** — only the requests needed for test coverage.
- ✅ **No editing third-party data** — negative auth tests use booking `id=1` (a pre-existing booking) only to verify the 403 gate; the deletion test only deletes the booking we created.

---

## Contact

- 💼 **LinkedIn:** [linkedin.com/in/aniruddhayadav12](https://linkedin.com/in/aniruddhayadav12)


---

*This is a portfolio project created to demonstrate API testing skills. The Restful-Booker API is a public practice API by [Mark Winteringham](https://www.mwtestconsultancy.co.uk/).*
