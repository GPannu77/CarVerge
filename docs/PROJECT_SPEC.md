# Carverge: Project Spec

Version 0.2.2 · 30 December 2026

This is our one source of truth. Changes need a pull request approved by both developers. Supporting files (API contract, codebook, data notes) are linked from here, and this spec wins if they disagree.

**Approved** means agreed. **Proposed** means recommended but not yet confirmed by both. **Open** means not yet known or decided. A label on a heading covers the whole section unless a line says otherwise.

## 1. Product (Approved)

**Bring the used cars you’re considering. See what’s known about each, what isn’t, and what to do before you pay.**

- For used-car buyers in Ontario who aren’t car experts, especially people comparing several cars.
- It is not a vehicle history report, an appraisal or a listings site.

## 2. Goals and constraints (Approved)

| Item | Decision |
|---|---|
| Goals | Internship portfolio, with the business option kept open |
| Team | Two developers. React, Flask and SQL: 3/5. ML: 2/5 |
| Stack | React, Flask REST API, MySQL, pandas, scikit-learn |
| Budget | $0 a month for data and hosting |
| Deadline | None |
| Hours per week | Open |

Business check (Proposed): the business case is unproven. After M3, about 10 real buyers try it, and we find out whether they compare a second car or share their list.

## 3. Release 1 scope (scope Approved; “done when” detail Proposed)

| ID | Feature | Done when |
|---|---|---|
| F1 | Add a car by VIN or year/make/model, with asking price (CAD) and odometer (km) | A VIN that isn’t 17 valid characters (no I, O or Q) is rejected with a reason; a failed check digit warns; a car without a VIN can be added |
| F2 | Vehicle page with decoded specs | Gaps say “unknown”; values show their source and date (section 6) |
| F3 | Recall campaigns for the model year | Shows one of the four states in section 8 |
| F4 | Compare up to 3 cars, saved under a private, read-only share link | Meets section 10 |
| F5 | Printable seller questions and inspection checklist | Rules use model year, km and recall results; each item says why it appears; missing inputs are stated, not guessed |
| F6 | “What we couldn’t check” | Covers accident history, liens, recall applicability and repair, and price fairness, with where to check each |
| F7 | Reported Complaint Themes (ML) | Meets section 11 |

Not in release 1: accounts, notes or comment fields, alerts, price estimates, recommendations, anomaly or scam flags, US market, dealers, payments.

Not planned without new data: vehicle history, reliability or repair-cost prediction.

## 4. Shared contracts and dependencies

Rule (Approved): both developers approve a shared interface before either builds against it independently. Changing one needs the same approval.

| ID | Contract (Proposed) | Covers | Used by | Approve by |
|---|---|---|---|---|
| C1 | Vehicle and shortlist data model | Decoded and entered fields, sources, dates, units | F1–F5, F7 | M1 |
| C2 | API contract | Endpoints, request and response shapes, errors | All features | M1 |
| C3 | Recall result | The four states, campaign fields, data date, matched model name | F3, F5, F6 | M1 |
| C4 | Complaint result | Display states, themes or categories, counts, version, data date | F7 | Before F7 is built |

| Feature | Owner | Depends on |
|---|---|---|
| F1 | A | C1, C2 |
| F2 | A | F1, C1 |
| F3 | A | F1 (year, make, model), recall import, C3 |
| F4 | B | C1 (vehicle data model), C2, F1 |
| F5 | B | Model year and km from F1; recall results through C3. Does not depend on F7 |
| F6 | B | C3 |
| F7 | Both | C1, C4, complaint import |

B builds F4–F6 against example data that matches the approved contracts, then switches to real data from A’s features. Milestones set the order things go live, not the order work starts.

## 5. VIN decoding (Proposed)

NHTSA’s vPIC is US-market-oriented. It holds foreign vehicle information only where the maker registered it for US sale, use or import ([NHTSA FAQ](https://vpic.nhtsa.dot.gov/api/Home/Index/FAQ)). Canadian models and trims may be missing or wrong.

M0 test (Approved): decode about 50 VINs from real Ontario listings, across makes and years, including a few models not sold in the US (such as Nissan Micra, Acura CSX or Chevrolet Orlando). For each, record:

- vPIC’s error code
- whether year, make and model match the listing
- whether trim, engine, transmission, drivetrain and fuel are missing, present or visibly wrong

We decide what to show, and any fallback, after seeing the results. Each decode is stored once per VIN with its date and error code. If decoding fails, the user can add the car by year/make/model.

## 6. Provenance, units and time (requirement Approved; details Proposed)

| Source type | Label shown | Stored with it |
|---|---|---|
| Entered | “Entered by you” (to visitors: “Entered by the list owner”) | Date entered or changed |
| Decoded | “NHTSA vPIC” | Retrieval date |
| Imported | “Transport Canada” or “NHTSA complaints” | Source file date and import date |
| Computed | “Carverge rule” or “Grouped by Carverge” | Rule or model version, data date |
| Missing | “Unknown” | Never shown as zero or blank |

- The API returns the source with each value; the front end never guesses it.
- Entered values never overwrite decoded ones. Decoded vehicle data is shared by VIN; price and km belong to one entry in one list.
- Price is in Canadian dollars, stored as whole cents and shown as CA$.
- Distance is in whole kilometres. Release 1 does not convert miles, and the input is labelled km.
- Times are stored in UTC and shown in Ontario time.

## 7. Data sources (Proposed)

| Source | Use | Terms and limits |
|---|---|---|
| [NHTSA vPIC](https://vpic.nhtsa.dot.gov/api/) | VIN decoding | Free, no key. Has [rate limits](https://vpic.nhtsa.dot.gov/Downloads), so we cache each VIN |
| [Transport Canada recalls](https://open.canada.ca/data/en/dataset/1ec92326-47ef-4110-b7ca-959fab03f96d) | Recalls | [Open Government Licence](https://open.canada.ca/en/open-government-licence-canada), credit required |
| [NHTSA complaints](https://www.nhtsa.gov/nhtsa-datasets-and-apis) | F7 | [Listed as US public domain](https://catalog.data.gov/dataset/nhtsas-office-of-defects-investigation-odi-complaints). Contains personal information (section 12) |
| [2023 Toronto listings](https://www.kaggle.com/datasets/farhanhossein/used-vehicles-for-sale) | Notebook only (section 13) | Non-commercial licence |

Links only: [UVIP](https://www.ontario.ca/page/used-vehicle-information-package), [CARFAX recall check](https://www.carfax.ca/tools/recall-check), makers’ VIN lookups, and [Cardog](https://cardog.app) for price checks.

Not used: the standard terms of [OmniaAuto](https://omniaauto.ca/terms) and [MarketCheck](https://www.marketcheck.com/terms-of-service) don’t allow what we’d need.

## 8. Recall matching and limits (limits Approved; method Proposed)

Transport Canada’s files list campaigns by make, model and model year. They have no VIN column and no repair-status column. A listed model year does not mean a particular car is affected.

Carverge never says that a recall applies to a VIN, is open or was repaired, that there are no recalls, or that a car is safe.

| State | When | Message |
|---|---|---|
| Found | Rows match make, model and year | “Transport Canada lists N campaigns for this model year. They may not apply to this car.” |
| None found | Make and model appear in the data, but not for this year | “No campaigns found for this model year in data dated [date]. This doesn’t guarantee there are none.” |
| Couldn’t match | Make and model match nothing | “We couldn’t match this model name, so we can’t say.” |
| Unavailable | No usable import, or a lookup error | “Recall information isn’t available right now.” |

Every state links to the maker’s VIN lookup and CARFAX’s recall check, and says to confirm applicability and repair with the maker or a dealer.

Matching:

- Normalize case, spacing and punctuation (“CR-V” and “CRV”), then require an exact normalized make, exact normalized model and exact model year.
- A hand-checked alias table covers known differences. One decoded model may map to several listed names, such as hybrid or performance variants. Every alias needs a written reason and a test; do not add an alias just to make a test pass.
- No automatic fuzzy matching. Show the matched Transport Canada make and model exactly as published.
- Matching can still miss variants, so no message implies completeness.
- Rows with no usable model year aren’t matched; the import counts them.

**Notification-type decision (Open; resolve in M0):** inspect the actual notification-type values in both published CSVs and read the Transport Canada data dictionary. The Open Government Portal says the Transport Canada API excludes “inconsequential” and “non-safety related” recall data; that statement alone does not prove that the bulk CSV has the same filter. Before F3 is implemented, document which notification types Transport Canada confirms are safety-related vehicle recalls. Do not silently assume that every row or every notification type belongs in F3. Preserve the source value in the audit; exclude unclassified types from the product until their meaning is confirmed. Also exclude non-vehicle categories from the car lookup. If the meaning remains unclear, ask Transport Canada and keep this decision Open rather than guessing.

## 9. Recall import (Proposed)

There are two overlapping files: the [full history](https://opendatatc.tc.canada.ca/vrdb_full_monthly.csv) and the [rolling 60-day file](https://opendatatc.tc.canada.ca/vrdb_60days_daily.csv). A recall has a row for each affected make, model and year.

Row key: recall number + make + model + year, as published. M0 checks that this is unique. If it isn’t, we add the field that tells rows apart.

Each run:

1. Download. Record the URL, download time, the file’s Last-Modified date (or download time if absent) and a SHA-256 checksum. Skip a file identical to the last one imported successfully.
2. Read with a CSV parser, because descriptions contain line breaks. Stop if the columns differ from those expected.
3. Stop if a full file has over 5% fewer rows than the last good one.
4. Insert or update the English fields by key, in batches. Running the same file twice changes nothing.
5. A row is overwritten only by a file with the same or a newer date.
6. After a successful full import, mark rows found in neither that file nor the latest 60-day file as absent from the latest successful import. Don’t delete them.
7. Log the run: file, timestamps, rows read, added, changed, unchanged, rejected and marked-absent, and success or error.

Each row keeps its source file and date, first seen, last seen, last changed and an `included_in_latest_import` flag. This flag only describes whether the row appears in the latest successful source import. It does not mean a recall campaign is open, active, unrepaired or applicable to a particular VIN. A failed run leaves earlier data usable and is safe to rerun.

A developer runs the import weekly; scheduling can come later. The app shows the source file’s date and warns if the last successful import is over 30 days old.

## 10. Share links (requirements Approved; mechanism Proposed)

Links must be unguessable and read-only for visitors, and revocable and deletable without accounts.

Each list has two random secrets:

- View link: read only. This is what gets shared.
- Manage link: change, revoke or delete. It stays in the creator’s browser, which offers to copy it as a private backup.

Access rules:

- Each secret is 32 bytes from a cryptographic random generator. The database stores only hashes.
- Secrets sit after # in the URL and reach the API in a request header, keeping them out of URL logs and referrer headers. We don’t log these headers.
- The view secret can only read its one list. Every change needs the manage secret. Tests prove this.
- No endpoint lists shortlists, and database IDs are never exposed. Wrong, revoked, deleted and expired links give the same “not found”.
- Rate limits on link lookups and list creation. HTTPS only, CORS limited to our front end, shared pages not indexed, no third-party scripts.

Revoking, deleting and expiry:

- The owner can replace the view link; the old one stops at once.
- The owner can delete the list, removing its entries, prices and km from the live database. Provider backups age out on their own schedule.
- A list expires 180 days after the owner’s last activity, which covers lost manage links. Expired lists stop loading at once and are erased during the weekly import run.

We collect no names, emails or contact details. The app says what a list stores, for how long, and how to delete it.

## 11. Reported Complaint Themes, F7 (Proposed)

### Meaning (Approved)

These are safety-related complaints that US consumers sent to NHTSA, grouped by the symptoms described. They are not verified mechanical failures, not representative failure rates, not Canadian data and not findings about the buyer’s car.

- On screen: “Based on N complaints from US consumers to NHTSA about this model year. Reports are unverified and don’t show how often cars fail.”
- Counts read “X of N complaints”, never a share of vehicles.
- The comparison view never ranks cars by complaint counts.
- Display states: themes; NHTSA categories (see outcome); no reports found (“This doesn’t mean there are no problems”); couldn’t match the model.

### Data preparation

- Keep vehicles only (PROD_TYPE V) and consumer sources only (CMPL_TYPE VOQ, IVOQ, EVOQ, MVOQ, MAVQ, MIVQ, SVOQ, LETR). This leaves out other and blank sources, including insurers, manufacturer early-warning reporting and recall investigations.
- One complaint = ODINO + make + model + year. The file repeats a complaint for each component, so merge those rows before counting or splitting.
- Remove exact-duplicate narratives and unknown model years (9999).
- Match make and model names as in section 8.

### Human labels

1. Write a short codebook before labelling. For every theme, record its name, definition, what belongs, what does not belong, and how to handle borderline examples. Include “other/unclear”. Use one primary theme per complaint for Release 1.
2. Both developers agree on the initial codebook, but do not use a model or an AI assistant to label real complaints.
3. Pilot (M0): both developers independently label the same approximately 100 unique complaints. Each person sees the complaint text only on their own computer and does not see the other person’s labels or any model output. Pilot complaints are kept out of both model development and final holdout scoring.
4. Do not upload, paste, email, commit or otherwise send complaint narratives to Claude, ChatGPT, GitHub, cloud spreadsheets or other outside services. The NHTSA file contains personal information. Each developer should download the same source snapshot independently and verify that its SHA-256 checksum matches. The raw file and any working copy containing narratives remain local.
5. Each developer keeps a separate local label file until both have finished. Do not push or share either label file early. A label file contains only the complaint identifier (ODINO), labeler ID, one primary theme and codebook version; it must not contain narrative text, copied excerpts, comments or hidden spreadsheet cells containing narratives.
6. After both label files are locked, combine the labels locally. Before discussing disagreements, calculate percent agreement and Cohen’s kappa overall and one-theme-versus-all-other per theme. Record the sample size and any theme that was too rare to evaluate meaningfully.
7. Discuss disagreements and update the codebook. If a definition changes materially, test the revised codebook on a fresh sample before wider labelling. Keep the original pilot labels and codebook version for the audit trail; do not silently rewrite them.
8. Later reference samples are also labelled twice independently, then reconciled into agreed reference labels.

Only the non-narrative label outputs and aggregate evaluation notes may go in Git. Raw complaint files, extracted working files and narratives never go in Git.

### Time-based holdout

Split by the date NHTSA received the complaint (LDATE). Earlier complaints are for development: fitting text features and clusters and choosing settings. Later complaints are the holdout: labelled by both of us before anyone sees model output on them, and scored once, after the method is frozen. We choose the cutoff from complaint volumes, before modelling.

### Method

scikit-learn with TF-IDF text features. Try clustering first. If the themes are messy, train a classifier on development labels only.

### Interpretability of clusters

- Separately, each of us names every cluster from its top words and a random sample, and marks it coherent, partly coherent or not.
- Intrusion test: a script shows several complaints from one cluster plus one from another. We try to spot the odd one out and compare our hit rate with chance.
- Stability: refit with other random seeds and samples, and report how much the groups change (adjusted Rand index).

### Baseline comparison

The baseline groups complaints by NHTSA’s top-level component (the text before the first colon), with no ML.

- On development data, give each group (component or cluster) its most common reference theme.
- On the holdout, score those predictions with macro-F1 and report the number of groups. A classifier is scored on its predictions directly.
- A complaint with several components counts as correct for the baseline if any of them matches, which favours the baseline.
- For each theme, note whether it yields a specific seller question or test-drive check.

### Pass rule (Open) and outcome (Proposed)

After the pilot, we decide which measures count and what margin over the baseline is enough. It is written here before anyone looks at holdout results.

If themes pass, show them. If not, F7 shows NHTSA’s component categories and counts, labelled as NHTSA’s, and we record the result. Everything is computed offline; only results go in the database. We write the theme names ourselves.

## 12. Complaint data privacy (requirement Approved; details Proposed)

The raw file has consumer locations, dealer contacts, the vehicle operator’s name and free-text narratives ([field list](https://static.nhtsa.gov/odi/ffdd/cmpl/CMPL.txt)). The loader reads by field number and stops if the layout differs from that list. Real complaint narratives are sensitive working data: do not send them to an AI assistant, an online spreadsheet, a shared drive or any other outside service. Both developers obtain the same source snapshot directly from NHTSA on their own computers; they compare its SHA-256 checksum and use the same sample-generation script so they can label the same complaints without transferring the raw file.

| Field # | Imported field | Purpose |
|---|---|---|
| 2 | ODINO | Group rows of one complaint |
| 4 | MAKETXT | Match the vehicle |
| 5 | MODELTXT | Match the vehicle |
| 6 | YEARTXT | Match the vehicle |
| 12 | COMPDESC | Baseline and categories |
| 17 | LDATE | Time split |
| 20 | CDESCR | Narrative, offline only |
| 21 | CMPL_TYPE | Keep consumer sources |
| 46 | PROD_TYPE | Keep vehicles |

All other fields are discarded, including consumer city and state (13, 14), partial VIN (15), purchase date (23), injuries, deaths and medical attention (10, 11, 48), tire ID (33), dealer details (41–45), state of incident (50) and operator name (51).

- Extract the allowed fields, then delete the raw download. Record its date and checksum.
- Treat narratives as personal information. They stay on our own computers: never committed to Git, uploaded to our database, shown in the app or sent to outside services, including AI tools.
- Before labelling or modelling, mask emails, phone numbers, full VINs and web addresses. Masking can miss things, so the rule above still applies.
- Before publishing, check that theme names contain no personal details.
- Tests use made-up complaint text.

## 13. Price-prediction notebook (Approved)

- Strictly educational, in a separate repository (Proposed).
- The product never imports its code, data or model, and none of its output appears in the app.
- It uses the 2023 Toronto listings, which we credit and don’t commit.
- A product price estimate can be proposed only if a suitable dataset and commercial rights to train on it and show results are established independently of the notebook, and approved as a change to this spec. It is not in release 1.

## 14. Architecture and hosting

| ID | Decision | Status | Reason |
|---|---|---|---|
| D1 | One app: React, Flask REST API, MySQL | Approved | Our stack; no need for separate services |
| D2 | Develop on local MySQL | Approved | Familiar and free |
| D3 | Host on Render, with TiDB Cloud Starter as the database | Proposed | Costs $0 |
| D4 | Import recall files instead of calling a live recall API | Proposed | Recall lookups don’t depend on an outside service at search time (VIN decoding still does) |
| D5 | No accounts in release 1 | Approved | Less security work |
| D6 | Only commercially usable data in the app | Proposed | Keeps the business option open |
| D7 | Integration tests run against MySQL and TiDB | Approved | They don’t behave identically |

### Compatibility

TiDB speaks MySQL’s protocol but is a different database ([compatibility](https://docs.pingcap.com/tidbcloud/mysql-compatibility), [constraints](https://docs.pingcap.com/tidb/stable/constraints/)).

| Difference | Our rule (Proposed) |
|---|---|
| TiDB’s default collation is case-sensitive (utf8mb4_bin); MySQL 8’s is not | Set character set and collation explicitly; normalise names in code |
| TiDB doesn’t enforce CHECK constraints by default | Validate in Flask; don’t rely on CHECK |
| No stored procedures, triggers, events or user-defined functions; limited full-text search; no spatial types | Don’t use them |
| Auto-increment IDs may not follow creation order | Never sort by ID to get order |
| Foreign keys are supported | Test them and their cascades anyway |

### Testing and hosting (Proposed)

- Both of us use MySQL 8.4 locally.
- CI runs database tests on MySQL 8.4 and on a separate TiDB Cloud Starter test instance, never production. Credentials live in GitHub secrets.
- Minimum database tests: migrations from empty, foreign keys, name matching regardless of case, a repeated recall import, list deletion.
- Render’s [free web service](https://render.com/docs/free) sleeps after 15 idle minutes and takes about a minute to wake.
- If TiDB proves unsuitable, Oracle Always Free offers real MySQL but needs a card and our own server. Aiven’s free MySQL has closed.
- Free tiers suit a demo, not a real business.

## 15. Team split (Approved)

| Who | Person | Owns |
|---|---|---|
| Developer A | You | F1–F3, VIN test, Transport Canada recall data audit/import, recall matching and aliases |
| Developer B | Your teammate | F4–F6, share-link security, NHTSA complaint extraction and initial data inspection |
| Both | Both developers | C1–C4, database schema, F7 and its human-label pilot, hosting and CI, and reviewing each other’s pull requests |

The existing GitHub repository is the shared project repository. Do not create a second repository. Each developer works on their own branch and opens a pull request; neither developer works directly on the default branch. Changes to this specification or shared contracts require approval from both developers. Each code pull request should be reviewed by the other developer before merge.

## 16. Milestones (milestones Approved; added conditions Proposed)

| ID | Milestone | Done when |
|---|---|---|
| M0 | Research | Section 17 is ticked off |
| M1 | Empty app online | React, Flask and the database work on the free hosts; tests run on both databases; C1–C3 approved |
| M2 | Add a car and see recalls | F1–F3 are live and on our resumes |
| M3 | Compare | F4–F6 are live; share-link tests pass |
| M4 | ML | Evaluation written up; F7 is live with themes or NHTSA categories |
| M5 | Polish | Security check done, README with screenshots, fresh setup works |

Tests are written inside each milestone, not at the end.

## 17. M0 tasks and working instructions (Proposed)

M0 is a research and validation milestone. The purpose is to understand the source files and prove the matching/label workflows before building production features. Do not build the live Flask endpoints, production database importer or customer-facing recall UI as part of these research tasks.

### 17.1 Developer A — Transport Canada recall files and matching

**Owner:** Developer A (you). **Status:** Not started. **Work mode:** local Python/pandas scripts in the existing repository; source CSVs stay outside Git.

#### Step 1 — Prepare the existing repository

1. Open the existing Carverge repository in your editor. Do not run `git init`, create another GitHub repository or push directly to the default branch.
2. In the terminal, run `git status`, `git branch --show-current` and `git remote -v`. Confirm which branch is the repository’s default branch in GitHub. If `git status` shows uncommitted work you do not understand, stop and ask before changing or deleting anything.
3. Update your local default branch from GitHub, then create your own task branch named `m0/transport-canada-a`. The Git workflow is documented in section 19.
4. Ask Claude to inspect the repository structure, Python environment, existing `.gitignore` and test setup before it creates or edits files. It must not overwrite existing project files without explaining the change first.

#### Step 2 — Download the official files outside the repository

Use the official Transport Canada resources linked below:

- Full monthly history CSV: <https://opendatatc.tc.canada.ca/vrdb_full_monthly.csv>
- Rolling 60-day CSV: <https://opendatatc.tc.canada.ca/vrdb_60days_daily.csv>
- Data dictionary: <https://opendatatc.blob.core.windows.net/opendatatc/recalls_variables.txt>
- Dataset description and licence: <https://open.canada.ca/data/en/dataset/1ec92326-47ef-4110-b7ca-959fab03f96d>

Save the downloads in a private local folder outside the Git repository, for example `Documents/Carverge-private-data/transport-canada/`. Do not place the full CSVs in the repository or commit them. In PowerShell, `Get-FileHash "<full-path-to-file.csv>" -Algorithm SHA256` calculates a file checksum and `Get-Item "<full-path-to-file.csv>" | Select-Object Name,Length,LastWriteTime` shows basic file metadata. Record each file’s download date/time, URL, available Last-Modified value, file size and SHA-256 checksum in a small text note that contains metadata only.

#### Step 3 — Inspect the data before writing matching logic

1. Read the official data dictionary. Do not guess the column names, column order, date format or encoding.
2. Use a Python script with pandas/a proper CSV parser to print the exact headers, row count, sample rows with descriptions truncated for the report, data types, unique values for category and notification type, and counts of missing make/model/year values. Keep the full source rows and comments local.
3. Confirm whether both files have the same columns and compatible formats. If the schema differs, stop and document the difference rather than forcing the files into one format.
4. Check that the dataset records relevant to cars can be distinguished from tires, child car seats and other non-car items. Record the exact source categories and decide which categories belong in the Carverge car lookup.
5. Inspect every distinct notification-type value and its row count. Compare the field meaning with the official dictionary and dataset documentation. The Portal description says the API excludes inconsequential and non-safety-related data, but do not assume that the bulk CSV applies the same exclusion. Ask Transport Canada if any value is ambiguous. Do not finalize the F3 filter while the meaning is unknown.

#### Step 4 — Validate the proposed row key

The proposed key is `recall number + make + model + model year`. Use the exact source column names identified in Step 3.

1. Count rows with a missing value in any proposed key field. Keep these in an audit count; do not silently turn missing values into strings such as `nan`.
2. Count duplicate groups using all proposed key fields. Do not just remove duplicates.
3. For every duplicate group, inspect which other source fields differ. Determine whether the rows are truly duplicate source records or separate records that need another field in the key.
4. If the key is not unique, propose the smallest additional source field that distinguishes the records, explain why it is stable, and get Developer B’s review before changing the shared specification or designing the database key.
5. Test that importing/reading the same file twice does not create a different result. This is an M0 validation only; the database upsert importer comes later.

#### Step 5 — Build and test make/model/year matching locally

1. Create a small local matcher that accepts make, model and model year and searches only the confirmed car-related, safety-recall rows.
2. Normalize text consistently: trim leading/trailing whitespace, make case consistent, and remove spacing/punctuation for comparison. For example, `CR-V` and `CRV` should normalize to the same comparison value. Do not remove meaningful letters or digits.
3. Require exact normalized make, exact normalized model and exact year. Do not use fuzzy matching, edit distance or “closest” model guesses.
4. Add a small, manually reviewed alias table only for known source-name differences. Every alias must record the Carverge make/model, the exact Transport Canada make/model, the reason for the mapping and a test. Do not automatically treat trims, hybrids or performance variants as the same vehicle unless the evidence supports it.
5. Run the matcher against the 50-vehicle Ontario VIN test from section 5, using the make/model/year from the original listing and the decoded values separately where available. Use a synthetic test ID in any tracked report; do not commit actual VINs or private listing details.
6. Test all four result states: `Found`; `None found` (make and model exist in the data but not for that year); `Couldn’t match` (make/model do not match); and `Unavailable` (simulate no usable import or a lookup error). Add unit tests for punctuation/case normalization, exact year handling, aliases and no-fuzzy-match behaviour.
7. For each match, show the exact Transport Canada make/model/year that matched. A match means only that a source row matches those attributes; it does not prove the recall applies to the VIN or that it is open, unrepaired or unresolved.

#### Step 6 — Write the M0 findings

Commit only scripts, tests and safe summary notes. The report should include:

- source URLs, download date/time, file size, Last-Modified (if available) and SHA-256 for both CSVs;
- exact column headers and any schema differences;
- row counts, car-category counts, notification-type counts, missing-key counts and duplicate-key counts;
- whether the proposed row key is unique and, if not, the evidence for a revised key;
- the notification-type/category decision and any unanswered question to Transport Canada;
- matching test totals, all failures/mismatches, the four-state test results and alias-table decisions;
- a recommendation for the next implementation step, clearly separated from facts observed in the source.

Do not include raw CSV rows, long recall descriptions, real VINs or private listing data in the report. Ask Developer B to review the pull request. Do not proceed to the production importer until the row key, source filters and matching rules are approved by both developers.

**Developer A task is done when:** both files and the dictionary have been inspected; the proposed key has been tested; notification/category values are understood or explicitly left Open; the matcher passes its tests; the 50-car test results are documented; and Developer B has reviewed the pull request.

### 17.2 Developer B — NHTSA complaint extraction and inspection

- [x] Extracted and inspected the NHTSA complaint data (reported complete by the team on 30 December 2026).
- [ ] Record the exact NHTSA source snapshot date and SHA-256 checksum. Keep the source file and all narrative-containing working files local; do not add them to Git.
- [ ] Give Developer A the source URL, snapshot date, checksum, extraction script/command and aggregate inspection notes. Do not send the raw file or complaint narratives.
- [ ] Confirm the extraction script reads only the field numbers listed in section 12, stops if the 51-field layout changes, filters by `PROD_TYPE` and `CMPL_TYPE` as specified in section 11, and produces no output containing fields that section 12 says to discard.
- [ ] Confirm repeated component rows are combined into one complaint key, conflicting rows are set aside and counted, exact duplicate narratives are handled as specified, unknown model years are excluded, and dates parse correctly.
- [ ] Produce aggregate counts by make/model/year and a list of common test models. The shared report must not contain narratives, names, locations, VINs or other discarded fields.

### 17.3 Both developers — independently label the ML pilot

**Status:** Not started. This task begins only after Developer B records the complaint source snapshot/checksum and both developers can reproduce the same cleaned sample locally.

1. **Agree on the rules first.** Read sections 11 and 12 together. Each developer should first review a small, separate set of cleaned complaints locally to understand the range of symptoms. Discuss the general categories and write the first codebook: theme name, definition, what belongs, what does not belong, boundary rules and `other/unclear`. Do not use the later 100-complaint pilot sample for this codebook discussion. Keep one primary label per complaint. Do not invent a theme list before reviewing the cleaned data locally.
2. **Use one identical source snapshot.** Each developer independently downloads the NHTSA source file to their own computer. Coordinate the downloads and compare SHA-256 checksums. If they differ, stop and coordinate a fresh download of the same published snapshot; do not label different snapshots and pretend they are the same sample.
3. **Generate one reproducible pilot sample.** Use the same extraction/cleaning script, sample-generation code, random seed and sample manifest. Target approximately 100 unique complaints, spread across the common test models where possible. Record the seed, sample size, model counts and source checksum. If fewer than approximately 100 eligible complaints exist, use the available number and record the limitation. The sample is for label-agreement practice, not a claim about how common failures are.
4. **Keep the pilot out of model scoring.** Mark the pilot complaint IDs in the manifest and exclude them from both model development and final holdout evaluation. This prevents the pilot from leaking into later evaluation.
5. **Label independently.** Each person labels the same IDs on their own computer using their own local copy of the complaint text. Do not discuss individual records while labelling. Do not look at the other person’s labels, and do not ask an AI tool to assign, suggest or verify labels for real complaints.
6. **Keep labels separate.** Save two separate local files. Each contains only `ODINO`, `labeler_id`, `theme` and `codebook_version`; no narrative text or excerpts. Do not push either file to GitHub until both people have finished and locked their labels.
7. **Measure agreement before discussing.** Combine the two non-narrative label files locally. Calculate percent agreement and Cohen’s kappa overall, plus a one-versus-rest kappa for each theme where the sample has enough examples. Report the number of complaints and labels in each theme. A rare theme may not have a meaningful per-theme score; say so instead of presenting a misleading number.
8. **Discuss and improve.** Review disagreements, clarify confusing definitions and update the codebook version. If a definition changes materially, label a fresh sample to check that both people interpret the revised rule similarly. Preserve the original pilot results as the record of the first codebook.
9. **Commit only safe outputs.** Once both label files are locked, commit only the non-narrative label files, codebook, sample manifest containing IDs only, agreement metrics and aggregate notes. Check the staged files before committing to make sure no narratives or personal data are included.

**Both-developer labelling task is done when:** the shared source checksum and sample manifest match; both independent label files are complete and were kept blind until locked; agreement metrics are calculated; disagreements and codebook changes are documented; and the committed artifacts contain no complaint narratives or other personal data.

### 17.4 Other M0 tasks

- [ ] B: ask OmniaAuto and MarketCheck about data rights for a possible later release only. Do not use their data in Release 1 unless written rights are obtained and the specification is changed by both developers.
- [ ] Both: try Cardog and CARFAX’s recall check and record what each lets a buyer check. Do not copy their content or imply Carverge has equivalent access.
- [ ] Both: talk to a few recent Ontario used-car buyers and record anonymized observations about their research process. Do not collect names or contact information in the project repository.
- [ ] Both: approve this specification and the M0 results through GitHub pull requests. Keep this document as the single source of truth.
## 18. Open questions

1. How many hours per week can each developer give, and what is the target weekly working rhythm?
2. What is the ML pass rule? Decide it after the pilot but before anyone views holdout model results.
3. What development/holdout cutoff date and minimum complaint volume are supported by the inspected data? Choose before modelling.
4. Is one primary theme per complaint still appropriate after the pilot, or is a separate multi-label design needed?
5. Is the proposed Transport Canada recall row key unique? If not, which source field makes it unique?
6. Which Transport Canada notification types are confirmed safety-related vehicle recalls, and which vehicle categories belong in the Carverge lookup?
7. What fields does vPIC commonly miss for Ontario vehicles, and what should be shown as unknown or entered manually?
8. Do share-link visitors see the full VIN? (Proposed: yes, so they can check recalls.)
9. Are 180-day expiry, the 30-day stale warning and the 5% full-file row-count drop limit right?
10. Which collation behaves the same on MySQL and TiDB? (Settle in M1.)

## 19. GitHub and Claude working rules (Proposed; confirm in this revision’s pull request)

### GitHub collaboration

The Carverge GitHub repository already exists. Use that repository; do not initialize or create another one. This workflow is proposed for both developers to approve in the pull request that adopts this revision.

1. **Before starting work:** open a terminal in the repository and run `git status`, `git branch --show-current` and `git remote -v`. Confirm the default branch name in GitHub. Most examples below use `main`; substitute the actual default branch if the repository uses another name.
2. **Start from the latest default branch:** only when your working tree is clean, run `git switch main` and `git pull --ff-only origin main` (replace `main` if needed).
3. **Create a separate task branch:** Developer A uses a branch such as `m0/transport-canada-a`; Developer B uses a different branch such as `m0/nhtsa-inspection-b`. Never both work on the same branch.
4. **Make and test a small change.** Before committing, run `git status` and `git diff`. Read the diff so you know exactly what is being changed. Stage only the intended files, for example `git add scripts/m0/inspect_transport_canada.py tests/`. Do not use `git add .` when raw data or private files might exist in the repository folder.
5. **Commit and push your branch:** run `git commit -m "M0: audit Transport Canada recall data"`, then `git push -u origin m0/transport-canada-a` (use your own branch name).
6. **Open a pull request on GitHub.** Explain what changed, how you tested it, and any known limitation. Ask the other developer to review it. Do not merge your own pull request without the other developer’s review.
7. **After the pull request is merged:** switch back to the default branch and run `git pull --ff-only origin main` before starting the next task.

If the working tree is not clean, a merge conflict appears, a command behaves unexpectedly, or you are unsure what a Git command will do, stop and ask for help. Never use `git reset --hard`, force-push, delete unfamiliar files or overwrite another developer’s work to “fix” a Git problem. Never commit raw data, complaint narratives, real VIN lists, credentials, `.env` files or database passwords.

### How Claude should help

Claude is a coding assistant and tutor, not the source of truth. This Markdown specification and the approved GitHub contracts are the source of truth.

- At the start of a task, attach this current specification and ask Claude to inspect the existing repository before proposing edits. It must not assume the repository is empty or replace the existing architecture.
- Work on one task at a time. For M0, first create a local inspection script and tests; do not jump ahead to production database tables, Flask routes or frontend screens.
- Ask Claude to explain what each file, command and important code block does, why it is needed, how to run it and how to verify its output. The developer doing the work must understand and be able to explain the code.
- Use PowerShell commands for the Windows development environment unless the developer says otherwise. Explain commands before asking the developer to run them.
- Claude may help write scripts using synthetic examples and aggregate metadata. It must never receive raw NHTSA complaint narratives or other personal data.
- Claude must not commit, push, merge, change Git history, delete source data or alter shared contracts unless the developer explicitly asks. Show a proposed diff before replacing an existing file.
- If the source data does not support a conclusion, Claude must say so and record the question as Open. It must not invent column names, notification-type meanings, recall coverage or test results.


## Change log

### 0.2.2 (30 December 2026)

- Assigned Developer A to the user and Developer B to the teammate; updated feature and M0 ownership.
- Marked Developer B’s NHTSA extraction/inspection task complete based on the team’s reported progress; added source-snapshot/checksum verification before the pilot.
- Replaced the high-level M0 checklist with step-by-step procedures, expected outputs and completion criteria for recall-file inspection, row-key validation, matching tests and independent complaint labelling.
- Clarified that M0 recall work is a local audit, not the production database importer.
- Added a required M0 decision on vehicle categories and notification types; the bulk CSV must not be assumed to have the same filters as the API.
- Clarified that import-presence flags do not mean a recall campaign is open, active or repaired.
- Added a privacy rule: complaint narratives must not be sent to Claude or other external services; both developers use the same source snapshot locally.
- Added the existing-repository GitHub branch/PR workflow and Claude tutoring rules.
- Removed the now-resolved Developer A/Developer B identity question.

### 0.2 (29 December 2026)

- Status: product, scope, stack, milestones and two-developer setup marked Approved after review of 0.1. The second developer confirms by approving this pull request.
- F7 renamed Reported Complaint Themes, with its meaning, wording, source filter and display states defined.
- Added the ML evaluation plan; the pass rule is deliberately left open.
- Added complaint-data privacy rules and the list of imported fields.
- Added the vPIC US-market limitation and a fuller Ontario VIN test.
- Added recall-matching limits and the four result states.
- Added the repeatable recall-import procedure.
- Added share-link security, revocation, deletion and expiry.
- Added MySQL/TiDB differences and testing on both.
- Added shared contracts and feature dependencies. F5 does not depend on F7.
- Added provenance, timestamp, CAD and kilometre rules.
- Price notebook separated from the product. This replaces 0.1’s line letting an estimate in if a provider gave free written permission.
- Milestones and features kept. For correctness and feasibility: “Research week” is now “Research” and includes a labelling pilot and row-key check; M1 adds contract approval and tests on both databases; M3 adds share-link tests; M4 can finish with NHTSA categories if themes don’t pass.
- Corrected 0.1’s claim that no outside service could fail during a search: VIN decoding is still live.
- Defined an invalid VIN, and stated that release 1 has no notes or comment fields.

### 0.1 (28 December 2026)

- Direction and constraints recorded; release 1, ML plan, hosting and team split proposed.