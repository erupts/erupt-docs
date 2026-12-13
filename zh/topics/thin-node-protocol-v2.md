---
title: "Protocol v2 × NodeBuilds × NodeRequestNormalizer：校验写在 8 种语言里，就是 8 份各自会错的校验"
description: "erupt-cloud 的节点协议升到 v2，节点 SDK 反而少了 2.6 万行。本期拆服务端新增的三个类：补全并严格回读 build、把每个值归一成字段存储的类型、把下钻和左树翻译成普通条件，以及 v2 节点为什么宁可停止注册也不降级。"
outline: deep
---

# 第 28 期 · 校验不该写八遍

> 协议升级通常意味着客户端要多做事。erupt-cloud 的节点协议 v2 反过来：**节点只声明它设置过的属性，只接收已签名、已检查、已归一的调用**；补默认值、校验、类型转换、下钻翻译全部收回服务端，用 Java 写一遍。结果是 `erupt-sdk` 在一次合并里净减 26,562 行，8 种语言各自内嵌的那份 2137 行 JSON Schema 全部删掉。
>
> _发布于 2026-11-11 · 阅读 ~10 min_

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

[第 20 期](/topics/cloud-node-protocol)讲过：节点不是一个 Spring 应用，是一份协议。协议定下来之后，`erupt-sdk` 仓库里陆续长出了 Python、Go、TypeScript、PHP、.NET、Rust、Ruby、Swift 八个节点 SDK。

然后问题来了。v1 协议里，服务端「可能」替节点做了检查（通过 `Erupt-Enforced` 签名声明），节点为了兼容不做检查的老服务端，必须自己保留一份。于是每个 SDK 都在重复同一批工作：用内嵌的 JSON Schema 校验注解 JSON、合并默认值、查权限、检查查询与记录、把字符串转成日期和数字、把下钻请求头拼成条件。

同一套规则，八种语言各写一遍。主仓 11 月 9 日的提交 `b0a5cb87c`（22 个文件，+1770 / −56）把方向掉了个头，本文的命题是：

> **跨语言的一致性，靠「每种语言都实现对」是守不住的；守得住的做法是让规则只存在于一个地方，其他地方只剩「接收结果」。**

## 二、两种协议：节点自己把关，还是节点只收成品

`erupt-cloud/PROTOCOL.md` §12.1 的分工表，压缩成四行：

| 事项 | v1：节点做 | v2：服务端做，节点收到的是 |
|---|---|---|
| 模型描述（build） | 按 schema 校验、合并 `erupt-node-defaults.json`，交出完整 JSON | 只交声明过的属性；服务端补全并回读 |
| 权限 | 回调 `erupt-power`，自己比对 | 用户权限**和**节点声明的 `power` 都已查过 |
| 查询条件与记录 | 检查字段、操作符、必填、长度；转换类型 | 每个值已是字段存储的 JSON 类型 |
| 下钻、左树、联动选择器 | 解析 `Drill*` 请求头、`linkTreeVal`、`dependValue` | 普通的 `EQ` / `IN` / `NULL` 条件 |

v2 节点还剩什么？§12.6 列得很短：验签；对拼进查询的字段名做成员检查并参数化绑定；应用租户与行级范围、`@Vis` 的 `filter`、下钻的 `linkCondition`；跑 `DataProxy` 钩子和行操作。**只有节点自己能做的事**——存数据、跑自己的代码、说自己的查询语言。

## 三、可数的事实：SDK 少了多少

`erupt-sdk` 的合并 #20（feat/protocol-v2）：135 个文件，+9,246 / −35,808。

| 被删掉的东西 | 行数 |
|---|---|
| 7 种语言内嵌的 `erupt-annotations.schema.json`，每份 2137 行 | 14,959 |
| 7 种语言内嵌的 `erupt-node-defaults.json`，每份 1577 行 | 11,039 |
| Swift 把两者编译进源码的 `Embedded.swift` | 3,724 |
| 合计：只是「规则的副本」 | 29,722 |

服务端为此新增的主要代码是三个类：`NodeRequestNormalizer` 397 行、`NodeBuilds` 171 行、`NodeDrillService` 135 行，加上三份测试共 479 行。703 行 Java，换掉八个仓库目录里各自维护的副本。

## 四、关键能力一：build 只写声明过的，服务端严格回读

v2 节点回答 `GET /build/{erupt}` 时，`eruptJson` 和每个 `eruptFieldJson` 里只放它**设置过**的属性。补全由 `xyz.erupt.cloud.server.util.NodeBuilds` 完成，v1 与 v2 走不同的路：

```java
public static void complete(EruptBuildModel build, CloudProtocol protocol) {
    for (EruptModel model : models(build)) {
        if (protocol == CloudProtocol.V2) {
            completeStrict(model);
        } else {
            completeFields(model);
        }
    }
}

private static void completeStrict(EruptModel model) {
    String name = model.getEruptName();
    try {
        model.setEruptJson(AnnotationProcess.completeJsonStrict(Erupt.class,
                Optional.ofNullable(model.getEruptJson()).orElseGet(JsonObject::new)));
    } catch (AnnotationProcess.AnnotationJsonException e) {
        throw invalid(name, e);
    }
    // 每个字段同样处理，随后 resolveAutos(field)
}
```

`xyz.erupt.core.proxy.AnnotationProcess#completeJsonStrict` 是同一批提交里加的（`13d304d20`）：把 JSON 读回成注解本身，再用注解的默认值补齐。读不回来就拒绝——注解没声明的枚举值、该是布尔的地方给了数字、该是数组的地方给了对象——异常里带着属性路径和出错的值，前端看到的是 `Invalid build of Article.title: ...`，并且这次 build 不进缓存。

这里没有引入第二套校验器。JSON Schema 文件本来就是从注解类型生成的；服务端直接拿注解类型去读，等于用「源头」校验，而不是用「源头的导出物」。

还有一个细节：`@View(type = AUTO)`、`@Search(operator = AUTO)`、`@BoolType(type = AUTO)` 在本地 erupt 里由代理类按 Java 字段解析，而节点没有 Java 字段。提交 `a9a1c17cf` 把这三条规则原样抽成静态方法——`ViewProxy.byEdit`、`SearchProxy.byDate`、`BoolTypeProxy.byNotNull`（在 `xyz.erupt.core.proxy.erupt_field` 包及其 `type` 子包下）——`NodeBuilds.resolveAutos` 调的是同一个方法。本地模型和远端节点的 AUTO 不会各走各的。

## 五、关键能力二：每个值按字段存储的类型到达

浏览器发来的值是五花八门的：数字可能是字符串，引用是 `{id, label}` 对象，日期带毫秒。v1 里每个 SDK 各自转换；v2 由 `xyz.erupt.cloud.server.util.NodeRequestNormalizer` 统一转换。它的 `scalar` 方法里有全文最要紧的一行注释：

```java
// a node builds its query from these: an object or a list where one value goes is refused, never passed on
if (!value.isJsonPrimitive()) throw incorrectFormat(edit);
String text = value.getAsString();
if (NUMBERS.contains(type)) {
    if (StringUtils.isBlank(text)) return JsonNull.INSTANCE;
    try {
        return new JsonPrimitive(new BigDecimal(text.trim()));
    } catch (NumberFormatException e) {
        throw new EruptApiErrorTip(R.error(edit.title() + " " + I18nTranslate.$translate("erupt.must.number")));
    }
}
if (type == EditType.BOOLEAN) {
    if (value.getAsJsonPrimitive().isBoolean()) return value;
    if ("true".equalsIgnoreCase(text) || "false".equalsIgnoreCase(text)) return new JsonPrimitive(Boolean.parseBoolean(text));
    throw incorrectFormat(edit);
}
if (type == EditType.DATE) return new JsonPrimitive(date(edit, text.trim()));
return new JsonPrimitive(text);
```

「该是一个值的地方出现了对象或数组」直接拒绝，而不是转交。原因很具体：设想一个文档数据库节点，把 `{"$ne": null}` 原样放进查询，它就成了操作符。服务端不知道节点背后是什么存储，所以它只保证一件事——**到达节点的值，形状是确定的**。

条件的形状同样固定（§12.4）：`RANGE` 必为两个非空边界，`IN` 必为非空数组，`LIKE` 传用户键入的原文（通配符和转义由节点加），`expression` 必定存在。下钻由 `xyz.erupt.cloud.server.service.NodeDrillService` 处理：核对下钻确实声明在来源模型的 build 里，读出来源行，在 `link.joinColumn` 上加一条 `EQ`；浏览器自己往请求体里写的 `drill` 成员先被删掉。

:::tip 反直觉的一点
v2 节点遇到老服务端，**不降级到 v1**，而是打一条错误日志、停止注册（§12.2）。看上去不够「健壮」，但一个能被降级的瘦节点等于没有校验的节点：它已经把校验代码删了，降级只会让未经检查的请求直接落到存储上。同理，服务端拒绝同一节点名下混跑两个协议版本的实例（`EruptNodeMicroservice`），升级只能是先停旧的、再起新的。
:::

协商本身只有一个枚举，`xyz.erupt.cloud.common.node.CloudProtocol`：不带版本号视为 `V1`，不认识的版本 `of()` 返回 `null`，`EruptMicroserviceController#registerNode` 据此拒绝注册；每次注册都回一个 `RegisterAnswer`，内容是服务端会说的最新版本。

## 六、跟 JeecgBoot 微服务版 / RuoYi-Cloud / 宜搭怎么比？

我们没有逐项实测这些平台。左列是**选型时值得问的问题**，不是结论，以各自官方文档为准。

| 维度 | 国内对位平台：选型时该问 | Erupt（协议 v2） |
|---|---|---|
| 子服务的入参校验 | JeecgBoot 微服务版、RuoYi-Cloud：每个服务各自引公共校验包？非 Java 的服务怎么办？ | 服务端校验一次，节点收到已归一的值；8 种语言 SDK 不带校验器 |
| 规则变更的传播 | 改了一条校验规则，要发布几个服务？ | 改注解并升级服务端；SDK 不再内嵌 schema 与默认值 |
| 外部系统接入 | 宜搭、简道云的连接器 / 自定义接口：字段类型转换在哪一侧？传入对象而非标量时谁拦？ | `NodeRequestNormalizer` 在转发前拒绝 |
| 版本不匹配 | 新旧版本混跑时，行为是否有定义？ | 注册时协商；未知版本拒绝，同名节点不允许混版本 |
| 模型声明的权限 | 模型上关掉「删除」，是每个服务自己守，还是统一守？ | 服务端同时强制用户权限与节点声明的 `power`，进程内调用方（AI 工具、工作流）也一样 |

### 代价与边界

- **还没随版本发布。** v2 的服务端实现在主仓 `develop` 分支，2.4.0 不包含；v2 的 SDK 需要会说 v2 的服务端。
- **Java 节点仍是 v1。** `erupt-cloud-node` 与 `erupt-cloud-node-lite` 不发送 `protocolVersion`，照旧服务。v2 目前是 `erupt-sdk` 八种语言的事。
- **服务端成了单点。** 归一规则有 bug，所有节点一起受影响；好处是修一处即可，坏处是没有第二道防线——所以 §12.6 仍要求节点对字段名做成员检查并参数化绑定。
- **按用户切换的权限不在此列。** 节点声明的 `power` 读自服务端缓存的 build（按语言、一分钟），不是按用户；按用户开关权限的节点仍要自己查。
- **还有没定的线格式。** `WEEK` / `QUARTER` 日期、`MULTI_CHOICE` / `TAGS` 的存储形态、子表行，目前按浏览器写的原样传（§13 的开放问题 5–7）。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

那一页起的是服务端。节点是另一个进程，各语言的安装与最小示例见 [erupt-sdk](/zh/modules/erupt-sdk/)；以 Python 为例，依赖只有一行：

```bash
pip install erupt-sdk
```

SDK 注册时自带 `"protocolVersion": 2`，不需要配置。服务端答不出 v2 时节点会直接报错停止注册——这是预期行为，升级服务端即可。服务端代办的完整清单见 [Cloud Server](/zh/modules/cloud-server)。

## 八、下一期预告

上期预告的「批量修改」顺延到下一期：主仓 #447 给列表加了批量修改——选中若干行，对同一字段一次写入同一个值。直觉上是一条 `UPDATE ... WHERE id IN (...)`，源码里它每一行都走一遍单元格编辑管线，任何一行被拒整批回滚。**批量操作为什么不该绕过管线**，下期细说。

---

:::info 参与讨论
本期涉及的源码：`erupt-cloud/PROTOCOL.md` §12、`erupt-cloud/erupt-cloud-common/.../node/CloudProtocol.java`、`.../model/RegisterAnswer.java`，`erupt-cloud/erupt-cloud-server/.../util/NodeBuilds.java`、`.../util/NodeRequestNormalizer.java`、`.../service/NodeDrillService.java`、`.../controller/EruptMicroserviceController.java`，以及 `erupt-core/.../proxy/AnnotationProcess.java`。

Java 节点要不要也切到 v2、把 `erupt-cloud-node-lite` 再削薄一层，欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
