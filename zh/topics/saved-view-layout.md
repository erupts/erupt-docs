---
title: "EruptTableView × VisLayout × EruptVisSource：用户画的视图，没有自己的写权限"
description: "让业务人员自己存一个看板、日历或甘特，最省事的做法是给「视图」配一套自己的配置和权限。Erupt 这周落地的保存视图反过来：用户画的布局只能引用表格已经给他看的字段，只能写回编辑表单已经允许他改的字段，拖动走的还是那三个端点。本期拆它怎么校验、怎么被写入端点找到，以及第 17 期那四笔欠账还了几笔。"
outline: deep
---

# 第 34 期 · 用户画的视图，没有自己的写权限

> 表格型低代码平台里，「视图」早就是业务人员自己建的东西：选一个分组字段，就是一块看板。Erupt 一直让开发者在 `@Erupt(vis = ...)` 里声明视图，这周第一次允许用户在运行时自己画一个——但我们给这件事定了一条约束：**用户画的视图不带任何新权限**。它能引用的字段，是表格已经给他看的；它能写回的字段，是编辑表单已经允许他改的；拖动一张卡片，走的还是 `@Vis` 声明的看板那条路由。
>
> _发布于 2026-12-05 · 阅读 ~10 min_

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

[第 17 期](/zh/topics/vis-one-query-many-views)我们把视图分成两种范式：**视图即对象**（每个视图自带筛选、分组、权限，像一个小应用）和**视图即投影**（视图只是同一次查询的另一种排版）。Erupt 选了后者，代价是视图只能由开发者在注解里声明，业务人员想要一块「按负责人分组的看板」，得提需求、改代码、发版。

这周主仓的 `eccbcca99` 把这个缺口补上了：表格页可以把当前的排序、搜索、列设置存成一个视图，私有或共享；视图还可以带一个**自己的布局**——分组表格、卡片、看板、日历、甘特、时间线、地图、编辑表——模型上不需要有对应的 `@Vis`。

难点不在存，在写。看板能拖、日历能改期、甘特能拉条，这些都是写操作。用户自己画了一块看板，选的分组字段是 `status`，拖一张卡片，服务端凭什么相信 `status` 是这个人可以改的？最省事的答案是给视图加一套权限：谁建的视图、谁能拖。我们没这么做：

> **视图是一种排版，不是一种授权。用户画出来的视图，权限上限是他已经拥有的表格和表单。**

:::info 版本说明
本期源码在主仓与 erupt-web 的 `develop` 分支，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种做法

| | 视图带自己的权限 | 视图借表格与表单的权限（Erupt） |
|---|---|---|
| 视图能引用哪些字段 | 视图配置里勾选，另设可见范围 | 表格里有列、或者有搜索项的字段 |
| 拖动能写回哪些字段 | 视图上配置「允许拖动」 | 编辑表单里出现、编辑时不是只读、不被 `@EruptScope` 占用的字段 |
| 写入走哪条路 | 视图的专用接口 | 看板 / 日历 / 甘特原有的三个端点 |
| 字段权限改了，旧视图怎么办 | 视图配置里要同步改 | 每次写入都重新校验布局，旧视图的写入直接被拒 |
| 谁能改共享视图 | 视图上的协作者设置 | 只有创建者或超级管理员 |

第四行是这套做法最实在的好处：布局在**保存时**校验一次，在**每次写入时**再校验一次。开发者把某个字段改成 `readonly`，所有用户存过的、以它为分组的看板，拖动立刻失效，不需要清理数据。

## 三、一组可数的事实

- 主仓 `eccbcca99`：21 个文件，+1427 / −35，其中约 430 行是重新生成的 `openapi/erupt.json`；
- 核心逻辑 3 个类共 383 行：`xyz.erupt.core.util.VisLayout`（182）、`xyz.erupt.upms.service.EruptTableViewService`（166）、`xyz.erupt.core.service.EruptVisService`（35）；
- `Vis.Type` 有 10 种，用户布局开放其中 **8 种**：`TABLE`、`CARD`、`BOARD`、`CALENDAR`、`GANTT`、`TIMELINE`、`MAP`、`SHEET`。`CUBE` 与 `TPL` 不开放——一个要引用语义层，一个要跑模板；
- 甘特的 `pidField`（树）与 `dependencyField`（依赖）在用户布局里**禁止出现**，它们会跨记录、跨模型写；
- 会被写回的设置项共 6 个：看板的 `groupField`、`swimlaneField`，日历的 `dateField`、`endDateField`，甘特的 `startDateField`、`endDateField`；
- 新表 `e_upms_table_view`，按租户隔离；每人每模型最多 100 个视图，名称 ≤ 64 字符，配置 JSON ≤ 64 KB；
- REST 4 个路由，挂在 `/erupt-api/table-view/{erupt}` 下，鉴权方式是 `EruptRouter.VerifyType.ERUPT`——能打开这个模型，就能用它的视图；
- 测试：`VisLayoutTest` 与 `TableViewTest`，后者 6 个用例，覆盖私有可见性、共享与改动权限、跨模型、输入校验、布局被写入找到、非法布局不入库。

## 四、校验：布局只是一段 `@Vis` 的 JSON

用户布局在前端和数据库里都是一段 JSON，形状就是 `@Vis` 本身：

```json
{"type": "BOARD", "boardView": {"groupField": "status", "wipLimit": 5}}
```

`VisLayout.resolve` 把它逐个成员检查一遍，再用 `JsonAnnotationProxy` 造出一个真正的 `Vis` 注解实例（这个代理类这周从 erupt-designer 挪进了 erupt-core）。检查规则全在一个方法里——视图注解里的字符串成员只有一种含义：字段名。

```java
// xyz.erupt.core.util.VisLayout#value（节选）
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

`readable` 与 `writable` 各一行，分别对应表格和表单：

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

注意 `writable` 的第三个条件：被 [@EruptScope](/zh/annotation/erupt-scope) 绑定的字段（比如「当前项目」）由页头的作用域选择器决定，用户画一块按项目分组的看板，再把卡片拖到别的项目列——这条路被堵死了。

整数成员（看板的 WIP 上限）限制在 0 到 1000，枚举成员必须是枚举常量名，没有默认值的成员（看板的分组字段、日历的日期字段）必须给出。任何一条不过，返回同一句 `Illegal view layout`，不告诉调用方是哪一条。

:::tip 一个反直觉的小结
我们没有为「视图」定义任何新的权限概念。判断一个用户能不能拖动卡片，用的是 `@View`、`@Edit(search)`、`@Edit(readonly)`、`@EruptScope` 这四个开发者早就写过的声明——视图功能本身对权限模型的改动是零。
:::

## 五、写入：三个端点多问一个来源

布局存进数据库之后，它的 code 是 `view.<id>`。用户在这块看板上拖卡片，前端把这个 code 当作 `visCode` 发给 `EruptBoardController#updateGroup`——和拖一块 `@Vis` 声明的看板是同一个路由。

端点原来只在 `eruptModel.getErupt().vis()` 里找 code，现在改为问 `EruptVisService`：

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

`EruptVisSource` 是一个新的单方法接口，`EruptTableViewService` 是它目前唯一的实现。它的 `find` 做三件事：按 id 取出视图，确认是**这个模型的**、是**当前用户自己的或共享的**，然后把布局**再交给 `VisLayout.resolve` 校验一次**。别人的私有视图，code 猜对了也找不到。

拿到 `Vis` 之后，三个端点的写法和第 17 期贴过的那段几乎一样，只多了两行：

```java
// xyz.erupt.core.controller.vis.EruptBoardController#updateGroup（节选）
Vis vis = eruptVisService.find(eruptModel, command.getVisCode()).orElse(null);
if (null == vis || vis.type() != Vis.Type.BOARD) return R.ok();
eruptService.verifyIdPermissions(eruptModel, String.valueOf(command.getPk()));
Object obj = DataProcessorManager.getEruptDataProcessor(eruptModel.getClazz()).findDataById(eruptModel, command.getPk());
this.assign(eruptModel, obj, vis.boardView().groupField(), command.getGroupValue());
DataProxyInvoke.invoke(eruptModel, (dataProxy -> dataProxy.beforeUpdate(obj)));
DataProcessorManager.getEruptDataProcessor(eruptModel.getClazz()).editData(eruptModel, obj);
DataProxyInvoke.invoke(eruptModel, (dataProxy -> dataProxy.afterUpdate(obj)));
```

第三行的 `verifyIdPermissions` 就是常规更新入口 `EruptModifyService` 用的那一个。日历的 `updateDate`、甘特的拉条与连依赖线，这周都补上了同一行。

### 第 17 期的四笔欠账，还了一笔

第 17 期 §五 列了拖动端点相对整行管线缺的四件事。对照这周的源码：

| 欠账 | 状态 |
|---|---|
| 行级权限 `verifyIdPermissions` | **已补**，看板、日历、甘特三个端点 |
| 整行校验（`@Edit` 限制、`DataProxy#validate`） | 未补 |
| 操作日志与 `EruptEditEvent` | 甘特一直有；看板、日历仍未发布 |
| 树层级校验 | 未补 |

所以第 17 期那条 warning 仍然有效：业务规则写在 `DataProxy#validate` 里的模型，开放拖动之前请在 `beforeUpdate` 里补一遍。用户能自己画看板之后，这件事的影响面变大了——以前只有开发者声明过看板的模型才有拖动入口，现在任何有可写字段的模型都可能被画出一块看板。

## 六、跟明道云 / 简道云 / 宜搭怎么比？

下表对位的是产品形态，我们没有逐项实测这些平台的内部实现，细节以各自官方文档为准。

| 维度 | 国内对位平台（明道云 / 简道云 / 宜搭） | Erupt |
|---|---|---|
| 谁定义视图 | 业务人员在界面上建，视图是一等对象 | 开发者 `@Vis` 声明 + 用户在表格页另存布局，两者并存 |
| 视图类型 | 表格、看板、日历、甘特、画廊、地图等，随平台演进 | 用户布局 8 种；`CUBE`、`TPL` 只能由开发者声明 |
| 视图可引用的字段 | 视图配置里选择，可见性另设 | 表格里有列或有搜索项的字段，不另设 |
| 拖动写回的授权 | 平台的视图 / 字段权限体系 | 编辑表单的可写性 + `@EruptScope` + 行权限，每次写入重新判断 |
| 视图的存储 | 平台元数据 | `e_upms_table_view` 一行 JSON，按租户隔离 |
| 拖动后的校验与事件 | 平台内部处理 | 触发 `beforeUpdate` / `afterUpdate`；看板、日历尚不跑整行校验、不发事件 |
| 远程数据模型 | — | erupt-cloud 节点的模型可存排序与列，**不能带布局** |

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

本期没有新的依赖和 yaml；`e_upms_table_view` 是 erupt-upms 的一个 JPA 实体，建表方式与其他 `e_upms_*` 表相同，手动维护表结构的项目需要自己加这张表。版本发布后，在任意模型的表格页：

1. 调好排序、搜索和列，从工具栏的视图菜单把当前状态存成一个视图，勾选是否共享；
2. 想换成看板或日历，在同一个弹窗里选布局类型，再选分组字段或日期字段——下拉里只会出现 §四 规则允许的字段（erupt-web 的 `table-layout.ts#settingFields` 在前端按同样的 readable / writable 先筛一遍，服务端再校验一次）；
3. 前后端直连的场景可以直接调 `GET/POST/PUT/DELETE /erupt-api/table-view/{erupt}`，接口说明见 [API 参考](/zh/api/) 的「Saved views」分组。

如果你在写自己的视图来源（比如从配置中心下发一组部门级看板），实现 `xyz.erupt.core.service.EruptVisSource` 注册成 Spring Bean 即可，三个写入端点会自动问到它；返回的 `Vis` 建议同样经过 `VisLayout.resolve`，否则 §四 的约束对你的来源不生效。

## 八、下一期预告

这周主仓还有一组改动和「拒绝」有关：`2b9094043` 与 `bb043b811` 让一次保存被拒时把**所有**出错的字段一起报回来，响应里多了 `R.errors`，`DataProxy#validate` 也能用 `EruptFieldException.of(Product::getPrice, "...")` 指名是哪个字段。有意思的是第二个提交把第一个砍掉了一半：字段规则与声明限制又拆回两步，子表只报一次。

**一次说完所有错，还是一次只说一个**——这跟 [第 19 期](/zh/topics/declared-limits-server-side) 的「声明一次，到处生效」是同一条线的下一站，下期从这两个提交之间被砍掉的那一半讲起。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-core/.../core/util/VisLayout.java`、`.../core/service/EruptVisService.java`、`.../core/service/EruptVisSource.java`、`.../core/controller/vis/EruptBoardController.java`、`EruptCalendarController.java`、`EruptGanttController.java`、`.../core/proxy/JsonAnnotationProxy.java`，`erupt-upms/.../upms/model/EruptTableView.java`、`.../upms/service/EruptTableViewService.java`、`.../upms/controller/EruptTableViewController.java`，以及 `erupt-test` 的 `VisLayoutTest`、`TableViewTest`；erupt-web 的 `src/app/build/erupt/view/table/table-views.component.ts` 与 `model/table-view.model.ts`。

共享视图要不要单独一个权限项——现在能打开模型的人都能把自己的视图共享给所有人——欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
