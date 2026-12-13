---
title: "Vis.Type.SHEET × findDataByIds × NodeCapability.BATCH: A Table You Can Fill In Added One Read Endpoint"
description: "Turning an admin list into a table you type into usually means giving the grid a batch save endpoint. The SHEET view Erupt landed this week adds no write endpoint at all: every row is an edit form, saved the way the form already saves. The only thing the server gained is a batch read by primary key. This issue covers why it is a read, how it reads, and what it does not cover."
outline: deep
---

# Issue 33 · A Table You Can Fill In Added One Read Endpoint

> "Let me type into it like a spreadsheet" is the most requested feature of an admin list, and the obvious implementation is a `saveBatch` for the grid: collect the changed rows into an array and submit them at once. `Vis.Type.SHEET`, which landed in Erupt this week, goes the other way: **the whole table is editable and not one write endpoint was added.** Every row is an edit form, saved along the path the edit dialog already takes. The only endpoint the server gained is a read: `POST /erupt-api/data/batch/{erupt}`.
>
> _Published 2026-12-03 · ~10 min read_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Follow Erupt on WeChat</div>
    <p class="topic-mp-qr__desc">Every issue is published here first, along with release notes, source walkthroughs and community picks.</p>
  </div>
</div>

[[toc]]

## 1. Why this issue

The [previous issue](/en/topics/ai-tool-borrowed-permission) ended on a question. [Issue 10](/en/topics/cell-edit-whole-row) argued that a cell edit does not deserve a write path of its own; does that still hold when the whole table is cells? The frontend half reached erupt-web this week, so the question can be answered.

First, the usual approach. Dictionaries, price lists and rosters are entered in bulk, and one dialog per row is slow. So the table becomes an editable grid with a new endpoint:

```
POST /api/{table}/saveBatch   body: [ {id: 1, ...}, {id: 2, ...}, {...新行} ]
```

Once that endpoint exists, questions follow. If row 3 of the array fails validation, are rows 1 and 2 rolled back? With new and changed rows mixed together, in what order do their hooks run? On a table under approval, is a submit of 20 rows one approval or twenty? Read-only mode, tenant scope, row-level permission: the form's path already checks them, so who adds them to this one?

How Jiandaoyun's and Mingdao's table views, JeecgBoot's JVxeTable or RuoYi's generated master-detail pages answer these, we have not verified one by one and draw no conclusion. This issue covers only our own choice:

> **An editable table is another layout of the form, not another kind of write. The endpoint it adds should be a read, not a write.**

:::info Version note
The source for this issue is on the `develop` branch of the main repository and of erupt-web. **It is not in 2.4.0** and ships with the next release.
:::

## 2. Two paradigms

| | The grid has its own batch save | A row is a form (Erupt `SHEET`) |
|---|---|---|
| Write endpoint | A new one that takes an array | None added: a new row goes to `POST /data/modify/{erupt}`, a changed row to `/update` |
| Validating a row | Redone in the new endpoint, or skipped | What the edit dialog's submit runs, on the same route |
| Approval, read-only mode | The new endpoint has to wire them in | `EruptModifyGate` sits in the route, so they apply |
| Initial value of a cell | Whatever the list returned | The record is read again by primary key (see §5) |
| Transaction over several rows | Can be one for the batch | **None**: one request and one transaction per row |
| Added on the server | A write path and all of its constraints | One read endpoint |

The fifth row is a cost, not a benefit. §6 comes back to it.

## 3. Some countable facts

- Main repository `5fbc408fe`: **7 files, +15 / −6**. One enum value each for `Vis.Type.SHEET` and `MenuTypeEnum.SHEET`, plus giving the new menu type the same function buttons as a table;
- main repository `332d9beec`: 23 files, +373 / −2, all for one read endpoint;
- erupt-web `97eca637` (40 files, +2208 / −304) and `b0623f51` (9 files, +209 / −150): the interface half;
- `xyz.erupt.core.controller.EruptModifyController` had **6** write routes before SHEET and has **6** after; `EruptDataController` gained **1**, `POST /batch/{erupt}`;
- `Vis.Type` now has **10** values and `MenuTypeEnum` **12**;
- the main repository has **6** implementations of `xyz.erupt.core.service.IEruptDataService`; **4** of them (JPA, JDBC, MongoDB, erupt-designer) override `findDataByIds` with a single query and the other 2 use the default;
- primary keys go out in chunks of **500** (`FIND_ID_CHUNK`; the comment cites Oracle's limit of 1000 values in an IN list);
- **16** edit types are edited in a cell, attachments are shown but not edited there; sub-tables, `COMBINE`, `TPL` and the like are left to the row's edit dialog;
- `xyz.erupt.cloud.common.node.NodeCapability` went from 1 value to **2**: `INVOKE` and `BATCH`.

## 4. A row is a form

There are two ways to open one. Declare a view on the model:

```java
@Erupt(
        name = "Price list",
        vis = @Vis(title = "Fill in", type = Vis.Type.SHEET)
)
@Entity
public class PriceItem extends BaseModel {
    // fields are declared with @EruptField as usual, nothing is written again for the sheet
}
```

Or leave the model alone and change the menu type from "Table View" to "Sheet View" (`MenuTypeEnum.SHEET`). The framework is its own first user: the dictionary and dictionary item menus were switched this week:

```java
// xyz.erupt.upms.EruptUpmsAutoConfiguration
// dictionaries are typed in by the batch: both open as an editable sheet
menus.add(MetaMenu.createEruptClassMenu(EruptDict.class, manager, 50, MenuTypeEnum.SHEET));
menus.add(MetaMenu.createEruptClassMenu(EruptDictItem.class, manager, 51, MenuTypeEnum.SHEET, MenuStatus.HIDE));
```

What the frontend does is stated in the class comment of `sheet.component.ts`: "every cell is the control of the edit form, and a row is saved with its save button, as the whole record the edit dialog would submit". Each row holds its own clone of the form model, and a cell contains the very control the edit form uses, so linkage rules and reference pickers work per row. The save button at the end of a row calls two functions the page hands it, the same two the add dialog and the edit dialog call.

So on the server, saving a row is this route, which has been there all along:

```java
// xyz.erupt.core.controller.EruptModifyController
@PostMapping("/{erupt}/update")
@EruptRecordOperate(value = "UPDATE", dynamicConfig = EruptRecordNaming.class)
@EruptRouter(skipAuthIndex = 3, authIndex = 1, verifyType = EruptRouter.VerifyType.ERUPT, highSafe = true, power = EruptRouter.Power.EDIT, payload = EruptRouter.Payload.RECORD)
@Transactional
@SneakyThrows
public R<Void> updateEruptData(@PathVariable("erupt") String erupt, @RequestBody JsonObject data) {
    EruptModel eruptModel = EruptCoreService.getErupt(erupt);
    Erupts.powerLegal(eruptModel, PowerObject::isEdit);
    for (EruptModifyGate gate : eruptModifyGates.orderedStream().toList()) {
        String message = gate.update(eruptModel, data);
        if (null != message) return takenOver(message);
    }
    eruptModifyService.updateEruptData(eruptModel, data);
    return R.ok();
}
```

Not one line of it changed for SHEET. Everything it brings therefore stays as it was:

- `@Power(edit)` and the role's "edit" button. `EruptFunPermissions.byMenuType` generates the same function buttons for a sheet menu as for a table menu, so the new menu type needs no authorization scheme of its own;
- whole-row validation and `validate` / `beforeUpdate` / `afterUpdate` of `xyz.erupt.annotation.fun.DataProxy`, given a complete entity;
- the approval gate of [issue 29](/en/topics/modify-gate-approval) and the read-only mode of [issue 31](/en/topics/site-settings-overlay). Both implement `xyz.erupt.core.service.EruptModifyGate` and run in the `for` loop above. Changing a row in the sheet of a table under approval produces an approval request, not a write;
- the operation log, `EruptEditEvent` and record history.

:::tip A counterintuitive takeaway
The cell edit of issue 10 "receives one field, so it fetches the whole row and patches it". SHEET does not even need that step: it never calls `update-cell`, because it already holds the whole row. **The more a table resembles a form, the less server code it needs of its own.** The Java the main repository changed for the write side of SHEET is 15 lines.
:::

## 5. The only addition is a read

The list has already fetched the rows of the page. Why read them again?

Because the values in a list are meant to be looked at. Issue 10 recorded this trap in its §5: `DataProxy#afterFetch` may format an amount or mask a phone number, and an in-table editor seeded from the list would write `138****0000` back to the database. The edit dialog does not have the problem. It opens through another endpoint, `GET /erupt-api/data/{erupt}/{id}`, which calls `editBehavior`, not `afterFetch`.

Every row of a SHEET is a form, so its initial values must come from that endpoint too. The first version did exactly that: one GET for each row coming into sight, 50 requests for a page of 50 rows. `332d9beec` turned them into one:

```java
// xyz.erupt.core.service.IEruptDataService
@Comment("Retrieve several records by primary key, in the order asked for; a record that does not exist is left out. " +
        "One read per key unless the store overrides it with a single query")
default List<Object> findDataByIds(EruptModel eruptModel, @Comment("Primary key values") Collection<?> ids) {
    List<Object> list = new ArrayList<>();
    for (Object id : ids) {
        Object data = this.findDataById(eruptModel, id);
        if (null != data) list.add(data);
    }
    return list;
}
```

The default is a loop, so any custom data source works unchanged; a store that wants to save queries overrides it. The JPA override writes the `IN` as a criteria query and leaves the SQL to the dialect:

```java
// xyz.erupt.jpa.service.EruptDataServiceDbImpl#findDataByIds
for (int i = 0; i < keys.size(); i += FIND_ID_CHUNK) {
    CriteriaQuery<Object> query = em.getCriteriaBuilder().createQuery(Object.class);
    Root<?> root = query.from(clazz);
    query.select(root).where(root.get(eruptModel.getErupt().primaryKeyCol()).in(keys.subList(i, Math.min(i + FIND_ID_CHUNK, keys.size()))));
    for (Object entity : em.createQuery(query).getResultList()) {
        this.initializeCollections(clazz, entity);
        found.put(unit.getIdentifier(entity), entity);
    }
}
// in the order asked for, as the read of one key after the other answers them
return ids.stream().map(found::get).filter(Objects::nonNull).collect(Collectors.toList());
```

Three things are worth pointing out.

**Its permission is copied.** The `@EruptRouter` on the batch route equals the one on the single GET (`EDIT` or `VIEW_DETAILS`), and so do the two checks in the method body: `Erupts.powerLegal`, then `eruptService.verifyIdPermissions(eruptModel, ids)`. The latter sends one `count` for the keys together with the caller's scope conditions and refuses the whole batch when the number falls short. `EruptControllerTest#testGetByIds` pins this down: with one id that does not exist, the response is not 200. Each record read then gets its own `editBehavior` call, as a single read does.

**Nodes need no upgrade.** On erupt-cloud, a node that declares the `batch` capability is forwarded the call. For a node that does not, or one that answers 404 / 405, the server reads the rows one by one through the node's existing GET and assembles them. The Spring node and erupt-cloud-node-lite declare it; the eight languages of erupt-sdk were not touched. §3.3 and §5.4 of `erupt-cloud/PROTOCOL.md` describe the rule.

**Only what is in sight is read.** The frontend watches every row with an `IntersectionObserver` (`rootMargin: 400px`). A row has its record read and its controls mounted when it comes near the viewport, and a row that leaves without changes falls back to the text of the list. Rows that come into sight together share one `/batch` call. A page of hundreds of rows costs one list query plus the few dozen rows on screen.

## 6. How does this compare with Jiandaoyun / Mingdao / JeecgBoot?

We have not verified each platform's implementation. The middle column lists questions worth asking, not conclusions.

| Dimension | Questions worth asking (Jiandaoyun / Mingdao / JeecgBoot / RuoYi) | Erupt `SHEET` |
|---|---|---|
| Write endpoint | Does saving an editable table use the same endpoint as submitting the form? | Yes: `POST /data/modify/{erupt}` and `/update` |
| Validation and hooks | Do cross-field rules and backend extensions configured on the form apply in the table, or are they configured twice? | Same route; `DataProxy` gets a complete entity |
| Approval | What happens when a row of a table under a workflow is changed in the grid? | It passes `EruptModifyGate` and becomes an approval request |
| Initial value of a cell | Can a masked or formatted display value be saved back as it is? | The value comes from the record endpoint, not from the list |
| Large pages | With hundreds of rows on a page, is every row a full set of controls? | Only rows in sight are mounted; records are read in batches |
| Remote data | Does the table view still work when the data is not in the local database? | Works on erupt-cloud nodes, row by row without the `batch` capability |
| Turning it on | Do the columns have to be designed again for the table? | `@Vis(type = Vis.Type.SHEET)`, or another menu type |

### Costs and limits

- **Not released yet**, see the note at the top.
- **Saving several rows is not one transaction.** "Save all" in the page's bottom bar sends one request per row and stops at the first row that does not go through; the rows before it are already committed. The source comment gives the reason: "each may ask something first (an approval flow to pick)". Where all-or-nothing is required, only the `update-cells` of [batch editing](/en/annotation/power) offers it today, and it changes one field at a time.
- **A comment in the main repository disagrees with the implementation.** The SHEET comments in `Vis.java` and `MenuTypeEnum.java` both say "saved cell by cell", which the previous issue quoted. erupt-web actually saves **by row**, submitting the whole record. The frontend source is what runs; those two comments should be changed.
- **SHEET does not read `cellEdit`.** We found no reference to it under `vis/sheet` or `row-grid`, and `PASSWORD` is on the list of controls edited in a cell. Issue 10 said `@Edit(cellEdit = false)` keeps credentials out of an in-table popover; that switch has no effect on a sheet. A sheet means the form, and obeys only `@Power(edit)`, row power and read-only.
- **Fields too large for a cell still open a dialog.** Rich text, code editors, sub-tables and the like are left to the row's edit dialog. If the model has even one required field without a cell, "new row" falls back to the page's add dialog.
- **Unsaved rows hold back paging.** Turning the page or changing the page size asks first; drafts (new rows without a primary key yet) stay at the end.
- **The batch read was verified narrowly.** The commit message says "run on H2 only" and, for MongoDB, "compiled but not run"; that implementation does not chunk. The branch of `EruptDataController` for `isRemote()` models still calls `findById` per key.
- **No permission item of its own.** Whether a sheet is available depends on the menu type or the `@Vis` declaration. There is no switch such as `@Power(sheet = false)`.

## 7. Up and running in 5 minutes

Going from an empty project to a working admin page has its own page:

**→ [Quick Start](/guide/quick-start)**

This issue needs no new dependency and no yaml. Once released there are two ways to use it:

- add a view to a model: `@Erupt(vis = @Vis(title = "Fill in", type = Vis.Type.SHEET))`. It sits in a tab next to the table, board and other views, see [@Vis](/en/annotation/vis);
- change no code: under **System Management → Menu**, set the menu type to Sheet View and keep the Erupt class name as its value, see [Menu Management](/en/modules/erupt-upms/menu).

Speeding up a custom data source is optional. A class that implements `IEruptDataService` runs unchanged, with one read per row of the page. To make it one query, override `findDataByIds` as in §5 and keep its two promises: answer in the order asked for, and leave out a row that does not exist. See [Custom Data Source](/en/advanced/custom-datasource).

## 8. Next issue

The backlog has not changed: `LoginPolicy` with `UpmsSettingsOverride`, and "batch editing", are still in the pool, with no date promised.

The main repository also took two very small commits this week, `d00e08b28` and `ce004e41a`. They turn "Reset Password" and "Reset MFA" in the user list into a button menu each under the user menu, through `ViaMenuValueCtrl`. Before that the two row operations had no `show` condition, so every role holding the user menu saw them. **When should a row operation have a permission item of its own?** The list of costs in the [previous issue](/en/topics/ai-tool-borrowed-permission) happens to owe exactly this, and the next issue may pick it up from there.

---

:::info Join the discussion
Source for this issue: in the main repository `erupt-annotation/.../annotation/Vis.java`, `erupt-core/.../core/constant/MenuTypeEnum.java`, `.../core/controller/EruptDataController.java`, `.../core/controller/EruptModifyController.java`, `.../core/service/IEruptDataService.java`, `.../core/service/PreEruptDataService.java`, `erupt-data/erupt-data-jpa/.../jpa/service/EruptDataServiceDbImpl.java`, `erupt-cloud/erupt-cloud-common/.../common/node/NodeCapability.java`, `erupt-cloud/PROTOCOL.md` and `erupt-test/.../core/EruptControllerTest.java`; in erupt-web `src/app/build/erupt/vis/sheet/` and `components/row-grid/`.

Should "Save all" be one transaction: when a row fails, is it better to keep the rows already committed or to roll them back? Leave a post in [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::
