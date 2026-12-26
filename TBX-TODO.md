# TBX TODO — open threads and future ideas

Running list of things worth exploring for the `tabnext` skill family (formerly `tbx-*`). Started 2026-08-06 during
the Bluebikes ingest-and-create session.

## Skill family (planned)

| Skill | Verbs | Status |
|---|---|---|
| `tabnext-dataobject-skill` | `prep` / `load` / `edit` / `delete` | ingest mechanics proven, skill not written |
| `tabnext-semantic-model-skill` | `create` / `retrieve` / `deploy` / `describe` | create + granular add proven |
| `tabnext-workspace-skill` | `create` / `attach` / `digest` | all three verified 2026-08-07 |
| `tabnext-viz-skill` | `create` / `read` / `recreate` | read verified via `.uaviz` metadata; create not exercised |
| `tabnext-dashboard-skill` (formerly `tbx-dashboard`) | `create` / `digest` / `port` | create and retrieve verified; port not run end to end |
| `tabnext-datatransform-skill` | union/reshape DLOs | APPEND + STL format captured |
| `tabnext-skill` | orchestrator, routes to the above | not started |

Design principles agreed:
- **Small, single-concern skills** over one large one, so a side-track doesn't partially unload it.
- **Verb-style invocation** (`/tabnext-dataobject-skill load`).
- **Accept an optional schema** for finer control; otherwise **ask questions when something looks
  off** rather than silently choosing. See the pre-load checklist below.

## Pre-load checklist for `tabnext-dataobject-skill prep`

Every one of these was catchable before load and permanent afterward. Ask, don't assume:
- **Primary key uniqueness.** The wizard *requires* a PK but does not check uniqueness. Bluebikes
  stations had 3 rows with the literal string `NULL` in `id`; they silently collapsed to one
  record (339 processed, 337 stored). Check distinct count + blanks/NULL sentinels per candidate.
- **Is the PK the actual join key?** `number` was unique and useless — the trip files join on `id`.
  Verify against the files that reference it, not just uniqueness.
- **Category.** UI defaults to `PROFILE`. Reference/lookup data wants `OTHER`. Immutable after save,
  affects billing.
- **Field types across sibling files.** 2018 inferred `start_station_id`/`end_station_id`/
  `user_birth_year` differently from 2017. Immutable after load; breaks DMO union and join keys.
- **Join key type match** with the table being joined to (Text vs Number).
- **Header typos / encoding.** `longtitude` was baked into a DLO. Also a mangled dash in a station
  name suggests an encoding mismatch worth checking.
- **Surrogate key needed?** Fact tables often have no natural key. Generate one, prefixed per file
  so it stays unique across sibling loads (`T17…` / `T18…`).
- **Row count reconciliation after load.** `lastProcessedRecords` vs `totalRecords` disagreeing is
  the only signal that the PK deduplicated rows.

## Unsolved / needs investigation

- **Dashboard creation. RESOLVED 2026-12-26.** It works through the Tableau Next Beta MCP connector
  (`create_dashboard`, `edit_dashboard`) and, since 2026-08-18, through an App Template Framework
  `DashboardUpsert` node. A real Metadata API deploy (`.uadash`) failed on 2026-08-14 even though the
  `--dry-run` returned `State: Created`, and a direct REST create failed too. Retrieve still works for
  `AnalyticsDashboard`, `AnalyticsVisualization` (`.uaviz`) and `AnalyticsWorkspace` (`.uawork`).
  **Still open:** metric, image, button and container widgets, and multi-page dashboards, through the
  connector.
- **The general lesson.** An sObject describe reporting `createable: false` says nothing about the
  Metadata API. Run `sf org list metadata-types` before recording anything as unwritable.
- **Dataspace filters.** Shape is known (see the ingest notes) but creating one against the
  `default` dataspace fails with `Unable to create data space member`, via both UI and REST, and
  `dataLakeObjectInfo` cannot be PATCHed for Uploaded Files streams. Hypothesis: filters are meant
  for **non-default** dataspaces. Test by creating a second dataspace.
- **File staging automation — partially solved, supported path still open (2026-08-07).**
  In-page staging (Aura presign + presigned PUT executed inside the Lightning page) was proven
  live 2026-08-06: 7 files, zero wizard. But the working recipe needed a localhost CORS file
  server plus a CSP Trusted URL, which is rejected as a user-facing path — nobody installing
  these skills should run a local server or touch org security settings. The ContentVersion
  same-origin route is dead (shepherd download redirects cross-origin into the CSP block;
  `/VersionData` 401s to a cookie). The **Bulk Ingestion API** is the real fix but is NOT
  reachable via `sf api request rest`: it lives on `<tenant>.c360a.salesforce.com` behind a Data
  Cloud token exchange, and needs a connected app plus an Ingestion API connector
  (`/ssot/connections?connectorType=` accepts only `UploadedFiles` and `SalesforceDotCom` in the
  orgs tested). Next action: stand up a connected app + Ingestion API connector in a test org and
  verify the token exchange end to end. Until then, staging = wizard (manual or browser-driven).
- **UNION solved via Batch Data Transform (APPEND).** See `tabnext-datatransform-skill`. Still open:
  export/import round-trip of an STL definition, and creating one over REST from scratch.
- **Transform-created DLOs have NO dataspace, and it blocks the semantic model.** A DLO produced by
  a Batch Data Transform Output node is not a member of any data space, unlike a stream-created one
  where `dataspaceInfo` is part of the create payload. The semantic model then refuses it:
  *Data object "X" has no dataspace assigned. The required semantic model dataspace is "default".*
  The DLO record page says the same in its Data Mapping panel. **No REST path found** — PATCH on
  `/ssot/data-lake-objects/<name>` accepts only `label` and `fields`; PATCH on
  `/ssot/data-spaces/<name>` accepts only `label` and `description`; and attaching the object to a
  Tableau Next workspace does not assign one either. Currently a manual step (Data Cloud Setup ->
  Data Spaces). Find the API for this — it blocks fully scripted union-to-model pipelines.
- **DMO mapping.** Two DLOs onto one DMO is the intended union for sibling year files. Not yet
  captured. Needed so 2017 + 2018 present as one Trips table. Confirmed the semantic layer accepts
  DMOs (`dataObjectType: "Dmo"`, `*__dlm`) and can mix Dmo + Dlo in one model.
- **Can a data stream ever attach to an existing DLO?** The File Upload wizard's DLO picker is
  disabled even though the lookup returns 116 DLOs including valid targets. Possibly enabled for
  other connector types.
- **`markup://aura:noAccess` on a REST-built model in the Tableau Next editor (observed
  2026-08-06, cleared unexplained; re-test 2026-08-07 PASSED).** The migrated model validated
  clean, matched its source on every count, and still refused to open in the editor; ownership,
  `sourceCreation`, and permission sets (`CDPAdmin`, `TableauEinsteinAdmin`) were all ruled out.
  It later opened without any identified change. Re-test 2026-08-07 in `{{YOUR_DEV_ORG}}`: a
  fresh REST-built model (`TBX_Verify_Model`, one object added via granular POST, no
  relationships) opened cleanly in the editor on first try. The failure does not reproduce; the
  cause was never identified. Keep "opens in the editor" in the migration verification checklist,
  and delete this entry if the next migration also opens clean.

## App template packaging, the Templates UI route (org clock 2026-08-14, `{{YOUR_PROOF_ORG}}-dev-ed`)

Findings are written up in `author-csv-data-template` (section "The Templates UI route", U1 to U8).
Open threads:

- **`Test008` (Sales Opportunity closure, 14 resources) has not installed yet.** Five of its eleven
  visualizations are Table or Radial layouts (`Product Family Table`, `Rep Table`,
  `Region Product Opps Table`, `Spiral Booking Amount`, `Donut for Spiral Booking Amount`). Remove
  them from the template AND from the `Sales Insights and Analysis` dashboard's widgets, or the
  dashboard task will 403. Check each remaining chart reads clean at 67.0 first (tabnext-viz-skill, R11).
- **Why did the Sales Opportunity closure add fail silently four times, then succeed later?** Same
  workspace, same session, no feedback either way. Unknown. Treat a Select that does not close as a
  rejected add.
- **`Employee_2fe` is locked to a deleted app (`1zAdi00000007r7EAA`).** No Decouple target exists.
  Either Salesforce releases it or it stays unusable for templates. Reported in the BUG2 write-up.
- **P3 Insights Dashboard (`Sales Analysis` workspace) is still not packageable as built:** its five
  visualizations have `Sales Opportunity` as home. Rebuild them inside `Sales Analysis` (or rebuild
  the whole app in one fresh workspace) before templatizing.
- Bug write-ups for Salesforce, in `~/Downloads` on Cooper's machine:
  `BUG1-addendum-template-builder-drops-all-visualizations.md` and
  `BUG2 - Template Builder silently drops cross-workspace visualizations.md`.
- Housekeeping in that org: failed apps `Test0011`, `Test007` and their minted workspace copies
  (`Sales_Analysis1`, `HR_New_Copy1`, ...). Decouple before deleting.

## Housekeeping owed in `{{YOUR_MIGRATION_ORG}}` (from the 2026-08-06 migration session)

- Kill the localhost CORS server if still running on `127.0.0.1:8765` (Celia's machine).
- Delete the `Local_CSV_Staging` Trusted URL (Setup -> Security -> Trusted URLs).
- Delete the 10 `MIG_*` ContentVersion files left by the abandoned same-origin staging route.
- Delete the orphaned 640-byte truncated `Product.csv` staged at
  `{{YOUR_USER_ID_18}}/2026-08-06T12:10:00:000Z`.

## Data cleanup owed on the Bluebikes set

- 3 stations with `id = "NULL"` (decommissioned test sites per Bluebike) collapse into one junk
  record. Filter or remove at source.
- `user_gender` is numeric 0/1/2 and needs decoding; confirm what `0` means (~5% of rows).
- ~0.28% of trip endpoints reference station ids absent from the stations file (station 88 is the
  big one). Decide whether to add a catch-all row.
- `user_birth_year` is Text, so rider-age math needs a cast.
- 2019 not loaded (208 MB, fine under the real 2 GB limit).

## Corrections worth remembering

- **File upload limit is 2 GB**, not 150 MB. A search result said 150 MB and was wrong; the UI
  states 2 GB and 1,050 columns, and warns that files over 100 MB take longer.
- **`isPrimaryKey` is writable at ingest** via `dataLakeObjectInfo.fields[]`, and reads back
  truthfully from `/ssot/data-streams`. It is only inert in the *semantic model* layer.
- **The semantic model sub-resources accept POST**, so single items can be created without a
  full-model PUT. This removes the "deploy from a stale read destroys someone else's work" hazard
  that motivated the whole investigation.
- **A wizard-created stream can GET back `dataspaceInfo: []`** while its record page shows Data
  Space `default`, and the semantic layer still accepts the DLO (2026-08-07). So an empty
  `dataspaceInfo` on the stream GET is NOT the transform-DLO "no dataspace" blocker; check the
  DLO record page or just try the model add before concluding anything.
- **The model-port recipe is verified end to end (2026-08-07, in-org).** SDX-Opportunity ported
  onto 5 freshly loaded TBX DLOs in `{{YOUR_DEV_ORG}}`: granular create + object POSTs,
  per-object field maps keyed by `dataObjectFieldName`, relationships/calcs/metrics POSTed with
  remapped references, field props + business preferences overlaid via one full PUT from a fresh
  GET. Result: 5 objects / 4 relationships / 10 calc dims / 29 calc measures / 6 metrics /
  12,300-char preferences, `isValid: true`, opens in the editor, attached to a workspace with its
  DLOs. Two source calcs were skipped because the SOURCE model carries a dangling reference
  (`gen_ai_Account_Has_Closed_Won_Opportunity_Flag_clc`, renamed long ago) — clean that up in
  SDX-Opportunity someday. Metric gotcha for the skill: `identifyingDimension` carries BOTH an
  `identifierDimensionReference` and a `namingDimensionReference`; remap both or the metric POST
  fails naming the pair.
