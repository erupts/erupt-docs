---
title: "EruptModifyGate × FlowModifyGate × FlowCommit：审批不是业务表上的一个状态字段"
description: "给一张表的增删改加审批，常见做法是先把数据写进去、再加一列审批状态。Erupt 反过来：变更在写表之前被一个 3 方法的 SPI 接走，停在流程实例里，通过后才落表。本期拆 erupt-core 的闸、erupt-flow 的两把锁，以及审批通过后那次写入以谁的身份执行。"
outline: deep
---

# 第 29 期 · 审批不是一个状态字段

> 给表格的增删改加审批，直觉做法是给业务表加一列 `status`：数据先写进去，再等人把它改成"已通过"。Erupt 的做法相反：**变更在碰到表之前就被接走，停在流程实例里；审批通过，才第一次写表**。实现它的不是模型上的注解，而是 `erupt-core` 里一个只有 3 个默认方法的接口，和 `erupt-flow` 里两把互相补位的锁。
>
> _发布于 2026-11-15 · 阅读 ~10 min_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt 微信公众号" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · 公众号</div>
    <div class="topic-mp-qr__title">扫码关注 Erupt 公众号</div>
    <p class="topic-mp-qr__desc">每期专题首发于此，另有版本动态、源码解读、社区精选案例。</p>
  </div>
</div>

[[toc]]

## 一、为什么写这篇

"这张表的修改要主管审批"是后台里最常见的需求之一。国内常见的两种落法：

- **JeecgBoot / 若依 RuoYi 系**：业务表上带一列流程状态（如 `bpm_status`、`status`），业务代码在保存之后发起流程，列表、报表、下游接口各自按状态过滤。
- **钉钉宜搭 / 简道云**：表单在创建时就分"流程表单"与"普通表单"两种，要不要审批是建表单那一刻的决定。

这些产品的内部实现我们没有看到，不做结论。我们能说的是状态字段这条路的固有成本：**未通过的数据已经在表里了**。每一个读这张表的地方都要记得过滤它；"修改待审批"更难办——行里放的是旧值还是新值？驳回之后谁负责改回去？

所以这一期的命题是：

> **审批中的变更不属于业务表。它是一份还没被执行的请求，应该停在请求该在的地方。**

银行业管这个叫 maker-checker（经办 / 复核）。主仓 `befd80d0a` 与 erupt-flow `#15` 把它做成了表格的默认行为。

:::info 版本说明
本期源码在主仓 `develop` 分支与 erupt-flow 主干，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种范式

| | 状态字段式 | 接管式（Erupt） |
|---|---|---|
| 审批中的新增 | 行已入表，`status = 审批中` | 可选：照旧先入表（`BEFORE`），或只存在于流程实例（`AFTER_APPROVAL`） |
| 审批中的修改 | 行里是新值或旧值，另一份要找地方放 | 行保持旧值，新值在实例里，通过后才更新 |
| 审批中的删除 | 软删标记或状态位 | 行原样保留，通过后才删除 |
| 驳回 | 改回状态，必要时回滚数据 | 表从未变过，无事可做 |
| 读这张表的代码 | 都要按状态过滤 | 不需要知道审批存在 |
| 模型代码 | 加字段，或加注解 | 不改；哪些操作要审批写在流程配置里 |

最后一行是这次改动里容易被忽略的一处：`xyz.erupt.flow.annotation.EruptFlow` 的注释现在写的是 "Optional on a model: any local model can be picked in the flow config"。模型不再需要声明自己"支持流程"，绑定关系在 `EruptFlowConfig` 的两列里，按租户各自生效。

## 三、一组可数的事实

- `xyz.erupt.core.service.EruptModifyGate`：**3 个默认方法**，整个文件 39 行；
- `EruptModifyController` 为它新增 24 行，接入 **3 个入口**：新增、修改、删除；
- `xyz.erupt.flow.constant.FlowAction` 3 个值（`ADD` / `EDIT` / `DELETE`），`FlowPersist` 2 个值（`BEFORE` / `AFTER_APPROVAL`）；
- `xyz.erupt.flow.erupt.FlowModifyGate` 159 行，读 **2 个请求头**：`erupt-flow-id`（多条流程时用户选的那条）、`erupt-flow-assignees`（自选审批人）；
- erupt-flow 这次提交 38 个文件、+2854 / −337 行，其中测试 `FlowModifyGateTest` 新增 266 行、`FlowInstanceServiceTest` 新增 503 行。

## 四、闸：写表之前，先问一圈

接口主体如下（省略 import 与类注释，方法注释压成一行）：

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

约定只有一条：**返回 `null` 放行，返回一句话表示"这次变更归我了"**。`EruptModifyController` 在权限校验之后、写表之前逐个询问：

```java
Erupts.powerLegal(eruptModel, PowerObject::isEdit);
for (EruptModifyGate gate : eruptModifyGates.orderedStream().toList()) {
    String message = gate.update(eruptModel, data);
    if (null != message) return takenOver(message);
}
eruptModifyService.updateEruptData(eruptModel, data);
return R.ok();
```

三个值得停一下的细节：

1. **闸在权限之后。**没有编辑权限的人连提交审批的资格都没有，闸不需要重做一遍鉴权。
2. **第一个应答者独占。**`orderedStream()` 按 Spring 的 `@Order` 排序，一旦有闸返回消息，后面的闸和写表都不再发生。
3. **响应是 `INFO`，不是 `SUCCESS`。**`takenOver` 把状态设为 `R.Status.INFO`、提示方式设为 `R.PromptWay.DIALOG`，注释写的是 "INFO tells the frontend not to report it as done"。用户看到的是一个对话框——"已提交审批（单号），审批通过后修改才会生效"——而不是一条"保存成功"的提示。

为什么不直接用 `xyz.erupt.annotation.fun.DataProxy#beforeUpdate`？因为 `DataProxy` 的钩子只有两种结局：正常返回（继续写表）或抛异常（报错）。"没有写，但也不是失败"这第三种结局，它表达不了。

## 五、两把锁：闸管正门，DataProxy 管其余的门

erupt-flow 的 `FlowModifyGate` 是 `EruptModifyGate` 的第一个实现。以修改为例：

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

没有启用中的流程服务这个操作，`chooseFlow` 返回 `null`，表格行为和没装 erupt-flow 时一样。有，就把提交的表单存进流程实例并发起。`createEditInstance` 在入库前把更新本该做的检查都做完：作用域绑定、字段校验、`verifyIdPermissions` 行级权限、`EruptValueValidator`——**草稿在提交时失败，而不是在最后一位审批人点通过时失败**。同时写一条 `EruptFlowInstanceFormHistory`，存下修改前后两份 JSON，复核人看到的是差异。

但闸只装在控制器的三个入口上。导入、单元格编辑、直接调服务的自定义代码都不经过它。所以还有第二把锁，装在写入管线里：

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

`xyz.erupt.flow.erupt.FlowPostDataProxy` 由 `EruptFlowAutoConfiguration` 通过 `xyz.erupt.core.interceptor.PostDataProxy.register(...)` 注册，对每个模型生效。它做两件事：

- `requireApproval`：这个操作需要审批，而写入不是流程自己发起的——拒绝，提示"该数据的变更需要走审批流程"；
- `requireUnlocked`：这一行有修改或删除正在审批——拒绝。注释给的理由是 "the checker approves what they see"：**复核人批准的是他看到的那一版，所以审批期间行必须冻结**。

那流程自己最后那次写入怎么通过第二把锁？靠 `xyz.erupt.flow.context.FlowCommit`，一个 `ThreadLocal<String>`，记着"当前正在为哪个模型落表"。只有这个模型放行；钩子里顺手写的其他模型照样被拦。

:::tip 反直觉的小结
闸负责**把请求改道**，锁负责**不让任何人绕道**。只有闸没有锁，一次 Excel 导入就能绕过审批；只有锁没有闸，用户得到的只是一句报错，不知道该去哪里提交。两个扩展点各做一半，哪一个都没有被拉长去干另一半的活。
:::

### 通过之后：以谁的身份写？

`FlowInstanceService#commit` 是真正落表的地方：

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

- **以发起人身份写入**（`asInitiator`）。这条记录的作者是提出变更的人，不是点通过的人。
- **不再校验行级数据范围**（`updateEruptData(..., false)`，主仓为此新增的重载）。行在提交时已经对照发起人的数据范围检查过；此刻的会话是审批人的，他的数据范围不该决定这次写入。
- **在独立事务里执行**（`tryCommit` 用 `PROPAGATION_REQUIRES_NEW`）。所有人都通过之后表仍可能拒绝：行没了、唯一键被占、某个钩子反对。这时实例置为 `TERMINATED`、原因写进 `commitError` 并通知发起人，**已经做出的审批不回滚**。

## 六、跟 JeecgBoot / 若依 / 宜搭怎么比？

我们没有逐项实测这些产品。左列是**选型时值得问的问题**，以各自官方文档为准。

| 维度 | 国内对位平台：选型时该问 | Erupt |
|---|---|---|
| 审批中的数据在哪 | JeecgBoot、若依：业务表是否需要流程状态列？未通过的行是否已入表？ | 修改、删除停在流程实例；新增按 `FlowPersist` 二选一 |
| 给已有的表补审批 | 是否要改表结构、改业务代码？宜搭、简道云：普通表单能否转成流程表单？ | 模型不改；流程配置里勾选它服务的表操作 |
| 修改待审批时的行 | 行里是新值还是旧值？驳回后谁恢复？ | 行保持旧值并冻结，驳回无需恢复 |
| 绕过界面的写入 | 导入、接口、批量操作是否同样受审批约束？ | `FlowPostDataProxy` 在管线里拒绝未经流程的写入 |
| 通过后的写入身份 | 记录的创建人 / 修改人是经办还是复核？ | 以发起人身份写入，独立事务 |
| 多条流程服务同一操作 | 能否按人、按条件分流？ | 按提交权限过滤，多条时用户选择 |

### 代价与边界

- **还没随版本发布**，见文首说明。
- **闸只在三个 HTTP 入口。**自己实现 `EruptModifyGate` 时，其余写入路径需要自己补一把锁，否则只拦住了表单按钮。
- **审批期间行是冻结的。**一条修改待审批的记录，任何人都不能再改，包括走另一条流程。
- **远程模型不支持。**`flowCapable` 排除了 erupt-cloud 节点的模型："a remote one has no class to hold its form"。
- **批量删除是 N 个实例。**一次删 20 行就是 20 张审批单。
- **通过不等于落表。**`tryCommit` 失败时实例终止，需要发起人重新提交。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

审批属于商业模块 erupt-flow，依赖与初始化见 [erupt-flow 快速开始](/zh/modules/pro/erupt-flow/quick-start)。装好之后给一张已有的表加审批不需要写代码：在流程配置里选中该模型，勾选它服务的表操作（`actions`），再选新增记录的入表时机（`persist`）。保存即生效——`FlowBindingService` 每次直接读流程配置，没有缓存要刷。

想接管写入但不用 erupt-flow（比如把变更送进公司已有的 OA），实现 `xyz.erupt.core.service.EruptModifyGate` 并注册为 Spring Bean 即可，记得回头看 §五 的第二把锁。

## 八、下一期预告

「批量修改」已经顺延了两期，下一期兑现，而且正好接上本期：选中若干行对同一字段写同一个值，直觉上是一条 `UPDATE ... WHERE id IN (...)`，源码里它每一行都走一遍单元格编辑管线，任何一行被拒整批回滚。也正因为走的是管线，本期的第二把锁对它同样生效。**批量操作为什么不该绕过管线**，下期细说。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-core/.../core/service/EruptModifyGate.java`、`.../core/controller/EruptModifyController.java`、`.../core/service/EruptModifyService.java`；erupt-flow 的 `.../flow/erupt/FlowModifyGate.java`、`.../flow/erupt/FlowPostDataProxy.java`、`.../flow/context/FlowCommit.java`、`.../flow/service/FlowInstanceService.java`、`.../flow/service/FlowBindingService.java`。

修改待审批时冻结整行是否太严，要不要放开到"只冻结被改的字段"，欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
