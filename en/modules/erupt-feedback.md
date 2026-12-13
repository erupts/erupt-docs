# Erupt Feedback Page Feedback

erupt-feedback lets users point at the admin UI itself: pick the button, column, field or form panel that is wrong, write one line about it, and submit — that is a piece of feedback with its context attached. Every picked element is recorded the way erupt sees it — its **model**, **field**, **view** (list / sheet / edit form / page) and which **panel** of the edit dialog it sat in — so whoever handles it knows which annotation on which class to change instead of guessing from a screenshot. No code to write.

> Minimum version: **2.5.0**

## Setup

```xml
<dependency>
  <groupId>xyz.erupt</groupId>
  <artifactId>erupt-feedback</artifactId>
  <version>${erupt.version}</version>
</dependency>
```

`erupt-spring-boot-starter-all` already includes this module, so projects on starter-all need not add it. The module depends on `erupt-upms`; feedback lives in two tables of its own on the server.

Auto configuration announces the module to the frontend through `registerProp("erupt-feedback")` and registers under **Audit & Logs**:

| Menu | Type | Description |
| --- | --- | --- |
| Feedback | Table | Where all feedback is handled, sort 60 |
| Submit Feedback | Button (value `erupt-feedback-submit`) | A button menu under Feedback. **Only users holding it see the feedback entry on the page** |

:::tip Who submits, who handles
Submitting and handling are separate permissions: grant the Submit Feedback button to the roles that should leave feedback, and the Feedback table menu to the people who handle it. A user holding only Submit Feedback never sees anyone else's feedback, only their own under My feedback.
:::

## Leaving Feedback

For users with the submit permission a **Feedback** tab appears on the right edge of the window (not on mobile). Drag it up or down out of the way; the position is remembered in the browser. Dropped onto another edge tab (the AI assistant, say) it moves just past it, so the two never overlap.

1. **Pick elements**: click the tab to start picking. The element under the pointer is framed with its name; click to choose it. Hold `Alt` for a finer element (the text inside a cell rather than the whole cell); `Esc` quits. While picking, clicks do not reach the page — a select does not open, a link does not navigate.
2. **Write**: a feedback card opens. Each element is marked on the page with a numbered frame that follows it as the page scrolls. The card lists each element's name and context (for example `Order › Amount (amount) › Form · panel 2`); **Pick another** adds more, up to 20 elements per feedback.
3. **Choose a type and submit**: the type is **Bug / Suggestion / Style**; say what is wrong and what it should be, then submit.

Submitting also records the page route (without the locate parameter), the page's model, the record ID of the edit dialog the elements sit in, and the browser user agent and window size.

### My Feedback

**My feedback**, on the picking tip bar and on the feedback card, lists your latest 50 pieces of feedback with type, status, time, the element list and the handler's reply:

- **Locate**: goes back to the page it was written on (reopening the record when it was written in an edit dialog), frames the elements chosen then and scrolls to the first. Elements no longer on the page are reported as "N element(s) are not on this page", usually because they were in a dialog that is closed now.
- **Delete**: only feedback still **Open** can be taken back by its writer; once accepted it stays.

## Handling Feedback

**Audit & Logs → Feedback** is the handling view of all feedback, newest first:

![Feedback list](/feedback/feedback-list.png)

| Column | Description |
| --- | --- |
| Type | Bug / Suggestion / Style, searchable, read-only |
| Content | The feedback text, fuzzy search, read-only |
| Status | Open / Accepted / Done / Rejected, as colored tags, searchable |
| Assignee | A user reference, searchable |
| Reply | A reply to the writer, shown under their My feedback (in the detail view) |
| Model | The model class of the page, searchable |
| Locate | A link that opens the page and frames the feedback's elements |
| Creator / Create Time | Who submitted it and when |

The form also carries the read-only **Page** (hash route), **Record** and **Client**, and an **Elements** tab listing each picked element: number, label, model (a sub-table cell is `ParentModel.field`), field, field title, view (List / Sheet / Form / Page), panel (0 is the record form, n the n-th sub row opened beside it), record path (such as `O-1 › Lines L1`) and CSS selector.

The model context is what finds an element again; the CSS selector is only a fallback. After a page changes a selector may break, while model + field + view still point at the element.

A typical flow: set the assignee and move the status to **Accepted** → change the annotation → write a reply and mark it **Done**; feedback you will not act on goes to **Rejected** with a reason. Feedback cannot be added from the table (only from the page); it can be edited, deleted and exported.

:::info Locate links
A Locate link looks like `#/build/table/Order?erupt_feedback=12&id=1024`: `erupt_feedback` makes the page fetch that feedback after loading and frame its elements, and `id` is the table's own record deep link, reopening the edit dialog it was written in. Handlers can pass the link on as is.
:::

## Endpoints

The page uses the endpoints below. Each only requires a login (`@EruptRouter(verifyType = LOGIN)`) and checks permissions inside the service; `cloudProxy = false`, so feedback is stored on the server even when the page's model belongs to an [erupt-cloud](/en/modules/erupt-cloud) node:

| Endpoint | Description |
| --- | --- |
| `POST /erupt-api/feedback` | Submit feedback; requires the Submit Feedback button |
| `GET /erupt-api/feedback/mine` | The current user's latest 50 |
| `GET /erupt-api/feedback/{id}` | One feedback, for its writer or a holder of the Feedback menu |
| `DELETE /erupt-api/feedback/{id}` | The writer takes back their own feedback, while it is Open |

## Multi-tenancy

`e_feedback` carries a `tenant_id` column (`@TenantId`, `"0"` for the platform), and feedback is stored under the writer's tenant. With [erupt-tenant](/en/modules/pro/erupt-tenant/) each tenant sees and handles only its own feedback; without it all feedback belongs to the platform.

## Tables

### e_feedback

Extends `HyperModelCreatorOnlyVo` (with `id`, `create_user_id`, `create_time`), indexed on `erupt_name`:

| Column | Type | Description |
| --- | --- | --- |
| `tenant_id` | VARCHAR | Owner tenant, `"0"` for the platform |
| `kind` | VARCHAR(20) | `BUG` / `SUGGESTION` / `STYLE` |
| `content` | VARCHAR(4000) | Feedback text |
| `status` | VARCHAR(20) | `OPEN` / `ACCEPTED` / `DONE` / `REJECTED` |
| `assignee_id` | BIGINT | Assignee |
| `reply` | VARCHAR(4000) | Reply |
| `erupt_name` | VARCHAR(100) | Model of the page |
| `route` | VARCHAR(500) | Hash route of the page |
| `record_id` | VARCHAR(100) | Record ID of the edit dialog |
| `client` | VARCHAR(500) | Browser user agent and window size |

### e_feedback_target

Extends `BaseModel` (with `id`), joined to its feedback by `feedback_id` and deleted with it:

| Column | Type | Description |
| --- | --- | --- |
| `feedback_id` | BIGINT | Owning feedback |
| `sort` | INT | Element number |
| `label` | VARCHAR(200) | Element label |
| `erupt_name` | VARCHAR(200) | Model of the element; `ParentModel.field` for a sub-table cell |
| `field_name` / `field_title` | VARCHAR | Field name and title |
| `view` | VARCHAR(20) | `TABLE` / `SHEET` / `FORM` / `PAGE` |
| `depth` | INT | Panel of the edit dialog, 0 for the record form |
| `trail` | VARCHAR(500) | Record path of the panel |
| `selector` | VARCHAR(2000) | CSS selector |
| `at_x` / `at_y` | DOUBLE | Click position as a share of the element's size |

Projects with JPA schema generation get the tables on upgrade; projects that manage the schema by hand should create them as above.
