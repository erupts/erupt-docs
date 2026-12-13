# 开发自定义 Tool

Tool 是 AI 与业务系统交互的桥梁：任何 Spring Bean 方法都能注册为工具，AI 在对话中按意图自动调用——查数据、触发业务、执行操作，一句话即可完成。

工具的可见范围由角色控制，见 [按角色授权 Tool](/zh/modules/erupt-ai/tool-auth)。

## 注册方式

:::info
通过 `@AiToolbox` + `@Tool` 将任意 Spring Bean 方法注册为 AI 工具，AI 在对话中可自动识别意图并调用，实现与当前系统的深度交互。
:::

**1.14.1 以下版本，详见：** https://www.yuque.com/erupts/1.13.x/qsk71q5zyy3segr6_gxxnld#jA3q1

**1.14.1 及以上版本：**

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;
import xyz.erupt.annotation.ai.AiToolbox;

/**
 * 1. 添加类注解 @AiToolbox
 * 2. 需要暴漏的方法增加 @Tool 注解即可，参数可使用 @P 注解
 **/
@AiToolbox
@Component
public class TestTools {

    @Tool("快捷使用shell open命令，当用户输入网址或者文件路径时帮助用户快捷打开")
    public String call(@P("路径信息") String uri) {
        Runtime runtime = Runtime.getRuntime();
        try {
            runtime.exec("open " + uri);
            return "已打开: " + uri;
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    @Tool("当前系统硬件信息")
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

## 模块内置的 AI 工具 <Badge type="tip" text="v2.5.0+" /> {#module-tools}

2.5.0 起，以下模块把"普通增删改查做不到的事"以 `@AiToolbox` 工具的形式提供出来，引入模块并启用 erupt-ai 后即可在对话中使用：

| 模块 | 工具 | 作用 |
| --- | --- | --- |
| [erupt-ai-decision](/zh/modules/erupt-ai-decision) | `listDecisions`、`runDecision` | 列出已保存的决策，按给定状态运行某个决策 |
| [erupt-notice](/zh/modules/erupt-notice) | `listNoticeOptions`、`sendNotice` | 列出可用的通知场景与渠道，向用户发送通知 |
| [erupt-atlas](/zh/modules/erupt-atlas) | `atlasGraph`、`atlasModelDetail`、`atlasPowerAudit` | 模型图谱、单个模型的完整明细、权限对账 |
| [erupt-comment](/zh/modules/erupt-comment) | `listRecordComments`、`addRecordComment` | 读取某条记录的评论，以当前用户身份发表评论（被 @ 的用户会收到通知） |
| [erupt-revision](/zh/modules/erupt-revision) | `listRecordRevisions`、`rollbackRecordRevision`、`restoreDeletedRecord` | 查看记录的修订历史，撤销一次修改，从最后一次修订恢复已删除的记录 |
| [erupt-ai-claw](/zh/modules/erupt-ai-claw/) | `eruptOperations`、`invokeEruptOperation` | 列出模型的行操作（审批、发货等业务动作），并执行其中之一 |
| erupt-ai | `findUsers` | 按姓名查找启用的用户，供需要用户 id 的工具使用 |

- 每个工具都要求与其页面或接口相同的权限：读写某个模型的工具要求当前用户拥有该模型的菜单，且模型未通过 [`@Power(ai = false)`](/zh/annotation/power) 关闭 AI 访问
- `invokeEruptOperation` 执行的是真实业务动作：模型会先调用 `eruptOperations` 了解操作模式、行条件（`ifExpr`）与确认提示，带确认提示的操作会先征得用户同意
- 这些模块对 langchain4j 只是可选依赖（仅用到注解），不引入 erupt-ai 时照常运行

## 平台级工具箱：@AiToolbox(platform = true) <Badge type="tip" text="v2.5.0+" /> {#platform-toolbox}

多租户部署（erupt-tenant）中，租户管理员只是**本租户内**的超级管理员。作用于整个部署共享资源的工具——服务器本身、其配置、不归任何租户所有的表（知识库、技能、决策、A2A 智能体）——应标记为平台级：

```java
@AiToolbox(platform = true)
@Component
public class MyServerTools {
    // ...
}
```

- 平台级工具箱的工具**永远不会授予租户用户**（包括租户管理员），它们的系统提示词也不会出现在租户用户的对话中
- 内置的平台级工具箱：erupt-ai-claw 的 Shell / 系统 / 运行时 / 数据库 / 技能工具、erupt-ai-rag、erupt-ai-decision 与 A2A 智能体工具
- 只有平台管理员会跳过模型工具的菜单校验，租户管理员只能看到本租户套餐内的模型；erupt-ai-claw 的沙箱目录按租户隔离（`~/.erupt/.tenants/{tenant}/{account}`）

## 工具执行时的上下文 <Badge type="tip" text="v2.5.0+" /> {#tool-context}

AI 工具运行在 langchain4j 的工作线程上，线程中没有 HTTP 请求。2.5.0 起，请求到达时页头 [作用域](/zh/annotation/erupt-scope)（`erupt-scope`）的选择与界面语言会一并存入上下文，每个工具执行前恢复：声明了必选作用域的模型在 AI 工具中也能正常读写，返回的文案也跟随用户的语言。在工具中读取作用域、`I18nTranslate` 翻译的写法与普通请求中相同。
