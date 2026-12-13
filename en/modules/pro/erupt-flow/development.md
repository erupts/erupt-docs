# Workflow Development

Forms driven by the erupt workflow engine are erupt classes — workflows and business models share the same annotation system, giving you full control over data. This guide covers data model definition, flow callbacks, and launching flows via API.

## Define the Data Model

Add the `@EruptFlow` annotation to any erupt class and it becomes available as a workflow form in the flow designer:

```java
@EruptFlow
@Erupt(name = "Student Management")
@Table(name = "demo_student")
@Entity
@Getter
public class Student extends BaseModel {

    @EruptField(
        views = @View(title = "Name"),
        edit = @Edit(title = "Name", notNull = true)
    )
    private String name;

    @EruptField(
        views = @View(title = "Gender"),
        edit = @Edit(title = "Gender",
                     boolType = @BoolType(trueText = "Male", falseText = "Female"))
    )
    private Boolean sex;

    @EruptField(
        views = @View(title = "Birthday"),
        edit = @Edit(title = "Birthday",
                     dateType = @DateType(pickerMode = DateType.PickerMode.HISTORY)
                    ))
    private Date birthday;

    @EruptField(
        views = @View(title = "Grade"),
        edit = @Edit(title = "Grade", type = EditType.CHOICE, search = @Search,
                     choiceType = @ChoiceType(vl = {
                         @VL(value = "1", label = "Grade 1"),
                         @VL(value = "2", label = "Grade 2"),
                         @VL(value = "3", label = "Grade 3")
                     }, type = ChoiceType.Type.RADIO, trigger = Student.class, triggerParams = {"123"})
                    ))
    private Integer grade;

}
```

<img src="/flow/model.png" width="820">

:::tip `@EruptFlow` is optional as of 2.5.0
The flow configuration can use any model the current user can open as the flow form: models that declare `@EruptFlow` are listed under "Flow models", the others under "Other models you can open". Declaring the annotation lists the model among the flow models and attaches [flow callbacks](#flow-callbacks-flowproxy) through `flowProxy`; models designed by drag and drop always carry it. Sending a table's add / edit / delete through approval no longer needs the annotation either; see [Table add / edit / delete through approval](#table-add-edit-delete-through-approval).
:::

## Flow Callbacks (FlowProxy)

Implement flow callbacks when business logic must run on node transitions (e.g., updating business status, sending notifications).

**1. Implement the `FlowProxy` interface** — the corresponding methods are invoked as nodes are passed:

```java
@Component
public class FlowProxyImpl implements FlowProxy {

    @Override
    public void onNodeStart(EruptFlowInstance flowInstance, NodeRule nodeRule) {

    }

    @Override
    public void onNodeEnd(EruptFlowInstance flowInstance, NodeRule nodeRule, Flow flow) {

    }

    @Override
    public void onReject(EruptFlowInstance flowInstance, NodeRule nodeRule) {

    }

}
```

**2. Bind it via the `@EruptFlow` annotation**:

```java
@EruptFlow(flowProxy = FlowProxyImpl.class)
@Erupt(name = "Student Management")
@Table(name = "demo_student")
@Entity
@Getter
public class Student extends BaseModel {
}
```

All `FlowProxy` methods are default methods — override only what you need:

| Method | Triggered |
| --- | --- |
| onNodeStart | When a node starts |
| onNodeEnd | When a node ends |
| onReject | When the flow is rejected (an automatic rejection on approval timeout included) |
| onFinish(flowInstance) <Badge type="tip" text="v2.5.0+" /> | When the instance ends approved; for a table approval the held-back change has reached the table by then |
| onWithdraw(flowInstance) <Badge type="tip" text="v2.5.0+" /> | When the initiator withdraws the instance |
| onTerminate(flowInstance, reason) <Badge type="tip" text="v2.5.0+" /> | When the instance is terminated: a node failed, or the table refused the change of an approved instance; `reason` is the node's error or the table's refusal and may be null |

The callbacks run inside the flow's transaction, so a callback that throws rolls the whole step back.

## Launch a Flow via API

Besides launching flows from the UI, you can inject `FlowExternalService` and call `launchFlow` in code:

```java
public class FlowTest extends EruptDemoApplicationTests {

    @Resource
    private FlowExternalService flowExternalService;

    @Resource
    private EruptDao eruptDao;

    @Test
    void testLaunchFlow() {
        Student student = new Student();
        student.setName("John");
        student.setSex(true);
        EruptUser eruptUser = eruptDao.lambdaQuery(EruptUser.class)
            .eq(EruptUser::getAccount, "erupt").one();
        // Param 1: flow code, visible on the edit page after the flow is created
        // Param 2: flow initiator, obtainable by querying the EruptUser table
        // Param 3: instance of the data model bound to the flow
        flowExternalService.launchFlow("P1te0FLS", eruptUser, student);
    }
}
```

The flow code is shown on the flow edit page:

<img src="/flow/flow-code.png" width="900">

## Table Add / Edit / Delete through Approval <Badge type="tip" text="v2.5.0+" />

A plain table's **add, edit and delete can go through approval first and take effect only once approved** (maker-checker). The business model needs no code change and no `@EruptFlow`: tick the table operations a flow takes over in its configuration in the flow designer. Bindings apply per tenant.

| Flow setting | Field | Description |
| --- | --- | --- |
| Table operations | `EruptFlowConfig.actions` | Any of `ADD` / `EDIT` / `DELETE`. While one enabled flow takes an operation over, that operation takes effect only once approved; with none ticked the flow leaves the table alone and is launched from the dashboard only |
| When a new record is saved | `EruptFlowConfig.persist` | `BEFORE` (at launch, the default) / `AFTER_APPROVAL` (once approved). Applies to adds on the table and launches from the dashboard alike; an edit or a delete is always applied once approved |

What each operation does while under approval:

| Operation | On submit | Approved | Rejected / withdrawn |
| --- | --- | --- | --- |
| Add, `BEFORE` | The record is written at once; the record is the request itself | The record stays | The record stays |
| Add, `AFTER_APPROVAL` | The record lives in the flow instance only | Written to the table | Never written |
| Edit | The row is unchanged and frozen | The row takes the submitted values | The row is unchanged |
| Delete | The row is unchanged and frozen | The row is deleted | The row stays |

After submitting, the table says "Submitted for approval (number); ... once approved" instead of reporting a save. Other rules:

- **Picking the flow and the approvers**: when several flows take an operation over, the submitter picks one in a dialog, along with the people of its self-select nodes; with a single flow they may submit to, it is submitted straight away. When an operation needs approval but no flow lets the current user submit, the submission is refused with a hint to ask an administrator for access
- **Pending rows are frozen**: a row with an edit or a delete awaiting approval cannot be changed or deleted again (`flow.change_pending_locked`), so the checker approves exactly what will apply
- **No way around it**: an operation under approval is only taken through the table's submission; a direct write by import, cell edit, API or a custom handler is refused (`flow.change_requires_approval`)
- **A change the table refuses**: when an approved change fails on the table (validation, a unique constraint, ...), the instance ends `TERMINATED` instead of `FINISH`, the reason is kept in `EruptFlowInstance.commitError` and the initiator is notified. If the flow finishes within the submitting request (no node to wait on), the submission itself fails on the spot
- **Disabling a flow** stops new launches only: instances in flight are still listed and decided
- **Who can read an instance**: besides its initiator and participants, whoever can see the row, not only through the approval menu
- `EruptFlowInstance.action` records the table operation that launched the instance (null for a sub-flow)

What the table and tree views show (erupt-web):

- "Pending approval" in the toolbar lists the current user's own changes not applied yet (number, operation, submitted at)
- "Approval settings" opens the flows bound to the model in the flow designer, or creates one when there is none
- Rows under approval carry a mark, and a row's "Approval history" lists every approval of that row; a tree node waiting on an edit or a delete shows a clock
- The approval detail shows the table operation of the instance; edit and delete requests carry a note, and "View changes" compares the request with the record; an approved instance whose change was not applied shows why

Under the hood the takeover is `FlowModifyGate`, an implementation of erupt core's [`EruptModifyGate`](/en/advanced/data-proxy-crud#modify-gate) extension point: before a table's add / edit / delete is written, every `EruptModifyGate` bean is asked in turn, and the first one answering with a message owns the change while the table is left untouched.

## Flow Simulation <Badge type="tip" text="v2.5.0+" />

The flow designer's menu gains "Simulate": a dry run of the rule on the canvas, published or not yet saved. Pick an initiator (yourself when left empty) and fill in form values; a bottom drawer replays the run on a read-only canvas and lists, step by step, the nodes reached and who each one goes to.

![Flow simulation](/flow/simulation.png)

- **No side effects**: nothing is written, nobody is notified, no callback runs
- **Everyone asked is taken to agree**; custom nodes and sub-flows have side effects, so they are not run but taken to pass; approvers known only at run time (self-select, assigned by another node) are listed as candidates
- **The engine's own decisions**: branch matching, approver resolution and skip rules call the engine's own code, so a simulation cannot drift from a real run

A simulation ends in one of three outcomes:

| Status | Meaning |
| --- | --- |
| `FINISH` | Reaches the end |
| `TERMINATED` | Terminates at a failing node, e.g. an approval node that resolves to nobody |
| `PENDING` | Stops at a gateway none of whose branches matches and stays pending |

The endpoint is `POST /erupt-api/flow/simulate` (flow management menu permission required) with the body `{erupt, rule, data, initiator}`: `rule` is the node rule from the start node, `data` needs only the fields the conditions read, and `initiator` is the initiator's user id, the caller when left out.

Node cards in the designer now say in words what their node does (who it goes to, how it is decided, what a branch requires), and gateways explain how their branches are taken:

| Gateway | Branches taken |
| --- | --- |
| Exclusive | Conditions are checked in order; only the first branch that matches is taken |
| Inclusive | Every branch that matches is taken at once; the flow goes on when all of them finish |
| Parallel | Every path is taken at once; the flow goes on when all of them finish |

A default branch reads "Taken when no other branch matches".

:::warning Fix: parallel gateways no longer stall
The paths of a parallel gateway, as the designer draws them, carry no condition, and the engine used to read "no condition" as "does not match": a flow reaching a parallel gateway started no path and stayed pending for good. As of 2.5.0 parallel paths without a condition are all taken.
:::

## Approval Timeout <Badge type="tip" text="v2.5.0+" />

For an approval node with a timeout, 2.5.0 corrects three things:

- **The clock starts on arrival at the node**: it used to start at the launch of the instance, so a node late in a flow expired the moment it was reached. `approvalTimeoutHours` now counts from the node's record, written on first arrival and written again after a rollback brings the flow back
- **Every pending task is decided**: on expiry all tasks of the node still pending are passed or rejected together (task type `TIMEOUT_AUTO_PASS` / `TIMEOUT_AUTO_REJECT`), so the other approvers of a counter-sign or or-sign node, and tasks handed on by add-sign or transfer, are no longer left behind
- **An automatic rejection is a rejection**: the instance ends `REJECTED`, `FlowProxy.onReject` is called and the initiator is told the request was rejected because the node was not approved in time. It used to end a pending instance, which the engine finished as approved — applying the held-back table change

## Approval Center <Badge type="tip" text="v2.5.0+" />

The approval page is redrawn: an inbox on the left (its width dragged and remembered) with the views Todo / Done / CC Me / Created as tabs, each with its count, and the detail on the right — a facts band, the form, a side rail (records as a timeline, comments, data changes) and the actions; a narrow window stacks the rail below.

![Approval Center](/flow/approval-center.png)

| Feature | Description |
| --- | --- |
| Keyword search | Search by instance number, form content or the initiator's name, in all four views; backed by `ApprovalQuery.keyword` in the approval list query |
| Waiting time | A to-do shows how long it has waited, from the list row's `taskCreateTime` (when the task reached its assignee) |
| Batch decisions | In batch mode, tick several to-dos and agree to or reject them one after another with the same opinion; the page then says how many went through. A to-do that needs a signature or must assign people for a later node, and a task of a handling node, is decided on its own |
| Recent opinions | The approve / reject dialogs offer the opinions written lately (up to 6, kept in the browser) |
| Shortcuts | `J` / `K` or the `↓` / `↑` keys walk the list (not while a field has the keyboard) |
| Next to-do | The next to-do takes the place of the one just handled |

## Efficiency Metrics <Badge type="tip" text="v2.5.0+" />

erupt-flow ships two cubes for [erupt-cube](/en/modules/pro/erupt-cube), both restricted to the tenant of the signed-in user. 2.5.0 adds efficiency figures to them:

| Cube | New dimensions / measures |
| --- | --- |
| `Erupt Flow Instance` | Dimension `Action` (the table operation that launched the instance); measures `Withdrawn Count`, `Terminated Count`, `Avg Duration Hours` / `Max Duration Hours` (launch to end), `Finish Rate` (approved among the instances that ended), `Reject Rate` (rejected among the instances that ended) |
| `Erupt Flow Approval` (approval tasks) | Measures `Transfer Count`, `Timeout Count`, `Avg Handling Hours` / `Max Handling Hours` (how long a task waited for its assignee — grouped by node it is the bottleneck of a flow, by assignee the pace of a person), `Approval Rate` (agreed among the decided tasks), `Timeout Rate` (decided by a timeout among the decided tasks) |

Durations are stored in seconds first, so a cube only averages a plain number and works on any database:

- `EruptFlowInstance.durationSeconds`: seconds from launch to the end, whatever the outcome
- `EruptFlowInstanceApprovalTask.handleSeconds`: seconds from a task's arrival to its decision; a task born complete (a copy, a withdrawal) never waited and has none

Both are filled by an entity listener on every path that ends an instance or decides a task. Rows written before the columns existed have no value and stay out of the averages. Also fixed: the instance cube counted `Reject Count` on the status `REJECT`, which no instance ever has, so it was always 0; it now counts `REJECTED`.

## AI Tools <Badge type="tip" text="v2.5.0+" />

The flow tables are not erupt models, so the generic model tools of the AI never reach them. erupt-flow 2.5.0 ships `FlowTools` (`@AiToolbox`); with [erupt-ai](/en/modules/erupt-ai/tools) the AI assistant can read and decide approvals on behalf of the current user:

| Tool | What it does |
| --- | --- |
| `flowMyTasks` | Lists the current user's approval work: `view` is `TODO` (waiting for my decision) / `DONE` (I agreed) / `CC` (copied to me) / `CREATED` (I launched); filters by flow id and instance number; page size 20 by default, 100 at most |
| `flowInstanceDetail` | Reads an instance by its number: status, every task with who holds it and what they decided, progress node by node, and the form under approval |
| `flowApprove` | Agrees to an approval task held by the current user, with an optional comment |
| `flowReject` | Refuses an approval task held by the current user (a reason is required and shown to the initiator); the flow ends rejected |

- The tools call the same endpoints the approval page calls, so who may read an instance and who may decide a task are checked where they always are; a decision also requires the approval menu
- A form model that opted out of AI with `@Power(ai = false)` stays closed: its form is not shown and no decision is taken on it
- The agent receives a summary instead of the rule tree and the raw form
- `langchain4j-core` is an optional dependency, for the annotations only; without erupt-ai the module runs unchanged

## Flex Nodes <Badge type="tip" text="v2.1.0+" />

Flex nodes are **automated action nodes**: when the flow reaches one, it executes automatically without human approval — calling HTTP APIs, running scripts, mutating data, computing variables, sending notifications, or waiting for an external callback — giving flows automation capabilities.

### Variable Placeholders

Flex node configs support the `${expression}` placeholder, where the expression is a **JavaScript expression** evaluated by a sandboxed Nashorn engine (all Java class access is denied). Three context objects are available:

| Context | Meaning | Example |
| --- | --- | --- |
| `form` | The submitted form data | `${form.amount}`, `${form.user.name}` |
| `vars` | Variables computed by variable nodes | `${vars.tax}` |
| `flow` | The flow instance itself | `${flow.no}`, `${flow.status}` |

Arithmetic, ternary expressions, and string methods are all supported, e.g. `${form.amount > 1000 ? 'high' : 'low'}`, `${form.amount * 2}`. Unknown variables or evaluation errors resolve to an empty string.

### HTTP Node

Calls an external HTTP API. On a 2xx response, the status code and body are recorded as the node's flow data; a request error or non-2xx status terminates the flow with an error. Connect timeout is 10s, read timeout 30s.

| Config | Description |
| --- | --- |
| Request Method | GET / POST / PUT / DELETE / PATCH |
| Request URL | Supports placeholders, e.g. `https://api.example.com/order/${form.id}` |
| Request Headers | One per line, format `Key: Value` |
| Request Body | Shown for POST / PUT / PATCH only; supports placeholders, e.g. `{"orderId": "${form.id}"}` |

### Script Node

Runs a JavaScript (Nashorn) script. The script can read `form` (form data) and `flow` (the instance), and call any Spring bean via `bean('name')`, for example:

```javascript
bean('orderService').audit(form.id)
```

The returned value is recorded as the node's flow data; a thrown error terminates the flow.

:::warning
Unlike the sandboxed engine used for `${...}` interpolation, the script node's engine is **not** sandboxed — it runs trusted logic, so only users allowed to edit flow definitions should configure it.
:::

### Data Node

Inserts / updates / deletes a row of any registered Erupt model, reusing the Erupt data layer (data proxies, validation, and permissions all apply).

| Config | Description |
| --- | --- |
| Target Erupt | The target Erupt model |
| Operation Type | INSERT / UPDATE / DELETE |
| Data (JSON) | Supports `${form.x}` / `${flow.x}`; Insert/Update: field values (Update must include the primary key); Delete: `{"ids": ["${form.id}"]}` |

### Variable Node

Computes named variables and writes them into the `vars` namespace of the process context, so downstream nodes can reference them via `${vars.<name>}` — letting nodes pass computed data to each other.

The config is a JSON object whose keys are variable names and values are JavaScript expressions (over `form.x` / `vars.x` / `flow.x`), evaluated in declaration order — later expressions can reference earlier results:

```json
{
  "tax": "form.amount * 0.1",
  "total": "form.amount + vars.tax"
}
```

### Notify Node

Sends a notification to the flow initiator, using channels from the erupt-notice module.

| Config | Description |
| --- | --- |
| Notification Title | Supports the `${form.field}` placeholder |
| Notification Content | HTML, supports the `${form.field}` placeholder |
| Notification Channel | Multi-select, from channels configured in erupt-notice |
| Notification Scene | Select the notification scene |

### Wait Callback Node

The flow **pauses** at this node until an external system calls back, then continues — ideal for asynchronous integrations (e.g. waiting for a third-party system to finish processing). The scheduler never drives waiting nodes, so it waits indefinitely for the external trigger.

The external system resumes the flow via the following endpoint (requires an erupt login token in the `token` request header):

```
POST /erupt-api/flow/callback/{no}
```

- `{no}`: the flow instance's business number (`EruptFlowInstance.no`); the instance must be pending and paused on a wait-callback node.
- Request body (optional): a JSON object, stored into the form data as `form.<resultKey>` (the **Result Key** config, default `callback`), so downstream nodes can read the callback result via `${form.callback.x}`.

```bash
curl -X POST "https://your-host/erupt-api/flow/callback/FL20260814001" \
  -H "token: <erupt-token>" \
  -H "Content-Type: application/json" \
  -d '{"result": "success", "score": 98}'
```

## Gateway Conditions on Multi-valued Fields <Badge type="tip" text="v2.4.0+" />

A gateway branch is decided by running one query against the form model. **Multi-valued fields** — `MULTI_CHOICE`, `TAGS`, `CHECKBOX`, `TRANSFER` — are stored as a JSON array, a joined string or a many-to-many relation, which an SQL `in` cannot compare, so their conditions are evaluated in Java with set semantics while the remaining single-valued conditions still run as one SQL query:

| Operator | Matches when |
| --- | --- |
| Equals (EQ) | the record holds **any** of the configured values |
| Not equals (NEQ) | the record holds **none** of the configured values |
| Is null (NULL) | the stored set is empty |
| Not null (NOT_NULL) | the stored set has at least one value |

The condition picker in the flow designer lists these fields, so they can be used as branch conditions directly.

## Reviewer Resolution Check <Badge type="tip" text="v2.4.0+" />

When the reviewers configured on an approval node resolve to no user (a specified user left empty, a null predefined user), the flow now fails before any approval task is written. The error carries the i18n key `flow.reviewer_resolves_to_nobody` ("A reviewer resolves to no user; check the node's specified user") plus the instance ID, instead of an unreadable exception at transaction flush.

## Multi-tenant Support <Badge type="tip" text="v2.4.0+" />

Together with [erupt-tenant](/en/modules/pro/erupt-tenant/), erupt-flow needs no extra configuration:

- **Per-tenant rows**: `EruptFlowConfig` (definitions), `EruptFlowConfigGroup` (groups) and `EruptFlowInstance` (instances) carry a Hibernate `@TenantId` column, `'0'` for platform rows. A tenant session only sees and launches its own tenant's flows, and the instance lists and approval center are isolated the same way; the child tables (node records, approval tasks, comments, form histories) follow their instance.
- **User references**: the flow tables reference `e_upms_user` through `EruptUserVo`; tenant and platform users share that table, so approvers, CC users and organization heads all resolve within the instance's tenant, enforced by Hibernate.
- **Scheduler**: `FlowScheduler` has no session of its own. It scans every tenant's waiting nodes with `allTenants()`, then processes each instance with `UpmsTenantSessions.runBound(instance.getTenantId(), ...)`, inside a session of the instance's tenant, so approvers and notices land in the right tenant.

---

Need custom node types or global flow behavior? Continue with [Custom Extensions](/en/modules/pro/erupt-flow/custom-node).
