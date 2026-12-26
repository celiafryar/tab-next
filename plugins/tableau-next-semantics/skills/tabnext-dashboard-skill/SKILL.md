---
name: tabnext-dashboard-skill
description: >-
  Build, edit, read, version, and port Tableau Next dashboards. Use when creating a Tableau Next
  dashboard from Claude, adding or moving its text, filter and visualization widgets, auditing a
  dashboard's structure, moving one between orgs, tracing which dashboards use a metric before
  renaming it, or diagnosing widget errors. Creating works through the Tableau Next Beta (pilot) MCP
  connector's create_dashboard and edit_dashboard (verified 2026-12-26) and through an App Template
  Framework DashboardUpsert node (verified 2026-08-18). It failed through the Metadata API and
  direct REST when tested. Formerly named tbx-dashboard.
---

# Tableau Next dashboards: build, edit, read, port

## Which route

| Job | Route | Status |
|---|---|---|
| Create or edit a dashboard | **Beta (pilot) MCP connector**: `create_dashboard`, `edit_dashboard` | **Works.** Verified 2026-12-26 in one org |
| Ship a dashboard inside an app template | App Template Framework `DashboardUpsert` | **Works.** Verified 2026-08-18, 42 widgets on 3 pages |
| Read, version, or diff a dashboard | Metadata API retrieve (`.uadash`), or SOQL | **Works.** Verified 2026-08-12, 24 dashboards |
| Read one dashboard's widgets and grid | `get_dashboard`, or REST GET | **Works** |
| Create by Metadata API deploy | `.uadash` | Failed 2026-08-14, even for an empty dashboard |
| Create by direct REST POST | `/tableau/dashboards` | Failed 2026-08-14 |

Check which connector you have. The regular Tableau Next MCP server only reads (`list_*`, `get_*`,
`analyze_data`). The Beta one has the create and edit tools. If only the regular one is connected,
tell the user, and offer the Tableau Next editor or the template route.

## `create`: with the Beta MCP connector

Building a dashboard adds content to the org, so agree on the workspace and layout first (see `mock`).

1. **Have the pieces ready.** The semantic model and each visualization must already exist. Note the
   model's `id` and API name, and each visualization's `id` and name.
2. **`create_dashboard`** with `name`, `label`, `workspaceIdOrApiName`, `description` and
   `minorVersion: -1`. It makes an empty dashboard with one page.
3. **Get the page name** from `get_dashboard`. It is a generated ID, not "Page 1".
4. **`edit_dashboard`** with `minorVersion: -1`, `autosave: true`, and a list of operations. Define each
   widget, then place it:

```json
[
  {"operation": "upsert_text_widget", "widget": {"name": "title_text", "type": "text",
    "parameters": {"content": [
      {"insert": "Sales by Region", "attributes": {"bold": true, "size": "24px", "color": "#0F273D"}},
      {"insert": "\n"}], "verticalAlignment": "center", "wrap": "wrap"}}},
  {"operation": "upsert_filter_widget", "widget": {"name": "region_filter", "label": "Region", "type": "filter",
    "source": {"id": "<model id>", "name": "<model API name>"},
    "parameters": {"viewType": "toggle", "filterOption": {"dataType": "Text", "objectName": "<data object>",
      "fieldName": "<dimension>", "selectionType": "multiple"}}}},
  {"operation": "upsert_visualization_widget", "widget": {"name": "main_table", "type": "visualization",
    "source": {"id": "<viz id>", "name": "<viz name>"},
    "parameters": {"isTitleHidden": true, "legendPosition": "Right",
      "receiveFilterSource": {"filterMode": "all"}}}},
  {"operation": "place_widget_on_page", "pageName": "<page name>",
    "placement": {"name": "title_text", "row": 0, "column": 0, "rowspan": 6, "colspan": 28}}
]
```

5. **Open it and use it.** `https://<org host>.lightning.force.com/tableau/dashboard/<API name>/view`.
   Click every filter and check the numbers against the source. A saved edit is not a working dashboard.

What the first build taught:

- **Every widget needs its own `place_widget_on_page`.** The page was 48 columns wide with 20-pixel rows.
- **To change a saved widget, include its `id`** in the upsert. Read the ids with `get_dashboard`. Use
  `move_widget` to change position or size.
- **`receiveFilterSource: {"filterMode": "all"}`** makes a visualization respond to the filters.
- **`selectionType` is `single` or `multiple`**, separate from how the filter looks. With `multiple`, `toggle` buttons
  add and remove values with ordinary clicks. Ctrl+click adds one too. No selection means every value. Verified
  2026-12-26: a two-region download held both regions and matched the source.
- **Long text is cut off with "..."** instead of growing the box. Use short lines and a taller widget.
- **A 502 does not say whether the call ran.** List the workspace's assets before repeating anything that
  creates.
- **If the connector stops answering**, read the dashboard with the Salesforce CLI:
  `sf api request rest "/services/data/v68.0/tableau/dashboards/<API name>?minorVersion=-1" -o <alias>`
- **First load took about 20 to 30 seconds.** Wait before calling it broken.
- **Viewers need access** to the dashboard and its semantic model.

Not tried yet through this connector: metric, image, button and container widgets, more than one page,
and any org other than the one it was verified in.

**Downloads.** Each visualization on a dashboard has its own arrow menu (it appears on hover, top right)
with Download Data. For a table it saved a CSV at once, holding only the filtered rows. The dashboard's
own menu also has Download Data, but prepares the file and sends a notification.

## `create`: with the App Template Framework

A `DashboardUpsert` node inside an App Template create chain creates real dashboards, and returns
specific errors that name the widget at fault. Use it when the dashboard ships as part of a template.

- **An image widget points to a `ContentAsset` by developer name**, a record that lives in the org and not
  in the bundle. **One image that cannot be found fails the ENTIRE dashboard.** The usual portability
  sweeps miss it, because it looks like a plain label.
- **`403 ACCESS_DENIED ... Please add the necessary permissions to access dashboard` is not about
  permissions.** A widget references a visualization that is not in the app context (the payload carries an
  unresolved `${App.Visualizations[Rules.CurrentNode.name]...}` placeholder). The causes and the fix are in
  `author-csv-data-template`, section "The Templates UI route" (U2, U3, U5, U6).

## Routes that failed, so nobody repeats them

- **Metadata API deploy.** A dry run says `State: Created`, but a real deploy returned
  `An unexpected error occurred ... ErrorId: 1148518231-1386 (-1759713720)`. Remapped references, a stripped
  file, and a 2.7 KB dashboard with no visualizations all failed the same way.
- **`POST /services/data/v67.0/tableau/dashboards?`** returned `RESOURCE_CREATE_FAILURE`: "You can't add this
  dashboard. Your Salesforce admin can help with that." The user held every Tableau Next and Data Cloud
  admin role, and nine visualizations had just deployed to the same workspace.
- **sObjects.** Every dashboard sObject (`AnalyticsDashboard`, its pages, layouts and widget definitions) is
  `createable: false` and `queryable: true`. The GraphQL Mutation root only offers generic sObject changes.
- **Aura actions.** The Tableau Next editor uses `AnalyticsController`. Replaying it is undocumented and
  brittle, and no longer needed.

Those tests ran in August 2026. Whether the routes work today, or in another org, has not been checked.

## `port`: move a dashboard to another org

Retrieve the source dashboard and use its layout as a build sheet: `columnCount` and `rowHeight`, then each
page's widgets with `row`, `column`, `colspan` and `rowspan`. Resolve each widget through the `<widgets>`
blocks (`<widgetName>` plus one of `vizWidgetDefs`, `metricWidgetDefs`, `filterWidgetDefs`,
`containerWidgetDefs`), because `<pageWidgets>` names them only through `<analyticsDashboardWidget>`. Recreate the
model and visualizations first, then rebuild with `edit_dashboard`. This full sequence has not been run yet.

## `digest`: the whole dashboard in one file

```bash
sf project generate -n dashprobe --template empty
cd dashprobe
sf project retrieve start -m "AnalyticsDashboard:<DeveloperName>" -o <alias>
# or every dashboard in the org:
sf project retrieve start -m "AnalyticsDashboard" -o <alias>
```

The `.uadash-meta.xml` file carries `analyticsWorkspace`, `customConfig` (HTML-escaped JSON with the query
cache settings), and a `layouts` block with `columnCount`, `maxWidth`, and one `pageWidgets` entry per widget
with its `row`, `column`, `rowspan` and `colspan`.

## `mock`: design before building

Dashboards are user-led; this skill's job is to make the conversation cheap. Before any viz or
dashboard is built, generate a **simple static HTML mock** of the proposed layout (metric tiles,
charts, filters, rough placement), show it to the user, and iterate until they approve. Keep it
deliberately low-fi: the mock exists to decide WHAT to build, not to look like Tableau. Then
build only the approved items (`tabnext-viz-skill` for charts, then `create` above for the dashboard).

Bake the platform limits into the mock so the discussion stays honest:
- A metric tile's title is the metric's label; there is **no per-widget title override**.
- Number formatting lives on the **widget**, not the metric or model.
- Canvas widths differ per dashboard (e.g. 1200px/48col vs 1600px/96col); a label that fits one
  overruns another.
- Metric breakdowns accept only Text, Number, Boolean, Email, PhoneNumber, Url dimensions (no
  geo-roled fields), and must never cross a one-to-many hop.

## `digest`: with SOQL
```bash
# every dashboard, and the widgets on it
sf data query -q "SELECT Id, DeveloperName, MasterLabel, AnalyticsWorkspaceId FROM AnalyticsDashboard" --target-org <alias>
sf data query -q "SELECT Id, Label, AnalyticsDashboardPageId FROM AnalyticsDashboardWidget" --target-org <alias>
sf data query -q "SELECT Id, ColumnCount, RowHeight, MaxWidth FROM AnalyticsDashboardLayout" --target-org <alias>

# which dashboards reference a given metric: run BEFORE renaming one
sf data query -q "SELECT Id, Source FROM AnalyticsMetricWidgetDef" --target-org <alias>
```

## Field facts worth knowing (from prior work)
- **`AnalyticsMetricWidgetDef.Source`** holds the metric apiName a widget points at. This is how you
  find every dashboard using a metric before you rename or delete it.
- **`AnalyticsDashboardWidget.Label` is empty on every metric widget** and populated only for
  filters. So a metric tile's title comes from the *metric's* label, there is **no per-widget title
  override**, and one label must serve every dashboard it appears on.
- **`AnalyticsDashboardLayout`** exposes `ColumnCount`, `RowHeight`, `MaxWidth`. Differing canvas
  widths (e.g. 1200px/48col vs 1600px/96col) are why an identical label fits one dashboard and
  overruns another. **Fix the canvas, not the label.** The same values appear in the retrieved
  `.uadash-meta.xml` as `columnCount` and `maxWidth`, alongside each widget's grid position.
- **An image widget references a `ContentAsset` by developer name**, and the asset is NOT carried
  inside a template bundle. Ship it as **sibling metadata** (`contentassets/<name>.asset` plus
  `.asset-meta.xml`, retrievable with `sf project retrieve start --metadata ContentAsset:<name>`)
  and `DashboardUpsert` resolves it at Create time, rewriting `source` to a full
  `{id, label, name, type, url}`. Verified 2026-08-19 with a two-node probe template
  (WorkspaceUpsert + DashboardUpsert, no data) that runs in ~30s, the way to test a dashboard
  question without paying for a full data build. **Consequence: a dashboard with an image widget
  is no longer self-contained.** A missing ContentAsset fails the ENTIRE dashboard, every widget,
  not just the image.
- **`imageScale` valid values: `fill`, `original`, `fitToHeight`, `fitToWidth`** (also accepted
  capitalized, e.g. `FitToHeight`). **`fit` is NOT valid** and neither are `contain`, `cover`,
  `none`, `stretch`, `crop`, `auto`. The UI label "Fit to Height" maps to `fitToHeight`. Deploy
  rejects a bad value with `Invalid value for image scale type: <v>`, so the enum is discoverable
  by probing. `fill` crops to the box aspect ratio, so a square logo needs a near-square box;
  `fitToHeight` scales to the box height and is usually what you want.
- **Resizing a widget persists; repositioning it does not.** Dragging a text widget to a new spot
  in the UI is silently lost, and the retrieve comes back byte-identical, which reads as "the
  retrieve is broken" when the edit simply never saved. Changing its height (`rowspan`) saves
  reliably. **To move a text widget vertically, shorten it rather than drag it**, a shorter box
  seats its text higher. Verified on a 3-page dashboard where all three titles needed the same
  position and only the resized one held.
- **A map renders without its basemap for a while after Create.** The tiles fill in on their own
  some time later. This is not a permissions problem and not a missing feature, resist
  "fixing" it. Confirmed twice; both times it resolved untouched.
- **Number format lives here, not in the model.** A metric has no format property; a tile's decimals
  come from the widget's style settings. Don't deploy model changes hoping to fix formatting.

## The stale-catalog gotcha
A metric created *after* a dashboard exists fails **in that dashboard only**:
`Error when loading invalid metric: <apiName> in dashboard!` from
`analytics_dashboard/metricWidget.js`, while `/validate` says `isValid: true` and the metric
renders fine in its own dialog and in a **new** dashboard. The widget holds a stale metric catalog.
Fix: hard refresh, remove and re-add the widget, or use a new dashboard. Warn customers about this;
the error names nothing useful and looks like a broken metric.

Related: `tabnext-viz-skill` (visualizations), `tabnext-workspace-skill`, `tabnext-semantic-model-skill`.
