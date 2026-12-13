---
title: "EruptModifyGate × FlowModifyGate × FlowCommit: Approval Is Not a Status Column on the Business Table"
description: "The usual way to put approval on a table's add, edit and delete is to write the row first and add a status column. Erupt does the opposite: a 3-method SPI takes the change over before it reaches the table, it waits in the flow instance, and it is written only once approved. This issue covers the gate in erupt-core, the two locks in erupt-flow, and whose identity the final write runs under."
outline: deep
---

# Issue 29 · Approval Is Not a Status Column

> The intuitive way to put approval on a table is a `status` column: write the row, then wait for someone to flip it to "approved". Erupt goes the other way: **the change is taken over before it touches the table and waits in the flow instance; approval is the first time the table is written**. What makes this work is not an annotation on the model but an interface with 3 default methods in `erupt-core`, and two locks in `erupt-flow` that cover for each other.
>
> _Published 2026-11-15 · ~10 min read_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Follow the Erupt Official Account</div>
    <p class="topic-mp-qr__desc">Each issue debuts here, along with release notes, source-code deep dives, and community case studies.</p>
  </div>
</div>

[[toc]]

## 1. Why this issue

"Edits to this table need a manager's approval" is one of the most common admin requirements. Two common ways it is built in China:

- **JeecgBoot / the RuoYi family**: the business table carries a flow status column (such as `bpm_status` or `status`), business code starts the flow after saving, and lists, reports and downstream APIs each filter by status.
- **DingTalk Yida / Jiandaoyun**: a form is created as either a "flow form" or a "plain form", so whether it needs approval is decided the moment the form is created.

We have not seen how these products are built inside and draw no conclusion about them. What we can state is the inherent cost of the status-column route: **the unapproved data is already in the table**. Every reader of the table has to remember to filter it. "Edit pending approval" is harder still: does the row hold the old values or the new ones, and who puts it back after a rejection?

So this issue's claim is:

> **A change under approval does not belong to the business table. It is a request that has not been carried out yet, and it should wait where requests wait.**

Banking calls this maker-checker. Commit `befd80d0a` in the main repository and erupt-flow `#15` make it the default behavior of a table.

:::info Version note
The source covered here is on the main repository's `develop` branch and erupt-flow's main branch. **2.4.0 does not include it**; it ships with the next release.
:::

## 2. Two paradigms

| | Status column | Takeover (Erupt) |
|---|---|---|
| Add under approval | The row is in the table, `status = pending` | A choice: written at launch as before (`BEFORE`), or held in the flow instance only (`AFTER_APPROVAL`) |
| Edit under approval | The row holds the new or the old values; the other copy needs a home | The row keeps its values, the new ones wait in the instance and apply on approval |
| Delete under approval | A soft-delete flag or status bit | The row stays as it is and is deleted on approval |
| Rejection | Flip the status back, roll data back if needed | The table never changed; nothing to do |
| Code reading the table | All of it filters by status | Does not need to know approval exists |
| Model code | Add a column, or an annotation | Unchanged; the flow config names the operations that need approval |

The last row is easy to miss in this change: the comment on `xyz.erupt.flow.annotation.EruptFlow` now reads "Optional on a model: any local model can be picked in the flow config". A model no longer declares that it "supports flows"; the binding lives in two columns of `EruptFlowConfig` and takes effect per tenant.

## 3. Facts you can count

- `xyz.erupt.core.service.EruptModifyGate`: **3 default methods**, 39 lines for the whole file;
- `EruptModifyController` gains 24 lines for it, wired into **3 entry points**: add, update, delete;
- `xyz.erupt.flow.constant.FlowAction` has 3 values (`ADD` / `EDIT` / `DELETE`), `FlowPersist` has 2 (`BEFORE` / `AFTER_APPROVAL`);
- `xyz.erupt.flow.erupt.FlowModifyGate` is 159 lines and reads **2 request headers**: `erupt-flow-id` (the flow the user picked when several apply) and `erupt-flow-assignees` (self-selected approvers);
- the erupt-flow commit touches 38 files, +2854 / −337 lines, including 266 new test lines in `FlowModifyGateTest` and 503 in `FlowInstanceServiceTest`.

## 4. The gate: ask around before writing

The body of the interface (imports and the class comment left out, method comments folded to one line):

```java
package xyz.erupt.core.service;

public interface EruptModifyGate {

    /** @return a message for the user when the insert was taken over, null to let it proceed */
    default String add(EruptModel eruptModel, JsonObject data) {
        return null;
    }

    /** @return a message for the user when the update was taken over, null to let it proceed */
    default String update(EruptModel eruptModel, JsonObject data) {
        return null;
    }

    /** @return a message for the user when the delete was taken over, null to let it proceed */
    default String delete(EruptModel eruptModel, List<Object> ids) {
        return null;
    }

}
```

There is one convention: **return `null` to let the change proceed, return a sentence to say "this change is mine"**. `EruptModifyController` asks each gate after the power check and before the write:

```java
Erupts.powerLegal(eruptModel, PowerObject::isEdit);
for (EruptModifyGate gate : eruptModifyGates.orderedStream().toList()) {
    String message = gate.update(eruptModel, data);
    if (null != message) return takenOver(message);
}
eruptModifyService.updateEruptData(eruptModel, data);
return R.ok();
```

Three details worth a pause:

1. **The gate comes after the power check.** Someone without edit power cannot even submit for approval, and the gate does not redo authorization.
2. **The first to answer owns the change.** `orderedStream()` follows Spring's `@Order`; once a gate returns a message, neither the later gates nor the write happen.
3. **The response is `INFO`, not `SUCCESS`.** `takenOver` sets the status to `R.Status.INFO` and the prompt to `R.PromptWay.DIALOG`; the comment says "INFO tells the frontend not to report it as done". The user gets a dialog, "Submitted for approval (number); the edit applies once approved", not a "saved" toast.

Why not `xyz.erupt.annotation.fun.DataProxy#beforeUpdate`? Because a `DataProxy` hook has two outcomes: return normally (the write goes on) or throw (an error). The third outcome, "not written, yet not a failure", is one it cannot express.

## 5. Two locks: the gate takes the front door, DataProxy the others

`FlowModifyGate` in erupt-flow is the first implementation of `EruptModifyGate`. Taking the edit:

```java
@Override
@Transactional
public String update(EruptModel eruptModel, JsonObject data) {
    EruptFlowConfig flow = this.chooseFlow(eruptModel, FlowAction.EDIT);
    if (null == flow) return null;
    EruptFlowInstance instance = flowInstanceService.createEditInstance(flow, eruptUserService.getCurrentUid(), data);
    this.launch(instance);
    return I18nTranslate.$translate("flow.edit_submitted").replace("{0}", instance.getNo());
}
```

When no enabled flow serves the operation, `chooseFlow` returns `null` and the table behaves as it does without erupt-flow. When one does, the submitted form is stored in a flow instance and launched. Before storing it, `createEditInstance` runs the checks an update would have run: scope binding, field validation, the row-level `verifyIdPermissions`, `EruptValueValidator`. **A draft fails at submission, not when the last approver clicks approve.** It also writes an `EruptFlowInstanceFormHistory` with the JSON before and after, so the checker reads a difference.

But the gate sits on the controller's three entry points only. Import, cell edit and custom code calling the service do not pass it. So there is a second lock, in the write pipeline:

```java
// An operation an enabled flow serves is taken only that way: the table's add / edit / delete
// are routed into the flow by FlowModifyGate, so a write reaching here unannounced bypassed the approval
// (import, cell edit, API, a custom handler) and is refused
@Override
public void beforeUpdate(Object o) {
    this.requireApproval(FlowAction.EDIT);
    this.requireUnlocked(o);
}
```

`xyz.erupt.flow.erupt.FlowPostDataProxy` is registered by `EruptFlowAutoConfiguration` through `xyz.erupt.core.interceptor.PostDataProxy.register(...)` and applies to every model. It does two things:

- `requireApproval`: the operation needs approval and the write was not made by the flow itself, so it is refused with "Changes to this data go through approval";
- `requireUnlocked`: the row has an edit or a deletion awaiting approval, so it is refused. The comment gives the reason: "the checker approves what they see". **The checker approves the version on screen, so the row must stay frozen while the request is open.**

How does the flow's own final write get past the second lock? Through `xyz.erupt.flow.context.FlowCommit`, a `ThreadLocal<String>` that remembers which model is being committed. Only that model passes; any other model a hook writes along the way is still guarded.

:::tip The counter-intuitive part
The gate **reroutes the request**; the lock **keeps anyone from going around**. A gate without the lock is bypassed by one Excel import. A lock without the gate leaves the user with an error and no idea where to submit. Two extension points each do half, and neither was stretched to do the other's half.
:::

### After approval: who writes?

`FlowInstanceService#commit` is where the table is finally written:

```java
this.asInitiator(instance, () -> FlowCommit.run(instance.getErupt(), () -> {
    switch (instance.getAction()) {
        case ADD -> {
            // inserted at launch already (persist BEFORE)
            if (null != instance.getEruptModelId()) return;
            Object pk = eruptModifyService.insertEruptData(eruptModel, JsonParser.parseString(instance.getData()).getAsJsonObject());
            Erupts.requireNonNull(pk, I18nTranslate.$translate("flow.form_pk_missing") + ": " + instance.getErupt());
            instance.setEruptModelId(pk.toString());
        }
        case EDIT -> eruptModifyService.updateEruptData(eruptModel, JsonParser.parseString(instance.getData()).getAsJsonObject(), false);
        case DELETE -> {
            // removed meanwhile by other means: the request is fulfilled either way
            if (null != preEruptDataService.getEruptById(eruptModel, instance.getEruptModelId())) {
                eruptModifyService.deleteEruptData(eruptModel, List.of(instance.getEruptModelId()), false);
            }
        }
    }
}));
```

- **It writes as the initiator** (`asInitiator`). The record's author is whoever asked for the change, not whoever approved it.
- **It skips the row's data-scope check** (`updateEruptData(..., false)`, the overload the main repository added for this). The row was checked against the initiator's data scope at submission; the session now is the approver's, whose scope should not decide this write.
- **It runs in a transaction of its own** (`tryCommit` uses `PROPAGATION_REQUIRES_NEW`). The table may still refuse after everyone approved: the row is gone, a unique key is taken, a hook objects. The instance then becomes `TERMINATED`, the reason goes into `commitError`, the initiator is notified, and **the approvals already given are not rolled back**.

## 6. How does it compare with JeecgBoot / RuoYi / Yida?

We have not tested these products item by item. The middle column lists **questions worth asking when choosing**; their official documentation is the authority.

| Dimension | Chinese counterparts: what to ask | Erupt |
|---|---|---|
| Where data under approval lives | JeecgBoot, RuoYi: does the business table need a flow status column? Is an unapproved row already in the table? | Edits and deletes wait in the flow instance; adds follow `FlowPersist` |
| Adding approval to an existing table | Does the schema or the business code change? Yida, Jiandaoyun: can a plain form become a flow form? | The model is unchanged; the flow config ticks the table operations it serves |
| The row while an edit is pending | New values or old? Who restores it after a rejection? | The row keeps its values and is frozen; a rejection restores nothing |
| Writes that skip the UI | Are import, APIs and batch operations held to approval too? | `FlowPostDataProxy` refuses a write the flow did not make |
| Identity of the final write | Is the creator / editor the maker or the checker? | Written as the initiator, in its own transaction |
| Several flows for one operation | Can it branch by person or condition? | Filtered by who may submit; the user picks when several remain |

### Costs and limits

- **Not released yet**; see the note at the top.
- **The gate is on three HTTP entry points only.** If you implement `EruptModifyGate` yourself, you owe the other write paths a lock of your own, or you have only blocked the form's button.
- **The row is frozen during approval.** Nobody can change a record with an edit pending, not even through another flow.
- **Remote models are excluded.** `flowCapable` rules out erupt-cloud node models: "a remote one has no class to hold its form".
- **A batch delete is N instances.** Deleting 20 rows is 20 approval requests.
- **Approved is not applied.** When `tryCommit` fails the instance terminates and the initiator submits again.

## 7. Up and running in 5 minutes

The full path from an empty project to a working admin page is its own page:

**→ [Quick Start](/guide/quick-start)**

Approval belongs to the commercial module erupt-flow; dependency and setup are in the [erupt-flow quick start](/en/modules/pro/erupt-flow/quick-start). After that, putting approval on an existing table takes no code: pick the model in a flow config, tick the table operations it serves (`actions`), and choose when a new record reaches the table (`persist`). It holds as soon as it is saved: `FlowBindingService` reads the flow configs each time, so there is no cache to refresh.

To take over writes without erupt-flow (say, to send changes into an OA system you already run), implement `xyz.erupt.core.service.EruptModifyGate` and register it as a Spring bean. Then reread the second lock in §5.

## 8. Next issue

"Batch edit" has been postponed twice; the next issue delivers it, and it follows from this one. Select rows and write one value to one field: it looks like `UPDATE ... WHERE id IN (...)`, but in the source every row goes through the cell-edit pipeline and any rejected row rolls the whole batch back. Because it uses the pipeline, this issue's second lock applies to it as well. **Why a batch operation should not bypass the pipeline** is next.

---

:::info Join the discussion
Source covered in this issue: in the main repository `erupt-core/.../core/service/EruptModifyGate.java`, `.../core/controller/EruptModifyController.java`, `.../core/service/EruptModifyService.java`; in erupt-flow `.../flow/erupt/FlowModifyGate.java`, `.../flow/erupt/FlowPostDataProxy.java`, `.../flow/context/FlowCommit.java`, `.../flow/service/FlowInstanceService.java`, `.../flow/service/FlowBindingService.java`.

Is freezing the whole row during a pending edit too strict, and should it freeze only the fields being changed? Leave a note in [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::
