# Build Custom Tools

Tools are the bridge between the AI and your business system: any Spring Bean method can be registered as a tool and invoked by intent during a conversation — querying data, triggering business logic, executing operations, all from one sentence.

Who may call which tool is decided by role, see [Authorize Tools by Role](/en/modules/erupt-ai/tool-auth).

## Registering a tool

:::info
Use `@AiToolbox` + `@Tool` to register any Spring Bean method as an AI tool. The AI recognizes intent during a conversation and calls it, reaching deep into the running system.
:::

**For versions below 1.14.1, see:** https://www.yuque.com/erupts/1.13.x/qsk71q5zyy3segr6_gxxnld#jA3q1

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;
import xyz.erupt.annotation.ai.AiToolbox;

/**
 * 1. Add the class annotation @AiToolbox
 * 2. Add the @Tool annotation to methods to expose; use @P for parameters
 **/
@AiToolbox
@Component
public class TestTools {

    @Tool("Quickly use the shell open command to help the user open a URL or file path")
    public String call(@P("Path information") String uri) {
        Runtime runtime = Runtime.getRuntime();
        try {
            runtime.exec("open " + uri);
            return "Opened: " + uri;
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    @Tool("Current system hardware information")
    public String systemInfo() {
        try {
            Process process = Runtime.getRuntime().exec("system_profiler SPHardwareDataType");
            return String.join("\n",
                    new BufferedReader(new InputStreamReader(process.getInputStream()))
                            .lines().collect(Collectors.toList()));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

}
```

<img src="/ai/tools-demo.png" width="760">

## AI Tools Shipped by Modules <Badge type="tip" text="v2.5.0+" /> {#module-tools}

Since 2.5.0 these modules expose what plain CRUD on their tables cannot do as `@AiToolbox` tools, available in chat once the module and erupt-ai are on the classpath:

| Module | Tools | What they do |
| --- | --- | --- |
| [erupt-ai-decision](/en/modules/erupt-ai-decision) | `listDecisions`, `runDecision` | List the stored decisions; run one against a given state |
| [erupt-notice](/en/modules/erupt-notice) | `listNoticeOptions`, `sendNotice` | List the notice scenes and channels available; send users a notice |
| [erupt-atlas](/en/modules/erupt-atlas) | `atlasGraph`, `atlasModelDetail`, `atlasPowerAudit` | The model atlas, one model's full detail, the permission audit |
| [erupt-comment](/en/modules/erupt-comment) | `listRecordComments`, `addRecordComment` | Read a record's comments; comment as the current user (mentioned users are notified) |
| [erupt-revision](/en/modules/erupt-revision) | `listRecordRevisions`, `rollbackRecordRevision`, `restoreDeletedRecord` | A record's revision history; undo one update; bring a deleted record back from its last revision |
| [erupt-ai-claw](/en/modules/erupt-ai-claw/) | `eruptOperations`, `invokeEruptOperation` | List a model's row operations (business actions such as approve or ship) and run one |
| erupt-ai | `findUsers` | Find enabled users by name, for the tools that take user ids |

- Every tool asks for the right its page or route asks for: a tool touching a model needs the user to hold the model's menu, and the model must not have opted out with [`@Power(ai = false)`](/en/annotation/power)
- `invokeEruptOperation` performs a real business action: the model calls `eruptOperations` first to learn the mode, the row condition (`ifExpr`) and the confirmation prompt, and asks the user before running an operation that carries one
- The modules take langchain4j only as an optional dependency (for the annotations), so they run unchanged without erupt-ai

## Platform Toolboxes: @AiToolbox(platform = true) <Badge type="tip" text="v2.5.0+" /> {#platform-toolbox}

In a multi-tenant deployment (erupt-tenant) a tenant's administrator is a super admin inside its tenant only. Mark the toolboxes that act on what the whole deployment shares — the server, its configuration, tables no tenant owns (knowledge bases, skills, decisions, A2A agents) — as platform toolboxes:

```java
@AiToolbox(platform = true)
@Component
public class MyServerTools {
    // ...
}
```

- The tools of a platform toolbox are **never granted to a tenant user**, its administrator included, and their system prompts are left out of a tenant user's chat
- Built-in platform toolboxes: erupt-ai-claw's shell / system / runtime / database / skill tools, erupt-ai-rag, erupt-ai-decision and the A2A agent tools
- Only the platform's administrator skips the menu check of the model tools, so a tenant's administrator sees the models of its package; erupt-ai-claw's sandbox is separated per tenant (`~/.erupt/.tenants/{tenant}/{account}`)

## The Context a Tool Runs In <Badge type="tip" text="v2.5.0+" /> {#tool-context}

An AI tool runs on a langchain4j worker thread that holds no HTTP request. Since 2.5.0 the header [scope](/en/annotation/erupt-scope) picks (`erupt-scope`) and the console language are stored in the context when the request arrives and restored before every tool runs: a model with a required scope reads and writes from an AI tool as it does from its page, and the texts a tool returns follow the user's language. Reading the scope or translating with `I18nTranslate` inside a tool works as in an ordinary request.
