# CRUD 拦截（before* / after*）

在新增、修改、删除操作的前后注入业务逻辑：`before*` 方法在数据持久化前触发，可修改数据或中止操作；`after*` 方法在持久化成功后触发，适合写缓存、推送消息等副作用操作。

## 钩子方法

| 方法 | 触发时机 | 典型用途 |
| --- | --- | --- |
| `beforeAdd(MODEL)` | 新增保存前 | 补充默认值、调用外部服务 |
| `afterAdd(MODEL)` | 新增保存后 | 写缓存、消息推送 |
| `beforeUpdate(MODEL)` | 修改保存前 | 动态改写数据 |
| `afterUpdate(MODEL)` | 修改保存后 | 同步下游系统 |
| `beforeDelete(MODEL)` | 删除前 | 关联数据检查，可中止删除 |
| `afterDelete(MODEL)` | 删除后 | 清理关联资源 |

> 纯校验逻辑建议放在 `validate` 中，详见[表单校验（validate）](/zh/advanced/data-proxy-validate)。

## 代码示例

```java
@Service
public class EruptTestDataProxy implements DataProxy<EruptTest> {

    @Override
    public void beforeAdd(EruptTest eruptTest) {
        // 保存前补充数据
        eruptTest.setCreateBy(getCurrentUser());
    }

    @Override
    public void beforeUpdate(EruptTest eruptTest) {
        // 动态写数据
        eruptTest.setName(eruptTest.getName() + "xxxxxxx");
    }

    @Override
    public void beforeDelete(EruptTest eruptTest) {
        // 删除前检查，抛出异常可中止操作
        if (hasRelatedOrder(eruptTest.getId())) {
            throw new EruptApiErrorTip("存在关联订单，禁止删除");
        }
    }

    @Override
    public void afterAdd(EruptTest eruptTest) {
        // 新增成功后推送消息、写缓存等
    }

}
```

:::tip
在任意 `before*` 方法中抛出 `EruptApiErrorTip`（或 `EruptException`）即可中止本次操作，并将错误信息提示给用户。
:::

## 接管写操作：EruptModifyGate <Badge type="tip" text="v2.5.0+" /> {#modify-gate}

`before*` 钩子要么放行、要么抛异常拒绝。若想让一次新增、修改或删除**先不落表**，而是转交给别处处理（典型如审批：提交后进入审批流，审批通过才真正写入），实现 SPI `xyz.erupt.core.service.EruptModifyGate`：

```java
public interface EruptModifyGate {

    // 返回给用户的提示语表示接管了这次新增；返回 null 表示放行
    default String add(EruptModel eruptModel, JsonObject data) { return null; }

    // 同上，修改
    default String update(EruptModel eruptModel, JsonObject data) { return null; }

    // 同上，删除
    default String delete(EruptModel eruptModel, List<Object> ids) { return null; }

}
```

- 在 `@Power` 权限校验**之后**、写入之前调用，所有实现该接口的 Spring Bean 按 `@Order` 依次询问
- **第一个**返回非 null 提示语的 Bean 接管本次操作：数据表不被修改、`DataProxy` 钩子不执行，接口返回 `status = INFO` 并以对话框展示该提示语，前端不会把它当作"已保存"
- 全部返回 null 时照常写入

```java
@Component
public class OrderApprovalGate implements EruptModifyGate {

    @Override
    public String delete(EruptModel eruptModel, List<Object> ids) {
        if (!eruptModel.getEruptName().equals(Order.class.getSimpleName())) return null;
        // 把删除请求存为待审批单……
        return "删除申请已提交，审批通过后生效";
    }

}
```

审批通过后在审批人的会话中执行这次修改时，可调用 `EruptModifyService.updateEruptData(eruptModel, data, false)`：第三个参数为 `false` 时跳过行级数据范围校验——该校验应已针对**发起人**做过，而不是审批人。

:::info 内置的接管者
erupt-upms 的站点「只读模式」就是一个最先被询问的 Gate（`SiteReadOnlyGate`）：开启后拒绝所有写入并提示原因；商业模块 erupt-flow 也借此把表格操作送入审批。Gate 只拦截表格的新增 / 修改 / 删除接口，不拦截表单视图（如站点设置本身）。
:::
