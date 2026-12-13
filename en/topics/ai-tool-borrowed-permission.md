---
title: "@AiToolbox × requireAiModel × platform: A Tool Has No Permission of Its Own"
description: "The cheapest way to give an AI a tool is to let it call the service layer under an application identity. This week Erupt added 15 tools to 7 modules without adding a single permission: each tool asks its caller for exactly what the matching page or route already asks for. This issue walks through the two methods and the one annotation attribute behind that rule, and what the rule does not cover."
outline: deep
---

# Issue 32 · A Tool Has No Permission of Its Own

> When you give an AI chat a "send a notice" or "roll back a record" tool, the obvious way to write it is to call the service layer directly. The service layer checks nothing, because the interceptor in front of it does. This week Erupt added 15 tools to 7 modules under one rule: **a tool has no permission of its own; it asks its caller for the one the same action asks for on the page.** The same work fixed the other half: in front of the AI, a tenant's administrator used to be treated as the platform's.
>
> _Published 2026-12-02 · ~10 min read_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Follow Erupt on WeChat</div>
    <p class="topic-mp-qr__desc">Every issue is published here first, along with release notes, source walkthroughs and community picks.</p>
  </div>
</div>

[[toc]]

## 1. Why this issue

Most of an admin system's permissions are not written in business code. They sit on the request path: an interceptor reads the annotation on the route, checks whether the session holds that menu, and lets the call through. The service layer can stay clean because it assumes whoever got this far has been checked.

AI tools break exactly that assumption. A tool is started by the model and runs on a langchain4j worker thread, **with no interceptor in front of it**. There are two ways to add tools to a module from here:

- Let the tool call the service layer directly. It is the fastest to write, and it opens an unchecked entry into every module; the only thing left standing is "was this role granted this tool";
- Build a separate "AI permission" system. Now the same action is authorized twice, once for the page and once for the chat, and the two drift.

We have not verified which path the tools in Dify, LangChain4j or JeecgBoot's AI module take to business data, so we draw no conclusion about them. This issue is about our own choice:

> **An AI tool is not a new permission surface. It is the same person coming in through another door, and should be asked the same question.**

[Issue 30](/en/topics/ai-tool-request-context) covered how the scope travels with the request to the tool thread; this one covers permission. The material is three commits from this week: `e0e2cd950`, `10720f978` and `d95e223e3`.

:::info Version note
The code is on the `develop` branch of the main repository. **2.4.0 does not include it**; it ships with the next release.
:::

## 2. Two paradigms

| | The tool is a new entry point | The tool borrows the page's permission (Erupt) |
|---|---|---|
| Whose identity the tool runs under | An application credential, or "holding the tool is enough" | The logged-in user's token |
| How many grants exist | Two: menu permission and tool permission, unaware of each other | The tool grant only decides whether it can be called; once called, the page's question is still asked |
| Adding a tool to a new module | Design who may use it again | Copy the annotation on the page's route |
| Administrators | Every tool means all data | True for the platform's; a tenant's is still held to the menus of its package |
| Cost | — | What the page does not check, the tool does not check either (see §6) |

The last row is the other side of the rule: it guarantees a tool is **no wider than the page**, not that it is stricter.

## 3. Some countable facts

- Three commits: `e0e2cd950` (18 files, +1040), `10720f978` (16 files, +291 / −45), `d95e223e3` (7 files, +176 / −114);
- **15 new tools across 7 modules**: erupt-ai-decision 2, erupt-notice 2, erupt-atlas 3, erupt-comment 2, erupt-revision 3, erupt-ai-claw 2, erupt-ai 1;
- The main repository now has **16 exposed `@AiToolbox` classes and 61 `@Tool` methods** (counting `@Tool(` in the source; `DevTools` with `exposed = false` and `EruptDatabaseTools`, whose annotation is commented out, are left out), of which **7 classes and 21 tools** carry `platform = true`;
- `xyz.erupt.upms.service.EruptUserService` gained **2 methods**: `requireMenu` with a one-line body, `requireAiModel` with six;
- The `pom.xml` of 5 modules grew by 7 lines each: `langchain4j-core`, `<optional>true</optional>`;
- Tests: `ModuleToolsTest` is 343 lines with 8 cases, `TenantAiAccessTest` has 4.

## 4. What a tool asks of its caller

### Two methods

A page route declares its permission with an annotation: `@EruptRouter(verifyType = ERUPT)` asks for the model's menu, `@EruptMenuAuth("...")` for a page's menu. No interceptor runs them on a tool thread, so `EruptUserService` now has versions that can be called directly:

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

`requireAiModel` does four things: the model exists, the session holds its menu, the model has not shut AI out with `@Power(ai = false)`, and it becomes the "current model". The last step is not incidental. A `PowerHandler` further down reads which model is being worked on from `MetaContext`, and on a tool thread that still names the `/ai/chat` request.

### One by one

With these two methods, adding tools to a module becomes mechanical: find the entry for the same action on the page, see what it asks for, and copy it.

| Tool | What the same action asks on the page | How the tool asks |
|---|---|---|
| `listRecordComments` / `addRecordComment` | `EruptCommentController`: `@EruptRouter(verifyType = ERUPT)`, the model's menu | `requireAiModel(eruptName)` |
| `listRecordRevisions` | `EruptRevisionController`: the same | `requireAiModel(eruptName)` |
| `rollbackRecordRevision` / `restoreDeletedRecord` | The model's menu; a rollback goes through the update pipeline, a restore through the add pipeline | `requireAiModel`, the rest is left to the `@Power` checks already in the pipeline |
| `atlasGraph` / `atlasModelDetail` / `atlasPowerAudit` | `EruptAtlasController`: `@EruptMenuAuth(AtlasConstant.MENU_ATLAS)` | `requireMenu(AtlasConstant.MENU_ATLAS)` |
| `listNoticeOptions` / `sendNotice` | Adding a row to the notice log by hand: the `NoticeLog` menu plus its add power | `requireMenu` + `powerLegal(isAdd)` |
| `eruptOperations` / `invokeEruptOperation` | The row operation route: the model's menu only | A menu check, then `EruptDataController#eruptOperatorExec` itself |

The class comment of `xyz.erupt.revision.tool.RevisionTools` states the whole idea: "a rollback goes through the regular update pipeline and a restore through the regular add pipeline, so the edit and add powers of the model are checked where they always are". A tool does not reimplement permission; it only sends the call back down the path that already checks.

### When there is no page to copy

Sending a notice is the exception: no route on the page sends one, business code does. `xyz.erupt.notice.tool.NoticeTools` looks for an **equivalent manual action** instead:

```java
private void requireSend() {
    eruptUserService.requireMenu(NOTICE_LOG);
    // power handlers resolve the model from MetaContext, which on a tool thread still names the chat request
    MetaContext.register(new MetaErupt(NOTICE_LOG, NOTICE_LOG));
    Erupts.powerLegal(PowerInvoke.getPowerObject(EruptCoreService.getErupt(NOTICE_LOG)).isAdd());
}
```

In the class comment's words: "Sending is the same right as adding a row to the notice log by hand, so the tool asks for exactly that". Whether the AI may send a notice for you equals whether you can click Add in the notice log yourself. No `ai:notice:send` was invented for it.

Recipients follow the same reasoning. `sendNotice` reads its user ids through `EruptUserVo`, a tenant-scoped model, so a user of another tenant gets the same answer as a missing one: `No such enabled user`, and the whole call is refused rather than that user skipped.

:::tip The counter-intuitive part
These 15 tools add **0** new permission items. The role page gains 15 tool names to tick and nothing else; once ticked, what the role can do through the AI is still a subset of what it could already do on the page. The matching case in `ModuleToolsTest` is called `aModelOrAPageTheUserCannotOpenIsClosedToTheToolsToo`.
:::

### The modules do not depend on erupt-ai

These tools live in the packages of erupt-notice, erupt-comment and the others, not in erupt-ai. They use only the `@Tool` / `@P` annotations and `xyz.erupt.annotation.ai.AiToolbox`, so the dependency is declared like this:

```xml
<!-- @Tool / @P on the AI toolbox: annotations only, so the module runs unchanged without erupt-ai -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-core</artifactId>
    <version>${langchain4j.version}</version>
    <optional>true</optional>
</dependency>
```

In a project without erupt-ai, `RevisionTools` is still an ordinary Spring bean whose `@Tool` methods nobody scans; with it, `AiToolboxManager` collects them at startup. The tools follow the module, not the other way round.

## 5. A tenant's administrator is not the platform's

The second commit fixes a quieter problem. Under multi-tenancy, a tenant's administrator is a super admin inside its tenant, and on the AI path "super admin" used to be read literally. The commit message lists what followed: it listed every model of the deployment, held the shell, skill, RAG, decision and A2A tools, saw the platform's installed skills in the system prompt, and shared a sandbox directory with the platform account of the same name.

The fix is four small changes.

**One: an attribute on the annotation.**

```java
/**
 * Whether the tools act on what the whole deployment shares — the server, its configuration, or tables
 * no tenant owns (knowledge bases, skills, decisions, A2A agents). Such tools are granted to platform
 * users only; a tenant user, its administrator included, is never handed them.
 */
boolean platform() default false;
```

**Two: a filter at grant time.** `xyz.erupt.ai.service.LLMRoleService#getAllowedToolsByUid`:

```java
boolean tenant = !UpmsTenant.isPlatform(user.getTenantId());
Set<String> tools;
if (Boolean.TRUE.equals(user.getIsAdmin())) {
    // an administrator gets every tool; a tenant's administrator is one inside the tenant only, so the
    // tools themselves still hold it to the menus of its package
    tools = AiToolboxManager.getAiMethodMap().keySet();
} else {
    // ... the tools ticked on the user's roles, omitted here
}
if (!tenant) return tools;
// what the whole deployment shares is the platform's to act on, whatever a tenant's role says
return tools.stream().filter(it -> !AiToolboxManager.getPlatformTools().contains(it)).collect(Collectors.toSet());
```

The comment on the last line is worth a second read: "whatever a tenant's role says". The filter runs **after** the role settings, so no matter who ticked what inside a tenant, a platform tool is never handed out.

**Three: "skip the menu check" asks a different question.** `xyz.erupt.core.module.MetaUserinfo` gains:

```java
public boolean isPlatformAdmin() {
    return superAdmin && null == tenantId;
}
```

Every `user.isSuperAdmin()` in `EruptModelTools` became this. A tenant's administrator no longer skips the menu check, so the models it can see and act on are back within the menus of its package. The rule from §4 applies once more: no table was built for "which models a tenant's AI may see", because the package's menus already answer that.

**Four: the prompt and the sandbox.** `LlmCore` leaves out the prompt sections of platform toolboxes when it assembles the system prompt; the comment reads "its prompt would only point at tools it lacks". `xyz.erupt.ai_claw.util.ClawSandbox` puts a tenant user under `~/.erupt/.tenants/{tenant}/{account}`. The name `.tenants` was chosen on purpose: a dot in an account name is replaced by an underscore, so no account can produce that directory name.

The third commit, `d95e223e3`, tidies up: the tool-name sets that `ClawSystemPrompt` used to spell out by hand now come from the class through `AiToolboxManager.toolNames(EruptSkillTools.class)`. Which tools belong to the platform is now declared in one place only, the annotation on the class.

## 6. How does this compare with Dify / LangChain4j / JeecgBoot?

We have not tested these products item by item. The left column lists **questions worth asking when you choose**; their own documentation is the authority.

| Dimension | Other platforms: what to ask | Erupt |
|---|---|---|
| The tool's identity | Dify, JeecgBoot's AI module: does a tool reach business data as the logged-in user or with an application credential? | The current user's token |
| How many grants | Once a tool permission exists, are the existing menu and button permissions still checked? | Yes; the tool grant is only the first gate |
| Where a new tool's permission comes from | LangChain4j, Spring AI: who writes the permission inside a `@Tool` method, and what does the framework give you? | `requireMenu` / `requireAiModel`, copied from the page's route |
| Business actions | Can the AI press buttons such as approve or ship, and does it take the button's path? | `invokeEruptOperation` calls the row operation route itself |
| Per-table switch | Can you declare "this table is not for AI"? | `@Power(ai = false)` |
| Multi-tenancy | What can a tenant administrator's AI reach, and how are platform-level resources kept apart? | `@AiToolbox(platform = true)` plus the package's menus |
| Where tools live | Gathered in the AI module, or with the business modules? | With the modules; `langchain4j-core` is optional |

### Costs and limits

- **Not released yet**, see the note at the top.
- **What the page does not check, the tool does not check.** The row operation route asks for the model's menu and does not tell one operation from another. A role granted `invokeEruptOperation` can therefore trigger any row operation of the models in its menus through the AI. That matches the page, but on the page a person sees a button, while the model sees only a code.
- **The confirmation dialog is left to the model.** On the page, an operation with a `callHint` opens a confirmation. The tool returns it as a `confirm` field and its description says "ask the user before running it". That is a line of prompt, not a gate. The same goes for `ifExpr`: it is JavaScript evaluated against a row in the browser, and the tool description asks the model to check it; at the top of `eruptOperatorExec` we only see a check on `show`.
- **`platform` is per class.** Knowledge bases, skills, decisions and A2A are withheld from tenants as whole toolboxes. That keeps things simple, and it means tenants cannot use any of the four today; there is no "a tenant's own knowledge base".
- **A tenant's administrator still receives every non-platform tool**, with no role settings involved; what holds it back is the package's menus, not the tool list.
- **Two places have no menu check.** The two methods of `DecisionTools` contain no `requireMenu` and rely on `platform = true` plus the role grant; `findUsers` needs only the tool grant and returns the id and name of the tenant's enabled users, 50 at most.
- **Row operations of remote models are unavailable.** `operable` refuses the models of an erupt-cloud node outright: "not reachable from here".
- **Issue 30's numbers are out of date.** It said `EruptModelTools` has 8 `@Tool` methods; there are 10 now, and the `isSuperAdmin()` it quoted is now `isPlatformAdmin()`.

## 7. Up and running in 5 minutes

Going from an empty project to a working admin page has its own page:

**→ [Quick Start](/guide/quick-start)**

The tools in this issue come with their modules and need no new yaml. Once released, a project with erupt-ai and any of erupt-comment, erupt-revision, erupt-notice or erupt-atlas will list the matching classes in the `AiToolbox initialized` block of the startup log; the two row operation tools are in erupt-ai-claw and need `erupt.ai.claw.enabled`, see [erupt-ai-claw](/en/modules/erupt-ai-claw/). Granting tools to roles is covered in [Authorize Tools by Role](/en/modules/erupt-ai/tool-auth).

To write tools for your own module, follow the order of §4: find the action's entry on the page, see what its route asks for, call `eruptUserService.requireAiModel(eruptName)` or `requireMenu(...)` on the first line of the `@Tool` method, then call the service the page calls. See [Build Custom Tools](/en/modules/erupt-ai/tools). If the tool acts on something the whole deployment shares, put `@AiToolbox(platform = true)` on the class.

## 8. Next issue

The last issue said this one would probably continue with `LoginPolicy` and `UpmsSettingsOverride`. It did not: this week's three AI commits were fresher. That topic stays in the pool next to "batch edit", with no date attached.

The main repository also took a 15-line commit this week: `Vis.Type.SHEET` and `MenuTypeEnum.SHEET`, with the dictionary and dictionary item menus switched to it. Its comment reads "every cell is the form's own control, saved cell by cell", a table you fill in directly. [Issue 10](/en/topics/cell-edit-whole-row) argued that a cell edit does not deserve a write path of its own; whether that still holds when the whole table is cells is something we will write about once the frontend half lands.

---

:::info Join the discussion
Source for this issue, in the main repository: `erupt-annotation/.../annotation/ai/AiToolbox.java`, `erupt-upms/.../upms/service/EruptUserService.java`, `erupt-ai/erupt-ai/.../ai/service/LLMRoleService.java`, `.../ai/core/AiToolboxManager.java`, `erupt-ai/erupt-ai-claw/.../ai_claw/tool/EruptModelTools.java`, `.../ai_claw/util/ClawSandbox.java`, `erupt-plugin/erupt-notice/.../notice/tool/NoticeTools.java`, `erupt-plugin/erupt-revision/.../revision/tool/RevisionTools.java`, `erupt-plugin/erupt-comment/.../comment/tool/CommentTools.java`, `erupt-plugin/erupt-atlas/.../atlas/tool/AtlasTools.java`, and `erupt-test/.../ai/ModuleToolsTest.java`, `TenantAiAccessTest.java`.

Should a row operation with a confirmation prompt require an explicit user confirmation on the server, instead of a sentence in the tool description? Leave a post in [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::
