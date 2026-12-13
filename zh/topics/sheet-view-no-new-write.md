---
title: "Vis.Type.SHEET × findDataByIds × NodeCapability.BATCH：一张能填的表，只多了一个读接口"
description: "把后台列表做成一张能直接填的表，常见做法是给表格配一个批量保存接口。Erupt 这周落地的 SHEET 视图没有加任何写入口：每一行就是一张编辑表单，保存走表单本来的那条路。服务端唯一新增的是一个按主键批量读的接口。本期拆它为什么是读、怎么读，以及没管住的地方。"
outline: deep
---

# 第 33 期 · 一张能填的表，只多了一个读接口

> 「像 Excel 一样直接填」是后台列表最常被提的需求，最顺手的实现是给表格配一个 `saveBatch`：把改过的行攒成数组，一次提交。Erupt 这周落地的 `Vis.Type.SHEET` 反着来：**整张表可编辑，写入口一个没加**——每一行就是一张编辑表单，保存走的是编辑弹窗本来走的那条路。服务端唯一新增的接口是一个读：`POST /erupt-api/data/batch/{erupt}`。
>
> _发布于 2026-12-03 · 阅读 ~10 min_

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

[上一期](/zh/topics/ai-tool-borrowed-permission)结尾留了一个问题：[第 10 期](/zh/topics/cell-edit-whole-row)说单元格编辑不配拥有自己的写入路径，当整张表都是单元格的时候，这句话还成不成立。前端那一半这周进了 erupt-web，可以回答了。

先说常见做法。字典、价格表、排班表这类数据是成批录入的，一行开一次弹窗确实慢，于是表格变成可编辑的网格，配一个新接口：

```
POST /api/{table}/saveBatch   body: [ {id: 1, ...}, {id: 2, ...}, {...新行} ]
```

这个接口一出现，要回答的问题就跟着来了：数组里第 3 行校验失败，前 2 行回不回滚？新增行和修改行混在一起，各自的钩子按什么顺序叫？接了审批的表，一次提交 20 行算几张审批单？只读模式、租户范围、行级权限，表单那条路上已经有的检查，这条路上谁来补？

简道云、明道云的表格视图，JeecgBoot 的 JVxeTable，若依生成的主子表，各自怎么回答这几个问题，我们没有逐一验证，不做结论。这一期只讲我们自己的选择：

> **可编辑表格是表单的另一种排版，不是另一种写入。多出来的那个接口应该是读，不是写。**

:::info 版本说明
本期源码在主仓与 erupt-web 的 `develop` 分支，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种范式

| | 表格自带批量保存 | 行就是表单（Erupt `SHEET`） |
|---|---|---|
| 写入口 | 新增一个收数组的接口 | 不新增：新增行走 `POST /data/modify/{erupt}`，改行走 `/update` |
| 一行的校验 | 在新接口里重做，或绕过 | 编辑弹窗提交时的那一套，同一个路由 |
| 审批、只读模式 | 新接口要自己接 | `EruptModifyGate` 在路由里，自动经过 |
| 格子的初值 | 列表返回什么就填什么 | 按主键再读一次记录（见 §五） |
| 多行保存的事务 | 可以整批一个事务 | **没有**：一行一个请求，一行一个事务 |
| 服务端新增 | 一条写路径及其全部约束 | 一个读接口 |

倒数第二行是代价，不是优点，§六 会再说一遍。

## 三、一组可数的事实

- 主仓 `5fbc408fe`：**7 个文件，+15 / −6**。`Vis.Type.SHEET` 与 `MenuTypeEnum.SHEET` 各一个枚举值，外加让新菜单类型拿到与表格相同的功能按钮；
- 主仓 `332d9beec`：23 个文件，+373 / −2，全部围绕一个读接口；
- erupt-web `97eca637`（40 个文件，+2208 / −304）与 `b0623f51`（9 个文件，+209 / −150）：界面这一半；
- `xyz.erupt.core.controller.EruptModifyController` 的写路由，SHEET 之前 **6 个**，之后还是 **6 个**；`EruptDataController` 多了 **1 个** `POST /batch/{erupt}`；
- `Vis.Type` 现在 **10 个**值，`MenuTypeEnum` **12 个**；
- 主仓 `xyz.erupt.core.service.IEruptDataService` 有 **6 个**实现，其中 **4 个**（JPA、JDBC、MongoDB、erupt-designer）用一条查询覆盖了 `findDataByIds`，另外 2 个用默认实现；
- 主键按 **500 个一段**下发（`FIND_ID_CHUNK`，注释写的是 Oracle 的 IN 列表上限 1000）；
- 能在格子里编辑的控件 **16 种**，附件只展示不编辑；子表、`COMBINE`、`TPL` 等留给行的编辑弹窗；
- `xyz.erupt.cloud.common.node.NodeCapability` 从 1 个值变成 **2 个**：`INVOKE`、`BATCH`。

## 四、行就是表单

打开方式有两种。在模型上声明一个视图：

```java
@Erupt(
        name = "价格表",
        vis = @Vis(title = "填报", type = Vis.Type.SHEET)
)
@Entity
public class PriceItem extends BaseModel {
    // 字段照常用 @EruptField 声明，不需要为表格另写一遍
}
```

或者不动模型，把菜单类型从「表格视图」换成「编辑表视图」（`MenuTypeEnum.SHEET`）。框架自己先用上了，字典与字典项的菜单这周改成了它：

```java
// xyz.erupt.upms.EruptUpmsAutoConfiguration
// dictionaries are typed in by the batch: both open as an editable sheet
menus.add(MetaMenu.createEruptClassMenu(EruptDict.class, manager, 50, MenuTypeEnum.SHEET));
menus.add(MetaMenu.createEruptClassMenu(EruptDictItem.class, manager, 51, MenuTypeEnum.SHEET, MenuStatus.HIDE));
```

前端的做法写在 `sheet.component.ts` 的类注释里："every cell is the control of the edit form, and a row is saved with its save button, as the whole record the edit dialog would submit"。每一行持有一份克隆出来的表单模型，格子里放的就是编辑表单的那个控件，联动规则、引用选择器都在行内各自生效。行尾的保存按钮调用的是页面交给它的两个函数，也就是新增弹窗和编辑弹窗在调的那两个。

所以一行的保存落到服务端，是这个早就存在的路由：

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

这段代码没有因为 SHEET 改过一行。它带来的东西因此全部照旧：

- `@Power(edit)` 与角色的「修改」按钮。`EruptFunPermissions.byMenuType` 给 sheet 菜单生成的功能按钮与表格菜单相同，不需要为新菜单类型重新授权一套；
- 整行校验与 `xyz.erupt.annotation.fun.DataProxy` 的 `validate` / `beforeUpdate` / `afterUpdate`，入参是完整实体；
- [第 29 期](/zh/topics/modify-gate-approval)的审批闸、[第 31 期](/zh/topics/site-settings-overlay)的只读模式。两者都是 `xyz.erupt.core.service.EruptModifyGate` 的实现，挂在上面那个 `for` 循环里。接了审批的表在 sheet 里改一行，得到的是一张审批单，不是一次写入；
- 操作日志、`EruptEditEvent`、记录历史。

:::tip 一个反直觉的小结
第 10 期的单元格编辑是"只收到一个字段，所以从库里把整行捞出来打补丁"。SHEET 连这一步都不需要：它不调 `update-cell`，因为它手里本来就是整行。**表格越像表单，需要为它单独写的服务端代码越少**——主仓为 SHEET 写入这一侧改的 Java，是 15 行。
:::

## 五、唯一新增的是读

既然列表已经把这一页的行查回来了，为什么还要再读一次？

因为列表里的值是给人看的。第 10 期 §五 记过这个坑：`DataProxy#afterFetch` 可以把金额格式化、把手机号打码，行内编辑器如果拿列表的值做初值，`138****0000` 就会被存回数据库。编辑弹窗没有这个问题，它打开时走的是另一个接口 `GET /erupt-api/data/{erupt}/{id}`，那里叫的是 `editBehavior`，不是 `afterFetch`。

SHEET 的每一行是表单，所以每一行的初值也必须来自那个接口。第一版确实是这么做的：每一行进入视野，发一次 GET。一页 50 行就是 50 个请求。`332d9beec` 把它收成一个：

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

默认实现就是循环，所以任何自定义数据源不改代码也能用；想省查询的存储自己覆盖。JPA 的覆盖用 Criteria 写 `IN`，SQL 交给方言：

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

三件事值得单独说。

**它的权限是照抄的。** 批量路由上的 `@EruptRouter` 与单条 GET 相同（`EDIT` 或 `VIEW_DETAILS`），方法体里的两行检查也相同：`Erupts.powerLegal`，然后 `eruptService.verifyIdPermissions(eruptModel, ids)`。后者把这批主键连同当前用户的范围条件发一条 `count`，数量对不上就整批拒绝。`EruptControllerTest#testGetByIds` 钉的就是这一点：混进一个不存在的 id，响应不是 200。读到之后每条记录各叫一次 `editBehavior`，与单条读一致。

**节点不需要升级。** erupt-cloud 上，声明了 `batch` 能力的节点直接收到这次调用；没声明的，或者回了 404 / 405 的，服务端用节点已有的单条 GET 一行一行读完再拼起来。Spring 节点与 erupt-cloud-node-lite 声明了它，八种语言的 erupt-sdk 没有动。`erupt-cloud/PROTOCOL.md` 的 §3.3 与 §5.4 写了这条规则。

**读也只读看得见的。** 前端用 `IntersectionObserver`（`rootMargin: 400px`）盯着每一行，进入视野的行才读记录、才挂控件，离开视野又没改过的行退回成列表文本。同一批进入视野的行合成一次 `/batch` 调用。一页几百行的开销是一次列表查询，加上屏幕上那几十行。

## 六、跟简道云 / 明道云 / JeecgBoot 怎么比？

国内平台各自的实现我们没有逐一验证，下表中间一列是值得拿去问的问题，不是结论。

| 维度 | 值得问国内对位平台的问题（简道云 / 明道云 / JeecgBoot / 若依） | Erupt `SHEET` |
|---|---|---|
| 写入口 | 可编辑表格的保存，与表单提交是不是同一个接口？ | 是，`POST /data/modify/{erupt}` 与 `/update` |
| 校验与钩子 | 表单上配的跨字段规则、后端增强，表格里生效吗？要不要再配一份？ | 同一路由，`DataProxy` 拿到完整实体 |
| 审批 | 接了流程的表，在表格里改一行会怎样？ | 经过 `EruptModifyGate`，变成一张审批单 |
| 格子初值 | 打码、格式化过的展示值，会不会被原样存回去？ | 初值来自记录接口，不来自列表 |
| 大页性能 | 一页几百行，每行都是完整控件吗？ | 只挂视野内的行，记录按批读 |
| 远程数据 | 数据不在本库时，表格视图还能用吗？ | erupt-cloud 节点可用，无 `batch` 能力时逐行回退 |
| 开启方式 | 要不要为表格单独设计一遍列？ | `@Vis(type = Vis.Type.SHEET)` 或换一个菜单类型 |

### 代价与边界

- **还没随版本发布**，见文首说明。
- **多行保存不是一个事务。** 页面底栏的「全部保存」是一行接一行地发请求，第一行没通过就停下，它前面的行已经提交了。源码注释写了原因："each may ask something first (an approval flow to pick)"。需要"要么全成、要么全不成"的场景，现在只有[批量编辑](/zh/annotation/power#batchedit-批量编辑)的 `update-cells` 能给，它一次只改一个字段。
- **主仓的注释和实现对不上。** `Vis.java` 与 `MenuTypeEnum.java` 里 SHEET 的注释都写着 "saved cell by cell"，上一期我们也照引了。erupt-web 里实际是**按行**保存、提交整条记录。以前端源码为准，那两行注释该改。
- **SHEET 不读 `cellEdit`。** 我们在 `vis/sheet` 与 `row-grid` 的源码里没有搜到对它的引用，`PASSWORD` 也在可编辑控件的清单里。第 10 期说 `@Edit(cellEdit = false)` 用来把凭据挡在表格浮层之外，这个开关对 sheet 不起作用：sheet 的语义是表单，只认 `@Power(edit)`、行权限与只读。
- **放不进格子的字段还是要开弹窗。** 富文本、代码编辑器、子表等留给行的编辑弹窗。模型里只要有一个必填字段没有格子，「新增一行」就退回成页面的新增弹窗。
- **未保存的行会拦翻页。** 翻页或改页大小前要先确认；草稿行（还没主键的新行）留在表尾。
- **批量读的验证范围有限。** 提交说明写的是 "run on H2 only"，MongoDB 的实现 "compiled but not run"，而且它没有分段。`EruptDataController` 里对 `isRemote()` 模型的分支仍是逐条 `findById`。
- **没有独立的权限项。** 能不能用 sheet 取决于菜单类型或 `@Vis` 声明，没有 `@Power(sheet = false)` 这样的开关。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

本期没有新的依赖和 yaml。版本发布后有两种用法：

- 给某个模型加一个视图：`@Erupt(vis = @Vis(title = "填报", type = Vis.Type.SHEET))`，它与表格、看板等视图并排成 Tab，见 [@Vis 多视图](/zh/annotation/vis)；
- 不改代码：到 **系统管理 → 菜单维护**，把菜单类型改成「编辑表视图」，类型值仍填 Erupt 类名，见 [菜单管理](/zh/modules/erupt-upms/menu)。

给自定义数据源提速是可选的：实现了 `IEruptDataService` 的类不改也能跑，一页的行会各读一次；想收成一条查询，照 §五 覆盖 `findDataByIds`，保持"按请求的顺序返回、缺的行略过"两条约定，见 [自定义数据源](/zh/advanced/custom-datasource)。

## 八、下一期预告

选题池里的旧账没有变：`LoginPolicy` 与 `UpmsSettingsOverride`、「批量修改」都还在，不许期。

这周主仓还有两个很小的提交：`d00e08b28` 与 `ce004e41a`，把用户列表里的「重置密码」「重置 MFA」各自变成用户菜单下的一个按钮菜单，用的是 `ViaMenuValueCtrl`。在此之前，这两个行操作上没有 `show` 条件，拿到用户菜单的角色都能看到它们。**一个行操作什么时候该有自己的权限项**，[上一期](/zh/topics/ai-tool-borrowed-permission)的代价清单里正好欠着这一条，下期可能从这里接着写。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-annotation/.../annotation/Vis.java`、`erupt-core/.../core/constant/MenuTypeEnum.java`、`.../core/controller/EruptDataController.java`、`.../core/controller/EruptModifyController.java`、`.../core/service/IEruptDataService.java`、`.../core/service/PreEruptDataService.java`、`erupt-data/erupt-data-jpa/.../jpa/service/EruptDataServiceDbImpl.java`、`erupt-cloud/erupt-cloud-common/.../common/node/NodeCapability.java`、`erupt-cloud/PROTOCOL.md`，以及 `erupt-test/.../core/EruptControllerTest.java`；erupt-web 的 `src/app/build/erupt/vis/sheet/` 与 `components/row-grid/`。

「全部保存」该不该是一个事务：一行失败时，前面已经提交的行是留着好，还是回滚好——欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
