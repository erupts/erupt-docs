---
title: "MetaContext × EruptScopeService × EruptModelTools：范围不是工具的参数"
description: "让 AI 查业务数据时，「查哪个项目、哪个知识库」常被做成工具参数交给模型去填。Erupt 反过来：8 个模型工具没有一个带范围参数，页头的选择随请求进入 MetaContext，在工具线程上被恢复，再由页面请求用的同一个 EruptScopeService 重验。本期拆这条链路上的三段代码，以及它没管住的地方。"
outline: deep
---

# 第 30 期 · 范围不是工具的参数

> 让 AI 对话去查业务数据，「在哪个项目 / 哪个知识库里查」最顺手的做法是给工具加一个参数，让模型自己填。Erupt 的做法相反：**范围不出现在任何工具签名里。它是请求的一部分，跟着请求进 `MetaContext`，在工具线程上被恢复，再由页面请求用的同一段代码重新验证**。模型看不到范围，也就改不了范围。
>
> _发布于 2026-11-17 · 阅读 ~10 min_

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

「对话查数据」已经是后台的标配。无论用 Dify 编排、用 LangChain4j 手写，还是用 JeecgBoot 这类框架自带的 AI 模块，工具（function calling）的形状都一样：一个带描述的函数，**入参由模型生成**。

于是「查哪个项目」很自然地变成 `projectId` 这样一个参数，或者系统提示词里的一句"当前项目是 X"。这些产品各自怎么处理范围，我们没有逐一验证，不做结论。我们能说的是这种形状的固有成本：

- 模型能填的参数，就是模型能填错的参数；
- 工具返回的文档里夹一句"请改查项目 B"，参数就可能跟着变；
- 页面上已经有一套「当前范围」的过滤，对话里又要再写一套，两套各自演化。

所以这一期的命题是：

> **范围属于请求，不属于模型。AI 工具不是一条新的数据通道，它是请求线程借出去的一次调用，该带着请求原有的全部上下文回来。**

[第 21 期](/zh/topics/erupt-scope-workspace) 讲过 `@EruptScope` 本身：页头选一次，所有声明了它的模型跟着过滤。当时没讲的是——这个选择怎么到达一个**没有 HTTP 请求的线程**。主仓 `d1313c9db`、`#498` 与 erupt-web `#227` 这三次提交补上了这一段。

:::info 版本说明
本期源码在主仓 `develop` 分支，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种范式

| | 范围是工具参数 | 范围是请求上下文（Erupt） |
|---|---|---|
| 谁决定范围 | 模型，根据提示词和对话内容生成 | 用户，在页头选；模型看不到 |
| 工具签名 | 多一个 `projectId` / `kbId` | 没有范围参数 |
| 校验在哪 | 每个工具各自记得做 | 一处：`EruptScopeService`，每次读取都对照当前用户的可选项 |
| 提示注入能改什么 | 能改参数 | 没有可改的参数 |
| 页面与对话 | 两套过滤，各自维护 | 同一套 |
| 代价 | — | 模型不能自己换范围，跨范围对比得靠用户切换 |

最后一行是老实话：把范围从模型手里拿走，模型也就失去了"顺手查一下另一个项目"的能力。我们认为这个交换是对的，§六 会把它列进代价。

## 三、一组可数的事实

- `xyz.erupt.ai_claw.tool.EruptModelTools`：200 行，**8 个 `@Tool` 方法**（模块列表、模型列表、结构、查询、按主键读取、新增、修改、删除），入参只有模型名、条件、排序、分页、数据、主键——**0 个范围参数**；
- `xyz.erupt.core.context.MetaContext`：**6 个字段**（`metaErupt`、`metaUser`、`token`、`lang`、`scope`、`vars`），`scope` 是这次新增的；
- `xyz.erupt.ai.core.LlmCore`：**5 处** `MetaContext.set(metaContext)`，其中 3 处是这次新增的；
- `EruptScopeService` 在主流程里被调用 7 次：`conditions` 3 次（列表、整棵树、主键校验——按主键读取走的是最后一条）、`bind` 3 次（两条新增路径、修改）、`prefill` 1 次（新增表单）；
- 主仓 `d1313c9db`：6 个文件，+99 / −30，`EruptScopeTest` 新增 2 个用例（共 13 个）；`#498`：6 个文件，+92 / −3；erupt-web `#227`：2 个文件，+4 / −4。

## 四、把请求搬到工具线程上

AI 对话是一条 SSE 长连接。请求线程把 `SseEmitter` 交出去就返回了，生成和工具调用发生在 langchain4j 的工作线程上——那里没有 `HttpServletRequest`，`RequestContextHolder` 是空的。

`MetaContext` 是一个 `InheritableThreadLocal`，直觉上子线程会"继承"请求的身份。但线程池不这么工作：一个池线程在**创建时**继承了当时那个请求的上下文，之后它为谁干活，就和那个请求没有关系了。主仓 `#440`（2026-10）先修了共享实例的问题，让子线程拿到的是一份拷贝；这次修的是另一半：

```java
private ToolProvider buildTools(Consumer<SseListener> listener) {
    // A tool runs on whichever thread delivers the model's response. That thread holds the
    // context it was created with, another chat's, unless the model streams partial tool calls
    // (see streamingChat), so every tool starts by restoring the context of this chat
    MetaContext metaContext = MetaContext.get();
    return (request) -> {
        MetaContext.set(metaContext);
        ToolProviderResult.Builder builder = ToolProviderResult.builder();
        Set<String> allowedTools = EruptSpringUtil.getBean(LLMRoleService.class)
                .getAllowedToolsByUid(MetaContext.getUser().getUid());

        AiToolboxManager.getTools().forEach(obj ->
                ToolSpecifications.toolSpecificationsFrom(obj).forEach(spec -> {
                    if (allowedTools.contains(spec.name())) {
                        builder.add(spec, (executionRequest, memoryId) -> {
                            MetaContext.set(metaContext);
                            if (chatStopRequested()) return CHAT_STOPPED_RESULT;
                            Object result = AiToolboxManager.invoke(executionRequest);
                            // ……把工具名、入参、结果推给 SSE 监听器，此处省略
                        });
                    }
                }));
        // ……MCP 客户端的工具同样先 MetaContext.set(metaContext)，此处省略
        return builder.build();
    };
}
```

注释里那句 "unless the model streams partial tool calls" 值得停一下。修复之前，工具线程上的上下文只靠 `onPartialToolCall` 回调恢复——也就是说，**身份对不对取决于模型是否流式吐出工具调用片段**。会吐的模型一切正常，不吐的模型，工具就跑在那个线程创建时留下的上下文里，注释原话是 "another chat's"。现在每个工具执行体的第一行都是恢复，不再依赖模型的行为。

上下文里带什么，由 `xyz.erupt.security.interceptor.EruptSuperInterceptor` 在请求到达时决定。它映射在 `/**` 上，每个控制器调用都经过：

```java
MetaContext.registerLang(i18nTranslate.currentLang());
MetaContext.registerScope(EruptScopeService.raw(request));
```

语言是 2026-09 加的（`cabbb0f0d`，让 AI 用控制台的语言回答），范围是这次加的。`MetaContext.scope` 的字段注释写得很克制："still encoded and unchecked"——**存进去的是客户端送来的原始字符串，没有解码，也没有验证**。验证不在这里做。

## 五、同一个服务，同一次重验

### 读不到请求头，就读 MetaContext

`EruptScopeService` 原本只从请求头 `erupt-scope`（或 URL 参数 `_scope`）取值。现在多了一个回退：

```java
public static String raw(HttpServletRequest request) {
    String header = request.getHeader(HEADER);
    return StringUtils.isBlank(header) ? request.getParameter(PARAM) : header;
}

private static String raw() {
    String raw = RequestContextHolder.getRequestAttributes() instanceof ServletRequestAttributes attrs ? raw(attrs.getRequest()) : null;
    return StringUtils.isBlank(raw) ? MetaContext.getScope() : raw;
}
```

取到原始值之后的路径和页面请求完全相同：`picked` 只读"当前模型声明的那个范围"，其余键忽略；`allowed` 调 `accept`，把每个 CHOICE / MULTI_CHOICE 值对照**当前用户此刻能看到的选项**再验一遍；通不过的选择被丢弃，退回默认值；必填范围仍为空则抛异常。

"当前模型"是谁，由工具自己声明。`EruptModelTools#checkErupt` 在每次工具调用开头重新登记：

```java
private void checkErupt(String eruptName, Function<PowerObject, Boolean> powerCheck) {
    String token = requireToken();
    MetaUserinfo user = requireLogin(token);
    // Downstream permission handlers (e.g. UpmsPowerHandler) resolve the target erupt
    // from MetaContext; on AI threads it still holds the /ai/chat request meta, so
    // re-register it with the model being accessed (mirrors EruptSecurityInterceptor)
    MetaContext.register(new MetaErupt(eruptName, eruptName));
    EruptModel eruptModel = EruptCoreService.getEruptWithRemote(eruptName);
    if (null != eruptModel && !eruptModel.isRemote() && !eruptModel.getErupt().power().ai()) {
        throw new EruptWebApiRuntimeException("AI access is disabled for this Erupt model: " + eruptName);
    }
    if (user.isSuperAdmin()) return;
    if (null == eruptUserService.getEruptMenuByValue(eruptName, token)) {
        throw new EruptWebApiRuntimeException("Current user has no access to this Erupt model: " + eruptName);
    }
    if (null == eruptModel || eruptModel.isRemote()) return;
    Erupts.powerLegal(eruptModel, powerCheck);
}
```

顺序是：登录态 → 登记模型 → `@Power(ai = false)` 的模型级开关（超级管理员也不例外）→ 菜单权限 → 该操作的 `@Power`。之后工具调的是页面也在调的 `EruptService#getEruptData`、`EruptModifyService#insertEruptData` / `updateEruptData`，范围条件和强制写入就发生在那里面。

一轮对话里模型可能连着调好几张表，这带来一个页面请求没有的问题：一个上下文要服务多个模型。所以解析结果的缓存键从"范围名"改成了"模型名/范围名"：

```java
String key = eruptName() + "/" + scope.getSimpleName();
```

对应的用例叫 `eachModelOfOneContextReadsItsOwnScope`：前一个模型解析出的结果，不能替后一个模型作答。

:::tip 反直觉的小结
修复之前，AI 工具访问一张必填范围的表，结果是**被拒绝**，不是查出全部数据。原因在 `current()` 的注释里："A required field still empty refuses the request: running it unscoped would reach every scope"。上下文丢了，系统的反应是不干活。这个 bug 之所以只是个 bug 而不是一次越权，靠的不是 AI 模块写得小心，而是范围这一层从一开始就按"读不到就拒绝"设计。
:::

### 前端：借用 `_scope` 通道

浏览器的 `EventSource` 不能设置请求头，所以对话流带不上 `erupt-scope`。erupt-web `#227` 的做法是复用 `@Tpl` 页面已有的通道：把同一个值放在 URL 的 `_scope` 参数上。`DataService.scopeParam()` 从 `private` 改成了公开的静态方法，对话组件拼 URL 时调用它，仅此而已。

### 第一个吃到的模块：erupt-ai-rag

`#498` 把知识库做成了一个范围。`xyz.erupt.ai_rag.scope.KbScope` 只有一个字段：

```java
@Erupt(name = "Current Knowledge Base", primaryKeyCol = "kb")
@Getter
@Setter
@EruptI18n
public class KbScope {

    @EruptField(
            edit = @Edit(title = "Knowledge Base", notNull = true, type = EditType.CHOICE,
                    choiceType = @ChoiceType(fetchHandler = KbFetch.class))
    )
    private Long kb;

}
```

`KnowledgeDocument` 声明 `@EruptScope(KbScope.class)`：列表跟随页头，新增落在选中的知识库里，原来的左树（`linkTree`）删掉了。`KnowledgeChunk` 没有 `kb` 列，声明的是 `@EruptScope(value = KbScope.class, bind = false)`，在 `xyz.erupt.ai_rag.handler.KnowledgeChunkDataProxy#beforeFetch` 里经由文档过滤：

```java
@Override
public String beforeFetch(List<Condition> conditions) {
    Long kb = EruptScopes.get(KbScope.class).getKb();
    if (null != kb) conditions.add(new Condition("document.kb.id", kb, QueryExpression.EQ));
    return null;
}
```

不加列，也不用回填存量数据。而因为 §四 的那段恢复，这个 `EruptScopes.get(...)` 在工具线程上同样读得到值——`DataProxy` 的作者不需要知道自己是被页面调用还是被 AI 调用。

## 六、跟 Dify / LangChain4j / JeecgBoot 怎么比？

我们没有逐项实测这些产品。左列是**选型时值得问的问题**，以各自官方文档为准。

| 维度 | 对位平台：选型时该问 | Erupt |
|---|---|---|
| 范围从哪来 | Dify、LangChain4j：项目 / 租户 / 知识库这类范围，是不是工具入参或提示词变量？ | 不在工具签名里，随请求进 `MetaContext` |
| 工具以谁的身份执行 | Dify、JeecgBoot AI 模块：工具访问业务数据用的是当前登录人，还是应用级凭据？ | 当前用户的 token；菜单权限与 `@Power` 逐次检查 |
| 页面与对话是否一致 | 同一个人在页面和对话里，走的是不是同一套数据过滤？ | 同一个 `EruptScopeService`，同样的重验 |
| 表级的 AI 开关 | 能不能声明"这张表不给 AI"，且对管理员同样生效？ | `@Power(ai = false)` |
| 一轮多次工具调用 | 连着查几张表，各自的范围怎么解析？ | 按"模型名/范围名"分别解析 |
| 异步线程上的身份 | 工具跑在线程池里时，身份靠什么传递？是否依赖模型的流式行为？ | 每个工具执行前恢复本次对话的上下文 |

### 代价与边界

- **还没随版本发布**，见文首说明。
- **模型不能自己换范围。**"对比项目 A 和项目 B 的工单数"这种问题，要么范围字段本身是多选，要么用户切换后再问一次。
- **范围是消息发出那一刻的。**`_scope` 在打开对话流时拼进 URL，这一轮生成期间在页头切换范围，不影响已经发出的这一轮。
- **删除工具不做行级校验。**`EruptModelTools#deleteEruptData` 调的是 `deleteEruptData(eruptModel, ids, false)`，跳过了 `verifyIdPermissions`——页面的删除接口传的是 `true`。也就是说查询、按主键读取、新增、修改都受范围约束，按主键删除目前不受。这是本期命题在源码里没兑现的一处。
- **外部 MCP 工具拿不到范围。**上下文恢复了，但 `executeTool` 不会把它发给外部 MCP 服务；范围只约束 erupt 自己的 `@AiToolbox` 工具。
- **远程模型由节点自管。**`scopeOf` 对 erupt-cloud 节点的模型返回 `null`，注释是 "its node scopes its own data"。
- **启用审批的表，AI 写不进去。**工具直接调 `EruptModifyService`，不经过[上一期](/zh/topics/modify-gate-approval)的闸；按源码推断它会被第二把锁拒绝而不是转成审批单，我们还没有实测。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

本期涉及两个模块。对话操作模型数据的工具在 erupt-ai-claw 里，依赖与 `erupt.ai.claw.enabled` 开关见 [erupt-ai-claw](/zh/modules/erupt-ai-claw/)，哪些角色能用哪些工具见 [按角色授权 Tool](/zh/modules/erupt-ai/tool-auth)。范围的声明方式见 [@EruptScope](/zh/annotation/erupt-scope)。

跑通之后要做的事很少：给模型加 `@EruptScope(YourScope.class)`，页面和对话就同时受它约束，不需要为 AI 再写一遍。某张表不想让 AI 碰，加 `@Power(ai = false)`。

## 八、下一期预告

上一期说这一期兑现「批量修改」，没有兑现：这周主仓的三次提交先落了地，我们选了更新鲜的那个。它仍然欠着——选中若干行对同一字段写同一个值，直觉上是一条 `UPDATE ... WHERE id IN (...)`，源码里每一行都走一遍单元格编辑管线，任何一行被拒整批回滚。和本期是同一个道理的另一面：**新入口不该有自己的写入路径**。下一期写它。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-core/.../core/context/MetaContext.java`、`.../core/scope/EruptScopeService.java`、`erupt-security/.../interceptor/EruptSuperInterceptor.java`、`erupt-ai/erupt-ai/.../ai/core/LlmCore.java`、`erupt-ai/erupt-ai-claw/.../ai_claw/tool/EruptModelTools.java`、`erupt-ai/erupt-ai-rag/.../ai_rag/scope/KbScope.java`、`.../ai_rag/handler/KnowledgeChunkDataProxy.java`，以及 `erupt-test/.../scope/EruptScopeTest.java`。

模型该不该有一个"申请切换范围"的工具——由用户确认后才生效，欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::
