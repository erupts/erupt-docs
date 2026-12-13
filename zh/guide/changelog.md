# 更新日志

## 2.5.0（2026-12-14） <Badge type="tip" text="Spring Boot 3.5.16" />

:::warning 升级须知
升级前请阅读 [V 2.5.0 升级指南](/zh/guide/upgrade#v-2-5-0-升级指南)：列表默认自动查询、重置密码 / 重置 MFA 改为独立的按钮权限需重新授权、行级数据权限在写入时同样校验、移除 Material 皮肤、集成与日志类菜单移出「系统管理」、erupt-cloud-node-lite 改用协议 v2 需同步升级 Server，并有[数据库变更](#数据库变更)。
:::

🦞 开源 [erupt-feedback](/zh/modules/erupt-feedback) 页面反馈模块：用户在后台任意页面点选有问题的按钮、列、字段或表单栏位并写下意见，反馈自动带上所属模型、字段、视图与记录，处理人可指派、跟进状态并回复；`erupt-spring-boot-starter-all` 已包含

🦞 新增商业模块 [erupt-iam](/zh/modules/pro/erupt-iam/) 身份与访问：密码策略、登录风控、会话上限与强制 MFA，[通行密钥 Passkeys](/zh/modules/pro/erupt-iam/#通行密钥-passkeys) 登录，LDAP / AD / 钉钉 / 企业微信 / 飞书[目录同步](/zh/modules/pro/erupt-iam/#目录同步-directory-sync)与 SCIM 2.0，按角色配置的[字段权限与数据权限](/zh/modules/pro/erupt-iam/#模型配置-model-config)（数据权限可再用[字段条件与条件表达式](/zh/modules/pro/erupt-iam/#字段条件)收窄），[模型配置](/zh/modules/pro/erupt-iam/#扩展字段)可为用户、组织、角色等内置模型及标注 `@EruptExtensible` 的业务模型在线追加字段，以及[权限查看](/zh/modules/pro/erupt-iam/#权限查看-access-inspector)与[分级管理员](/zh/modules/pro/erupt-iam/#分级管理员-delegated-admin)

🌟 [表格视图 SHEET](/zh/annotation/vis-sheet)：把模型记录当电子表格编辑，支持区域选择与批量填充、冻结表头、拖拽排序与批量设值，可见行经 [`POST /data/batch/{erupt}`](/zh/advanced/rest-api#batch-read) 一次读取；新增 SHEET 菜单类型，数据字典默认以表格视图打开

🌟 [矩阵视图 MATRIX](/zh/annotation/vis-matrix)：`@MatrixView(rowField, columnField, valueField)` 按两个字段把记录透视成网格，在行列交叉的格子里直接编辑

🌟 [保存的视图](/zh/annotation/vis#保存的视图)：表格的排序、搜索与列设置可保存为个人或共享视图，每个视图还能[自带布局](/zh/annotation/vis#视图自带布局)（分组表格 / 卡片 / 看板 / 日历 / 甘特 / 时间线 / 地图 / 表格视图），没有声明 `@Vis` 的模型也能拖看板、改日历

🌟 [字段级与行级权限扩展点](/zh/advanced/auth#field-row-power)：`FieldPowerHandler` 按场景（列表 / 详情 / 导出 / 新增 / 编辑）隐藏、脱敏、只读或必填字段，`RowPowerHandler` 为列表、统计与按 id 校验注入条件，`RolePower.Row` 可附带 `where` 条件在范围内按字段收窄；角色数据范围新增[本人及下属、所管组织、指定组织](/zh/modules/erupt-upms/org-post#按角色的数据范围)，并在[写入时同样校验](/zh/modules/erupt-upms/org-post#写入时同样校验)

🌟 [站点设置](/zh/modules/erupt-upms/site-setting)：在后台配置标题、Logo、主题色、登录页布局与公告、页脚、水印、语言、默认首页、顶部链接与默认皮肤，保存即覆盖 `app.js` 对应项；支持[维护模式](/zh/modules/erupt-upms/site-setting#维护模式)、[只读模式](/zh/modules/erupt-upms/site-setting#只读模式)与灰度 / 高对比滤镜，租户可[逐项覆盖](/zh/modules/erupt-upms/site-setting#多租户)平台设置

🌟 [`EruptModifyGate`](/zh/advanced/data-proxy-crud#modify-gate) 写入接管 SPI：增删改落表前由第一个应答的 Bean 接管变更；erupt-flow 借此实现[表格增删改走审批](/zh/modules/pro/erupt-flow/development#表格增删改审批)，新增记录可选发起时入库或审批通过后入库

🌟 erupt-flow：设计器内[流程仿真](/zh/modules/pro/erupt-flow/development#流程仿真)试跑规则；[审批中心](/zh/modules/pro/erupt-flow/development#审批中心)重做，支持关键字搜索、批量审批、等待时长与快捷键；[审批超时](/zh/modules/pro/erupt-flow/development#审批超时)从节点到达时计时；流程 Cube 新增[效率指标](/zh/modules/pro/erupt-flow/development#效率指标)，`FlowProxy` 新增 `onFinish` / `onWithdraw` / `onTerminate` 回调；待办、实例与审批记录作为 [AI 工具](/zh/modules/pro/erupt-flow/development#ai-工具)开放

🌟 erupt-cube [数据大屏](/zh/modules/pro/erupt-cube/visual-analysis#数据大屏)：仪表盘新增自由布局类型，支持图层、组件、强调色、配色与标题栏样式；新增排行、翻牌器、KPI 组与水波图[图表类型](/zh/modules/pro/erupt-cube/visual-analysis#图表类型)

🌟 [erupt-cloud 协议 v2](/zh/modules/cloud-server#protocol-v2)：节点只声明自己设置的部分，Server 补全构建、规范化并校验请求、执行节点声明的权限；[erupt-cloud-node-lite](/zh/modules/cloud-node-lite#protocol-v2) 改走 v2，所有调用均需签名；新增可选的 [`batch` 能力](/zh/modules/cloud-server#batch-read)

🌟 [一次报告所有出错字段](/zh/advanced/data-proxy-validate#field-errors)：保存被拒时 `R.errors` 按表单顺序列出每个字段的 `{field, message}`，表单逐项标红；`DataProxy#validate` 可用 `EruptFieldException.of(Product::getPrice, "...")` 指明字段

🌟 [标签页菜单 TABS](/zh/modules/erupt-upms/menu#标签页菜单-tabs)：子菜单作为页面内的标签；菜单值支持[参数](/zh/modules/erupt-upms/menu#菜单值参数)，如 `Model?vis=board`

🌟 [分级管理员](/zh/modules/erupt-upms/user#分级管理员-upmsadminscope) `UpmsAdminScope` 限定管理员可管理的用户与角色；[登录策略](/zh/modules/erupt-upms/user#登录策略-loginpolicy) `LoginPolicy` SPI 在登录、签发会话与改密时统一把关，策略拒绝不计入登录锁定

🧩 皮肤：新增 [Polaris 与 Neon](/zh/guide/ui#新增与移除的皮肤)，Neon 与 Terminal 仅提供深色；移除 Material 皮肤

🧩 顶部搜索改为[命令面板](/zh/guide/ui#命令面板)；会话过期时[原地重新登录](/zh/guide/ui#会话过期后原地重新登录)，不丢失当前页面；表格支持[三档行密度](/zh/guide/ui#行高与密度)并按模型记住；分步表单的步骤描述收进问号提示；模型页的视图、搜索、树节点与作用域[写入 URL](/zh/guide/ui#页面状态写入-url)

🧩 [`Edit.colSpan`](/zh/annotation/edit#colspan-跨列) 让字段在表单中跨 1 ~ 3 列，设计器可拖拽调整；[`@Search(fillAdd)`](/zh/annotation/search#filladd-从搜索条件填充新增) 新增时带入当前搜索条件；[`@Search(notNull)`](/zh/annotation/search#notnull-必填搜索项) 的「为空 / 不为空」视为已填写；[`@Layout(autoQuery)`](/zh/annotation/layout#autoquery-自动查询) 选择类条件变化即查询

🧩 [`EditExpr`](/zh/annotation/on-change#edit-expr) 让 OnChange 把字段换成另一种控件，[配置中心](/zh/modules/erupt-config#配置项)的值随类型切换为数字框、开关、日期、取色器、标签等；一对多子表行的选项可用 [`ChoiceType.PARENT`](/zh/field-types/choice#parent-depend) 跟随主表单字段

🧩 [TAGS 可绑定 `String[]` / `List<String>`](/zh/field-types/tags#绑定数组或列表)；[COLOR 字段可搜索](/zh/annotation/search#颜色字段搜索)；自定义数据源可重写 [`findDataByIds`](/zh/advanced/custom-datasource#find-data-by-ids) 支持批量读取

🧩 AI：新会话[自动生成标题](/zh/modules/erupt-ai/chat#auto-title)（`erupt.ai.auto-title` 可关闭）；决策、通知、Atlas、评论、记录历史模块提供 [AI 工具](/zh/modules/erupt-ai/tools#module-tools)，Claw 可执行行操作；租户用户不再获得[平台级工具](/zh/modules/erupt-ai/tools#platform-toolbox)；页头作用域与语言[带入工具执行](/zh/modules/erupt-ai/tools#tool-context)；LLM 报错的对话轮次也会保存；Moonshot 默认模型改为 kimi-k3；RAG 知识文档按页头所选知识库过滤

🧩 [Atlas](/zh/modules/erupt-atlas#open-page-access) 可直接打开模型页面并查看哪些角色能访问；表单视图提示未保存的改动与未填的必填项；子表行在表单旁并排展开；带颜色的选项显示为着色标签；周选择器使用 ISO 周

🧩 前端瘦身：移除 moment、lodash、print-js 等依赖，首屏资源由 3.81 MB 降至 3.26 MB；上传超过 Spring multipart 上限时[提示具体上限](/zh/advanced/upload#multipart-limit)；[H2 下自动为标识符加引号](/zh/guide/database#h2)，避免保留字 `value` 导致启动失败；功能权限按钮名称支持多语言

🐞 修复编辑保存时子表提交对象触发 `detached entity passed to persist`；一对多子表行每次打开顺序不同；复制行报错

🐞 修复 TIME 字段保存时 `LocalTime` 序列化失败；令牌对应的用户已不存在时返回 500 而非 401 导致页面卡死；PASSWORD 视图误遮蔽引用字段的其他列；SINGLE / MULTI 行操作未选行时仍提示执行成功；`PagingType.NONE` 一次读取的行数不足

🐞 修复 devtools 等场景重启上下文后模块与模型被重复计数；新数据库旁存在旧版标记文件时跳过初始化数据；AI 对话 Cube 在 PostgreSQL / H2 等数据库因 `user` 别名报错；多个模块 i18n 键重复导致翻译随机

🐞 修复列表含 JSON 列存储的集合字段（如 `Set<String>` 多选）时报 `is not joinable`；AI 新增 / 修改数据与执行行操作时模型传入的字段被丢成空对象；租户 CSS / JS 超过 255 字符无法保存；甘特图工具栏与时间轴固定显示中文、高德地图不随界面语言切换

### 数据库变更

::: details 展开表结构变更与 SQL（MySQL 语法，其他数据库请自行转换）
> 表结构变更由 JPA / Hibernate 在启动时自动执行，仅当项目禁用了自动 DDL（`spring.jpa.hibernate.ddl-auto=none` 或 `validate`）时才需手动执行。

本版本涉及：

- `e_flow` 新增 `actions`、`persist` 列，`e_flow_instance` 新增 `action`、`commit_error`、`duration_seconds` 列，`e_flow_instance_approval_task` 新增 `handle_seconds` 列（引入 erupt-flow 时）
- `e_cube_dashboard` 新增 `type` 列（引入 erupt-cube 时）
- `e_tenant_config` 的 `css`、`js` 列由 `VARCHAR(255)` 改为 `LONGTEXT`（引入 erupt-tenant 时）。Hibernate 不会修改已有列的类型，需手动执行

新表由 Hibernate 自动创建，无需手动执行：

- erupt-upms：`e_upms_site_setting`（站点设置）、`e_upms_table_view`（保存的视图）
- erupt-feedback：`e_feedback`、`e_feedback_target`

另外，[运行时扩展字段](/zh/modules/erupt-designer#extend-mode)会在发布时由 erupt 直接执行 `ALTER TABLE … ADD` 为模型表追加列（与 `ddl-auto` 设置无关），使用该功能时数据库账号需具备 `ALTER` 权限。

**`e_flow` / `e_flow_instance` / `e_flow_instance_approval_task` 新增字段（erupt-flow）**

```sql
ALTER TABLE e_flow                        ADD COLUMN actions          VARCHAR(2000) COMMENT '经由该流程审批的表格操作';
ALTER TABLE e_flow                        ADD COLUMN persist          VARCHAR(255)  COMMENT '新增记录入库时机 BEFORE / AFTER_APPROVAL';
ALTER TABLE e_flow_instance               ADD COLUMN action           VARCHAR(255)  COMMENT '发起实例的表格操作 ADD / EDIT / DELETE';
ALTER TABLE e_flow_instance               ADD COLUMN commit_error     VARCHAR(2000) COMMENT '审批通过后写入失败的原因';
ALTER TABLE e_flow_instance               ADD COLUMN duration_seconds BIGINT        COMMENT '发起到结束的秒数';
ALTER TABLE e_flow_instance_approval_task ADD COLUMN handle_seconds   BIGINT        COMMENT '任务等待处理的秒数';

UPDATE e_flow SET persist = 'BEFORE' WHERE persist IS NULL;
```

**`e_cube_dashboard` 新增字段（erupt-cube）**

```sql
ALTER TABLE e_cube_dashboard ADD COLUMN type VARCHAR(255) COMMENT '仪表盘类型 DASHBOARD / SCREEN';

UPDATE e_cube_dashboard SET type = 'DASHBOARD' WHERE type IS NULL;
```

**`e_tenant_config` 修改字段类型（erupt-tenant，需手动执行）**

```sql
ALTER TABLE e_tenant_config MODIFY COLUMN css LONGTEXT COMMENT '租户 CSS';
ALTER TABLE e_tenant_config MODIFY COLUMN js  LONGTEXT COMMENT '租户 JS';
```

:::

## 2.4.0（2026-11-01） <Badge type="tip" text="Spring Boot 3.5.16" />

:::warning 升级须知
升级前请阅读 [V 2.4.0 升级指南](/zh/guide/upgrade#v-2-4-0-升级指南)：导出按钮默认开启、选项值与表单限制改为服务端强制校验、`erupt.init-method-enum` 改名为 `erupt.init-modules-menu`、反向代理后需配置 `erupt.upms.trusted-proxies`、用户 / 角色 / 组织 / 岗位等表新增 `tenant_id` 列，erupt-cloud 节点需同步升级，并有[数据库变更](#数据库变更-1)。
:::

🦞 开源 [erupt-share](/zh/modules/erupt-share) 公开链接模块：登录用户为一个表单或自己持有的任意菜单页面签发链接，访问者无需账号即可填表、查看报表 / 仪表盘 / 画布；链接可设有效期、访问次数与密码，随时关闭；访问会话只拿到目标所需的最小权限，其余接口一律 403

🦞 开源 [erupt-webhook](/zh/modules/erupt-webhook) 数据事件推送模块：订阅模型的新增 / 修改 / 删除事件，变更提交后以 JSON 推送到外部 URL，HMAC-SHA256 签名、自定义请求头、三次重试与逐条推送日志，可一键重发

🦞 开源 [erupt-config](/zh/modules/erupt-config) 运行时配置模块：按 Spring Profile 分层的键值配置项，作为属性源供 `@Value` / `Environment` / `@ConfigurationProperties` 读取，保存后无需重启即生效，多实例经 Redis 广播刷新；17 种配置项类型，密钥自动脱敏

🦞 开源 [erupt-revision](/zh/modules/erupt-revision) 记录历史模块：每次新增 / 修改 / 单元格编辑 / 删除都留下字段级差异版本，记录面板可查看历史并回滚；版本表兼作回收站，删除的记录可一键恢复；`@Power(revision = false)` 可按模型关闭

🦞 开源 [erupt-file-center](/zh/modules/erupt-file-center) 文件中心模块：Finder 式分栏浏览上传目录、本地文件夹、S3 桶与 SFTP 目录，图片 / 视频 / 音频 / PDF / 文本在线预览；上传、建目录、重命名、删除由独立的「写入」按钮授权

🦞 开源 [erupt-ai-dev](/zh/modules/erupt-ai-dev) AI 软件交付模块：项目挂多个 Git 仓库，需求池里的需求经评审后交给服务器上安装的编码 CLI（Claude Code、Codex、OpenCode、Kimi Code、Cursor CLI、Qwen Code 或任意 CLI）在独立工作区自动开发，进度与 QA 结论经 MCP 回传，人工验收后 rebase 推送；配套新增 erupt-git 支持模块

🦞 开源 [erupt-cloud-node-lite](/zh/modules/cloud-node-lite) 无 Spring 的轻量节点：用 erupt 注解在纯 Java / Kotlin、Solon、Quarkus、Micronaut、Vert.x、Ktor 或任意 Servlet 容器中声明模型，由 erupt 服务端渲染界面与鉴权

🦞 开源 [erupt-sdk](/zh/modules/erupt-sdk/) 多语言节点 SDK：[Python](/zh/modules/erupt-sdk/python)、[Go](/zh/modules/erupt-sdk/go)、[TypeScript](/zh/modules/erupt-sdk/typescript)、[PHP](/zh/modules/erupt-sdk/php)、[.NET](/zh/modules/erupt-sdk/dotnet)、[Rust](/zh/modules/erupt-sdk/rust)、[Ruby](/zh/modules/erupt-sdk/ruby)、[Swift](/zh/modules/erupt-sdk/swift) 写的服务都能作为 erupt-cloud 节点，把自己的模型变成管理页面；各语言零依赖或仅标准库，基于同一份[节点协议](https://github.com/erupts/erupt/blob/develop/erupt-cloud/PROTOCOL.md)与注解 JSON Schema 生成，并通过同一套一致性测试

🦞 开源 [erupt-k8s-dashboard](https://github.com/erupt-io/erupt-k8s-dashboard) 开箱即用的 Kubernetes 管理台：引入依赖即得 Pod / Deployment / StatefulSet / DaemonSet / Service / ConfigMap / Event / Namespace / Node 管理，日志、Web 终端、扩缩容、重启与 YAML 编辑，按集群 + 命名空间切换工作区（见 [erupt-data-k8s](/zh/modules/erupt-k8s)）

🌟 [SAML 2.0 单点登录](/zh/modules/erupt-sso#saml-2-0-单点登录)：erupt-sso 在 OAuth2 之外支持 SAML（SAML / ADFS / Microsoft Entra ID 预设），SP 元数据可导出给 IdP，仅用 JDK XML-DSig 校验不引入新依赖；租户也可配置[自己的认证源](/zh/modules/erupt-sso#租户专属认证源)

🌟 [@EruptScope 全局上下文](/zh/annotation/erupt-scope)：在页头选一次「集群 / 项目 / 公司」，声明了该作用域的所有模型自动按它过滤、新增时自动带入；选择值每次请求都对照用户可见的选项校验，改请求头也越不过权限

🌟 [多租户共用 upms 表](/zh/modules/erupt-upms/#多租户与-tenantid)：用户 / 角色 / 组织 / 岗位以及登录日志、操作日志、评论、历史版本表增加 Hibernate `@TenantId` 列，租户用户与平台共用一套表、互不可见，账号与编码按租户唯一；erupt-tenant 不再维护独立的租户用户表，erupt-flow 的流程定义与实例按租户隔离

🌟 @Vis 新增三种视图：[时间线 TIMELINE](/zh/annotation/vis-timeline)、[地图 MAP](/zh/annotation/vis-map)（高德 / 百度 / 腾讯 / 天地图 / Google / OSM，按厂商自动转换坐标系）、[指标图表 CUBE](/zh/annotation/vis-cube)（把 erupt-cube 探索的图表网格嵌进模型页面，列表搜索条件即图表筛选）

🌟 [看板](/zh/annotation/vis-board)新增泳道 `swimlaneField`、列合计 `sumField` 与 WIP 上限；[日历](/zh/annotation/vis-calendar)新增 `mode` 初始视图（月 / 周 / 年）与拖拽改期；[甘特图](/zh/annotation/vis-gantt)新增任务依赖 `dependencyField` 与里程碑 `milestoneField`；[表格分组](/zh/annotation/vis) `@TableView(groupField)` 按字段折叠分组并显示小计

🌟 [列统计](/zh/annotation/view#statistic-列统计) `@View(statistic = SUM | AVG | COUNT | ...)`：对列表查询命中的全部行而非当前页做聚合，JPA / JDBC / Mongo 原生执行，计算列回退内存统计

🌟 [批量编辑](/zh/annotation/power#batchedit-批量编辑)：表格工具栏新增「批量编辑」，选中多行后一次设置某个字段，每一行都走完整的单元格编辑管线，任一行被拒绝则整批回滚；`@Power(batchEdit = false)` 可关闭

🌟 [多格式导出](/zh/advanced/data-proxy-excel#多格式导出)：导出按钮可选 Excel / CSV / JSON / JSON Lines / Markdown，实现 `TableCodec` 即可增加格式；Excel 导出结果可原样导入回去

🌟 [按 Java 类型推断组件](/zh/field-types/auto#按-java-类型推断)：`@Erupt` 类型字段自动成引用表 / 引用树，`Collection<@Erupt>` 成子表，`Collection<Enum>` 成多选，`Map` 成键值对，[枚举字段自动成下拉](/zh/field-types/choice#枚举字段即下拉框)且选项取自枚举常量；[`DateType.Type.AUTO`](/zh/field-types/date#按-java-类型推断日期子类型) 按 `LocalDate` / `LocalDateTime` / `LocalTime` 推断日期类型

🌟 [服务端强制校验声明的限制](/zh/advanced/data-proxy-validate#服务端强制校验声明的限制)：INPUT 长度、NUMBER / SLIDER 区间、RATE 范围、TAGS 数量与可选值、DATE 的 FUTURE / HISTORY 与区间、子表每一行的规则都在服务端执行，直接调接口也绕不过；[`erupt.choice-validate`](/zh/field-types/choice#服务端选项校验) 默认开启，CHOICE / MULTI_CHOICE 的值必须在用户可见的选项之内

🌟 [模块中心](/zh/modules/erupt-upms/menu#模块中心)：系统管理下按分组列出已安装模块及其文档，可一键关闭某个模块的菜单；侧栏按模块分组显示小标题，根菜单按用途重新排序；[模块菜单按指纹自动对账](/zh/modules/erupt-upms/menu#模块菜单的自动维护)，模块升级后新菜单与按钮自动补齐、管理员的改动保留，不再依赖 `.erupt/*.loaded` 标记文件

🌟 [erupt-cloud 服务端代节点完成](/zh/modules/cloud-server#服务端代节点完成的工作)权限校验、载荷校验、HMAC 请求签名、引用解析、Excel、上传、静态选项、单元格 / 批量编辑、拖拽排序与看板 / 日历 / 甘特写回，节点协议缩减到九个端点；注册 `invoke` 能力的节点把 fetch 选项、onchange、按钮与行操作统一走 `/erupt-api/invoke`

🌟 [Material 与 Terminal 皮肤](/zh/guide/ui#外观)：Material 3 / Google Workspace 风格与磷光终端风格各一套，锁屏页也可切换明暗、皮肤与主题色

🌟 [内置打印](/zh/modules/erupt-print)：打印前可设置标签位置、列数、边框、字号、标题、纸张与页边距；一对多 / 多对多 / 多表单字段以表格打印，经隐藏 iframe 打印使页面按纸张重排

🌟 [erupt-cube 支持 YAML / JSON 定义 Cube](/zh/modules/pro/erupt-cube/semantic-model#用-yaml-json-文件定义-cube)：`cube/**/*.yml|json` 一文件一 Cube，与注解 Cube 可互相 join，发布 [JSON Schema](https://docs.erupt.xyz/schema/erupt-cube.schema.json) 供 IDE 补全

🌟 [erupt-tenant 订阅生命周期](/zh/modules/pro/erupt-tenant/subscription)：套餐可设试用天数，到期状态（生效 / 宽限 / 过期）按到期日实时推导，过期或锁定的租户会话下一次请求即下线；`TenantSubscriptionService#extend` 供自有支付接入续期；租户登录页可用租户自己的 SSO 认证源

🌟 [erupt-data-http 适配器钩子](/zh/modules/erupt-http#适配器钩子-erupthttpadapter)：`EruptHttpAdapter` 覆盖 url / 请求 / 响应各阶段，请求模板支持 `${}` 属性与 `#{}` SpEL（可取当前用户与 Bean），内置三种分页方式与响应信封解包

🌟 [OpenAPI 3.1 规范](/zh/advanced/rest-api#openapi-规范)：仓库内提供由控制器 Javadoc 生成的 `openapi/erupt.json`，覆盖 core / upms / tpl / excel 全部接口

🌟 首页新增[账号安全](/zh/guide/config-home)磁贴（密码修改天数、MFA 状态）与 AI 提问框；MCP 端点支持[模块级授权](/zh/modules/erupt-ai/mcp-server#模块级授权-mcpauthenticator) `McpAuthenticator`，工具输入 Schema 改用 langchain4j 的类型化定义，代用户调用在该用户的租户与权限下执行

🧩 [`@Power(export)` 默认开启](/zh/annotation/power#export-导出默认开启)，与增删改查一致由角色的菜单按钮决定；`@View(export = false)` 保留列不导出；`importable` 仍需显式开启

🧩 [`@ReferenceTreeType(leafOnly = true)`](/zh/field-types/reference-tree#只选叶子节点-leafonly) 只允许选择叶子节点，感谢 [chenxiaolong8023](https://github.com/chenxiaolong8023) 贡献的代码

🧩 [卡片视图支持瀑布流布局](/zh/annotation/vis-card#瀑布流布局)：`@CardView(layout = CardView.Layout.MASONRY)` 保留封面原始比例，按列错落排布

🧩 `EditType.MAP` 字段可用类型化的 [`Location`](/zh/field-types/map#location-类型) 值对象（经纬度、名称、地址、坐标系），String 字段可无迁移切换

🌟 [地图支持多厂商](/zh/field-types/map#多厂商地图)：`EditType.MAP` 字段与地图视图共用 `eruptSiteConfig.map` 配置，可选高德、百度、腾讯、天地图、Google、OpenStreetMap（无需 key），前端按 `Location.crs` 自动换算坐标系，换厂商无需迁移数据

🧩 [支持 `spring.jpa.open-in-view: false`](/zh/modules/erupt-jpa#finddatabyid-预加载集合字段)：`findDataById` 在查询内部初始化集合字段，详情、打印、模板、记录历史不再依赖 open-in-view 保持 EntityManager 打开；`@EruptDataSource` 多数据源模型同样适用

🧩 erupt-data-s3：`S3ObjectModel` 类型化基类，`@EruptS3` 留空的属性回退到 `erupt.s3.*`；自定义 endpoint 时按需计算校验和以兼容 MinIO / OSS 等 S3 兼容存储

🧩 [`X-Forwarded-For` 仅在来自可信代理时采信](/zh/guide/configuration)（`erupt.upms.trusted-proxies`，默认回环与内网段），登录锁定与 IP 白名单不再能被伪造的请求头绕过

🧩 性能：DataProxy 调用链按模型缓存、`@Match` SpEL 缓存、LambdaQuery 参数占位符固定以命中 Hibernate 查询缓存、批量校验行权限只发一条 count 语句、`EruptRole.users` 改为懒加载、各模块引用用户改用精简的 `EruptUserVo`

🧩 构建支持 JDK 27；依赖更新：gson 2.14、guava 33.7、commons-lang3 3.21、POI 5.5.1、AWS SDK 2.55、ShedLock 7.10、JSch 2.28.7 等；移除 Requesty 与 OrcaRouter 两个 LLM 适配器；移除 erupt-ai-decision 的 HTTP 接口（Java API 不变）

🧩 所有复制按钮在 http 部署下也可用；`theme.menuGroups` 可隐藏侧栏分组标题；erupt-start 脚手架已更新至 2.4.0 模块清单

🐞 修复应用列注释时公式字段报错的问题，感谢 [AryanGupta833](https://github.com/AryanGupta833) 贡献的代码

🐞 erupt-flow 修复：网关条件对多选 / 标签 / 多对多字段始终不命中；审批人解析为空时事务刷新报错难以排查；无表单行的实例查询 NPE；独立打开的审批详情缺少任务上下文导致催办 / 撤回不显示

### 数据库变更

::: details 展开表结构变更与 SQL（MySQL 语法，其他数据库请自行转换）
> 表结构变更由 JPA / Hibernate 在启动时自动执行，仅当项目禁用了自动 DDL（`spring.jpa.hibernate.ddl-auto=none` 或 `validate`）时才需手动执行。

本版本涉及：

- `e_upms_user`、`e_upms_role`、`e_upms_org`、`e_upms_post` 新增 `tenant_id` 列，账号 / 编码的唯一约束改为「租户 + 账号 / 编码」
- `e_upms_login_log`、`e_upms_operate_log` 新增 `tenant_id` 列
- `e_upms_sso` 新增 `tenant_id`、`idp_certificate` 列，`e_upms_sso_bind` 新增 `tenant_id` 列（引入 erupt-sso 时）
- `e_record_comment` 新增 `tenant_id` 列（引入 erupt-comment 时）
- `e_flow`、`e_flow_group`、`e_flow_instance` 新增 `tenant_id` 列（引入 erupt-flow 时）
- `e_tenant_package` 新增 `trial_days` 列（引入 erupt-tenant 时）；租户侧用户 / 角色 / 组织表不再使用，见[升级指南](/zh/guide/upgrade#v-2-4-0-升级指南)

新引入的模块建表由 Hibernate 自动完成，无需手动执行：

- erupt-upms：`e_upms_module`（模块菜单指纹与开关、默认管理员与遥测实例状态）
- erupt-share：`e_share_link`
- erupt-webhook：`e_webhook`、`e_webhook_log`
- erupt-config：`e_config_profile`、`e_config_item`
- erupt-revision：`e_record_revision`
- erupt-ai-dev：`e_ai_dev_project`、`e_ai_dev_project_repo`、`e_ai_dev_project_member`、`e_ai_dev_requirement`、`e_ai_dev_requirement_review`、`e_ai_dev_requirement_delivery`、`e_ai_dev_agent_session`、`e_ai_dev_agent_event`

**`e_upms_user` / `e_upms_role` / `e_upms_org` / `e_upms_post` 新增字段（erupt-upms）**

```sql
ALTER TABLE e_upms_user ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户，平台为 0';
ALTER TABLE e_upms_role ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户，平台为 0';
ALTER TABLE e_upms_org  ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户，平台为 0';
ALTER TABLE e_upms_post ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户，平台为 0';

ALTER TABLE e_upms_user ADD CONSTRAINT uk_upms_user_account UNIQUE (tenant_id, account);
ALTER TABLE e_upms_role ADD CONSTRAINT uk_upms_role_code    UNIQUE (tenant_id, code);
ALTER TABLE e_upms_org  ADD CONSTRAINT uk_upms_org_code     UNIQUE (tenant_id, code);
ALTER TABLE e_upms_post ADD CONSTRAINT uk_upms_post_code    UNIQUE (tenant_id, code);
```

未使用 erupt-tenant 的项目可以保留 `account` / `code` 列上原有的单列唯一索引；使用 erupt-tenant 的项目必须删除它们，否则不同租户无法使用相同账号（索引名因数据库而异，先 `SHOW INDEX FROM e_upms_user WHERE Non_unique = 0;` 查出再删除）。

**`e_upms_login_log` / `e_upms_operate_log` 新增字段（erupt-upms）**

```sql
ALTER TABLE e_upms_login_log   ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
ALTER TABLE e_upms_operate_log ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
```

**`e_upms_sso` / `e_upms_sso_bind` 新增字段（erupt-sso）**

```sql
ALTER TABLE e_upms_sso      ADD COLUMN tenant_id       VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
ALTER TABLE e_upms_sso      ADD COLUMN idp_certificate LONGTEXT    COMMENT 'SAML IdP 签名证书';
ALTER TABLE e_upms_sso_bind ADD COLUMN tenant_id       VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
ALTER TABLE e_upms_sso      ADD CONSTRAINT uk_upms_sso_code UNIQUE (tenant_id, code);
```

**`e_record_comment` 新增字段（erupt-comment）**

```sql
ALTER TABLE e_record_comment ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
```

**`e_flow` / `e_flow_group` / `e_flow_instance` 新增字段（erupt-flow）**

```sql
ALTER TABLE e_flow          ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
ALTER TABLE e_flow_group    ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
ALTER TABLE e_flow_instance ADD COLUMN tenant_id VARCHAR(64) NOT NULL DEFAULT '0' COMMENT '租户';
```

**`e_tenant_package` 新增字段（erupt-tenant）**

```sql
ALTER TABLE e_tenant_package ADD COLUMN trial_days INT COMMENT '试用天数';
```

:::

## 2.3.0（2026-09-24） <Badge type="tip" text="Spring Boot 3.5.16" />

:::warning 升级须知
升级前请阅读 [V 2.3.0 升级指南](/zh/guide/upgrade#v-2-3-0-升级指南)：登录锁定默认开启、改密后其他会话下线、`app.js` 中 `logoPath: null` 改为不显示 Logo，并有[数据库变更](#数据库变更-2)。
:::

🦞 开源 [erupt-sso](/zh/modules/erupt-sso) 单点登录模块：OAuth2 授权码 + PKCE，内置 Keycloak、Okta、Auth0、Entra ID、GitHub、飞书、钉钉、企业微信、微信等 17 种[供应商预设](/zh/modules/erupt-sso#供应商预设)，选好类型贴上凭据即可；认证源在后台配置、不用重启，授权码在服务端交换，token 不经 URL 传递

🦞 开源 [erupt-comment](/zh/modules/erupt-comment) 记录评论模块：任意记录可评论，支持一级回复、置顶 / 已解决、表格行评论计数，@提及经 erupt-notice 通知并深链到该记录；`@Power(comment = false)` 可按模型关闭

🦞 开源 [erupt-ai-decision](/zh/modules/erupt-ai-decision) AI 决策模块：把「是否 / 选项 / 评分」三类判断交给 System One 决策模型，返回带概率分布的类型化答案，代码按阈值分支而不是解析一句话；支持 TypeSafe Jev 与可本地部署的开源 Laya

🦞 开源 [erupt-data-dingtalk](/zh/modules/erupt-dingtalk) 钉钉多维表与 [erupt-data-airtable](/zh/modules/erupt-airtable) 数据源，与飞书、Notion 共用同一套 REST 表格基座

🌟 新增 [ICON 图标选择](/zh/field-types/icon) 编辑组件：在完整的 Font Awesome 图标库中检索选取，表格直接渲染图标

🌟 新增 [KEY_VALUE 键值对](/zh/field-types/key-value) 编辑组件：编辑 JSON 对象，可存 String 或 JSON 列上的 `Map`

🌟 新增 [TRANSFER 穿梭框](/zh/field-types/transfer) 编辑组件：以可搜索的双列表处理多对多关联，`@MultiChoiceType(type = TRANSFER)` 让多选值列表也能用穿梭框

🌟 表格支持[多级表头](/zh/annotation/view#group-多级表头)：`@View(group)` 相同的相邻列合并到同一个上级表头，列设置仍按单列操作

🌟 [表单面板](/zh/guide/ui#表单面板)：记录表单支持居中 / 侧栏 / 全屏三种模式，切换不丢未保存内容；标题栏可上一条 / 下一条翻页、查看与编辑互切、复制链接、删除、AI 助手、打印，`?id=` 深链直接打开记录

🌟 [登录页布局](/zh/guide/ui#登录页布局)：新增 cover / wide / wallpaper / poster 四种布局与自定义登录图片（`theme.loginLayout` / `theme.loginBackground`），登录页上就能切换

🌟 [Workspace 与 Classic 皮肤](/zh/guide/ui#外观)：Workspace 是 Slack / 飞书式一体化导航框架，内置 32 组明暗色预设；Classic 是 Ant Design Pro 经典深色侧栏；Brutalist 皮肤按 raft.build 重绘

🌟 [安装为桌面应用（PWA）](/zh/guide/pwa)：manifest 按站点配置实时生成，顶栏充当可拖拽的窗口标题栏，`pwa.icon` / `pwa.shortcuts` / `faviconPath` 可定制

🌟 [双因素认证（MFA）](/zh/modules/erupt-upms/user#双因素认证-mfa)：TOTP 动态口令，用户在头像菜单自助绑定，密码正确后还要再输 6 位验证码才发放会话；恢复码单次有效并哈希存储，管理员可一键重置 MFA

🌟 [登录锁定](/zh/modules/erupt-upms/user#登录锁定)：同一账号 + IP 连续密码错误 10 次锁定 10 分钟（`erupt.upms.login-lock`），错误验证码同样计数；修改密码后该账号其他会话立即下线

🌟 erupt-notice 新增[认证源推送渠道](/zh/modules/erupt-notice#认证源推送渠道)：飞书、钉钉、企业微信、Slack 四个渠道直接借用 erupt-sso 的认证源凭据向用户推送通知，用户通过该认证源登录过即可送达，无需再单独配置机器人；`EruptSsoBindService` 可供其他模块读取用户在认证源侧的标识与资料快照

🌟 [erupt-generator 重写](/zh/modules/erupt-generator#从数据库导入)：从任意已注册数据源读取表结构直接生成实体类，注释成标题、外键成引用、注释里的枚举说明成 `@Choice`，代码编辑器抽屉预览，多选打包 zip 下载

🌟 [S3AttachmentProxy](/zh/modules/erupt-s3/upload)：`erupt-data-s3` 内置附件代理，`erupt.s3.*` 配好即可把全部附件上传到 S3 / MinIO / OSS / COS / R2；附件域名改由后端下发，不用再改 app.js

🌟 [erupt-remote SFTP 文件传输](/zh/modules/erupt-remote#sftp-文件传输)：SSH 终端旁新增文件面板，浏览远程目录、拖拽上传、下载、建目录、删文件，可按主机开关，与终端共用凭据与授权

🧩 新增 [`ViewType.AVATAR`](/zh/annotation/view#展示类型-viewtype) 圆形头像展示类型，用户表的头像列已采用

🧩 [`@Tree(maxLevel)`](/zh/annotation/tree#maxlevel-限制层级) 限制树的最大层级：前端不再提供越级的「添加子节点」，服务端拒绝任何会让节点更深的保存

🧩 [`@Layout(tableTruncate = false)`](/zh/annotation/layout#tabletruncate-单元格换行) 让超长单元格换行而非省略，操作列按钮多时不再被截断

🧩 [`@BoolType(type)`](/zh/field-types/boolean#控件类型) 可指定开关或单选，默认 AUTO：必填字段渲染为开关，其余为单选；表格中的空值不再显示空标签

🧩 [`theme.customizable = false`](/zh/guide/config-frontend) 可锁定外观（主题色、顶栏色、皮肤、菜单模式）让全员界面一致，明暗与紧凑仍由用户自选

🧩 `app.js` Logo 语义明确：不写取默认、`null` / `''` 不显示；折叠侧栏无 Logo 时显示站点首字母而非 Erupt 标识；新增 `faviconPath`

🧩 报表、设计器、图谱、AI 画布的「发布到菜单」可直接选择菜单图标

🧩 [个人资料与锁屏](/zh/modules/erupt-upms/user#个人资料与锁屏)：用户可自助修改头像与姓名（`LoginProxy.beforeUpdateProfile` 可否决），头像菜单新增锁屏，凭密码解锁且不产生新会话

🧩 IP 白名单支持 IPv4 / IPv6 CIDR 网段，感谢 [chenxiaolong8023](https://github.com/chenxiaolong8023) 贡献的代码

🧩 [erupt-atlas 使用方追溯](/zh/modules/erupt-atlas#使用方追溯)：模块通过 `EruptUsageProvider` 上报模型被谁使用（流程表单与自定义节点、菜单、Cube 仪表盘、打印模板、行操作表单），图谱视图改为自适应全屏宽度

🐞 修复开启 `redis-session` 且宿主应用用 `@ComponentScan` 扫描 `xyz.erupt` 时，定时任务因找不到 ShedLock `LockProvider` 而全部失败的问题；缺少锁时任务改为跳过并记入任务日志，不会在多节点上无锁执行

🐞 修复周选择器抛 RangeError 的问题

🐞 修复 `@Power(print = false)` 仍显示打印入口的问题

🐞 修复 `@View(column)` 在 COMBINE 字段上不显示的问题（Gitee IKGOKN）

🐞 修复 `@View(template)` 中 `item.xxx` 读到的是存储值而非单元格显示文案的问题

### 数据库变更

:::info
表结构变更由 JPA / Hibernate 在启动时自动执行，仅当项目禁用了自动 DDL（`spring.jpa.hibernate.ddl-auto=none` 或 `validate`）时才需手动执行。
:::

本版本涉及：

- `e_upms_user` 新增三列（MFA）
- `e_generator_class`、`e_generator_field` 新增列（引入 erupt-generator 时）
- `e_remote_host` 新增一列（引入 erupt-remote 时）

新引入的模块建表由 Hibernate 自动完成，无需手动执行：

- erupt-sso：`e_upms_sso`、`e_upms_sso_role`、`e_upms_sso_bind`
- erupt-comment：`e_record_comment`
- erupt-ai-decision：`e_ai_decision_def`、`e_ai_decision_model`、`e_ai_decision_question`

::: details 展开 SQL（MySQL 语法，其他数据库请自行转换）

**`e_upms_user` 新增字段（erupt-upms）**

```sql
ALTER TABLE e_upms_user ADD COLUMN mfa_enabled        BIT(1)        COMMENT '是否开启双因素认证';
ALTER TABLE e_upms_user ADD COLUMN mfa_secret         VARCHAR(64)   COMMENT 'TOTP 密钥';
ALTER TABLE e_upms_user ADD COLUMN mfa_recovery_codes VARCHAR(2000) COMMENT '恢复码哈希 JSON 数组';
```

**`e_generator_class` 新增字段（erupt-generator）**

```sql
ALTER TABLE e_generator_class ADD COLUMN super_class  VARCHAR(255) COMMENT '父类';
ALTER TABLE e_generator_class ADD COLUMN package_name VARCHAR(255) COMMENT '包名';
```

**`e_generator_field` 新增字段（erupt-generator）**

```sql
ALTER TABLE e_generator_field ADD COLUMN column_name    VARCHAR(255) COMMENT '列名';
ALTER TABLE e_generator_field ADD COLUMN java_type      VARCHAR(255) COMMENT 'Java 类型';
ALTER TABLE e_generator_field ADD COLUMN length         INT          COMMENT '长度';
ALTER TABLE e_generator_field ADD COLUMN type_code      VARCHAR(255) COMMENT 'JDBC 类型编码';
ALTER TABLE e_generator_field ADD COLUMN primary_key    BIT(1)       COMMENT '是否主键';
ALTER TABLE e_generator_field ADD COLUMN auto_increment BIT(1)       COMMENT '是否自增';
```

**`e_remote_host` 新增字段（erupt-remote）**

```sql
ALTER TABLE e_remote_host ADD COLUMN file_transfer BIT(1) DEFAULT b'1' COMMENT 'SSH 主机是否允许 SFTP 文件传输';
```

:::

## 2.2.0（2026-09-15） <Badge type="tip" text="Spring Boot 3.5.16" />

:::warning 破坏性变更
升级前请阅读 [V 2.2.0 升级指南](/zh/guide/upgrade#v-2-2-0-升级指南)。

**erupt-designer 数据迁移到内嵌 SQLite**：业务数据不再存放于主库 `e_designer_data` 表，**不会自动迁移**，该文件需单独纳入备份与持久化卷。

另有数据库表结构变更，见本版本末尾的[数据库变更](#数据库变更-3)。
:::

🦞 开源 [erupt-atlas](/zh/modules/erupt-atlas) 模型图谱模块：注解里已有的关系直接画成图，含血缘追溯、依赖分层、模块耦合矩阵、影响面分析，以及循环引用 / 共享表 / 孤岛模型的结构体检

🦞 开源 [erupt-remote](/zh/modules/erupt-remote) 远程访问模块：浏览器内直连远程主机，VNC 桌面与 SSH 终端共用一条 WebSocket，凭据 AES-GCM 加密存储，VNC 认证由服务端代答，密码不下发到前端

🌟 表格新增[多维表格能力](/zh/annotation/power#celledit-单元格编辑)：双击单元格就地改一个字段，无需打开行表单。服务端按整行校验，`DataProxy`、操作日志与事件的表现同表单提交完全一致；模型级 `@Power(cellEdit)` 与字段级 `@Edit(cellEdit)` 两级开关

🌟 文本字段新增 [表单 AI 写作助手](/zh/modules/erupt-ai/writing-assistant)：以同表单其他字段为背景，生成 / 润色 / 续写 / 缩写 / 扩写字段内容，SSE 流式返回且不落库，`@Edit(prompt)` 即该字段的写作指引

🌟 [erupt-ai 支持多模态对话](/zh/modules/erupt-ai/chat#多模态对话)：回形针按钮或剪贴板粘贴即可上传图片，与文本一并发给大模型；图片随消息持久化，重建历史上下文、重新生成、编辑重发时一并带上

🌟 新增 [Liquid Glass 液态玻璃皮肤](/zh/modules/erupt-web#主题与皮肤)：侧边栏是一块带背景模糊与高光边缘的半透明玻璃面板，悬浮在环境色场之上，与默认、Brutalist 皮肤在设置抽屉中一键切换

🌟 新增[暗色主题](/zh/modules/erupt-web#主题与皮肤)：亮色 / 暗色 / 跟随系统三档，跟随系统随 OS 实时切换，图表、代码编辑器、Markdown 预览同步适配；紧凑模式可与之自由组合

🌟 [TPL 字段](/zh/field-types/tpl#与表单通信)与表单双向通信：模板可读取同表单全部字段值，也能回写 formData 与 editExpr，自定义编辑器不再是信息孤岛

🧩 [主题色与顶栏色](/zh/modules/erupt-web#主题与皮肤)支持取色器自定义并记住选择，默认主题色调整为 `rgb(22, 119, 255)`

🧩 [菜单布局](/zh/modules/erupt-web#主题与皮肤)新增单列 / 分栏 / 双列三种模式，双列为一级图标栏 + 所选分类子菜单；侧边栏折叠时可在图标下方显示菜单名

🧩 亮色主题下可单独启用[深色侧边栏](/zh/modules/erupt-web#主题与皮肤)

🧩 [登录页](/zh/modules/erupt-web#主题与皮肤)新增皮肤下拉与主题色取色器，登录前就能把界面调成想要的样子

🧩 多标签页增强：行操作或链接打开的非菜单页面（远程主机、AI 画布、Cube 仪表盘、表单设计器）按其数据命名标签，返回时自动关闭

🧩 菜单树默认只展开一级，菜单较多时不再一次铺满屏幕

🧩 图标库升级至 Font Awesome 7，可用图标由 675 个增加到 1992 个，FA4 旧类名继续可用

🧩 微前端容器改用 iframe 沙箱，Vite / ESM 构建的子应用可正常加载，多个微前端菜单可同时打开

🧩 菜单新增[微前端链接类型](/zh/modules/erupt-upms/menu)：目标站点拒绝被 iframe 嵌入时，改在微前端容器中打开

🧩 甘特图与 Markdown 编辑器按需加载，页面真正用到时才拉取依赖

🧩 [TEXTAREA](/zh/field-types/textarea#配置项) 新增配置项：最大长度、可见行数区间，以及 `@` / `#` 提及（静态候选项 + `TagsFetchHandler` 动态候选项，服务端按需下发）

🧩 [AUTO_COMPLETE](/zh/field-types/auto-complete#静态候选项) 支持 `values` 静态候选项，`handler` 不再必填

🧩 [NUMBER](/zh/field-types/number) 数值输入框不再响应鼠标滚轮，滚动页面时不会误改数值

🧩 树视图标签支持 [@EruptI18n](/zh/advanced/i18n) 多语言翻译，菜单管理等树形页面不再固定显示中文

🧩 [erupt-designer](/zh/modules/erupt-designer#数据存储) 数据改存内嵌 SQLite：每个已发布设计对应一张真实表，过滤 / 排序 / 分页全部下推为 SQL，不再受宿主数据库类型影响

🧩 [erupt-ai-canvas](/zh/modules/erupt-ai-canvas) 增强：一个画布可绑定多个数据模型并分别配置增 / 改 / 删权限，生成改为异步轮询，新增页面校验与发布版本

🧩 AI 对话输入栏新增[模型选择器](/zh/modules/erupt-ai/chat#模型选择器)，存在多个已启用模型时可随时切换，`?llm=` 锁定模型时自动隐藏

🧩 AI 回复语言跟随控制台当前语言，不再无论用什么语言提问都倾向中文作答

🧩 新增 [`erupt.ai.request-timeout`](/zh/modules/erupt-ai/) 配置，LLM 请求读超时默认放宽到 15 分钟（langchain4j 默认 60 秒，长文本非流式生成会被截断）

🧩 [erupt-print](/zh/modules/erupt-print) 打印模板内容改用 CKEditor 编辑，与前端打印模板编辑器的存储格式（Velocity 占位符 + 组件标记）保持一致

🧩 新增[匿名遥测](/zh/guide/telemetry)，仅上报版本、模块等匿名信息，可随时关闭

🧩 用户与角色列表不再按创建人过滤，可见性统一由菜单与角色权限决定，**升级后请复核这两个菜单的授权范围**，详见[升级指南](/zh/guide/upgrade#v-2-2-0-升级指南)

🧩 WebSocket 推送改为按连接异步队列，业务线程不再被慢客户端阻塞

🧩 ip2region 改为按需加载 xdb 文件，不再随包分发内置库

🐞 修复 erupt-api 返回 Map / Collection 时绕过 Gson 安全序列化，导致 64 位 ID 在浏览器端精度丢失的问题

🐞 修复开启 `redis-session` 后定时任务崩溃的问题，改为从 Spring 容器获取 LockProvider，感谢 [chenxiaolong8023](https://github.com/chenxiaolong8023) 贡献的代码

🐞 修复子表临时主键不稳定导致行数据错乱的问题

🐞 修复拖拽排序时占位行与测量行也带出拖拽手柄的问题

🐞 修复设计器复制字段时沿用原字段 id 的问题

### 数据库变更

:::info
表结构变更由 JPA / Hibernate 在启动时自动执行，仅当项目禁用了自动 DDL（`spring.jpa.hibernate.ddl-auto=none` 或 `validate`）时才需手动执行。
:::

本版本涉及：新增 `e_ai_canvas_model` 表；`e_ai_canvas` 迁移后删除两列；`e_ai_chat_message` 新增一列；`e_designer_data` 不再使用。引入 [erupt-remote](/zh/modules/erupt-remote) 时会新建 `e_remote_host` 表，由 Hibernate 自动创建。

::: details 展开 SQL（MySQL 语法，其他数据库请自行转换）

**`e_ai_canvas_model` 新增表（erupt-ai-canvas）**

```sql
CREATE TABLE e_ai_canvas_model
(
    id           BIGINT NOT NULL AUTO_INCREMENT,
    canvas_id    BIGINT,
    data_type    VARCHAR(255),
    model        VARCHAR(255),
    purpose      VARCHAR(255),
    allow_add    BIT(1),
    allow_edit   BIT(1),
    allow_delete BIT(1),
    PRIMARY KEY (id)
);
ALTER TABLE e_ai_canvas_model ADD CONSTRAINT fk_ai_canvas_model_canvas FOREIGN KEY (canvas_id) REFERENCES e_ai_canvas (id);
```

**`e_ai_canvas` 字段调整（erupt-ai-canvas）**

数据模型绑定移入 `e_ai_canvas_model`，原单模型字段不再使用。**先迁移数据，再删除旧列**：

```sql
INSERT INTO e_ai_canvas_model (canvas_id, data_type, model, allow_add, allow_edit, allow_delete)
SELECT id, data_type, target_model, 0, 0, 0 FROM e_ai_canvas WHERE target_model IS NOT NULL;

ALTER TABLE e_ai_canvas DROP COLUMN data_type;
ALTER TABLE e_ai_canvas DROP COLUMN target_model;
```

**`e_ai_chat_message` 新增字段（erupt-ai）**

```sql
ALTER TABLE e_ai_chat_message ADD COLUMN images LONGTEXT COMMENT '用户消息携带的图片附件路径 JSON 数组';
```

**`e_designer_data` 不再使用（erupt-designer）**

设计器业务数据改存内嵌 SQLite（默认 `data/designer.db`），该表不再被读写，**Hibernate 也不会再自动删除它**。数据不会自动迁移，请确认已无需要保留的数据（或已导出）后再手动删除：

```sql
-- 删除前务必确认数据已迁移或不再需要，该操作不可逆
DROP TABLE e_designer_data;
```

设计配置表 `e_designer` 仍在使用，请勿删除。

:::

## 2.1.1（2026-08-30） <Badge type="tip" text="Spring Boot 3.5.16" />

🌟 新增 [MULTI_FORM 多表单块](/zh/field-types/multi-form)编辑类型，一对多子表以内联表单块方式直接编辑，适合子表字段较多的录入场景

🌟 [@Layout](/zh/annotation/layout) 新增 [formSteps 分步表单](/zh/annotation/form-steps)向导模式，以 DIVIDE 分割线为分步边界，长表单分步填写

🌟 [erupt-cube](/zh/modules/pro/erupt-cube/visual-analysis#地图报表) 新增地图报表类型：基于 ECharts 的区域分布图，GeoJSON 地图注册表统一管理，点击区域可下钻联动过滤

🧩 [@Search](/zh/annotation/search) 新增 `lockOperator` 锁定操作符配置，服务端强制查询操作符，防止构造请求绕过前端查询限制

🧩 选择与引用字段搜索支持 [IN / NOT_IN 多选查询](/zh/annotation/search#多选搜索-in--not-in)，一次命中多个选项

🧩 [DATE](/zh/field-types/date) 日期选择新增季度（QUARTER）模式与 `min` / `max` 可选日期区间

🧩 [NUMBER](/zh/field-types/number) 数值输入增强：小数精度、步进值、前后缀单位、千分位分隔符

🧩 [COLOR](/zh/field-types/color) 颜色选择新增配置项：透明度通道、预设色板、色值文本显示

🧩 [erupt-job](/zh/modules/erupt-job#集群去重执行) 定时任务支持多实例集群去重，开启 `redis-session` 后同一任务全集群仅单节点执行

🧩 安全增强：嵌套子模型（TAB、COMBINE、引用字段等）请求按其父级菜单权限进行鉴权校验

🧩 FORM 类型菜单自动生成新增/修改按钮权限，无需手动配置

🧩 侧边栏菜单新增工具栏：刷新、重置、全部展开、分栏模式

🧩 树形视图支持复选框批量删除

🧩 表格列宽按实际文本测量计算更精准，页头面包屑过长时省略显示，多标签栏在移动端自动隐藏

🧩 新增 OrcaRouter 大模型服务商，感谢 [XiaoHuo888-hue](https://github.com/XiaoHuo888-hue) 贡献的代码

🐞 修复 RAG 知识库远程附件无法摄取、嵌入模型配置变更后客户端未刷新的问题

🐞 修复 TIME 时间搜索过滤器无法输入的问题

🐞 修复 Markdown 字段异步加载数据后不显示内容的问题，感谢 [chenxiaolong8023](https://github.com/chenxiaolong8023) 贡献的代码

🐞 修复 erupt-cube 语义模型 left join 关联查询的问题

🐞 修复固定多标签模式下标签栏遮挡页面内容的问题

## 2.1.0（2026-08-23） <Badge type="tip" text="Spring Boot 3.5.16" />

> 🦞 新模块开源 ×15 &emsp; 🔌 数据连接层 13+ 数据源 &emsp; 🤖 AI 能力全面升级

🦞 开源 [Erupt Report 报表图表](/zh/modules/erupt-report/)模块（原商业版 erupt-bi），纯 SQL 定义报表与图表，零前端代码完成多维数据分析

🦞 开源 [erupt-ai-canvas](/zh/modules/erupt-ai-canvas) 模块：一句话生成一个页面，SSE 流式生成、版本回退、元素拾取修改、多设备预览、一键发布到菜单，数据实时来自 Erupt 后端

🦞 开源 erupt-ai-rag 模块：[知识库与向量检索（RAG）](/zh/modules/erupt-ai-rag)，可插拔嵌入模型与向量存储（pgvector、Redis 等），支持 Agentic RAG

🦞 开源 erupt-ai-staff 模块：[AI 数字员工](/zh/modules/erupt-ai-staff)，绑定系统账户上岗、继承 UPMS 权限、Cron 排班执行任务，工作报告自动推送到钉钉、企业微信、飞书或 Slack

🦞 开源 erupt-data 数据连接层：数据在哪，后台就在哪——统一数据源接口，同一套注解模型即可对任意数据完成增删改查、分页与检索，本次新增 11 个数据源模块：

| 模块 | 说明 |
|---|---|
| [erupt-data-jdbc](/zh/modules/erupt-jdbc) | 纯 JDBC 单表数据源，无需 JPA 实体映射，支持 ClickHouse、Doris、TDengine、达梦等仅有 JDBC 驱动的数据库 |
| [erupt-data-http](/zh/modules/erupt-http) | REST 接口即数据源，将任意 HTTP 服务映射为可管理的后台表格 |
| [erupt-data-es](/zh/modules/erupt-es) | Elasticsearch 数据源，索引数据的管理与全文检索 |
| [erupt-data-redis](/zh/modules/erupt-redis) | Redis 键值数据的可视化管理 |
| [erupt-data-memory](/zh/modules/erupt-memory) | 内存数据源，无需数据库即可管理数据 |
| [erupt-data-file](/zh/modules/erupt-file) | 文件即数据表，支持 CSV、JSONL、TSV、INI 等格式 |
| [erupt-data-k8s](/zh/modules/erupt-k8s) | Kubernetes 集群资源的可视化管理 |
| [erupt-data-ldap](/zh/modules/erupt-ldap) | LDAP 目录服务数据源 |
| [erupt-data-feishu](/zh/modules/erupt-feishu) | 飞书多维表格数据源 |
| [erupt-data-notion](/zh/modules/erupt-notion) | Notion 数据源 |
| [erupt-data-s3](/zh/modules/erupt-s3/) | S3 对象存储数据源 |

🌟 [erupt-cube](/zh/modules/pro/erupt-cube/sql) 新增 SQL Port：PostgreSQL 兼容协议端口（基于 Calcite 查询下推），任意 BI 工具可像连接 PostgreSQL 一样直连语义层

🌟 [erupt-ai-claw](/zh/modules/erupt-ai-claw/) 增强：沙箱化文件与 Shell 工具、Agent Skills 技能库与技能沉淀、Erupt 模型增删改查工具箱、JVM 与 Spring 运行时诊断工具

🌟 [erupt-cloud](/zh/modules/erupt-cloud) 增强：节点生命周期管理、资源上报、路由容灾与优雅停机，并支持挂载 erupt-flow、erupt-ai-claw、erupt-monitor 等模块

🌟 [erupt-flow](/zh/modules/pro/erupt-flow/development#flex-节点) 新增 Flex 自动化节点：HTTP 请求、脚本、数据、变量（JS 表达式解析）、通知、等待回调，流程无需人工介入即可执行自动化动作

🌟 新增 erupt-docker all-in-one 镜像，一条命令拉起完整 Erupt 运行环境

🌟 AI 聊天支持中途停止生成，已生成内容保留并标记中断状态

🧩 [erupt-monitor](/zh/modules/erupt-monitor#erupt-类注册表) 新增 Erupt 类注册表页面，运行时模型一览，并支持一键发布到菜单

🧩 [@Power](/zh/annotation/power) 新增 `ai` 开关，按实体控制 AI 能力的可用范围

🧩 管理后台视觉升级：新增 Brutalist 主题一键切换，登录页与品牌 Logo 全新设计

🧩 表格列跟随 [@Vis](/zh/annotation/vis) 字段可见性动态过滤

🐞 修复 `pwd-transfer-encrypt = false` 时修改密码接口报错的问题

🐞 修复操作日志脱敏失败导致日志记录异常的问题

:::warning 破坏性变更
- `erupt-jpa` 更名为 `erupt-data-jpa`，`erupt-mongodb` 更名为 `erupt-data-mongodb`（统一归入 erupt-data 数据连接层），请同步修改 Maven 依赖的 artifactId
- `erupt-tpl-ui` 中的 AMIS 集成模块已移除，如有使用请迁移至其他模板引擎集成方式
:::

## 2.0.4（2026-07-19） <Badge type="tip" text="Spring Boot 3.5.16" />

🌟 新增 [`BUTTON` 编辑类型](/zh/field-types/button)，表单内按钮点击后携带全部表单数据调用后端处理器，支持回填表单值与动态调整字段配置

🌟 新增 [`@DragSort` 行拖拽排序](/zh/annotation/drag-sort)，表格支持直接拖拽行调整顺序，结果自动持久化到排序字段

🌟 新增 [`PROGRESS` 视图类型](/zh/annotation/view#展示类型viewtype)，数值列以进度条形式展示，SLIDER 编辑类型自动取其最大值

🌟 新增 [`PASSWORD` 视图类型](/zh/annotation/view#展示类型viewtype)，敏感字段以掩码展示，实际值不再下发到客户端

🧩 [`PASSWORD` 编辑组件](/zh/field-types/password#编辑回显掩码)安全增强：编辑回显仅返回掩码占位符，占位符未修改时保留原密码

🌟 [卡片视图](/zh/annotation/vis-card)支持选中卡片，选中状态与操作按钮联动

🧩 AI 模型、MCP Server、智能体、定时任务等内置表单新增测试/校验按钮，连接与配置正确性一键验证

🧩 [erupt-ai](/zh/modules/erupt-ai/) 支持嵌入式聊天模式，LLM 的 apiKey 改用密码视图掩码展示

🧩 日期解析更宽容，兼容更多日期/时间输入格式

🐞 修复操作日志中密码字段未脱敏的问题

🐞 修复菜单状态枚举「隐藏」与「禁用」标签互换的问题

🐞 修复 AI 聊天抽屉在 Angular Zone 外打开导致的异常

## 2.0.3（2026-07-04） <Badge type="tip" text="Spring Boot 3.5.16" />

🌟 新增 [`erupt-spring-boot-starter` 与 `erupt-spring-boot-starter-all`](/zh/guide/quick-start) 启动器，一个依赖即可集成 Erupt 核心能力或全部功能模块

🌟 新增 [`CALLOUT` 编辑类型](/zh/field-types/callout)，在表单中展示静态引导内容，支持 HTML 与卡片、信息、警告等多种样式，字段不采集不入库

🌟 [`@Search`](/zh/annotation/search) 新增 `operator` 属性，可为搜索字段指定默认查询操作符，`AUTO` 按组件类型自动解析

🌟 [erupt-print](/zh/modules/erupt-print) 打印模板支持块级模板变量，编辑器新增变量插件与打印变量自动生成，打印预览增加加载反馈

🧩 操作日志增强：新增 [`record-operate-log-max-body-size`](/zh/guide/configuration) 配置限制记录的请求体大小，并完善请求上下文清理逻辑

🧩 管理后台首页视觉重构：动画蓝图背景、可折叠侧边栏、终端标签页样式优化

🐞 修复验证码接口图片高度参数未限制，可能被恶意利用生成超大图片的问题

🐞 修复 erupt-designer 表单 `view` 字段反序列化遇到空值时报错的问题

## 2.0.1（2026-06-29） <Badge type="tip" text="Spring Boot 3.5.15" />

> 🚀 新模块开源 ×2 &emsp; 🌟 新功能 ×21 &emsp; 🎨 前端重构 50+ 项

:::warning
2.0.0 包含多项破坏性变更，升级前请务必阅读 [1.14.x → 2.0.0 升级指南](/zh/guide/upgrade)
:::

🚀 开源 [erupt-designer](/zh/modules/erupt-designer) 模块，可在运行时可视化设计 Erupt 实体模型，并支持动态注册与一键发布到菜单

🚀 开源 [erupt-print](/zh/modules/erupt-print) 模块，支持为 Erupt 实体定义模板、配置变量并一键打印

🌟 [erupt-monitor](/zh/modules/erupt-monitor) **完全重写**：全新诊断监控体系，覆盖 JVM、HikariCP 连接池、HTTP 统计、Redis 健康指标

🌟 [erupt-ai](/zh/modules/erupt-ai/prompt#llmrequest-请求级扩展)：LLM 请求支持 `agentPrompt` 与 `contextPrompt`，可按调用场景注入上下文感知提示词

🌟 [@Vis](/zh/annotation/vis) 新增日历视图（`CALENDAR`）与看板视图（`BOARD`）类型，数据可视化展示方式更多样

🌟 [@Power](/zh/annotation/power) 新增 `copy` 权限开关，支持表格行一键复制

🌟 [@Layout](/zh/annotation/layout) 新增 `collapseActionButton` 配置，将查看详情、修改、删除按钮折叠到下拉菜单

🌟 新增 [`@GroupType` 注解](/zh/field-types/group)，支持将字段分组到可折叠面板中（`EditType.GROUP`）

🌟 [`@Erupt`](/zh/annotation/erupt) 与 [`@Edit`](/zh/annotation/edit) 注解新增 `prompt` 字段，用于 AI 智能体场景的提示词配置

🌟 新增 [`PASSWORD` 编辑类型](/zh/field-types/password)，密码字段独立渲染，传输更安全

🌟 搜索栏支持开放式搜索，INPUT、NUMBER 等组件支持用户自主选择等于、不等于、包含、范围等搜索操作符

🌟 动态下拉刷新：`ChoiceFetchHandler` / `AutoCompleteHandler` / `TagsFetchHandler` 支持按需重新加载选项

🌟 选择类 Handler 接口泛型化，回调中可直接访问表单其他字段，支持级联联动

🌟 新增[独立表单视图（`FormView`）](/zh/advanced/form-view)，提供专用后端接口与 `DataProxy.formViewBehavior` / `formSave` 钩子，适合单记录全页表单场景

🌟 Excel 导出支持仅导出已选中的行

🌟 密码加密算法从 MD5 升级至 SHA-512 + 盐值，安全性大幅提升，感谢 [段鹏鹏](https://gitee.com/erupt/erupt/pulls/35) 贡献的代码

🌟 Spring Boot 升级至 3.5.15

🌟 操作日志新增变更前实体数据记录，修改/删除前的字段值可在日志详情中完整查看

🌟 erupt-ai 新增 [Requesty](https://requesty.ai) LLM 提供商支持

🌟 OpenAPI 新增 `getAppid` 接口，支持通过 token 获取 appid 信息

🌟 [`EruptLambdaQuery`](/zh/advanced/erupt-dao-lambda) 新增 `or` 条件支持，可构建 OR 逻辑的复合查询

🌟 [erupt-cube](/zh/modules/pro/erupt-cube) 新增 `drillFields` 维度过滤与 `drillMeasure` 指标级下钻

🌟 [erupt-cube](/zh/modules/pro/erupt-cube) Cube 注解新增 `prompt` 字段，为 AI 语义分析提供字段级描述

🧩 `dependField` 改为 getter 风格引用，支持 IDE 字段名自动补全

🧩 [erupt-designer](/zh/modules/erupt-designer) 发布菜单时自动生成对应按钮权限

🐞 修复 Ollama 模型配置中缺少 `baseUrl` 参数的问题，感谢 [canjian215215](https://github.com/canjian215215) 贡献的代码

🎨 前端全面重构（erupt-web 2.0）
>  Angular 20 → 21，UI 层从架构到交互全面重写。

- 全新登录页、预加载动画，新增分栏菜单（Split Menu）模式
- 侧边栏宽度可拖拽、收藏夹支持拖拽排序，响应式布局优化
- 表格支持列拖拽排序、列固定、列密度调整，行复制、搜索状态持久化、可折叠搜索区域
- 左树右表布局树面板可折叠，表格-树形布局支持全屏模式
- **表格 / 树形视图内嵌 AI 侧边面板**，无需离开当前页即可 AI 辅助分析数据
- erupt-ai 聊天新增宽屏模式、会话搜索、输入历史导航
- 代码编辑器支持智能提示、全屏模式；附件组件支持拖拽排序与批量更新
- MultiChoice / Checkbox 新增全选按钮；Choice 支持颜色圆点可视化；输入框实时字数计数
- 树形视图支持排序、节点定位；BI / Monitor 模块全屏优化
- 终端模块（[erupt-terminal](/zh/modules/erupt-terminal)）UI 集成，支持多标签页动态切换与 WebSocket 实时通信
- 表格与弹窗新增动态按钮，可根据行数据状态动态控制按钮显示
- erupt-flow 审批组件 UI 全面重构，新增移动端响应式主从布局与无障碍优化
- TAGS 组件支持 `joinSeparator = "[]"` JSON 数组格式标签值解析

### 1.14.x → 2.0.0 升级指南

> 完整升级指南详见：[/zh/guide/upgrade](/zh/guide/upgrade)

**破坏性变更**

+ **密码加密算法升级**：密码加密从 MD5 升级为 SHA-512 + 盐值（Salt）。升级向后兼容——现有用户可继续使用原 MD5 密码登录；新建或重置的密码将使用 SHA-512 + 盐值加密。感谢 [段鹏鹏](https://gitee.com/erupt/erupt/pulls/35) 贡献此安全改进。
+ **`DataProxy.extraContent` 签名变更**：新增第二个参数 `Collection<Map<String, Object>> list`。覆盖了此方法的类需更新方法签名。
+ **`AutoCompleteHandler`、`ChoiceFetchHandler`、`TagsFetchHandler` 需要泛型参数**：`fetchFilter` 方法的 `formData` 参数（`Map<String,Object>`）已替换为实际模型对象（泛型 `T`）。
+ **Excel 导入模板格式从 `.xls` 改为 `.xlsx`**：已缓存或收藏导入模板下载链接的用户需重新下载。
+ **`@Search.vague` 属性已移除**：删除所有 `vague = true` / `vague = false` 配置即可，高级搜索现为默认行为。
+ **`EruptApiModel` 类已删除**：响应模型统一改为 `R<T>`，需将代码中的 `EruptApiModel.PromptWay` 替换为 `R.PromptWay`。
+ **`ChoiceTrigger` 接口已移除**：请使用 `@ChoiceType.fetchHandler` 替代。
+ **登录、修改密码接口改为 HTTP POST**：`/login`、`/change-pwd` 接口由 GET 改为 POST，自定义登录页需同步调整请求方式。

## 历史版本

1.x 各版本的更新日志与历史文档已拆分至 [历史版本](/zh/guide/history) 页面。
