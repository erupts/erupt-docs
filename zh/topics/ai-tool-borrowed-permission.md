---
title: "@AiToolbox × requireAiModel × platform：工具没有自己的权限"
description: "给 AI 加工具，最省事的做法是让工具用一个应用级身份直接调服务层。Erupt 这周给 7 个模块加了 15 个工具，没有新增一条权限：每个工具向调用它的人要的，就是对应页面或路由本来要的那一个。本期拆这条规则的两个方法、一个注解属性，以及它没管住的地方。"
outline: deep
---

# 第 32 期 · 工具没有自己的权限

> 给 AI 对话加一个「发通知」「回滚记录」的工具，最顺手的写法是在工具里直接调服务层——服务层不查权限，因为查权限的是它前面的拦截器。Erupt 这周给 7 个模块加了 15 个工具，规则只有一条：**工具没有自己的权限，它向调用者要的，就是同一件事在页面上要的那一个**。顺带修掉的是另一半：租户的管理员，在 AI 面前曾经被当成平台的管理员。
>
> _发布于 2026-12-02 · 阅读 ~10 min_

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

一个后台的权限，绝大部分不写在业务代码里。它写在请求的路上：拦截器看一眼路由上的注解，查当前会话有没有这个菜单，再放行。服务层因此可以写得很干净——它默认"能走到这里的人已经被查过了"。

AI 工具打破的正是这个默认。工具由模型发起，跑在 langchain4j 的工作线程上，**前面没有拦截器**。这时候给模块加工具，有两条路：

- 让工具直接调服务层。写起来最快，但这等于给每个模块开了一个不查权限的入口，能挡住人的只剩"这个角色有没有被授予这个工具"；
- 另做一套"AI 权限"。于是同一件事有两份授权：页面一份，对话一份，各自演化。

Dify、LangChain4j、JeecgBoot 的 AI 模块里，工具对业务数据的访问各自走哪条路，我们没有逐一验证，不做结论。这一期只讲我们自己的选择：

> **AI 工具不是一个新的权限面。它是同一个人换了一个入口，该被问同一个问题。**

[第 30 期](/zh/topics/ai-tool-request-context) 讲的是「范围」怎么跟着请求到达工具线程；这一期讲的是「权限」。主仓这周的三次提交 `e0e2cd950`、`10720f978`、`d95e223e3` 是材料。

:::info 版本说明
本期源码在主仓 `develop` 分支，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种范式

| | 工具是一个新入口 | 工具借用页面的权限（Erupt） |
|---|---|---|
| 工具以谁的身份执行 | 应用级凭据，或"有这个工具就行" | 当前登录用户的 token |
| 授权有几份 | 两份：菜单权限 + 工具权限，互不相识 | 工具授权只决定"能不能调"；调了之后仍问页面那一个 |
| 新模块加工具 | 再设计一遍谁能用 | 抄一遍页面路由上的注解 |
| 管理员 | 拥有全部工具 = 拥有全部数据 | 平台管理员如此；租户管理员仍被自己套餐的菜单约束 |
| 代价 | — | 页面上没查的东西，工具也不会查（见 §六） |

最后一行是这条规则的另一面：它保证工具**不比页面宽**，不保证比页面严。

## 三、一组可数的事实

- 三次提交：`e0e2cd950`（18 个文件，+1040）、`10720f978`（16 个文件，+291 / −45）、`d95e223e3`（7 个文件，+176 / −114）；
- 新增 **15 个工具，分布在 7 个模块**：erupt-ai-decision 2、erupt-notice 2、erupt-atlas 3、erupt-comment 2、erupt-revision 3、erupt-ai-claw 2、erupt-ai 1；
- 主仓现在有 **16 个对外的 `@AiToolbox` 类、61 个 `@Tool` 方法**（按源码里的 `@Tool(` 计数；`exposed = false` 的 `DevTools` 与注解被注释掉的 `EruptDatabaseTools` 不计入），其中 **7 个类、21 个工具**标了 `platform = true`；
- `xyz.erupt.upms.service.EruptUserService` 新增 **2 个方法**：`requireMenu` 方法体 1 行，`requireAiModel` 6 行；
- 5 个模块的 `pom.xml` 各加了 7 行：`langchain4j-core`，`<optional>true</optional>`；
- 测试：`ModuleToolsTest` 343 行、8 个用例，`TenantAiAccessTest` 4 个用例。

## 四、工具向调用者要什么

### 两个方法

页面路由的权限由注解声明：`@EruptRouter(verifyType = ERUPT)` 要模型的菜单，`@EruptMenuAuth("...")` 要某个页面的菜单。工具线程上没有拦截器替它们执行，于是 `EruptUserService` 多了两个可以直接调用的版本：

```java
// The verdict @EruptMenuAuth gives, for a caller no interceptor stands in front of (an AI tool on a worker thread)
public void requireMenu(String menuValue) {
    Erupts.powerLegal(null != this.getEruptMenuByValue(menuValue));
}

public EruptModel requireAiModel(String eruptName) {
    EruptModel model = EruptCoreService.getEruptWithRemote(eruptName);
    Erupts.requireNonNull(model, "No such Erupt model: " + eruptName);
    this.requireMenu(eruptName);
    Erupts.requireTrue(model.isRemote() || model.getErupt().power().ai(), "AI access is disabled for this Erupt model: " + eruptName);
    MetaContext.register(new MetaErupt(eruptName, eruptName));
    return model;
}
```

`requireAiModel` 做四件事：模型存在、当前会话有它的菜单、模型没有用 `@Power(ai = false)` 把 AI 关在门外、把它登记为"当前模型"。最后一步不是顺手——下游的 `PowerHandler` 从 `MetaContext` 里读"现在在操作哪个模型"，而工具线程上那里还写着 `/ai/chat` 这次请求。

### 逐个对照

有了这两个方法，给模块加工具就变成一件机械的事：找到同一个动作在页面上的入口，看它要什么，照抄。

| 工具 | 页面上的同一件事要什么 | 工具里怎么要 |
|---|---|---|
| `listRecordComments` / `addRecordComment` | `EruptCommentController`：`@EruptRouter(verifyType = ERUPT)`，即模型菜单 | `requireAiModel(eruptName)` |
| `listRecordRevisions` | `EruptRevisionController`：同上 | `requireAiModel(eruptName)` |
| `rollbackRecordRevision` / `restoreDeletedRecord` | 模型菜单；回滚走修改管线、恢复走新增管线 | `requireAiModel`，其余交给管线里原有的 `@Power` 检查 |
| `atlasGraph` / `atlasModelDetail` / `atlasPowerAudit` | `EruptAtlasController`：`@EruptMenuAuth(AtlasConstant.MENU_ATLAS)` | `requireMenu(AtlasConstant.MENU_ATLAS)` |
| `listNoticeOptions` / `sendNotice` | 在通知日志里手工新增一行：`NoticeLog` 菜单 + 新增权限 | `requireMenu` + `powerLegal(isAdd)` |
| `eruptOperations` / `invokeEruptOperation` | 行操作路由：只要模型菜单 | 菜单检查后调 `EruptDataController#eruptOperatorExec` 本身 |

`xyz.erupt.revision.tool.RevisionTools` 的类注释把这个思路说完了："a rollback goes through the regular update pipeline and a restore through the regular add pipeline, so the edit and add powers of the model are checked where they always are"。工具不重新实现权限，只负责把调用送回已有检查的那条路上。

### 没有页面可抄的时候

「发通知」是个例外：页面上没有"发一条通知"的路由，通知是业务代码发的。`xyz.erupt.notice.tool.NoticeTools` 的做法是找一个**等价的人工动作**——

```java
private void requireSend() {
    eruptUserService.requireMenu(NOTICE_LOG);
    // power handlers resolve the model from MetaContext, which on a tool thread still names the chat request
    MetaContext.register(new MetaErupt(NOTICE_LOG, NOTICE_LOG));
    Erupts.powerLegal(PowerInvoke.getPowerObject(EruptCoreService.getErupt(NOTICE_LOG)).isAdd());
}
```

类注释的原话："Sending is the same right as adding a row to the notice log by hand, so the tool asks for exactly that"。能不能让 AI 替你发通知，等于你自己能不能在通知日志里点「新增」。没有为它造一个 `ai:notice:send`。

收件人同理。`sendNotice` 的用户 id 经 `EruptUserVo` 查一遍，这个模型按租户隔离，所以别的租户的用户和不存在的用户是同一个结果：`No such enabled user`，整条拒绝而不是跳过。

:::tip 反直觉的小结
这 15 个工具带来的新权限项是 **0 个**。角色管理页上多出来的只有 15 个可勾选的工具名；勾上之后，这个角色能通过 AI 做的事，仍然是它在页面上本来就能做的事的子集。`ModuleToolsTest` 里对应的用例叫 `aModelOrAPageTheUserCannotOpenIsClosedToTheToolsToo`。
:::

### 模块不依赖 erupt-ai

这些工具写在 erupt-notice、erupt-comment 这些模块自己的包里，而不是集中放进 erupt-ai。它们只用到 `@Tool` / `@P` 两个注解和 `xyz.erupt.annotation.ai.AiToolbox`，所以依赖是这样声明的：

```xml
<!-- @Tool / @P on the AI toolbox: annotations only, so the module runs unchanged without erupt-ai -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-core</artifactId>
    <version>${langchain4j.version}</version>
    <optional>true</optional>
</dependency>
```

不引 erupt-ai 的项目里，`RevisionTools` 仍是一个普通的 Spring Bean，没有人扫描它的 `@Tool`；引了，`AiToolboxManager` 启动时把它收进工具表。工具跟着模块走，而不是模块跟着 AI 走。

## 五、租户的管理员不是平台的管理员

第二次提交修的是一个更隐蔽的问题。多租户下，租户管理员在自己租户里是超级管理员——但"超级管理员"这四个字，在 AI 这条路上原先被照字面理解。提交说明列了后果：它能列出整个部署的所有模型，握有 Shell、Skill、RAG、Decision、A2A 的工具，在系统提示词里看到平台安装的 Skill，还和平台上同名的账号共用一个沙箱目录。

修法是四处，每处都很小。

**一、注解上多一个属性。**

```java
/**
 * Whether the tools act on what the whole deployment shares — the server, its configuration, or tables
 * no tenant owns (knowledge bases, skills, decisions, A2A agents). Such tools are granted to platform
 * users only; a tenant user, its administrator included, is never handed them.
 */
boolean platform() default false;
```

**二、授权时过滤。**`xyz.erupt.ai.service.LLMRoleService#getAllowedToolsByUid`：

```java
boolean tenant = !UpmsTenant.isPlatform(user.getTenantId());
Set<String> tools;
if (Boolean.TRUE.equals(user.getIsAdmin())) {
    // an administrator gets every tool; a tenant's administrator is one inside the tenant only, so the
    // tools themselves still hold it to the menus of its package
    tools = AiToolboxManager.getAiMethodMap().keySet();
} else {
    // ……按角色取已勾选的工具，此处省略
}
if (!tenant) return tools;
// what the whole deployment shares is the platform's to act on, whatever a tenant's role says
return tools.stream().filter(it -> !AiToolboxManager.getPlatformTools().contains(it)).collect(Collectors.toSet());
```

最后一行的注释值得读两遍："whatever a tenant's role says"。过滤发生在角色配置**之后**，租户里不管谁给谁勾了什么，平台工具都发不出去。

**三、"跳过菜单检查"换了一个问法。**`xyz.erupt.core.module.MetaUserinfo` 新增：

```java
public boolean isPlatformAdmin() {
    return superAdmin && null == tenantId;
}
```

`EruptModelTools` 里原来的 `user.isSuperAdmin()` 都改成了它。租户管理员不再跳过菜单检查，于是它能看到、能操作的模型，回到自己套餐的菜单范围内。§四的规则在这里又用了一次：没有为"租户的 AI 能看哪些模型"建一张表，套餐菜单本来就回答了这个问题。

**四、提示词和沙箱。**`LlmCore` 拼系统提示词时跳过平台工具箱的提示段——注释是 "its prompt would only point at tools it lacks"；`xyz.erupt.ai_claw.util.ClawSandbox` 把租户用户的目录放到 `~/.erupt/.tenants/{tenant}/{account}`。`.tenants` 这个名字是挑过的：账号名里的点会被替换成下划线，所以没有任何账号能生成这个目录名。

第三次提交 `d95e223e3` 是收尾：`ClawSystemPrompt` 里原来手写的工具名集合，改成 `AiToolboxManager.toolNames(EruptSkillTools.class)` 从类上反射。"哪些工具算平台的"从此只有一处声明——类上的注解。

## 六、跟 Dify / LangChain4j / JeecgBoot 怎么比？

我们没有逐项实测这些产品。左列是**选型时值得问的问题**，以各自官方文档为准。

| 维度 | 对位平台：选型时该问 | Erupt |
|---|---|---|
| 工具的身份 | Dify、JeecgBoot AI 模块：工具访问业务数据，用的是当前登录人还是应用级凭据？ | 当前用户的 token |
| 授权有几份 | 有了工具权限之后，原有的菜单 / 按钮权限还查不查？ | 查；工具授权只是第一道 |
| 新工具的权限从哪来 | LangChain4j、Spring AI：`@Tool` 方法里的权限由谁写？框架给了什么？ | `requireMenu` / `requireAiModel`，照抄页面路由 |
| 业务动作 | 审批、发货这类按钮，AI 能不能点？走的是不是按钮那条路？ | `invokeEruptOperation` 调的是行操作路由本身 |
| 表级开关 | 能不能声明"这张表不给 AI"？ | `@Power(ai = false)` |
| 多租户 | 租户管理员的 AI 能碰到什么？平台级资源怎么隔开？ | `@AiToolbox(platform = true)` + 套餐菜单 |
| 工具放在哪 | 工具集中在 AI 模块，还是跟着业务模块？ | 跟着模块，`langchain4j-core` 为 optional |

### 代价与边界

- **还没随版本发布**，见文首说明。
- **页面没查的，工具也不查。**行操作路由只要模型菜单，不区分是哪一个操作；所以被授予 `invokeEruptOperation` 的角色，能通过 AI 触发它菜单内模型的任何一个行操作——和页面一致，但页面上人会看见按钮，模型只看见一个 code。
- **确认弹窗交给了模型。**页面上带 `callHint` 的操作会弹确认框。工具把它作为 `confirm` 字段返回，并在描述里写"ask the user before running it"——这是一句提示词，不是一道闸。`ifExpr` 同理：它是一段在浏览器里对行求值的 JavaScript，工具描述让模型自己对照；我们在 `eruptOperatorExec` 开头只看到对 `show` 的检查。
- **`platform` 的粒度是类。**知识库、Skill、Decision、A2A 整箱不给租户，换来的是简单：租户目前完全用不了这四样，没有"租户自己的知识库"。
- **租户管理员仍然拿到全部非平台工具**，不经过角色配置；约束它的是套餐菜单，不是工具清单。
- **两处没有菜单检查。**`DecisionTools` 的两个方法体里没有 `requireMenu`，靠的是 `platform = true` 加角色授权；`findUsers` 只要工具授权，返回本租户启用用户的 id 与姓名，最多 50 条。
- **远程模型的行操作不可用。**`operable` 对 erupt-cloud 节点的模型直接拒绝："not reachable from here"。
- **第 30 期的数字过期了。**那一期写 `EruptModelTools` 有 8 个 `@Tool`，现在是 10 个；引用的 `isSuperAdmin()` 现在是 `isPlatformAdmin()`。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

本期的工具随各自模块引入，没有新的 yaml。版本发布后，引了 erupt-ai 又引了 erupt-comment、erupt-revision、erupt-notice 或 erupt-atlas，启动日志里 `AiToolbox initialized` 那一段就会多出对应的类；行操作的两个工具在 erupt-ai-claw 里，需要 `erupt.ai.claw.enabled`，见 [erupt-ai-claw](/zh/modules/erupt-ai-claw/)。给角色勾选工具见 [按角色授权 Tool](/zh/modules/erupt-ai/tool-auth)。

给自己的模块写工具，照 §四 的顺序：先找到这个动作在页面上的入口，看它的路由要什么，在 `@Tool` 方法第一行调 `eruptUserService.requireAiModel(eruptName)` 或 `requireMenu(...)`，然后调页面也在调的那个服务。写法见 [开发自定义 Tool](/zh/modules/erupt-ai/tools)。工具操作的是整个部署共享的东西，就在类上写 `@AiToolbox(platform = true)`。

## 八、下一期预告

上一期说这一期可能接着讲 `LoginPolicy` 与 `UpmsSettingsOverride`，没有兑现：这周 AI 这三次提交更新鲜。它和「批量修改」一起留在选题池里，不许期。

这周主仓还进了一个只有 15 行的提交：`Vis.Type.SHEET` 与 `MenuTypeEnum.SHEET`，字典和字典项的菜单改成了它。注释是 "every cell is the form's own control, saved cell by cell"——一张可以直接填的表。[第 10 期](/zh/topics/cell-edit-whole-row) 说单元格编辑不配拥有自己的写入路径；当整张表都是单元格的时候，这句话还成不成立，等前端那一半落地后我们来写。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-annotation/.../annotation/ai/AiToolbox.java`、`erupt-upms/.../upms/service/EruptUserService.java`、`erupt-ai/erupt-ai/.../ai/service/LLMRoleService.java`、`.../ai/core/AiToolboxManager.java`、`erupt-ai/erupt-ai-claw/.../ai_claw/tool/EruptModelTools.java`、`.../ai_claw/util/ClawSandbox.java`、`erupt-plugin/erupt-notice/.../notice/tool/NoticeTools.java`、`erupt-plugin/erupt-revision/.../revision/tool/RevisionTools.java`、`erupt-plugin/erupt-comment/.../comment/tool/CommentTools.java`、`erupt-plugin/erupt-atlas/.../atlas/tool/AtlasTools.java`，以及 `erupt-test/.../ai/ModuleToolsTest.java`、`TenantAiAccessTest.java`。

带确认提示的行操作，该不该在服务端要求一次显式的用户确认，而不是靠工具描述里的一句话——欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
