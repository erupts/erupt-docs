---
title: "EruptTableView × VisLayout × EruptVisSource: A View a User Draws Has No Write Permission of Its Own"
description: "The easy way to let business users save their own board, calendar or gantt is to give a 'view' its own settings and permissions. Erupt's saved views go the other way: a layout a user draws may only name fields the table already shows them, may only write back fields the edit form already lets them change, and a drag goes through the same three endpoints. This issue covers how a layout is checked, how the write endpoints find it, and how many of Issue 17's four debts were paid."
outline: deep
---

# Issue 34 · A View a User Draws Has No Write Permission of Its Own

> On table-style low-code platforms a "view" has long been something business users build themselves: pick a group field and you have a board. Erupt has always had developers declare views in `@Erupt(vis = ...)`; this week, for the first time, a user can draw one at runtime. We gave it one constraint: **a view a user draws carries no new permission**. The fields it may name are the ones the table already shows them; the fields it may write back are the ones the edit form already lets them change; dragging a card goes through the same route as a board declared with `@Vis`.
>
> _Published 2026-12-05 · ~10 min read_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Follow Erupt on WeChat</div>
    <p class="topic-mp-qr__desc">Every issue appears here first, along with release news, source walkthroughs and community picks.</p>
  </div>
</div>

[[toc]]

## 1. Why this issue

In [Issue 17](/en/topics/vis-one-query-many-views) we split views into two paradigms: **view as object** (each view carries its own filter, grouping and permissions, like a small app) and **view as projection** (a view is another layout of the same query). Erupt chose the latter, at a price: only developers could declare views, in annotations. A business user who wanted "a board grouped by owner" had to file a request, wait for a code change and a release.

This week's `eccbcca99` in the main repository closes that gap. The table page can save its current sort, search and column settings as a view, private or shared, and a view may carry **a layout of its own** — grouped table, card, board, calendar, gantt, timeline, map, sheet — with no matching `@Vis` on the model.

Saving is not the hard part; writing is. Boards drag, calendars reschedule, gantt bars stretch: all of them are writes. A user draws a board grouped by `status` and drags a card. Why should the server believe `status` is a field this person may change? The easy answer is to give views permissions of their own: who built it, who may drag on it. We did not:

> **A view is a layout, not a grant. The permission ceiling of a view a user draws is the table and the form they already have.**

:::info Version note
The code in this issue is on the `develop` branch of the main repository and erupt-web. **2.4.0 does not include it**; it ships with the next release.
:::

## 2. Two approaches

| | A view with permissions of its own | A view borrowing the table's and form's permissions (Erupt) |
|---|---|---|
| Fields a view may name | Picked in the view settings, visibility set separately | Fields with a column or a search entry in the table |
| Fields a drag may write back | "Allow dragging" set on the view | Fields the edit form offers, not read-only on edit, not bound by `@EruptScope` |
| Where the write goes | An endpoint of the view's own | The three existing board / calendar / gantt endpoints |
| When field permissions change | The view settings must be updated too | Every write checks the layout again; writes through stale views are refused |
| Who may change a shared view | Collaborators set on the view | Its creator or a super admin only |

The fourth row is the most concrete gain: a layout is checked **when saved** and again **on every write**. When a developer makes a field `readonly`, every board any user saved grouped by that field stops accepting drags at once, with no data to clean up.

## 3. Countable facts

- Main repository `eccbcca99`: 21 files, +1427 / −35, about 430 lines of which are the regenerated `openapi/erupt.json`;
- The core logic is 383 lines in 3 classes: `xyz.erupt.core.util.VisLayout` (182), `xyz.erupt.upms.service.EruptTableViewService` (166), `xyz.erupt.core.service.EruptVisService` (35);
- `Vis.Type` has 10 values; user layouts offer **8**: `TABLE`, `CARD`, `BOARD`, `CALENDAR`, `GANTT`, `TIMELINE`, `MAP`, `SHEET`. `CUBE` and `TPL` are not offered — one reaches the semantic layer, the other runs a template;
- A gantt's `pidField` (tree) and `dependencyField` (dependencies) are **refused** in a user layout; they write across records and models;
- 6 settings are written back: a board's `groupField` and `swimlaneField`, a calendar's `dateField` and `endDateField`, a gantt's `startDateField` and `endDateField`;
- A new table, `e_upms_table_view`, tenant-scoped; at most 100 views per user per model, names up to 64 characters, settings JSON up to 64 KB;
- 4 REST routes under `/erupt-api/table-view/{erupt}`, checked with `EruptRouter.VerifyType.ERUPT` — whoever may open the model may use its views;
- Tests: `VisLayoutTest` and `TableViewTest`, the latter with 6 cases covering private visibility, sharing and who may change, cross-model access, input checks, a layout found by writes, and an illegal layout not saved.

## 4. Checking: a layout is just the JSON of a `@Vis`

A user layout is JSON in the frontend and in the database, shaped like `@Vis` itself:

```json
{"type": "BOARD", "boardView": {"groupField": "status", "wipLimit": 5}}
```

`VisLayout.resolve` checks it member by member and then builds a real `Vis` annotation instance with `JsonAnnotationProxy` (which moved from erupt-designer into erupt-core this week). The rules sit in one method — a string member of a view annotation has exactly one meaning: a field name.

```java
// xyz.erupt.core.util.VisLayout#value (excerpt)
if (type == String.class) {
    // the only strings a view annotation holds are field names
    String name = primitive.getAsString();
    EruptFieldModel field = eruptModel.getEruptFieldMap().get(name);
    if (null == field || !readable(field)) throw illegal();
    if (written && !writable(eruptModel, field)) throw illegal();
    return primitive;
} else if (type == int.class) {
    double number = primitive.getAsDouble();
    if (number != Math.rint(number) || number < 0 || number > MAX_COUNT) throw illegal();
    return new JsonPrimitive((int) number);
}
```

`readable` and `writable` are one expression each, one for the table and one for the form:

```java
// the fields its user can already read in the table: a column, or a search entry
private static boolean readable(EruptFieldModel field) {
    return field.getEruptField().views().length > 0 || field.getEruptField().edit().search().value();
}

// the edit form offers the field and lets it be changed, and no scope owns it
private static boolean writable(EruptModel eruptModel, EruptFieldModel field) {
    return StringUtils.isNotBlank(field.getEruptField().edit().title())
            && !field.getEruptField().edit().readonly().edit()
            && !EruptScopeService.boundFields(eruptModel).contains(field.getFieldName());
}
```

Note the third condition of `writable`: a field bound by [@EruptScope](/en/annotation/erupt-scope) (say, "current project") is decided by the scope picker in the header. Drawing a board grouped by project and dragging a card into another project's column is ruled out.

Integer members (a board's WIP limit) must be between 0 and 1000, enum members must name a constant, and members without a default (a board's group field, a calendar's date field) must be given. Any failure returns the same `Illegal view layout`, without telling the caller which rule it broke.

:::tip A counter-intuitive takeaway
We defined no new permission concept for "views". Whether a user may drag a card is decided by `@View`, `@Edit(search)`, `@Edit(readonly)` and `@EruptScope` — four declarations developers have written all along. The feature changes the permission model by exactly nothing.
:::

## 5. Writing: three endpoints ask one more source

Once saved, a layout's code is `view.<id>`. When the user drags a card on that board, the frontend sends this code as `visCode` to `EruptBoardController#updateGroup` — the same route as dragging on a board declared with `@Vis`.

The endpoint used to look the code up in `eruptModel.getErupt().vis()` only; now it asks `EruptVisService`:

```java
// xyz.erupt.core.service.EruptVisService
public Optional<Vis> find(EruptModel eruptModel, String code) {
    if (null == code) return Optional.empty();
    Optional<Vis> declared = Arrays.stream(eruptModel.getErupt().vis())
            .filter(it -> code.equals(it.code())).findFirst();
    if (declared.isPresent()) return declared;
    return sources.orderedStream().map(it -> it.find(eruptModel, code))
            .filter(Objects::nonNull).findFirst();
}
```

`EruptVisSource` is a new single-method interface, and `EruptTableViewService` is its only implementation for now. Its `find` does three things: load the view by id, confirm it belongs to **this model** and is **the current user's own or shared**, and hand the layout **to `VisLayout.resolve` once more**. Someone else's private view is not found even if the code is guessed right.

With the `Vis` in hand, the three endpoints read almost exactly like the excerpt in Issue 17, with two more lines:

```java
// xyz.erupt.core.controller.vis.EruptBoardController#updateGroup (excerpt)
Vis vis = eruptVisService.find(eruptModel, command.getVisCode()).orElse(null);
if (null == vis || vis.type() != Vis.Type.BOARD) return R.ok();
eruptService.verifyIdPermissions(eruptModel, String.valueOf(command.getPk()));
Object obj = DataProcessorManager.getEruptDataProcessor(eruptModel.getClazz()).findDataById(eruptModel, command.getPk());
this.assign(eruptModel, obj, vis.boardView().groupField(), command.getGroupValue());
DataProxyInvoke.invoke(eruptModel, (dataProxy -> dataProxy.beforeUpdate(obj)));
DataProcessorManager.getEruptDataProcessor(eruptModel.getClazz()).editData(eruptModel, obj);
DataProxyInvoke.invoke(eruptModel, (dataProxy -> dataProxy.afterUpdate(obj)));
```

The `verifyIdPermissions` on the third line is the one the regular update path, `EruptModifyService`, uses. The calendar's `updateDate` and the gantt's bar and dependency writes got the same line this week.

### Issue 17's four debts: one paid

Section 5 of Issue 17 listed four things the drag endpoints lacked compared with the whole-row pipeline. Against this week's code:

| Debt | Status |
|---|---|
| Row permission, `verifyIdPermissions` | **Paid**, on the board, calendar and gantt endpoints |
| Whole-row validation (`@Edit` limits, `DataProxy#validate`) | Open |
| Operation log and `EruptEditEvent` | Gantt always had them; board and calendar still publish nothing |
| Tree level check | Open |

So Issue 17's warning still stands: for a model whose rules live in `DataProxy#validate`, repeat them in `beforeUpdate` before allowing drags. With users drawing their own boards the exposure grows — drags used to exist only on models whose developer declared a board; now any model with a writable field may get one.

## 6. How does it compare with Mingdao / Jiandaoyun / Yida?

The table compares product shape. We did not test the internals of these platforms; their official documentation is authoritative.

| Dimension | Domestic platforms (Mingdao / Jiandaoyun / Yida) | Erupt |
|---|---|---|
| Who defines views | Business users in the UI; views are first-class objects | Developers via `@Vis`, plus layouts users save on the table page, side by side |
| View types | Table, board, calendar, gantt, gallery, map and more, evolving per platform | 8 for user layouts; `CUBE` and `TPL` only via developer declaration |
| Fields a view may name | Chosen in the view settings, visibility set separately | Fields with a column or search entry in the table, nothing extra |
| Authorizing a drag | The platform's view / field permission system | Edit-form writability + `@EruptScope` + row permission, judged on every write |
| Where a view lives | Platform metadata | One JSON row in `e_upms_table_view`, tenant-scoped |
| Validation and events after a drag | Handled inside the platform | `beforeUpdate` / `afterUpdate` run; board and calendar do not yet validate the row or publish events |
| Models of remote nodes | — | Models of erupt-cloud nodes may save sort and columns, **but not layouts** |

## 7. Up and running in 5 minutes

From an empty project to a working admin page, the full walkthrough has its own page:

**→ [Quick Start](/guide/quick-start)**

No new dependency or yaml this time; `e_upms_table_view` is a JPA entity of erupt-upms, created the same way as the other `e_upms_*` tables — projects that maintain their schema by hand need to add it. Once released, on any model's table page:

1. Set the sort, search and columns, then save the current state as a view from the views menu on the toolbar, choosing whether to share it;
2. To make it a board or a calendar, pick a layout type in the same dialog, then the group or date field — the dropdowns only list the fields the rules of section 4 allow (erupt-web's `table-layout.ts#settingFields` filters by the same readable / writable rules first, and the server checks again);
3. A frontend of your own can call `GET/POST/PUT/DELETE /erupt-api/table-view/{erupt}` directly; see the "Saved views" group in the [API reference](/en/api/).

If you are writing a view source of your own (say, department-level boards pushed from a config center), implement `xyz.erupt.core.service.EruptVisSource` as a Spring bean and the three write endpoints will ask it. Have the `Vis` you return go through `VisLayout.resolve` as well, or the constraints of section 4 do not apply to your source.

## 8. Next issue

This week's main repository has another pair of changes about refusal: `2b9094043` and `bb043b811` make a refused save report **every** field it refused at once, adding `R.errors` to the response, and let `DataProxy#validate` name the field with `EruptFieldException.of(Product::getPrice, "...")`. Interestingly, the second commit cut the first in half: field rules and declared limits are back to two steps, and a sub-table is named once.

**Say every error at once, or one at a time** — the next stop on the line from [Issue 19](/en/topics/declared-limits-server-side), "declare once, enforced everywhere". Next issue starts from the half that was cut between those two commits.

---

:::info Join the discussion
Source covered in this issue: main repository `erupt-core/.../core/util/VisLayout.java`, `.../core/service/EruptVisService.java`, `.../core/service/EruptVisSource.java`, `.../core/controller/vis/EruptBoardController.java`, `EruptCalendarController.java`, `EruptGanttController.java`, `.../core/proxy/JsonAnnotationProxy.java`; `erupt-upms/.../upms/model/EruptTableView.java`, `.../upms/service/EruptTableViewService.java`, `.../upms/controller/EruptTableViewController.java`; and `VisLayoutTest`, `TableViewTest` in `erupt-test`; in erupt-web, `src/app/build/erupt/view/table/table-views.component.ts` and `model/table-view.model.ts`.

Should sharing a view be a permission of its own? Today anyone who can open a model can share their view with everyone. Tell us on [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::
