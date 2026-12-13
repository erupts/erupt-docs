# 流程开发

erupt 流程引擎中驱动的表单即 erupt 类，流程与业务模型共用同一套注解体系，实现数据深度可控。本文介绍数据模型定义、流程回调与 API 发起流程。

## 定义数据模型

在任意 erupt 类中增加 `@EruptFlow` 注解，该类即可作为流程表单被流程设计器使用：

```java
@EruptFlow
@Erupt(name = "学生管理")
@Table(name = "demo_student")
@Entity
@Getter
public class Student extends BaseModel {

    @EruptField(
        views = @View(title = "姓名"),
        edit = @Edit(title = "姓名", notNull = true)
    )
    private String name;

    @EruptField(
        views = @View(title = "性别"),
        edit = @Edit(title = "性别",
                     boolType = @BoolType(trueText = "男", falseText = "女"))
    )
    private Boolean sex;

    @EruptField(
        views = @View(title = "出生日期"),
        edit = @Edit(title = "出生日期",
                     dateType = @DateType(pickerMode = DateType.PickerMode.HISTORY)
                    ))
    private Date birthday;

    @EruptField(
        views = @View(title = "年级（高中）"),
        edit = @Edit(title = "年级（高中）", type = EditType.CHOICE, search = @Search,
                     choiceType = @ChoiceType(vl = {
                         @VL(value = "1", label = "一年级"),
                         @VL(value = "2", label = "二年级"),
                         @VL(value = "3", label = "三年级")
                     }, type = ChoiceType.Type.RADIO, trigger = Student.class, triggerParams = {"123"})
                    ))
    private Integer grade;

}
```

<img src="/flow/model.png" width="820">

:::tip 2.5.0 起 `@EruptFlow` 可选
流程配置里可以选用任意当前用户能访问的模型作为流程表单：声明了 `@EruptFlow` 的模型列在「流程模型」分组，其余列在「其他可访问的模型」分组。声明注解的作用是把模型列入流程模型，并通过 `flowProxy` 挂上[流程回调](#流程回调-flowproxy)；拖拽设计的表单模型始终带有它。让表格增删改走审批也不再要求声明注解，见 [表格增删改审批](#表格增删改审批)。
:::

## 流程回调（FlowProxy）

当需要在节点流转时执行业务逻辑（如更新业务状态、发送通知）时，可实现流程回调。

**1、实现 `FlowProxy` 接口**，节点经过后会调用对应方法：

```java
@Component
public class FlowProxyImpl implements FlowProxy {

    @Override
    public void onNodeStart(EruptFlowInstance flowInstance, NodeRule nodeRule) {

    }

    @Override
    public void onNodeEnd(EruptFlowInstance flowInstance, NodeRule nodeRule, Flow flow) {

    }

    @Override
    public void onReject(EruptFlowInstance flowInstance, NodeRule nodeRule) {

    }

}
```

**2、绑定到 `@EruptFlow` 注解**：

```java
@EruptFlow(flowProxy = FlowProxyImpl.class)
@Erupt(name = "学生管理")
@Table(name = "demo_student")
@Entity
@Getter
public class Student extends BaseModel {
}
```

`FlowProxy` 的方法均为 default 方法，按需重写即可：

| 方法 | 触发时机 |
| --- | --- |
| onNodeStart | 节点开始时 |
| onNodeEnd | 节点结束时 |
| onReject | 流程被驳回时（含审批超时自动拒绝） |
| onFinish(flowInstance) <Badge type="tip" text="v2.5.0+" /> | 实例审批通过结束时；表格审批的变更此时已写入表 |
| onWithdraw(flowInstance) <Badge type="tip" text="v2.5.0+" /> | 发起人撤回实例时 |
| onTerminate(flowInstance, reason) <Badge type="tip" text="v2.5.0+" /> | 实例被终止时：某个节点失败，或审批已通过但表拒绝了这次变更；`reason` 为节点的错误或表的拒绝原因，可能为 null |

这些回调运行在流程的事务内，回调抛出异常会让这次流转整体回滚。

## 通过 API 发起流程

除了在界面上发起流程，也可以在代码中注入 `FlowExternalService` 调用 `launchFlow` 方法发起：

```java
public class FlowTest extends EruptDemoApplicationTests {

    @Resource
    private FlowExternalService flowExternalService;

    @Resource
    private EruptDao eruptDao;

    @Test
    void testLaunchFlow() {
        Student student = new Student();
        student.setName("张三");
        student.setSex(true);
        EruptUser eruptUser = eruptDao.lambdaQuery(EruptUser.class)
            .eq(EruptUser::getAccount, "erupt").one();
        // 参数1 流程编码，创建流程后可在编辑页面看到
        // 参数2 流程发起人，可通过查询 EruptUser 表拿到
        // 参数3 流程绑定的数据模型实例对象
        flowExternalService.launchFlow("P1te0FLS", eruptUser, student);
    }
}
```

流程编码在流程编辑页面查看：

<img src="/flow/flow-code.png" width="900">

## 表格增删改审批 <Badge type="tip" text="v2.5.0+" />

让普通表格的**新增、编辑、删除先走审批、通过后才生效**（经办 / 复核，maker-checker）。业务模型不用改一行代码，也不需要声明 `@EruptFlow`：在流程设计器的流程配置中勾选这个流程要接管的表格操作即可，绑定关系按租户各自生效。

| 流程配置项 | 字段 | 说明 |
| --- | --- | --- |
| 用于表格操作 | `EruptFlowConfig.actions` | 多选 `ADD` / `EDIT` / `DELETE`。勾选的操作只要有一个启用中的流程接管，就必须审批通过才生效；不勾选则该流程不接管表格，仅从流程面板发起 |
| 新增数据入库时机 | `EruptFlowConfig.persist` | `BEFORE`（发起即入库，默认）/ `AFTER_APPROVAL`（审批通过后入库）。对表格新增与流程面板发起同样生效；编辑和删除始终在审批通过后执行 |

各操作在审批期间的表现：

| 操作 | 提交时 | 审批通过 | 驳回 / 撤回 |
| --- | --- | --- | --- |
| 新增，`BEFORE` | 记录立即写入表，记录本身就是申请 | 记录保持 | 记录保留 |
| 新增，`AFTER_APPROVAL` | 记录只存在于流程实例中 | 写入表 | 不写入 |
| 编辑 | 原行不变，并被冻结 | 原行改为提交的值 | 原行不变 |
| 删除 | 原行不变，并被冻结 | 删除原行 | 原行保留 |

提交后表格提示「已提交审批（单号），审批通过后……才会生效」，而不是「保存成功」。其他规则：

- **选择流程与审批人**：同一操作有多个流程接管时，由提交人在弹窗中选择流程，并为流程中的「发起人自选」节点选人；只有一个可提交的流程时直接提交。操作需要审批但当前用户没有任何可提交的流程时，提交被拒绝并提示联系管理员开通提交权限
- **待审行冻结**：一行有编辑或删除正在审批时，不能再修改或删除它（`flow.change_pending_locked`），复核人看到的就是将要生效的变更
- **不能绕过**：接管中的操作只能经由表格提交走审批；导入、单元格编辑、API、自定义处理器等直接写入会被拒绝（`flow.change_requires_approval`）
- **变更落不了表**：审批已通过但表拒绝了这次变更（如校验、唯一约束失败）时，实例以 `TERMINATED` 结束而不是 `FINISH`，原因写入 `EruptFlowInstance.commitError` 并通知发起人；若流程在提交请求内就走完（例如没有需要等待的节点），提交本身直接失败并当场提示
- **停用流程**：只停止新的发起，已在途的实例照常列出、照常审批
- **可见范围**：实例除发起人与参与人外，能看到这一行数据的人也可以查看，不再只能经由审批菜单
- `EruptFlowInstance.action` 记录发起实例的表格操作（子流程为空）

表格与树视图上的配套界面（erupt-web）：

- 工具栏的「审批中」列出当前用户自己提交、尚未生效的变更（单号、操作、提交时间）
- 「审批设置」在流程设计器中打开绑定到该模型的流程，没有时可直接新建
- 有审批的行带审批标记，行的「审批记录」列出这一行的全部审批；树节点有编辑或删除待审时显示时钟图标
- 审批详情页显示实例对应的表格操作，修改与删除申请带说明，「查看变更」对比修改前后；已通过但未生效的实例显示原因

实现上，接管由 `FlowModifyGate` 完成，它是 erupt 核心扩展点 [`EruptModifyGate`](/zh/advanced/data-proxy-crud#modify-gate) 的一个实现：表格的增删改写入前依次询问所有 `EruptModifyGate` Bean，第一个返回提示信息的接管这次变更，表不被触动。

## 流程仿真 <Badge type="tip" text="v2.5.0+" />

流程设计器的菜单中新增「流程仿真」：对画布上的规则（已发布或尚未保存都可以）空跑一遍，选择发起人（留空则以当前用户发起）并填写表单值，底部抽屉在只读画布上回放这次运行，并逐步列出到达的节点与每个节点交给了谁。

![流程仿真](/flow/simulation.png)

- **不产生任何副作用**：不写入数据、不发通知、不执行回调
- **默认每位处理人都同意**；自定义节点与子流程有副作用，不实际执行，按通过处理；「发起人自选」「由节点指定」这类运行时才确定的审批人列为候选人
- **与引擎同一套判定**：分支匹配、审批人解析、跳过规则都直接调用引擎自己的代码，仿真结果与真实运行不会分叉

仿真的结论有三种：

| 状态 | 含义 |
| --- | --- |
| `FINISH` | 可以走到结束 |
| `TERMINATED` | 会在某个节点异常终止，例如审批节点解析不到任何人 |
| `PENDING` | 会卡在某个网关：没有一个分支满足条件，一直处于审批中 |

接口为 `POST /erupt-api/flow/simulate`（需要流程管理菜单权限），请求体 `{erupt, rule, data, initiator}`：`rule` 为从开始节点起的节点规则，`data` 只需填条件会读取的字段，`initiator` 为发起人用户 ID，留空即当前用户。

同时，设计器里的节点卡片会用文字说明节点做什么（交给谁、如何决定、分支需要满足什么），网关说明分支的走法：

| 网关 | 走法 |
| --- | --- |
| 排他网关 | 按顺序判断条件，只进入第一个满足的分支 |
| 包容网关 | 所有满足条件的分支同时进入，全部完成后再继续 |
| 并行网关 | 所有路径同时进入，全部完成后再继续 |

默认分支说明为「其他分支都不满足时进入」。

:::warning 修复：并行网关不再卡住
设计器画出的并行网关路径本身不带条件，而此前引擎把「没有条件」当成「不满足」，流程到达并行网关时一条路径也不启动，永远停在审批中。2.5.0 起没有条件的并行路径全部进入。
:::

## 审批超时 <Badge type="tip" text="v2.5.0+" />

审批节点开启超时后，2.5.0 修正了三处行为：

- **从到达节点开始计时**：此前从实例发起时算起，流程靠后的节点一到达就已经超时；现在从该节点的记录写入（首次到达，回退后重新到达会重新写入）开始计算 `approvalTimeoutHours`
- **一次决定所有待办**：超时后该节点所有仍待处理的任务一起被自动通过或自动拒绝（任务类型 `TIMEOUT_AUTO_PASS` / `TIMEOUT_AUTO_REJECT`），会签、或签以及加签、转交出的任务不再被漏下
- **自动拒绝即真正拒绝**：实例以 `REJECTED` 结束，调用 `FlowProxy.onReject` 并通知发起人「您的申请因『节点名』超时未审批已被自动拒绝」。此前自动拒绝会让待处理的实例被当作审批通过结束，表格审批中被扣下的变更反而被写入

## 审批中心 <Badge type="tip" text="v2.5.0+" />

审批页面重新绘制：左侧收件箱（宽度可拖拽并记忆）以标签页列出「待办 / 已办 / 抄送我 / 已创建」及各自数量，右侧为详情——顶部信息带、表单、侧栏（审批记录时间线、评论、数据变更）与操作按钮，窄屏下侧栏堆叠到下方。

![审批中心](/flow/approval-center.png)

| 能力 | 说明 |
| --- | --- |
| 关键字搜索 | 按实例编号、表单内容或发起人姓名搜索，四个视图都可用；接口为审批列表查询 `ApprovalQuery.keyword` |
| 等待时长 | 待办显示已等待多久，取自列表行的 `taskCreateTime`（任务到达处理人的时间） |
| 批量审批 | 进入批量模式勾选多条待办，以同一条意见依次同意或拒绝，结束后提示成功条数。需要签名、或需要为后续节点指定处理人的待办，以及办理节点的任务，只能单独处理 |
| 常用意见 | 同意 / 拒绝弹窗中提供最近写过的意见（最多 6 条，存于浏览器）一键复用 |
| 快捷键 | `J` / `K` 或方向键 `↓` / `↑` 在列表中移动（输入框聚焦时不生效） |
| 自动接续 | 处理完一条待办后，下一条待办自动补上 |

## 效率指标 <Badge type="tip" text="v2.5.0+" />

erupt-flow 自带两个 Cube 供 [erupt-cube](/zh/modules/pro/erupt-cube) 分析，均已限定在当前登录用户的租户内。2.5.0 起新增效率类指标：

| Cube | 新增维度 / 指标 |
| --- | --- |
| `Erupt Flow Instance`（流程实例） | 维度 `Action`（发起实例的表格操作）；指标 `Withdrawn Count`、`Terminated Count`、`Avg Duration Hours` / `Max Duration Hours`（发起到结束的平均 / 最长小时数）、`Finish Rate`（已结束实例中通过的比例）、`Reject Rate`（已结束实例中驳回的比例） |
| `Erupt Flow Approval`（审批任务） | 指标 `Transfer Count`、`Timeout Count`、`Avg Handling Hours` / `Max Handling Hours`（任务等待处理人的平均 / 最长小时数，按节点分组即流程瓶颈，按处理人分组即个人效率）、`Approval Rate`（已决任务中同意的比例）、`Timeout Rate`（已决任务中因超时决定的比例） |

时长先以秒存入列中，Cube 只对普通数值求平均，因此在任何数据库上都可用：

- `EruptFlowInstance.durationSeconds`：实例从发起到结束的秒数，无论结果如何
- `EruptFlowInstanceApprovalTask.handleSeconds`：任务从到达到被决定的秒数；抄送、撤回这类生成即完成的任务没有该值

两个字段由实体监听器在每条结束实例、决定任务的路径上自动填写。新增列之前的历史数据没有该值，不计入平均。另修复：实例 Cube 的 `Reject Count` 此前按不存在的状态 `REJECT` 统计，恒为 0，现改为 `REJECTED`。

## AI 工具 <Badge type="tip" text="v2.5.0+" />

流程表不是 erupt 模型，通用的模型类 AI 工具触达不到它们。erupt-flow 2.5.0 提供 `FlowTools`（`@AiToolbox`），配合 [erupt-ai](/zh/modules/erupt-ai/tools) 后，AI 助手可以代当前用户查看与处理审批：

| 工具 | 作用 |
| --- | --- |
| `flowMyTasks` | 列出当前用户的审批工作：`view` 为 `TODO`（待我审批）/ `DONE`（我已同意）/ `CC`（抄送我）/ `CREATED`（我发起的），可按流程 ID、实例编号过滤，分页默认 20、最大 100 |
| `flowInstanceDetail` | 按实例编号读取实例：状态、每个任务的处理人与决定、逐节点进度、受审表单 |
| `flowApprove` | 同意当前用户持有的一个审批任务，可附意见 |
| `flowReject` | 拒绝当前用户持有的一个审批任务（必须填写理由，展示给发起人），流程以驳回结束 |

- 工具调用的就是审批页面所用的接口，谁能读实例、谁能决定任务仍在原处校验；做出决定前额外要求审批菜单权限
- 表单模型以 `@Power(ai = false)` 关闭 AI 时，不向 AI 展示其表单，也不在其上做任何决定
- 返回给 AI 的是摘要，而不是完整的规则树与原始表单
- `langchain4j-core` 为可选依赖，仅用于注解；不引入 erupt-ai 时模块照常运行

## Flex 节点 <Badge type="tip" text="v2.1.0+" />

Flex 节点是流程中的**自动执行节点**：流程流转至该节点时无需人工审批，自动完成调用接口、执行脚本、操作数据、计算变量、发送通知、等待外部回调等动作，让流程具备自动化编排能力。

### 变量占位符

Flex 节点的配置项支持 `${表达式}` 占位符，表达式为 **JavaScript 表达式**，由沙箱化的 Nashorn 引擎求值（禁止访问任何 Java 类），可用的上下文对象有三个：

| 上下文 | 含义 | 示例 |
| --- | --- | --- |
| `form` | 流程表单数据 | `${form.amount}`、`${form.user.name}` |
| `vars` | 变量节点计算出的变量 | `${vars.tax}` |
| `flow` | 流程实例本身 | `${flow.no}`、`${flow.status}` |

支持算术运算、三元表达式与字符串方法，如 `${form.amount > 1000 ? '高' : '低'}`、`${form.amount * 2}`。表达式求值失败或变量不存在时替换为空字符串。

### HTTP 请求节点

调用外部 HTTP 接口。请求返回 2xx 时，响应状态码与响应体记录为节点流转数据；请求异常或非 2xx 状态则流程以异常终止。连接超时 10 秒，读取超时 30 秒。

| 配置项 | 说明 |
| --- | --- |
| 请求方式 | GET / POST / PUT / DELETE / PATCH |
| 请求地址 | 支持占位符，如 `https://api.example.com/order/${form.id}` |
| 请求头 | 每行一条，格式 `Key: Value` |
| 请求体 | 仅 POST / PUT / PATCH 显示，支持占位符，如 `{"orderId": "${form.id}"}` |

### 脚本节点

执行 JavaScript（Nashorn）脚本。脚本中可读取 `form`（表单数据）与 `flow`（流程实例），并通过 `bean('name')` 调用任意 Spring Bean，例如：

```javascript
bean('orderService').audit(form.id)
```

脚本返回值记录为节点流转数据；脚本抛出异常则流程终止。

:::warning
与 `${...}` 占位符使用的沙箱引擎不同，脚本节点的引擎**未做沙箱限制**，属于可信逻辑，仅允许具备流程定义编辑权限的用户配置。
:::

### 数据节点

对任意已注册的 Erupt 模型执行数据的新增 / 修改 / 删除，复用 Erupt 数据层能力（DataProxy、校验、权限均生效）。

| 配置项 | 说明 |
| --- | --- |
| 目标 Erupt | 选择目标 Erupt 模型 |
| 操作类型 | INSERT / UPDATE / DELETE |
| 数据（JSON） | 支持 `${form.x}` / `${flow.x}`；新增/修改填字段值（修改必须包含主键）；删除格式为 `{"ids": ["${form.id}"]}` |

### 变量节点

计算命名变量并写入流程上下文的 `vars` 命名空间，供下游节点通过 `${vars.<name>}` 引用，实现节点间传递计算数据。

配置为一个 JSON 对象，键为变量名，值为 JavaScript 表达式（可引用 `form.x` / `vars.x` / `flow.x`），按声明顺序依次求值，后面的表达式可引用前面已计算出的变量：

```json
{
  "tax": "form.amount * 0.1",
  "total": "form.amount + vars.tax"
}
```

### 通知节点

向流程发起人发送通知，依赖 erupt-notice 模块的通知渠道。

| 配置项 | 说明 |
| --- | --- |
| 通知标题 | 支持 `${form.字段}` 占位符 |
| 通知内容 | HTML，支持 `${form.字段}` 占位符 |
| 通知渠道 | 多选，来自 erupt-notice 已配置的渠道 |
| 通知场景 | 选择通知场景 |

### 等待回调节点

流程流转至该节点后**暂停**，直至外部系统主动回调后继续向下流转，适合对接异步任务（如等待第三方系统处理完成）。定时调度不会驱动处于等待状态的节点，可无限期等待外部触发。

外部系统通过以下接口恢复流程（需携带 erupt 登录令牌鉴权，请求头 `token`）：

```
POST /erupt-api/flow/callback/{no}
```

- `{no}`：流程实例的业务编号（`EruptFlowInstance.no`），且实例须处于审批中状态并停留在等待回调节点；
- 请求体（可选）：JSON 对象，会存入表单数据的 `form.<resultKey>`（配置项 **Result Key**，默认 `callback`），下游节点可通过 `${form.callback.x}` 读取回调结果。

```bash
curl -X POST "https://your-host/erupt-api/flow/callback/FL20260814001" \
  -H "token: <erupt-token>" \
  -H "Content-Type: application/json" \
  -d '{"result": "success", "score": 98}'
```

## 网关条件与多值字段 <Badge type="tip" text="v2.4.0+" />

网关分支的条件是对表单模型执行一次查询来判定的。`MULTI_CHOICE`、`TAGS`、`CHECKBOX`、`TRANSFER` 这类**多值字段**在库里分别存为 JSON 数组、拼接字符串或多对多关联，无法用 SQL 的 `in` 比较，因此它们的条件在 Java 中按集合语义判定，其余单值条件仍合并成一条 SQL 执行：

| 操作符 | 命中条件 |
| --- | --- |
| 等于（EQ） | 记录持有配置值中的**任意一个** |
| 不等于（NEQ） | 记录**不持有**任何一个配置值 |
| 为空（NULL） | 记录的该字段为空集合 |
| 不为空（NOT_NULL） | 记录的该字段至少有一个值 |

流程设计器的条件选择器会列出这些字段，可直接作为分支条件使用。

## 审批人解析校验 <Badge type="tip" text="v2.4.0+" />

审批节点配置的审批人（指定用户留空、预设审批人为空等）如果解析不到任何用户，流程会在写入任何审批任务之前直接失败，错误信息为 i18n 键 `flow.reviewer_resolves_to_nobody`（「审批人配置无法解析到用户，请检查节点的指定用户」）并附带实例 ID，不再在事务提交时抛出难以定位的异常。

## 多租户支持 <Badge type="tip" text="v2.4.0+" />

与 [erupt-tenant](/zh/modules/pro/erupt-tenant/) 配合时，erupt-flow 无需任何额外配置：

- **按租户分列**：`EruptFlowConfig`（流程定义）、`EruptFlowConfigGroup`（流程分组）、`EruptFlowInstance`（流程实例）带有 Hibernate `@TenantId` 列，平台行为 `'0'`。租户会话只能看到并发起自己租户的流程，实例列表、审批中心同样按租户隔离；子表（节点记录、审批任务、意见、表单历史）跟随实例。
- **用户引用**：流程表通过 `EruptUserVo` 引用 `e_upms_user`，租户用户与平台用户同在一张表，审批人、抄送人、组织负责人等解析都由 Hibernate 限定在实例所属租户内。
- **定时调度**：`FlowScheduler` 没有自己的会话，它用 `allTenants()` 扫描所有租户的等待节点，再对每个实例调用 `UpmsTenantSessions.runBound(instance.getTenantId(), ...)`，在该实例所属租户的会话中推进流程，审批人与通知都落在正确的租户里。

---

需要自定义节点类型或全局流程行为？请继续阅读 [自定义扩展](/zh/modules/pro/erupt-flow/custom-node)。
