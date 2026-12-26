---
name: tableau-semantics-dx
description: >-
  Build, modify, and deploy Tableau Next semantic models using the Tableau
  Semantics DX pro-code workflow (Salesforce CLI + the "Salesforce Tableau
  Semantics" VS Code extension, model stored as JSON, versioned in git). Use
  whenever working with a retrieved semantic model folder (calculatedMeasurements.json,
  calculatedDimensions.json, metrics.json, dataObjects.json, model.json, relationships.json,
  etc.), authoring semantic calculated fields / metrics / field or table descriptions,
  deploying changes to a Salesforce Data 360 org, or debugging Semantics DX deploy errors.
  Also relevant for Tableau Pulse / Tableau Agent metadata quality.
---

# Tableau Semantics DX — Pro-Code Semantic Model Workflow

How to develop Tableau Next semantic models as code. The semantic model is retrieved
from a Salesforce Data 360 org as a folder of JSON files, edited locally, validated,
and deployed back. All steps are proven against a real Partner/OrgFarm demo org.

> ## READ FIRST — the deploy mechanics in this skill are superseded (2026-08-06)
>
> This skill still describes the **extension-driven, folder-and-full-model-PUT** workflow. That
> works, but it is no longer the best way, and the full PUT is genuinely dangerous: it is
> **full state**, so any item missing from the payload is **deleted on the org**.
>
> **Granular per-item endpoints exist.** You can create one object, one calc, one relationship
> without touching anything else:
> ```bash
> POST /ssot/semantic/models?                                # create a model (3 fields)
> POST /ssot/semantic/models/<model>/data-objects?           # add ONE object
> POST /ssot/semantic/models/<model>/relationships?
> POST /ssot/semantic/models/<model>/calculated-dimensions?  # …-measurements, metrics, groupings, parameters
> ```
> **For mechanics (create, read, add, deploy, delete), use `tabnext-semantic-model-skill`.**
> **For loading source data / data streams / DLOs / primary keys, use `tabnext-dataobject-skill`.**
>
> **What this skill is still the authority on:** formula syntax, calculated dimension and measure
> shape, metric rules (`aggregationType` matching, grain, filters, `isCumulative`), description
> authoring and the 255-char cap, geo roles, label hygiene, and the failure modes
> (silent deploy, lying validator, dimension hierarchies being destroyed by deploy).

## When to use
- Editing any file inside a retrieved `Semantic Models/<Model Name>/` folder.
- Adding/changing calculated measures, calculated dimensions, metrics, or descriptions.
- Deploying to the org, or diagnosing a failed deploy.
- Bulk metadata work (e.g., "add descriptions to a dozen fields at once").

## Start here — confirm the target (ask, don't assume)
Before retrieving or deploying, confirm three things with the user; ask if any is unstated and
never invent an org alias, folder path, or model name:
- **Which org** — is it authorized to the `sf` CLI? Check `sf org list`; if not, do the
  domain-targeted login below.
- **Which project folder** — an existing SFDX project / git repo, or scaffold a new one.
- **Which semantic model** — the exact model name to retrieve and operate on.

## Prerequisites (all installable; verify, don't reinstall blindly)
- **Git**, **Node/npm**, **Salesforce CLI** (`sf`), **VS Code**.
- VS Code extensions: **Salesforce Extension Pack** (`salesforce.salesforcedx-vscode`)
  and **Salesforce Tableau Semantics** (`salesforce.salesforce-tableau-semantics`).
  Install headless with `code --install-extension <id> --force`.
- A Salesforce org with **Data 360 + Tableau Next** provisioned.

## Org authorization — KNOWN GOTCHA
`sf org login web` against generic `login.salesforce.com` tends to time out
(`AuthTimeoutError`) or land on an "Agentforce DX" marketing page — the OAuth redirect
doesn't return to the CLI's localhost callback. **Fix: target the org's own My Domain.**

```bash
# Get the domain from the org's browser URL, e.g. orgfarm-XXXX.lightning.force.com
sf org login web --instance-url https://orgfarm-XXXX.my.salesforce.com \
  --alias <alias> --set-default -b chrome
```

Run it in the background so the tool/CLI timeout doesn't kill the callback while the
user logs in. This CLI generation has **no device-code flow** — only
`web`, `jwt`, `access-token`, `sfdx-url`. Verify with `sf org list`.

### Extension 401 "Session expired or invalid" — do NOT re-login, just refresh the token
Retrieve/Deploy failing with:
```
Failed to export semantic models: API error (401):
[{ "message": "Session expired or invalid", "errorCode": "INVALID_SESSION_ID" }]
```
means the cached **access token** expired. It almost never means the auth is dead — the CLI's
**refresh token** is typically still valid, and the extension reads the token the CLI stores.

**Fix (CONFIRMED 2026-07-29, ~5 seconds):** run any `sf` command to force a token refresh, then
retry the extension command. No window reload, no browser re-login.
```bash
sf data query -q "SELECT Id FROM Organization LIMIT 1" --target-org <alias>
```
Then click Retrieve/Deploy again. Escalate only if that fails: first
**Ctrl+Shift+P → "Developer: Reload Window"** (extension holding the old token in memory), and only
then the full `sf org login web` above.

Note a failed **retrieve** is read-only and risks nothing — the deployed model and local edits are
both untouched, so the only cost is a stale local view. A failed **deploy** likewise creates nothing.

## Project setup
```bash
sf project generate --name <proj> --template standard --output-dir .
cd <proj> && git init && git add . && git commit -m "Initial commit: SFDX project scaffolding"
```
Create a `Semantic Models` folder at the project root to retrieve into.

## The core loop
1. **Retrieve** — right-click the `Semantic Models` folder (or Command Palette) →
   **Tableau Semantic: Retrieve Model to Folder** → pick the model. Writes a JSON folder.
   Commit this as the baseline.
2. **Edit** the JSON (see file map + rules below).
3. **Validate** — right-click `model.json` → **Tableau Semantic: Validate Model**
   (expects "Model is Valid"). NOTE: **validation can pass while deploy still fails.**
4. **Deploy** — right-click `model.json` → **Tableau Semantic: Deploy Model**.
5. **Retrieve again** to capture server-auto-populated fields, then commit a save point.
6. Hard-refresh the Tableau Next browser UI (Ctrl+Shift+R) to see changes.

The retrieve/validate/deploy commands are **extension-only** — there is **no `sf` CLI
plugin** for them.

## File map (inside `Semantic Models/<Model>/`)
- `calculatedMeasurements.json` — calculated measures (items[])
- `calculatedDimensions.json` — calculated dimensions (items[])
- `metrics.json` — metrics (items[])
- `dataObjects.json` — the DMOs and their fields; also holds **field- and table-level descriptions**
- `relationships.json` — joins between objects
- `model.json` — model-level settings (right-click target for validate/deploy)
- `modelInfo.json`, `modelFilters.json`, `fieldsOverrides.json`, `logicalViews.json`,
  `dimensionHierarchies.json`, `groupings.json`, `parameters.json`, `metadata/`

## CRITICAL rules for editing

### 1. Field API names get numeric suffixes — ALWAYS verify in `dataObjects.json`
Data 360 makes field API names **globally unique per org**. If a source (e.g. Superstore)
was uploaded more than once, plain names collide and get numeric suffixes:
`Profit` → `Profit2`, `Sales` → `Sales2`, `Region` → `Region9`, `Ship Mode` → `Ship_Mode2`,
`Data Source` → `Data_Source13`, etc. Sample formulas from docs (`[Sales]`, `[Order_ID]`)
will **deploy-fail** on such an org. Before writing any formula, read `dataObjects.json`
and use the real `apiName` of each field. Objects are also referenced by apiName
(e.g. `Superstore_Orders`, spaces → underscores).

### 2. Formula syntax (verified)
- Reference fields as `[Object_ApiName].[Field_ApiName]` (underscores, not display names).
- Conditionals: `IF <cond> then <a> ELSE <b> END`. Lowercase `then` works and so does **uppercase
  `THEN`** — both deploy.
- String literals in **double OR single quotes** (`= "ICE"` and `= 'New Customer'` both work).
  Escape doubles as `\"` in JSON.
- Operators confirmed: `AND`, `OR`, `NOT`, comparisons, arithmetic `/`. **`AND` and `NOT` work on
  raw Boolean table fields, not just on calculated-field references** — verified by worksheet test,
  not merely by a clean deploy.

> **Deploys-clean is NOT evidence that it evaluates.** A formula can parse, validate, and deploy and
> still return nothing useful. Before recording any syntax as "confirmed", put the measure on a
> worksheet and check the number against a value you computed independently. I have been wrong in
> both directions on `NOT` by treating a successful deploy as proof.
- Functions confirmed: `SUM`, `AVG`, `COUNTD`, `count`, `ISNULL()`.
- Literals confirmed: `TRUE`, `FALSE`, and **`NULL`**.
- Measures: `"aggregationType": "UserAgg"` with `level: AggregateFunction` when the expression
  already contains the aggregate. Row-level 1/0 flags instead use `level: Row` +
  `aggregationType: "Sum"` and let the platform sum them. Dimensions get `level: Row`.

**`COUNTD` accepts a conditional, and you often NEED it.** To count entities rather than rows:
```
COUNTD(IF [Opportunity_csv1].[IsWon1] then [Opportunity_csv1].[OpportunityId1] ELSE NULL END)
```
`SUM(IF … then 1 ELSE 0 END)` looks equivalent but counts at whatever grain the query lands on, so an
opportunity with 3 line items counts 3x. Use `COUNTD` on the entity key for any "how many deals"
denominator (win rate, average deal size).

**LOD expressions work**, with `"level": "Lod"`:
```
{ FIXED [Account_csv1].[AccountName1] : IF SUM(IF [Opportunity_csv1].[IsWon1] THEN 1 ELSE 0 END) > 0 THEN TRUE ELSE FALSE END }
```
Check the FIXED key is actually unique in the data first, or groups silently collapse.

**Calcs can reference other calcs, in both directions** — a calculated dimension can read a
calculated measure's flag, and a calculated measure can read that dimension. Reference them by bare
apiName with no table qualifier: `[gen_ai_Customer_Status_Label_clc] = 'New Customer'`.

**Scope measures inside the formula, not by hope.** A measure over a field that is only populated
for some rows will be silently diluted. Example: `AVG(Gold.SalesCycleDays)` returned 98 days instead
of 163, because sales cycle is 0 on every open deal. Either add `IF <scope> then … ELSE NULL END`
or put a filter on the metric.

### 2b. `sentiment` — the enum is `UpIsBad`, not `DownIsGood`
For "lower is better" measures set `"sentiment": "SentimentTypeUpIsBad"`. The obvious guess
`SentimentTypeDownIsGood` is **wrong** and would fail the whole atomic deploy. `directionality` is a
separate property and stays `"Up"`.

**Raw measure fields support `sentiment` too**, not just calcs — the key is simply **absent until
set**. General lesson for this platform: *an absent key does not mean an unsupported key.* Don't
conclude a property is unavailable from inspecting an object that has never had it set.

### 3. The `%` literal breaks the parser
`[Discount2] > 15%` fails with `Syntax Error - no viable alternative at input 'then'`.
Discounts are stored as decimals, so use `> 0.15`. Prefer plain decimals over `%`.

### 4. Cross-table references in a calc
A row-level calc can reference a field on a **related object** when that object is on the
**"one" side of a Many-to-One relationship**. Example (Orders → Returns, Many-to-One):
```
Return Status (dim):  IF [Superstore_Returns].[Returned1] = "Yes" then "Returned" ELSE "Kept" END
Net Sales   (measure): SUM(IF [Superstore_Returns].[Returned1] = "Yes" then 0 ELSE [Superstore_Orders].[Sales2] END)
```
Relying on `= "Yes"` (null falls through to ELSE) is lower-risk than an `ISNULL()` you
haven't confirmed is supported.

### 5. Descriptions (both levels are pro-code editable and round-trip)
- **Field description**: add a `"description"` key directly on the field object inside
  `dataObjects.json` (NOT in `fieldsOverrides.json` — that stays empty here).
- **Table/object description**: add a `"description"` key at the top level of the object's
  item in `dataObjects.json` (objects start with none; adding one deploys and persists).
- **Calc/metric description**: the `"description"` key on the object in the respective file.
- Table descriptions can also be set on the DMO in Data 360 and inherited down.
- Good descriptions materially improve how **Tableau Agent / Pulse** map natural-language
  questions to fields: state business meaning, units/format (dollars, decimal fraction,
  date), known category values, synonyms, and key/relationship notes.

### 6. Object display labels are pro-code editable — ALWAYS strip the `.csv` suffix
An object's display name is the `label` key on its item in `dataObjects.json`; edit it, deploy,
and it persists. The **`apiName` is the immutable identity** (relationships reference it via
`leftSemanticDefinitionApiName`/`rightSemanticDefinitionApiName`), so renaming a `label` is
cosmetic and safe — it won't break joins or field refs.

**Do this on every model, as a standard step.** Tables ingested from a File Upload / Data Stream
arrive labeled with the filename, `.csv` and all (`Account.csv`, `Budgets.csv`). That suffix leaks
into the Tableau Next object list, into agent answers, and into any doc generated from the model.
It is easy to miss at upload time and cannot be fixed at ingest, only here. Strip it in a loop
rather than by hand:
```python
for o in data["items"]:
    if o["label"].endswith(".csv"):
        o["label"] = o["label"][:-4]          # Account.csv -> Account ; apiName stays Account_csv1
```
Then consider going further and applying the **business** label from the metadata spreadsheet
(`TableLabel` / `ColumnLabel` columns), e.g. `Account` → `Accounts`, `AccountId` → `Account ID`.
Field labels are the `label` key on each field and are editable the same way. Confirm with the user
before renaming beyond the `.csv` strip, since business labels are a naming decision, not a cleanup.

**Watch out:** if you strip `.csv` *before* resolving anything by label, every later label lookup
breaks. Resolve labels to apiNames first (or strip and match on the stripped name consistently) —
the metadata spreadsheet keys on the clean table name, the model ships the dirty one.

### 7. Data Cloud primary key must be TEXT (surrogate keys for date dimensions)
A DLO/data-stream primary key must be a **text** field — Date and Number columns are NOT
offered as PK candidates. For a **date-dimension / Calendar scaffold** (unique key = the date),
add a **text surrogate key** before upload, e.g. `Date ID = "DT-" + ISO date` ("DT-2025-01-01").
The leading letters force text typing (a bare `YYYYMMDD` would be read as a Number, also
ineligible). Keep the real `Date` column as a Date type for time logic; use the text key as PK.
Category for a Calendar scaffold = **Other** (it's reference data, not Profile or Engagement).

### 8. Field visibility, primary keys, and what actually drives Many-to-One
- **Hide a field** — set `"isVisible": false` on it in `dataObjects.json` and deploy; it stays
  hidden on round-trip. No `overriddenProperties` entry needed. Use to hide Data Cloud
  system/lineage fields, matched by apiName prefix: `cdp_sys_*`, `KQ_*`, `Data_Source*`,
  `Internal_Organization*`, `uuid_temp*` (5–6 per File-Upload table).

**The object hover card shows TWO key properties and they are different things. Do not conflate
them** (this cost real time twice):

| UI row | JSON | Writable pro-code? | What it does |
|---|---|---|---|
| **Primary Key Field** | *not present in any retrieved file* | **No** — set at Data Stream ingest, immutable | The uniqueness guarantee. **This is what Many-to-One depends on.** |
| **Primary Name Field** | `primaryNameField` on the object | Yes | The record's display/name field. Cosmetic, but see below. |

- **Many-to-One is driven by the load-time Primary Key Field, NOT by `primaryNameField`.** CONFIRMED
  2026-07-29 on the AAA sales model: 9 relationships all deployed and round-tripped as `ManyToOne`
  with `primaryNameField` absent on every object, purely because the business key was assigned as
  the primary key when each CSV was loaded through Data Streams. The UI cardinality dialogue states
  the same rule from the other side: it won't offer 1:M unless the column on the "one" side is
  already known to be unique.
- **So: assign the primary key at Data Stream load.** That is the fix, and it is the *only* place it
  can be done. If you skip it, Data Cloud generates a `uuid_temp` (+ `KQ_uuid_temp`) row-id and makes
  *that* the Primary Key Field, which cannot be reassigned afterward — re-ingest, or map the DLO to a
  DMO keyed on the business field.
- **`primaryNameField` is the FALLBACK, not the mechanism.** On HR Test it did unlock M:1, but only
  because that model had no real key for the platform to use. Setting it to a business key is a
  workaround for a missing Primary Key Field. When the key IS set properly, leave `primaryNameField`
  for its real job: point it at the readable name (`AccountName1`, `ProductName`, `FullName`) so
  records name themselves legibly to the agent instead of showing an 18-char ID. CONFIRMED safe —
  pointing it at a non-key name field disturbed none of the 9 existing M:1 joins.
- **`isPrimaryKey` is read-only AND meaningless as evidence — IN THE SEMANTIC MODEL LAYER ONLY.**
  In `dataObjects.json` it deploys without error but has no effect, and it reads `false` even on a
  field that genuinely IS the DLO primary key. Never conclude "this model has no primary keys" from
  it. **But see §8b below: the same flag IS writable, and reads back correctly, one layer down at
  the data stream.** CORRECTED 2026-08-05 — an earlier version of this note said the load-time key
  was unreachable to code full stop, which was wrong.
- **Fingerprint for reading key state from the files alone:** exactly one `KQ_<businessKey>` per
  object and no `uuid_temp` anywhere means the keys were assigned at load. `KQ_uuid_temp` +
  `uuid_temp` means they were not. That is the only trace the *model folder* carries. You no longer
  have to rely on this fingerprint if you have org access — `GET /ssot/data-streams` reports
  `isPrimaryKey` truthfully (§8b).

### 8b. DATA STREAMS over REST — and where the load-time Primary Key is actually set
CONFIRMED 2026-08-05 by capturing the Data Cloud "New Data Stream" wizard's own network traffic and
then replaying it. **This closes the primary-key gap.** Everything here is the documented
**Data 360 Connect REST API**, not Aura, so it is safe to build on.

**The FULL lifecycle is REST — create, read, update, run, delete. No Aura needed except file
staging.** All five verified live 2026-08-05/06.
```bash
POST   /services/data/v66.0/ssot/data-streams?                      # create stream + DLO + PK
GET    /services/data/v66.0/ssot/data-streams?                      # list (paged, totalSize)
GET    /services/data/v66.0/ssot/data-streams/<name>?               # one stream, full config
PATCH  /services/data/v66.0/ssot/data-streams/<name>?               # update
POST   /services/data/v66.0/ssot/data-streams/<name>/actions/run?   # trigger the ingest
DELETE /services/data/v66.0/ssot/data-streams/<name>?shouldDeleteDataLakeObject=true
GET    /services/data/v66.0/ssot/data-lake-objects?                 # DLOs
```
`<name>` accepts the **developer name OR the 18-char record ID**.
`/ssot/connections` also exists (needs a valid `connectorType` param).

**DELETE gotchas (all three cost time):**
- **`shouldDeleteDataLakeObject` is REQUIRED**, not optional — omit it and you get
  `MALFORMED_QUERY: Required request parameter missing: shouldDeleteDataLakeObject`. `false` keeps
  the DLO and its data while dropping the pipeline; `true` is what teardown scripts want.
- **The `sf` CLI demands `--body "@empty.json"` even on DELETE.** Without it you get
  `SfError: No 'mode' found in 'body' entry`, which reads like a broken endpoint and is not.
- **Delete is ASYNC.** Empty response body, then `status: DELETING`, then `ITEM_NOT_FOUND`. Poll;
  don't assume.

**THE SCHEMA IS SELF-DESCRIBING — use it instead of guessing.** This resource rejects unknown
fields by name (`Unrecognized field "zzz"`) and names missing required ones
(`Required request parameter missing: shouldDeleteDataLakeObject`). So you can enumerate whether a
property exists with a throwaway `PATCH {"candidateName": null}` — "Unrecognized field" means no,
anything else means yes. That is how `shouldDeleteDataLakeObject` was found. Note it does NOT emit
a known-properties list, so it is a yes/no oracle per name, not a dump.

**Deleting from the UI** (for reference, if you need the bulk path) is two Aura calls on
`DataStreamDeploymentController`, both taking only `{"ids": [...]}`:
`ACTION$getDataStreamsThatCanBeDeleted` (an eligibility PRECHECK — returns the deletable subset,
because Data Cloud refuses to drop streams with downstream dependents; run this first before any
bulk cleanup) then `ACTION$deleteMassDataStream`. Both are `ids` **arrays**, so the UI path is
built for bulk. The confirmation dialog is client-side and never hits the server.

**Stream FILTERS are NOT a property of this resource.** The UI offers "Set Filters" on the
wizard's final screen, but 14 candidate names (`filters`, `filterCriteria`, `dataFilters`,
`streamFilters`, `filterConditions`, `criteria`, `recordFilters`, `selectionCriteria`,
`filterExpression`, `whereClause`, `dataStreamFilter`, `ingestionFilters`, `sourceFilters`,
`filterInfo`) all came back "Unrecognized field" against a control (`label`) that was recognized.
So filters are either nested inside an accepted object or a separate concept. **UNRESOLVED** —
capture a UI run with Set Filters to settle it. Filters also appear to be **create-time only**:
the record page (Fields / Details / Refresh History) exposes no filter section at all.

**THE POINT — `isPrimaryKey` is WRITABLE here:**
```jsonc
"dataLakeObjectInfo": {
  "name": "Bluebike_Stations__dll", "label": "Bluebike Stations",
  "category": "OTHER",                              // OTHER | PROFILE | ENGAGEMENT
  "dataspaceInfo": [{ "name": "default" }],
  "fields": [
    { "name": "id", "label": "id", "dataType": "TEXT", "isPrimaryKey": true },   // <-- the lever
    { "name": "latitude", "label": "latitude", "dataType": "NUMBER", "isPrimaryKey": false }
  ]
}
```
It round-trips: `GET /ssot/data-streams` reports `id … isPrimaryKey: true`, and the UI's Fields tab
shows *Field Used As: Primary Key*. So a **scripted** stream creation can assign the key that
Many-to-One cardinality depends on — no GUI step, and no `primaryNameField` workaround.

Full create body (file-upload connector):
```jsonc
{ "name": "Bluebike_Stations", "label": "Bluebike Stations",
  "datastreamType": "CONNECTORSFRAMEWORK",
  "connectorInfo": { "connectorType": "DataConnector",
                     "connectorDetails": { "name": "UploadedFiles" } },
  "sourceFields": [ { "name": "id", "dataType": "Text" } ],      // the FILE's headers, typos included
  "dataLakeObjectInfo": { ... as above ... },
  "mappings": [ { "sourceFieldLabel": "longtitude", "targetFieldName": "longitude" } ],
  "refreshConfig": { "refreshMode": "TOTAL_REPLACE",
                     "frequency": { "frequencyType": "None" } },
  "advancedAttributes": { "parentDirectory": "s3://…/flup-fileUploads/dc_file_upload",
                          "importDirectory": "<userId>/<ISO timestamp>",
                          "fileName": "x.csv", "delimiter": ",", "fileType": "CSV" } }
```

**`mappings` renames a column on the way in.** `sourceFieldLabel` -> `targetFieldName`. A misspelled
CSV header can be corrected in the DLO **without re-uploading the file** — the DLO column becomes
`longitude__c` and only the lineage-side Field Name keeps the typo. Verified live.

**Ingest-time decisions that CANNOT be undone later, so get them right on the first pass:**
- **`category`** — the UI defaults to `PROFILE`. Reference/lookup data (stations, products, calendars)
  should be **`OTHER`**. Profile is for entities in identity resolution, Engagement for timestamped
  events. The dialog itself warns it is unchangeable after save and has billing implications.
- **The primary key** — skip it and Data Cloud mints `uuid_temp` permanently.
- **Data types** — inferred from the CSV. Confirm lat/long land as `NUMBER`, or geo roles won't work
  later. A numeric-looking column can still be inferred as `TEXT` (`id` was), which is what made it
  eligible as PK, since **PKs must be text**.

**Staging a NEW file needs a live Lightning session.** `advancedAttributes` points at a CSV already
in S3. The UI stages it via `SfDriveController/ACTION$generateSFDrivePresignedCredentials` +
`DataStreamDeploymentController/ACTION$getSFDriveFullyQualifiedPath`, then a plain presigned
`PUT /sfdrive/a360-prod2-<tenant>/flup-fileUploads/dc_file_upload/<userId>/<ISO ts>/<file>`. The PUT
itself is ordinary HTTP; only the credential fetch is Aura. In-page staging (presign + PUT run
inside the page) was proven live 2026-08-06 but is not packaged as a skill path; see
`tabnext-dataobject-skill load` for the current staging options and the honest-verification rules. The
**Bulk Ingestion API** is the eventual CLI-only route, but it lives on the tenant's `c360a` host
behind a Data Cloud token exchange and needs a connected app plus an Ingestion API connector.

**Method for finding any of this yourself:** the wizard is **read-only until Deploy** — roughly 35
calls across five screens, all reads. Capture with an in-page XHR/fetch hook, one UI action at a
time, clearing the buffer between actions. Guessing which of 300 requests mattered wastes hours;
one-action-per-capture makes the answer obvious.

### 9. Calculated dimensions — item shape, and where they appear in the UI
`calculatedDimensions.json` items are **leaner than measures**: no `aggregationType`, `decimalPlace`,
`directionality`, `sentiment`, `totalAggregationType`, `shouldTreatNullsAsZeros` or
`isSystemDefinition`. Confirmed working shape (omit `id`/`createdBy`/`*Date` when creating):
```json
{ "apiName":"OpenOpportunityFlag", "dataType":"Boolean", "description":"...",
  "displayCategory":"Discrete", "expression":"IF [Opportunity_csv1].[IsClosed1] then false ELSE true END",
  "filters":[], "isOverrideBase":false, "isQueryable":"Queryable", "isVisible":true,
  "label":"Open Opportunity", "level":"Row", "overriddenProperties":[],
  "semanticDataType":"None", "sortOrder":"None" }
```
- **`dataType: "Boolean"` is valid**, and bare `true` / `false` literals work in the result branches.
  No need for a `"Yes"`/`"No"` text workaround.
- A **Boolean field can be used directly as the `IF` condition** (`IF [x].[IsClosed1] then …`), which
  sidesteps needing a verified comparison operator for booleans.
- A **bare field reference is a valid expression** (`[Opportunity_csv1].[IsClosed1]`). Corollary:
  `IF X THEN TRUE ELSE FALSE END` is just `X` — don't build flag fields that merely restate an
  existing boolean column; they add no information and give the agent two names for one idea.
- **WHERE THEY SHOW UP (confirmed with the user, saves 10 minutes of hunting):** a calculated field
  referencing only ONE table is appended to the **end of that table's column list**, not to the
  "Calculated Fields" section. Only calcs spanning MULTIPLE tables appear under **Calculated Fields**.
- There is **no object-binding key** on a calculated dimension — the base object is inferred from the
  field references in the expression. For a cross-table calc, that inference is untested; prefer
  putting single-table calcs in first and treat multi-table dimensions as the risky case.
- Still **unverified** in this formula language: `NOT`, `AND`, `OR`, `<>`, and the `NULL` literal.
  Dodge them where possible (test `= "ICE"` instead of `<> "ICE"`; nest `IF`s instead of `AND`).

## Authoring descriptions for Tableau Agent / Pulse (recipe)
Descriptions are what the conversational agent reads to map natural-language questions
to fields, so write them for recall, not just documentation. Proven recipe:
1. **Lead with business meaning** in the domain's context — never restate the field name
   ("Business-friendly field describing X" is useless).
2. **State units/format** for measures and coded fields: currency (USD), decimal rate
   (0.154 = 15.4%), 0–100 score (say if higher is better), days, Yes/No flag, date.
3. **For IDs/keys**, say what it identifies and what it links to (from `relationships.json`);
   mark primary keys.
4. **Synonyms — anchors only, curated only.** Embed "Also called …" at *anchor points*
   for an entity (the **table description** + the entity's **ID** and **Name** fields), not
   on every column. Pull synonyms from a curated business glossary; do NOT invent new ones.
   Keep the glossary as the human source of truth AND embed at anchors — the deployed model
   is the only thing the agent sees, so a synonyms-only spreadsheet tab won't reach it.
5. **Keep it tight**: 1–2 sentences, and **≤255 characters** (hard platform cap — see below).

### Description length limit — 255 characters (CONFIRMED)
Semantic descriptions (both field- and table/object-level) are capped at **255 characters**.
The docs don't publish this; deploy fails with `SemanticAuthoringError` /
`Semantic Definition Description: data value too large ... (max length=255)`. Validate does
NOT catch it — only deploy does. Keep every description ≤255 chars (aim ≤250 for margin).
When authoring in bulk, enforce the cap at generation time and re-check before deploy:
```python
assert all(len(x)<=255 for x in descriptions)
```

## Bulk description workflow (large models)
For a model with dozens of tables / hundreds of fields, driven from a metadata spreadsheet
(columns like Table, Field, basic Description, Example Value, Recommended Role, plus a
Business Synonyms tab and a Relationships tab):
1. **Extract** all tabs to a single JSON working file (fields, tables, relationships, synonyms).
2. **Lock the style** on a small sample with the user before generating everything.
3. **Generate in parallel** — split by domain (group related tables) and run one subagent per
   group with the recipe above + the shared JSON path; each writes a strict JSON file
   (`{"tables":[{"table","table_description","fields":[{"field","improved"}]}]}`).
4. **Assemble + QC** into a review spreadsheet (Original vs Improved side by side, plus a
   Table Descriptions tab); verify 100% field coverage and max lengths.
5. After sign-off, **write into `dataObjects.json`**: match each row to the real (suffixed)
   field API name, set field `description` keys and object-level `description` keys, then
   validate → deploy → retrieve. Excel may lock the source file — copy it to a scratch dir
   before reading with openpyxl (`PermissionError [Errno 13]` = it's open in Excel).

## DEPLOY SILENTLY DESTROYS DIMENSION HIERARCHIES (CONFIRMED 2026-07-27)
`dimensionHierarchies.json` **cannot be deployed**. The model PUT accepts
`semanticDimensionHierarchies`, returns `statusCode: 200`, and returns the collection **empty** — the
hierarchy is deleted server-side with no warning anywhere in the deploy output.

| Deploy attempt | Sent | Returned |
|---|---|---|
| with server fields (`id`, `createdBy`, dates) | 1 item | `[]` |
| with server fields stripped | 1 item | `[]` |

Stripping read-only fields does **not** help, so this is not the same rule as relationship authoring.
Every other collection (data objects, relationships, metrics, calculated measures and dimensions)
round-trips correctly. Verified twice on construction-sdx.

**Working rule: build dimension hierarchies in the GUI as the very LAST step, after all pro-code
deploys are done — and re-check them after any subsequent deploy.** Keep
`dimensionHierarchies.json` in version control as the spec for what to rebuild, but treat it as
documentation, not as something deployable.

## Metrics (metrics.json) — CONFIRMED 2026-07-31

`measurementReference` has **two forms**. Point at one of your calcs, or straight at a raw column:
```jsonc
"measurementReference": { "calculatedFieldApiName": "BookingsAmount" }
"measurementReference": { "tableFieldReference": { "tableApiName": "OpportunityLineItem_csv",
                                                   "fieldApiName": "NetRevenue" } }
```
Time role is `timeDimensionReference` (same `tableFieldReference` shape) + `timeGrains`. Polarity is
`insightsSettings.sentiment`. Allowed slices go in `additionalDimensions` **and must be mirrored in
`insightsSettings.insightsDimensionsReferences`** — if insights misbehave, check those two lists
haven't diverged. The platform appends `_mtc` to the apiName. There is **no display-format property**,
so a rate metric returns `0.309` not `30.9%`; say so in the description and format at the viz layer.

### The apiName is minted from the label at creation and NEVER updates
Rename a metric and the apiName keeps the old name forever. Seen live: `Revenue_mtc` displaying
"Net Revenue", `of_Customers_mtc` displaying "# of New Customers". **To rename a metric meaningfully,
DELETE and RECREATE it** rather than relabel. The only thing rewriting buys is preserving the metric
`id` for existing dashboard references, which is worth little (see the dashboard cache gotcha below).
Same hazard applies to calcs: `New_Customers_clc_1` is labelled "Existing Customers".

### THE AGGREGATION MUST MATCH THE CALC — silent failure if it doesn't
A metric's `aggregationType` is not cosmetic. It must agree with whether its underlying calculated
measure **self-aggregates**:

**The rule is simply: the metric's `aggregationType` must EQUAL the calc's.** (An earlier version of
this note said "self-aggregating → UserAgg, row-level → Sum", which is narrower than the truth: an
LOD calc carrying `Sum` needs the metric on `Sum` too, not `UserAgg`.)

| calc expression | calc `level` | calc `aggregationType` | metric `aggregationType` |
|---|---|---|---|
| `SUM(IF … END)` | `AggregateFunction` | `UserAgg` | **`UserAgg`** |
| an LOD `{ FIXED … }` | `Lod` | `Sum` | **`Sum`** |
| a bare row-level expression, no aggregate | `Row` | `Sum` | **`Sum`** |

`UserAgg` means *"the measure already aggregated itself, do not touch it."* Point a metric at a
**row-level** calc while the metric still says `UserAgg` and **nothing aggregates anything**. The
metric then has no scalar to show.

**How it presents (CONFIRMED 2026-07-31):** the tile renders its title but the value is a dash, plus
*"Hmm, we couldn't load the metric comparison"* and *"Unable to generate insights summary."*

**Why it is so hard to find:**
- Both objects are valid **individually**, and `/validate` returns `isValid: true`.
- Every other field on the metric can be byte-identical to a working metric.
- **The calc works correctly on a worksheet**, because there the platform applies the calc's own
  `Sum`. Only the metric overrides it. So "the calc is fine" does NOT clear the calc.

**Diagnosis shortcut:** list every metric beside its calc's `level`/`aggregationType`. The broken one
is the row whose two aggregations disagree. Setting the metric to `Sum` (or `AVG` — any concrete
aggregation) makes it render instantly, which confirms the cause; use the one that is
*arithmetically* right, normally `Sum`.

The GUI enforces the same constraint from the other side, refusing to save with
*"AggregativeFunction-level calculated fields require UserAgg."* Same rule, opposite direction.

**Watch for this after ANY edit to a calc that a metric points at.** Changing an expression from
`SUM(IF … END)` to a bare row-level form (e.g. while chasing a `dataType` change) silently breaks
every metric built on it.

### `UserAgg` and `isCumulative: true` are MUTUALLY EXCLUSIVE (CONFIRMED 2026-08-03)
```
Aggregation type: (UserAgg) can't be cumulative.
Allowed cumulative aggregation types are: Sum, Count, CountDistinct.
```
So whenever you move a metric's `aggregationType` **to** `UserAgg`, you must clear `isCumulative` in
the **same change**. This bites specifically when repointing a metric from an LOD calc (`Sum`, where
cumulative is legal) to a `SUM(...)`-wrapped calc (`UserAgg`, where it is not).

`isCumulative: false` is usually right on the merits anyway — a running total of a `COUNTD` is
arithmetically meaningless, since distinct counts do not add across periods.

**The deploy is ATOMIC, so this one property rejects the ENTIRE model update.** Nothing at all
changes: not the metrics, not the descriptions, not the preferences. See the silent-deploy recipe
below, because that is exactly how this presents.

### Metrics cannot be hidden, only deleted
There is no `isVisible` on a metric. Deletion does work.

### A metric cannot slice below its measure's grain
An opportunity-grain measure (`SUM(Opportunity.Amount)`) broken down by a **product** dimension
counts each deal once per product family it touches. CONFIRMED live: a bookings-by-product-family
answer returned **1,062.92M against a true 393.87M (2.7x)**, and got the ranking wrong too. Same
metric sliced by account or region is fine, because those sit *above* the grain.

Fix: build a second measure at the **finest** grain and point product questions at it.
```
opportunity grain:  SUM(IF [Opp].[IsWon] then [Opp].[Amount] ELSE 0 END)
line grain:         SUM(IF [Opp].[IsWon] then [OpportunityLineItem].[NetRevenue] ELSE 0 END)
```
Identical totals when the parent amount equals the sum of its lines (verify this first), but the line
version decomposes exactly. **The self-check to give the agent, and to use yourself: a breakdown must
add up to the same total as the whole.** If the parts exceed the whole, the measure was taken at the
wrong level.

### Metric filters work, and can reference a calculated dimension
GUI-seed one to get the shape, then replicate. Confirmed working:
```jsonc
"filterLogic": "1",
"filters": [{ "fieldName": "OpenOpportunityFlag", "operator": "Equals", "value": "TRUE", "values": [] }]
```
Note the **bare `fieldName` with no table qualifier** (unlike everything else in the model), and
`"TRUE"` as an **uppercase string** against a Boolean. Multi-filter `filterLogic` syntax is still
unverified. **Add a filter even when the calc already scopes the dollars**: a calc that contributes 0
for out-of-scope rows leaves those rows in the population, so Top/Bottom Contributors fill up with
zero-value records. The filter makes population match measure.

### Number format is NOT controllable from pro-code — do not try (CONFIRMED 2026-08-03)
A metric has **18 properties and not one of them affects number display.** There is no format,
decimalPlace, prefix, suffix or currency property on `metrics.json`.

**The calc's `decimalPlace` does NOT reach the metric tile.** Tested directly: three money KPIs
showed `832.06M / 393.87M / 343.34M` with their calcs at `decimalPlace: 2`, while two count KPIs
showed `162 / 276` at `decimalPlace: 0`. That correlation looks conclusive and **is coincidence** —
setting the three calcs to `1` and deploying changed nothing on the tiles. The widget simply defaults
to two decimals for non-integers.

So a metric tile's format lives entirely in the **viz layer, per widget**. Look in the dashboard's
**widget style settings** (the same panel that holds background colour), not in the model. Tell the
user this early rather than deploying a model change that cannot work.

Useful side finding: `decimalPlace` **can** be changed on a calc that a metric depends on. The
dependency lock is specific to `dataType`, not to properties in general.

### Other metric limits
- **A geo-roled field CANNOT be a metric dimension.** `dataType: "Geo"` is rejected; metrics accept
  only Text/Number/Boolean/Email/PhoneNumber/Url. Break down by region/territory instead. Direct
  agent questions about state still work.
- **Dimension count is not tightly capped** — 14 works fine (7 also works).
- **Avoid dimensions reached through a one-to-many hop**, which fans the measure out.
- Fill `singularNoun`/`pluralNoun` or the agent says "records".
- Match `isCumulative` across comparable metrics. A running total beside period totals makes two
  money metrics behave differently on a trend chart for no stated reason.

### DASHBOARD GOTCHA: "Error when loading invalid metric"
A metric created *after* a dashboard exists fails **in that dashboard only**, with
`Error when loading invalid metric: <apiName> in dashboard!` from `analytics_dashboard/metricWidget.js`
— while `/validate` returns `isValid: true` and the metric renders correctly both in its own
definition dialog and in a **new** dashboard. The widget is holding a stale metric catalog. Consistent
with `cacheKey` being just the model's own URL, which does not change when the model does.
**Fix:** hard refresh, remove/re-add the widget, or use a new dashboard. Tell customers about this —
the error names nothing useful and looks like a broken metric.

## Relationships (relationships.json)
Each relationship item:
```json
{ "apiName":"Child_Parent", "cardinality":"ManyToMany",
  "criteria":[{"joinOperator":"Equals","leftFieldType":"TableField",
               "leftSemanticFieldApiName":"<left field apiName>","rightFieldType":"TableField",
               "rightSemanticFieldApiName":"<right field apiName>"}],
  "isEnabled":true, "isQueryable":"Queryable", "joinType":"Auto",
  "label":"Child : Parent",
  "leftSemanticDefinitionApiName":"<obj apiName>", "rightSemanticDefinitionApiName":"<obj apiName>" }
```
`leftSemanticFieldApiName` is a field on `leftSemanticDefinitionApiName`; resolve all names by
**label → real (suffixed) apiName** from `dataObjects.json`. Omit server fields (id/createdBy/dates).

Three constraints learned the hard way:
1. **Cardinality needs a primary key for Many-to-One.** If no field has `isPrimaryKey:true` in the
   model (common — File-Upload DMOs expose `KQ_<id>` key-qualifier fields but none flagged PK),
   the platform rejects `ManyToOne` on deploy (500: *"API Name has no mapped semantic definition
   ID"*) and the GUI offers **only Many-to-Many**. Use **`ManyToMany`** — it is Tableau's safe
   default and gives correct aggregation even when the data is many-to-one (M:1 is only a perf
   optimization that requires a recognized key). To get M:1, establish DMO primary keys upstream.
2. **The relationship graph must be ACYCLIC.** Validate fails with `CYCLIC_RELATIONSHIP_ERROR`
   listing the objects in the loop. Two fact tables sharing 2+ common dimensions IS a cycle
   (conformed dimensions aren't allowed). Resolve: make one fact the **dimension hub**; the other
   connects via a single **conversion/leaf link** and slices on its own denormalized inline columns
   (e.g., Projects owns Clients/Offices/Project Types; Opportunities links only via
   Projects→Opportunities and uses its inline Client Name / Project Type / Nearest Office).
   Also avoid redundant second paths (e.g., don't add Tasks→Projects when Tasks→Milestones→Projects
   already exists).
3. **Validate catches cycles; deploy catches cardinality/key-mapping.** Both gates matter — a set
   can validate clean and still fail deploy on cardinality.

Seed one relationship in the GUI + retrieve to confirm the exact structure and the cardinality the
platform will accept (same trick as descriptions/field-overrides).

## Clean-diff formatting convention
The server emits JSON as 2-space indent, alphabetically sorted keys, UTF-8, trailing
newline. To keep git diffs minimal and additive when editing programmatically:
```python
json.dump(data, open(path,"w",encoding="utf-8"), indent=2, ensure_ascii=False, sort_keys=True)
open(path,"a",encoding="utf-8").write("\n")
```
Then confirm the diff is purely additive (`git diff --stat`).

## Inspect the org yourself, read-only, without the extension (CONFIRMED 2026-07-31)
You do NOT need the user to retrieve in order to see what the server actually thinks. Use the CLI's
REST passthrough, which handles auth itself:
```bash
sf api request rest "/services/data/v66.0/ssot/semantic/models/<modelApiName>" \
  --target-org <alias> > model.json
```
Confirmed GET endpoints, all non-mutating:
- `/ssot/semantic/models/<apiName>` — the whole model. Top-level keys are **`semanticDataObjects`**,
  `semanticCalculatedMeasurements`, `semanticCalculatedDimensions`, `semanticMetrics`,
  `semanticRelationships`, plus **`businessPreferences`** (the live preference text!) and `cacheKey`.
- `/ssot/semantic/models/<apiName>/validate` → `{"isValid": true, ...}`. Validates the **server's**
  current state, so it tells you whether a reported failure is a metadata problem at all.
- `/ssot/semantic/models/<apiName>/metrics` and `/metrics/<metricApiName>`.

Two gotchas: **redirect stdout to a file**, or the CLI's "update available" warning buries the body.
And **do not try to hand-roll the token** — `sf org display --verbose` now redacts it (returns a
~54-char stub that 401s). `sf api request rest` is the way.

Note object fields live under **`semanticDimensions` / `semanticMeasurements`** on each object, not a
single `fields` array. Same in the retrieved `dataObjects.json`.

## Debugging a failed deploy (e.g., "Error 400")
The extension logs the **outgoing payload** (not the response body) to the VS Code Output
channel **"Semantic Layer Deploy"**, on disk under
`AppData/Roaming/Code/logs/<session>/window1/exthost/output_logging_*/*Semantic Layer Deploy.log`.
The full error is surfaced as a toast — ask the user to copy it from the toast or the
Output panel. To capture the raw server response yourself, replay the PUT with the org token
(a 400 creates nothing, so it's non-mutating):
```bash
# token/instance from: sf org display --verbose --json  (result.accessToken / result.instanceUrl)
curl -sS -w "\nHTTP:%{http_code}\n" -X PUT \
  "$INSTANCE/services/data/v66.0/ssot/semantic/models/<modelApiName>" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  --data-binary @payload.json
```
The `<modelApiName>` (e.g. `New_Semantic_Model_xxxx`) is in the deploy log's endpoint line
and in `model.json` (`apiName`). Common 400 causes: wrong field apiName (missing suffix),
unsupported formula syntax (`%`), malformed JSON (missing comma between items).

### THE SILENT DEPLOY: it ran, it sent the right payload, and NOTHING changed
The worst failure mode on this platform. The user deploys, sees no obvious error, refreshes, and the
dashboard is identical. **Do not assume it wasn't run, and do not assume a stale cache.**

**First, prove whether the org actually changed** — one read, no guessing:
```bash
sf api request rest "/services/data/v66.0/ssot/semantic/models/<model>" --target-org <alias> > now.json
# compare lastModifiedDate against before. Unchanged = the deploy was REJECTED.
```

**Then get the error the user never saw.** The extension logs the outgoing payload but **never the
response**, so a rejection surfaces only as a toast. Extract the logged payload and replay the PUT
yourself:
```powershell
$log = Get-ChildItem "$env:APPDATA\Code\logs" -Recurse -Filter "*Semantic Layer Deploy*.log" |
       Sort-Object LastWriteTime -Descending | Select-Object -First 1
$lines = Get-Content $log.FullName
# payload starts on the line after "--- Payload being sent ---" and ends before "--- API Endpoint ---"
$start = ($lines | Select-String "Payload being sent").LineNumber      # 1-based
$end   = ($lines | Select-String "API Endpoint").LineNumber
[System.IO.File]::WriteAllText("$env:TEMP\replay.json",
  ($lines[$start..($end-3)] -join "`n"), (New-Object System.Text.UTF8Encoding($false)))

sf api request rest "/services/data/v66.0/ssot/semantic/models/<model>" `
  --method PUT --body "@$env:TEMP\replay.json" --target-org <alias>
```
**Note the `@` prefix on `--body`.** Without it the CLI sends the literal file *path* as the body and
you get a misleading `JSON_PARSER_ERROR: Unexpected character ('C' …)`.

The replay returns the real message, e.g.:
```
"errorCategory": "ENTITY_NOT_VALID", "errorName": "UPDATE_ENTITY_API_NAME_ERROR"
"message": "… caused by: Aggregation type: (UserAgg) can't be cumulative. …"
```
Because deploys are **atomic**, one bad property anywhere rejects the whole model, which is why
absolutely nothing moved. Fix that property, patch the same payload, and PUT it again — that also
completes the deploy, so there's no need to hand it back to the extension.

Verified 2026-08-03: a metric left on `isCumulative: true` while moving to `UserAgg` blocked a deploy
that also carried label, description and Business Preference changes. All of it silently did nothing.

## Reusable calc patterns
- **Ratio measure**: `SUM([Obj].[A]) / SUM([Obj].[B])` with `UserAgg`.
- **Classification dimension**: `IF [Obj].[Field] = "X" then "A" ELSE "B" END`.
- **Threshold dimension** (decimals!): `IF [Obj].[Discount2] > 0.15 then "High" ELSE "Standard" END`.
- **Distinct-count metric base**: `SUM([Obj].[Sales2]) / COUNTD([Obj].[Order_ID2])` (AOV).
- **Returns / Net Sales**: see cross-table example above.

## Reference projects & companion skills
Worked examples:
- `C:\Users\celia\source\repos\superstore-sdx` (GitHub `celiafryar/superstore-sdx`) — the Superstore
  SDM; smallest end-to-end run of the loop. See the `semantics-dx-project` memory.
- `C:\Users\celia\source\repos\construction-sdx` (GitHub `celiafryar/construction-sdx`) — the
  Alderstone "All Tables" model at scale: 25 tables described, 287 field descriptions, 21
  relationships. Source of the 255-char, acyclic, and Many-to-Many lessons above. See the
  `alderstone-construction-model` memory.

Companion skills (this one owns the retrieve/validate/deploy mechanics they call into):
- `semantic-descriptions-from-spreadsheet` — bulk field/table descriptions from a metadata workbook.
- `tableau-semantic-relationships` — joins & cardinality authored in `relationships.json`.
- `snowflake-dbt-to-semantic-metadata` — extract source metadata (Snowflake/dbt) to feed the pipeline.
