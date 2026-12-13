# CRUD Interception (before* / after*)

Inject business logic around add, update, and delete operations: `before*` methods run before data is persisted and can modify data or abort the operation; `after*` methods run after successful persistence — ideal for side effects such as cache writes and message push.

## Hook Methods

| Method | Trigger | Typical use |
| --- | --- | --- |
| `beforeAdd(MODEL)` | Before an add is saved | Fill defaults, call external services |
| `afterAdd(MODEL)` | After an add is saved | Cache writes, message push |
| `beforeUpdate(MODEL)` | Before an update is saved | Rewrite data dynamically |
| `afterUpdate(MODEL)` | After an update is saved | Sync downstream systems |
| `beforeDelete(MODEL)` | Before a delete | Related-data checks, can abort the delete |
| `afterDelete(MODEL)` | After a delete | Clean up related resources |

> Pure validation logic belongs in `validate` — see [Form Validation (validate)](/en/advanced/data-proxy-validate).

## Code Example

```java
@Service
public class EruptTestDataProxy implements DataProxy<EruptTest> {

    @Override
    public void beforeAdd(EruptTest eruptTest) {
        // Supplement data before saving
        eruptTest.setCreateBy(getCurrentUser());
    }

    @Override
    public void beforeUpdate(EruptTest eruptTest) {
        // Dynamically modify data before saving
        eruptTest.setName(eruptTest.getName() + "xxxxxxx");
    }

    @Override
    public void beforeDelete(EruptTest eruptTest) {
        // Check before delete; throwing an exception aborts the operation
        if (hasRelatedOrder(eruptTest.getId())) {
            throw new EruptApiErrorTip("Related orders exist — deletion is not allowed");
        }
    }

    @Override
    public void afterAdd(EruptTest eruptTest) {
        // Push messages, write caches, etc. after a successful add
    }

}
```

:::tip
Throw `EruptApiErrorTip` (or `EruptException`) in any `before*` method to abort the operation and show the error message to the user.
:::

## Taking Over a Write: EruptModifyGate <Badge type="tip" text="v2.5.0+" /> {#modify-gate}

A `before*` hook either lets a change through or refuses it with an exception. To keep an insert, update or delete **away from the table** and hand it elsewhere instead — typically an approval (maker-checker) that applies the change only once approved — implement the SPI `xyz.erupt.core.service.EruptModifyGate`:

```java
public interface EruptModifyGate {

    // a message for the user when the insert was taken over; null lets it proceed
    default String add(EruptModel eruptModel, JsonObject data) { return null; }

    // the same, for an update
    default String update(EruptModel eruptModel, JsonObject data) { return null; }

    // the same, for a delete
    default String delete(EruptModel eruptModel, List<Object> ids) { return null; }

}
```

- Asked **after** the `@Power` check and before the write; every Spring bean implementing it is asked in turn, in `@Order`
- The **first** bean answering with a message owns the change: the table is left untouched, no `DataProxy` hook runs, and the response carries `status = INFO` with the message in a dialog, so the frontend does not report the change as saved
- When every bean answers null, the write goes ahead as usual

```java
@Component
public class OrderApprovalGate implements EruptModifyGate {

    @Override
    public String delete(EruptModel eruptModel, List<Object> ids) {
        if (!eruptModel.getEruptName().equals(Order.class.getSimpleName())) return null;
        // store the delete as a pending approval ...
        return "Delete request submitted; it takes effect once approved";
    }

}
```

When an approved edit is applied later in the approver's session, call `EruptModifyService.updateEruptData(eruptModel, data, false)`: `false` skips the row's data-scope check, which should already have been made against the **requester**, not the approver.

:::info Built-in gates
erupt-upms's site read-only mode is a gate asked before all others (`SiteReadOnlyGate`): while on, it refuses every write and tells the user why. The commercial module erupt-flow uses the same SPI to send table operations through an approval. Gates guard the table's insert / update / delete endpoints only, not form views (such as the site settings themselves).
:::
