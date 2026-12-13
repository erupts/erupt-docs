# Organizations & Posts

Organizations and posts do not decide which menus a user can open. They decide **whose data a user can see inside those menus**. They are the foundation of Erupt's data permissions.

## Organization Management

Maintains a tree of companies / departments / teams at any depth. Navigation expands five levels by default.

| Field | Description |
| --- | --- |
| Org Code | Unique key |
| Org Name | Display name |
| Parent Org | Empty means top level |
| Display Order | Sort among siblings |

![Organization management](/upms/org-tree.png)

The left panel of [User Management](/en/modules/erupt-upms/user) is this tree. Selecting a node filters its users.

## Post Management

A post describes a user's rank inside the organization.

| Field | Description |
| --- | --- |
| Post Code | Unique key |
| Post Name | Display name |
| Post Weight | Higher means more senior. Used for "seniors see juniors' data" comparisons |

![Post management](/upms/post-tree.png)

A user must have an organization before a post can be set.

## Data Visibility

Extend one of these base classes and Erupt appends a filter to every query, and fills in creator, create time, updater and update time on add / edit. Super admins are never filtered.

| Base class | Non-admins see |
| --- | --- |
| `LookerSelf` | Rows they created |
| `LookerOrg` | Rows whose creator is in the **same organization** |
| `LookerPostLevel` | Rows they created, or rows from the same organization whose creator has a **lower post weight** |

```java
@Erupt(name = "Customer")
@Entity
@Table(name = "biz_customer")
public class Customer extends LookerOrg {
    // only business fields here; creator / org / timestamps come from the base class
}
```

- `LookerOrg` requires the current user to have an organization, `LookerPostLevel` requires both organization and post. Otherwise the query fails with a clear message.
- The filter is injected through `@PreDataProxy` and stacks with your own `DataProxy`, see [PreDataProxy](/en/advanced/pre-data-proxy).
- The creator appears in the table automatically as name / org / post columns with no extra declaration.

## Data Scope by Role <Badge type="tip" text="v2.5.0+" />

The base classes above give a model a **fixed** scope. Since 2.5.0 a role can carry a **row rule** on a model that overrides what the class gives: the rule names the model's field that says whose a row is (a to-one reference to a user or an organization — creator, owner, department) and the reach by that field:

| Scope | Rows visible |
| --- | --- |
| Self | Rows owned by the user |
| Self and subordinates | The user's own, plus those of users in the **same organization on a post of lower weight**; a user without an organization or a post sees only their own |
| Organization | Rows of the user's organization |
| Organization and below | The user's organization and every one under it |
| Organization and managed | Organization and below, plus the organizations the user [heads or supervises](#responsible-and-supervising-orgs) and everything under them |
| Chosen organizations | The organizations picked on the rule itself, wherever the user belongs |
| All | No restriction |

Self and subordinates, Organization and managed, and Chosen organizations are new in 2.5.0. When the owner field points to an organization, Self and Self and subordinates do not apply and match no row.

With several roles, only the active roles that hold a menu of the model have a say, and their reaches are **united**; a role without a rule keeps the class's own scope (`LookerSelf` / `LookerOrg` / `LookerPostLevel`, or none); super admins are never restricted. Rules are read afresh on every request, so a change applies to signed-in users at once.

The rules come from the `RolePower` SPI — erupt-upms stores none itself; the interface and the merge rules are in [Field-Level and Row-Level Permission Extension Points](/en/advanced/auth#field-row-power). The commercial module [erupt-iam](/en/modules/pro/erupt-iam) provides the screens to set them per role and per model.

### Checked on Write Too <Badge type="tip" text="v2.5.0+" />

The data scope governs not only which rows can be seen but also what can be written: a row just added or changed must still be one the user's scope reaches — **one may neither add a row beyond one's own reach nor move a row out of it** (by changing a customer's department to another one, say).

- The check runs inside the write's transaction for insert, update and cell edits, before after-hooks such as `afterAdd` / `afterUpdate`; a refusal rolls the whole write back with "The saved record would be outside the rows you are allowed to reach".
- It uses every row condition in force, including the scopes of `LookerSelf` / `LookerOrg` / `LookerPostLevel` and custom `RowPowerHandler`s.
- An approved change applied in the approver's session is not checked again.

## Responsible and Supervising Orgs

Users also carry two multi-select fields, **Responsible Org** and **Supervising Org**. They do not take part in the query filters above. They serve approval scenarios: when [erupt-flow](/en/modules/pro/erupt-flow/) resolves a "department head" or "supervising leader" node, it walks up the initiator's org tree and picks the users responsible for, or supervising, that organization.
