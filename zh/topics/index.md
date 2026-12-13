---
title: 专题
description: Erupt 的专题栏目 —— 以一个核心话题为线索，把分散在源码、注解、模块里的能力串成一条可读、可上手、可对位竞品的叙事。
outline: deep
---

# 专题 · Topics

> 每一期专题以一个核心话题为线索，把零散在源码、注解、模块里的 Erupt 能力，串成**一条可读、可上手、可对位竞品**的叙事。
>
> 节奏：约每月一期。

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt 微信公众号" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · 公众号</div>
    <div class="topic-mp-qr__title">扫码关注 Erupt 公众号</div>
    <p class="topic-mp-qr__desc">每期专题首发于此，另有版本动态、源码解读、社区精选案例。回复「<b>加群</b>」加入用户群，回复「<b>入门</b>」获取 5 分钟上手指南。</p>
    <div class="topic-mp-qr__hint">📚 已发布专题向下滑动 → 查看历史文章</div>
  </div>
</div>

<h2 class="topic-list__heading">历史文章 · Archive</h2>

<div class="topic-list">

<a class="topic-card" href="/topics/saved-view-layout">
  <div class="topic-card__index">#34</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">用户画的视图，没有自己的写权限</h3>
    <p class="topic-card__desc">让业务人员自己建看板，常见做法是给视图配一套自己的权限。Erupt 的保存视图反过来：用户布局就是一段 @Vis 的 JSON，VisLayout 只允许它引用表格里有列或搜索项的字段、只允许写回编辑表单可改且不被 @EruptScope 占用的字段，保存时校验一次、每次写入再校验一次；拖动经 EruptVisService 找到 view.&lt;id&gt; 布局，走的还是看板 / 日历 / 甘特原来的三个端点，并补上了 verifyIdPermissions。8 种布局开放、CUBE 与 TPL 不开放，新增权限概念为 0。代价写在明处：尚未随版本发布，第 17 期四笔欠账只还了行权限一笔，看板与日历拖动仍不跑整行校验、不发事件，erupt-cloud 节点模型不能带布局。</p>
    <div class="topic-card__meta">
      <span>2026-12-05</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/sheet-view-no-new-write">
  <div class="topic-card__index">#33</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">一张能填的表，只多了一个读接口</h3>
    <p class="topic-card__desc">把列表做成能直接填的表，常见做法是给表格配一个批量保存接口。Erupt 的 Vis.Type.SHEET 反过来：每一行就是一张编辑表单，保存走编辑弹窗本来的路由，EruptModifyController 的写路由前后都是 6 个，审批闸与只读模式自动经过；主仓为它改的 Java 是 15 行。唯一新增的是读：POST /data/batch/{erupt} 与 IEruptDataService.findDataByIds，因为格子的初值不能来自被 afterFetch 改写过的列表；6 个数据实现里 4 个用一条 IN 查询覆盖，erupt-cloud 节点靠 NodeCapability.BATCH 声明，没有的逐行回退。代价写在明处：尚未随版本发布，多行保存不是一个事务，sheet 不读 cellEdit，批量读只在 H2 上跑过。</p>
    <div class="topic-card__meta">
      <span>2026-12-03</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-tool-borrowed-permission">
  <div class="topic-card__index">#32</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI</div>
    <h3 class="topic-card__title">工具没有自己的权限</h3>
    <p class="topic-card__desc">给 AI 加工具，最省事的做法是让工具直接调服务层——那里不查权限，因为查权限的是前面的拦截器。Erupt 这周给 7 个模块加了 15 个工具，新增权限项为 0：EruptUserService 的 requireMenu 与 requireAiModel 让每个工具向调用者要页面路由本来要的那一个，发通知等于在通知日志里点新增；@AiToolbox(platform = true) 把 7 个类 21 个工具留给平台，租户管理员回到自己套餐的菜单之内。代价写在明处：尚未随版本发布，页面没查的工具也不查，确认弹窗交给了模型，platform 的粒度是类。</p>
    <div class="topic-card__meta">
      <span>2026-12-02</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/site-settings-overlay">
  <div class="topic-card__index">#31</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">UPMS</div>
    <h3 class="topic-card__title">空着也是一个值</h3>
    <p class="topic-card__desc">后台的「站点设置」通常是一张表：存什么，站点就是什么。Erupt 反过来，站点设置只是一份补丁：EruptSiteSetting 的 42 个设置项存成 EruptSiteSettingStore 里的一个 JSON 文档，只下发填过的键，叠在 app.js 之上；租户的设置再按字段盖在平台之上，3 个平台专属字段由 PlatformOnly 一处声明同时管渲染、存储与覆盖。表单上没有一个 boolean——开关是 on / off / 留空三态。只读模式是 EruptModifyGate 的第二个实现，维护模式挂在 LoginPolicy 上。代价写在明处：尚未随版本发布，补丁清不掉一个值，其他节点滞后 30 秒，只读模式只守三个入口。</p>
    <div class="topic-card__meta">
      <span>2026-11-25</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-tool-request-context">
  <div class="topic-card__index">#30</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI</div>
    <h3 class="topic-card__title">范围不是工具的参数</h3>
    <p class="topic-card__desc">让 AI 查业务数据，「查哪个项目」常被做成工具参数交给模型去填。Erupt 反过来：erupt-ai-claw 的 8 个模型工具没有一个带范围参数，页头的选择随请求进 MetaContext，LlmCore 在每个工具执行前恢复本次对话的上下文，EruptScopeService 照页面请求同样重验；erupt-ai-rag 的 KbScope 是第一个吃到的模块。修复前的表现是拒绝而不是越权。代价写在明处：尚未随版本发布，模型不能自己换范围，删除工具不做行级校验，外部 MCP 工具拿不到范围。</p>
    <div class="topic-card__meta">
      <span>2026-11-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/modify-gate-approval">
  <div class="topic-card__index">#29</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Flow</div>
    <h3 class="topic-card__title">审批不是一个状态字段</h3>
    <p class="topic-card__desc">给表格的增删改加审批，常见做法是先写表再加一列审批状态。Erupt 反过来：erupt-core 里 3 个默认方法的 EruptModifyGate 在权限校验之后、写表之前把变更接走，响应是 INFO 而不是 SUCCESS；erupt-flow 的 FlowModifyGate 把它存进流程实例，修改与删除通过后才落表，行在审批期间冻结。导入、单元格编辑等绕过闸的写入由 FlowPostDataProxy 在管线里拒绝，流程自己的落表靠 FlowCommit 放行；通过后以发起人身份、在独立事务里写入。代价写在明处：尚未随版本发布，闸只在三个 HTTP 入口，远程模型不支持。</p>
    <div class="topic-card__meta">
      <span>2026-11-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/thin-node-protocol-v2">
  <div class="topic-card__index">#28</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cloud</div>
    <h3 class="topic-card__title">校验不该写八遍</h3>
    <p class="topic-card__desc">协议升级通常让客户端多做事，erupt-cloud 的节点协议 v2 反过来：节点只声明设置过的属性，只接收已签名、已检查、已归一的调用。NodeBuilds 用注解类型补全并严格回读 build，NodeRequestNormalizer 把每个值转成字段存储的类型、拒绝该是标量处的对象，NodeDrillService 把下钻翻译成普通条件；erupt-sdk 八种语言因此净减 26,562 行。v2 节点遇到老服务端停止注册而不降级。代价写在明处：尚未随版本发布，Java 节点仍是 v1，服务端成为单点。</p>
    <div class="topic-card__meta">
      <span>2026-11-11</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/module-center-menu-reconcile">
  <div class="topic-card__index">#27</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Modules</div>
    <h3 class="topic-card__title">模块开关不是卸载</h3>
    <p class="topic-card__desc">装上 46 个模块后，新人面对的是一排看不懂的菜单。erupt-upms 的模块中心不做插件市场：关掉模块只是 e_upms_module.enabled 的一列，真正干活的是 EruptMenuSeeder——按指纹跳过没变的模块，变了就对每个菜单字段做三方合并（库里值、上次写入值、本次声明值），管理员改过的保留；关闭走同一条对账路径，菜单置为禁用而非隐藏，因为隐藏的菜单仍会授权。代价写在明处：关的只是入口，Bean、接口与定时任务仍在运行。</p>
    <div class="topic-card__meta">
      <span>2026-11-04</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/share-link-scoped-session">
  <div class="topic-card__index">#26</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Share</div>
    <h3 class="topic-card__title">公开链接不该是第二套认证</h3>
    <p class="topic-card__desc">给陌生人一个能提交数据的链接，最容易的做法是开一条匿名接口。erupt-share 反过来：打开链接就是以签发人名义铸一枚普通会话，再由 SessionScopeGuard 按一张 22 条路由的白名单收窄到一张表单；链接权限不超过签发人，停用即注销已发会话，失败按 IP 限速，访问次数用一条 UPDATE 计数。代价写在明处：访客会话仍以签发人名义落库。</p>
    <div class="topic-card__meta">
      <span>2026-11-02</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-dev-requirement-pool">
  <div class="topic-card__index">#25</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI Dev</div>
    <h3 class="topic-card__title">编码 Agent 的工牌</h3>
    <p class="topic-card__desc">让 AI 写代码不难，难的是授权与交付。erupt-ai-dev 不给 Agent 造权限体系：每次运行由 DevMcpGrants 签发一枚只指向一张需求的 MCP 令牌，经 McpAuthenticator 接入 erupt-ai 的 /mcp，数据权限借需求创建者的 AI 角色；评审、验收、交付全是 @RowOperation，自审默认禁止；多仓库交付先 rebase 全部、任一冲突整批不推。代价写在明处：Agent 以服务器账号运行，读到的数据会发给模型提供方。</p>
    <div class="topic-card__meta">
      <span>2026-10-28</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/runtime-config-property-source">
  <div class="topic-card__index">#24</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Config</div>
    <h3 class="topic-card__title">配置中心不必是另一个服务</h3>
    <p class="topic-card__desc">后台里的「系统参数」常是一张 key/value 表加一个 getConfig 工具方法：读的人自己管缓存，和 application.yml 互不相识。erupt-config 不造新的读取 API，而是把配置项做成 Spring 环境最前面的一层 PropertySource：启动前由 EruptConfigEnvironmentPostProcessor 用 JDBC 读入，@Value 与 @ConfigurationProperties 原样读取，保存后替换整层、重设 @Value 字段并发 EruptConfigRefreshedEvent，多节点靠 Redis 广播或轮询聚合签名。代价写在明处：没有版本、灰度和审批，密文只遮罩不加密，SpEL 与构造器注入只在启动时解析。</p>
    <div class="topic-card__meta">
      <span>2026-10-21</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/saml-sso-jdk-only">
  <div class="topic-card__index">#23</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">SSO</div>
    <h3 class="topic-card__title">SAML 的难点是拒绝</h3>
    <p class="topic-card__desc">接入企业 SAML 单点登录，常见反应是找个成熟库——但库只解决 XML 签名的数学，一份响应能不能登录取决于验签前后查哪几样、按什么顺序。erupt-sso 的 SsoSamlService 只有 406 行、只用 JDK 的 javax.xml.crypto.dsig：状态一次性、InResponseTo、Destination、受众与有效期、只引用自身的签名，ID 只在被签元素上可解析以挡住签名包装，加密断言直接拒绝。代价写在明处：不解密断言、不签 AuthnRequest、没有单点登出，也不能充当 IdP。</p>
    <div class="topic-card__meta">
      <span>2026-10-20</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/webhook-after-commit">
  <div class="topic-card__index">#22</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Webhook</div>
    <h3 class="topic-card__title">事务没提交，别通知外部</h3>
    <p class="topic-card__desc">数据变更要推给外部系统，最顺手的写法是在 DataProxy#afterAdd 里发 HTTP——它在事务提交之前执行，请求线程还得替接收方等着。erupt-webhook 押反向：订阅管线已发的 EruptAddEvent / EruptEditEvent / EruptDeleteEvent，AFTER_COMMIT 之后才匹配订阅，后台线程做 HMAC-SHA256 签名、3 次尝试、写投递日志，回滚的写入不通知。订阅表与日志表本身也是 @Erupt 模型，测试按钮、下钻、重发都是已有扩展点。代价写在明处：没有持久化队列、订阅缓存只在本节点刷新、脱敏只管 PASSWORD 字段。</p>
    <div class="topic-card__meta">
      <span>2026-10-19</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/erupt-scope-workspace">
  <div class="topic-card__index">#21</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Scope</div>
    <h3 class="topic-card__title">「当前项目」不该是一条 where</h3>
    <p class="topic-card__desc">多项目、多集群的后台里，「当前范围」常是前端下拉框加每张表手写的过滤。@EruptScope 把范围声明成一个普通 @Erupt 表单类：客户端只递一个值，EruptScopeService 每次请求对照当前用户的可选项重验，并改写列表查询、按 id 校验和新增 / 编辑，必填范围从不猜。边界写在明处：范围不是权限，要隔离用户仍须用按用户过滤的选项或数据权限。</p>
    <div class="topic-card__meta">
      <span>2026-10-19</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/cloud-node-protocol">
  <div class="topic-card__index">#20</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cloud</div>
    <h3 class="topic-card__title">节点不是 Spring 应用，是一份协议</h3>
    <p class="topic-card__desc">传统分布式后台里，每接一个服务就要再接一遍网关、token 与权限。erupt-cloud 押反向：登录、菜单、校验、Excel、附件都由服务端代办，节点只交模型描述和数据读写；转发由 CloudSignature 做 HMAC 签名，Erupt-Enforced 声明服务端已查项。薄到 erupt-cloud-node-lite 约 2400 行、不依赖 Spring。代价写在明处：协议仍是 Draft v0，lite 节点未支持子表、树、文件上传，跨语言一致性测试在独立仓库。</p>
    <div class="topic-card__meta">
      <span>2026-10-16</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/declared-limits-server-side">
  <div class="topic-card__index">#19</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Validation</div>
    <h3 class="topic-card__title">声明一次，到处生效</h3>
    <p class="topic-card__desc">低代码里的字段规则多半是设计器里的 UI 配置：浏览器拦得住，直接调写入接口未必。Erupt 的 @Edit 是页面与服务端共读的同一份注解，EruptValueValidator 在写入管线里把选项、长度、数值与日期边界再执行一遍，覆盖 8 类组件、5 个写入入口，连子表行与 Excel 导入也不例外。代价写在明处：时间类选择器不校验边界，choice-validate 默认开启会拒绝旧的越界写入。</p>
    <div class="topic-card__meta">
      <span>2026-10-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/record-revision-pipeline-event">
  <div class="topic-card__index">#18</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">History</div>
    <h3 class="topic-card__title">改动历史不属于任何一个 DataProxy</h3>
    <p class="topic-card__desc">字段历史在业务代码里通常是每个模型一份 xxx_history。erupt-revision 押反向：不碰 DataProxy，订阅管线已发的 EruptEditEvent，在调用方事务里写字段级 diff；回滚把旧值送回同一条 updateEruptData 管线，校验与钩子照常执行，回滚本身也留修订。代价写在明处：拖拽排序不发事件、绕过管线的写入看不见、历史写失败只打 warn。</p>
    <div class="topic-card__meta">
      <span>2026-10-08</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/vis-one-query-many-views">
  <div class="topic-card__index">#17</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">一张表，八种视图</h3>
    <p class="topic-card__desc">明道云、简道云、宜搭把视图做成平台里的对象，各带一套筛选与分组。@Vis 押反向：视图只是同一次 TableQuery 的投影，行级权限写在 DataProxy#beforeFetch 里对 8 种视图一次生效，列统计与列表共用 assembleQuery。代价也写明了：看板、日历、甘特的拖动写回还没走整行校验，也没有 verifyIdPermissions。</p>
    <div class="topic-card__meta">
      <span>2026-10-03</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/remote-table-as-storage">
  <div class="topic-card__index">#16</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Data Source</div>
    <h3 class="topic-card__title">数据不在你库里的时候</h3>
    <p class="topic-card__desc">数据在钉钉多维表、飞书多维表格、Airtable 或别人的 REST 接口里，宜搭、明道云、简道云的答案是"连接器 + 同步"。Erupt 押反向：不搬数据，换引擎——一行 @EruptDataProcessor，校验、DataProxy、权限、日志一条管线不动；任意 REST 的差异收进 EruptHttpAdapter 的 8 个钩子。代价也写在明处：5000 行上限、默认只下推等值条件、beforeFetch 只认等值片段、跨 HTTP 无事务。</p>
    <div class="topic-card__meta">
      <span>2026-10-02</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/typed-decision">
  <div class="topic-card__index">#15</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Decision</div>
    <h3 class="topic-card__title">让 AI 判断回到 if 语句里</h3>
    <p class="topic-card__desc">工作流里的大模型节点吐出一段文本，下游条件分支再去猜它的意思。erupt-ai-decision 只回答三种类型化的问题——NOUL 是/否、CHOICE 多选一、SCORE 有序打分——每个答案都带概率分布，"拿不准"是一条 Optional.empty() 分支。对照宜搭、简道云、JeecgBoot、Dify：模型负责"有多像"，代码负责"算不算"，阈值永远写在你的 if 里。</p>
    <div class="topic-card__meta">
      <span>2026-10-01</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/generator-reads-database">
  <div class="topic-card__index">#14</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Generator</div>
    <h3 class="topic-card__title">从数据库反向生成模型</h3>
    <p class="topic-card__desc">第 05 期我们说 Erupt 没有"生成"这个动词。现在 erupt-generator 能反读一个存量数据库，把列注释里的"0-待支付 1-已支付"读成 @ChoiceType、把外键约束读成按真实列标注的引用。两者不矛盾：若依、JeecgBoot 一张表生成一套分层，Erupt 一张表只生成一个 @Erupt 类，不写源码目录、不留运行时痕迹——生成一次，然后退场。</p>
    <div class="topic-card__meta">
      <span>2026-09-23</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/identity-without-security-stack">
  <div class="topic-card__index">#13</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Identity</div>
    <h3 class="topic-card__title">不依赖 Spring Security 的登录链</h3>
    <p class="topic-card__desc">接 SSO 的常规路径是引 spring-security-oauth2-client、写 SecurityFilterChain、再挑一个 JWT 库。Erupt 一个都没引——不是造轮子的偏好，而是登录链一旦拆进 Filter 与外部 starter，"这个账号能不能进来"就再也不是一份判断。这一期讲那条自己走完的七关登录链：SSO Provider 是一张 @Erupt 表不是 yaml、从不读 id_token、token 不进 URL、锁定键是 account+IP 而不是 account。</p>
    <div class="topic-card__meta">
      <span>2026-09-21</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/remote-sftp-boundary">
  <div class="topic-card__index">#12</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Remote Access</div>
    <h3 class="topic-card__title">远程主机的安全边界</h3>
    <p class="topic-card__desc">浏览器里开一个 SSH 终端，国内只有两条成熟的路——上 JumpServer 这类堡垒机，另起一套账号体系与审计；或者装 1Panel / 宝塔，装上即 root、边界基本不存在。Erupt 押第三条：远程主机就是一个普通的 @Erupt 模型，走同一套菜单权限、同一套 DataProxy、同一套行过滤，不新增账号表也不新增常驻进程。代价是安全边界要一条条自己画——这一期把那几条线逐条摊开，包括两个明确"不做"。</p>
    <div class="topic-card__meta">
      <span>2026-09-18</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/record-comment-crosscut">
  <div class="topic-card__index">#11</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Record Comment</div>
    <h3 class="topic-card__title">记录评论为什么不绑定业务表</h3>
    <p class="topic-card__desc">所有做后台的人都给某张表加过 remark 字段，然后加 remark_user、remark_time，然后建一张 xxx_comment 子表——下一个实体来了再来一遍。宜搭把评论挂在流程节点上，简道云挂在表单上。Erupt 押反向：一张表不认识任何业务实体，靠 (模型名, 主键字符串) 寻址；而在多节点部署里，记录在节点、评论在中心——这逼出了 @EruptRouter 的 cloudProxy 开关。</p>
    <div class="topic-card__meta">
      <span>2026-09-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/cell-edit-whole-row">
  <div class="topic-card__index">#10</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cell Edit</div>
    <h3 class="topic-card__title">单元格编辑为什么走整行管线</h3>
    <p class="topic-card__desc">后台表格集体向多维表格靠拢，双击就地改一个字段。体验好，但它在服务端开了一条只带一个字段的写入路径——跨字段规则跑不了、DataProxy 拿到残缺实体、只读形同虚设、afterFetch 的回显值会被写回。Erupt 押反向：单元格编辑不配拥有自己的路径，把整行捞出来打补丁，再原样走一遍编辑管线。七道关全在服务端。</p>
    <div class="topic-card__meta">
      <span>2026-09-16</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/model-atlas-audit">
  <div class="topic-card__index">#09</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Model Atlas</div>
    <h3 class="topic-card__title">模型图谱与静态审计</h3>
    <p class="topic-card__desc">低代码平台画模型关系图，通常是为了"看起来专业"。erupt-atlas 押反向——图只是副产品，真正的输出是对运行时注册表的一次静态审计：循环依赖（Tarjan SCC）、共享物理表、孤儿模型、建了没挂菜单的模型、声明了权限却没长出按钮。三个 REST 端点返回结构化 JSON，能被人看，也能被 CI 断言。</p>
    <div class="topic-card__meta">
      <span>2026-09-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/annotation-language-injection">
  <div class="topic-card__index">#08</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Annotation DX</div>
    <h3 class="topic-card__title">注解里写的不是字符串，是有语法的代码</h3>
    <p class="topic-card__desc">画布党最爱的反驳是"注解就是把 SQL 写成没高亮的哑字符串"。Erupt 押反向——用 JetBrains @Language 往自己的注解属性里注入 10 种嵌入式语言（hql/sql/VTL/markdown/java…），一行 sql="..." 在 IntelliJ 里有高亮、补全、报错；@Comment 再让同一个属性对人和 AI 都自描述。</p>
    <div class="topic-card__meta">
      <span>2026-07-01</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/bytecode-designer">
  <div class="topic-card__index">#07</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Runtime Designer</div>
    <h3 class="topic-card__title">ByteBuddy × JsonAnnotationProxy × @EruptDataProcessor：我们做了设计器，但它编译成一个真 @Erupt 类</h3>
    <p class="topic-card__desc">在线表单设计器几乎都把设计稿存成一份 JSON DSL，运行时靠解释器渲染。erupt-designer 押反向：设计稿在运行时被 ByteBuddy 编译成一个真正的 @Erupt 类，复用与手写实体完全相同的管线——Gson、反射、校验、DataProxy、@EruptFlow，无重启、无生成代码、无解释器。</p>
    <div class="topic-card__meta">
      <span>2026-06-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/security-defaults">
  <div class="topic-card__index">#06</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Secure by Default</div>
    <h3 class="topic-card__title">@Power × SHA512+Salt × PowerHandler：低代码的"安全"不该是上线前才补的那一栏</h3>
    <p class="topic-card__desc">国内后台框架的安全是"配齐再上线"——RBAC、按钮权限、密码加密都是清单上的待办项。Erupt 押反向：安全是注解默认值。@Power 的 export/importable 默认 false，PowerHandler 在运行时收口，密码 MD5→SHA-512+盐 在改密时自动平滑迁移，无停机、无 rehash 脚本。</p>
    <div class="topic-card__meta">
      <span>2026-06-10</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/controllable-low-code">
  <div class="topic-card__index">#05</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Design Philosophy</div>
    <h3 class="topic-card__title">注解 × Spring × Git：史上最可控的低代码——没有"生成"这个动词</h3>
    <p class="topic-card__desc">国内低代码 = 拖拽画布 / Node.js 在线脚本，给业务运营用。Erupt 押的是反向那条路——做给后端工程师的低代码：注解就是配置，扩展点都是 Spring Bean，真理在 Git 里，框架不向你源码目录写一个字节；17 个 LLM + A2A + Memory + @AiToolbox 是默认依赖，不是 AI 加件。</p>
    <div class="topic-card__meta">
      <span>2026-06-01</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/cube-llm">
  <div class="topic-card__index">#04</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cube × LLM</div>
    <h3 class="topic-card__title">让 BI 看板自己回答"为什么变了"——Erupt Cube × LLM 的新姿势</h3>
    <p class="topic-card__desc">传统 BI 给你"是什么"，Erupt Cube × LLM 给你"为什么"。@EruptCube 注解定义语义层，LLM 在领域模型旁边长出三只眼睛（cubeList → cubeMetadata → cubeQuery），自己写 SQL、出图、写归因。这一期把第 01 期的 AI Harness 和第 03 期的"注解派"缝到一起。</p>
    <div class="topic-card__meta">
      <span>2026-05-28</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/jpa-superset">
  <div class="topic-card__index">#03</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI × Flow × Cloud</div>
    <h3 class="topic-card__title">当 MyBatis-Plus 还在卷 SQL DSL，Erupt 给 JPA 加了一整圈后台基础设施</h3>
    <p class="topic-card__desc">一个 @Entity，在 Erupt 里能长出 10 种身份——UI、RBAC、REST API、Auto DDL、i18n、DataProxy、Lambda 查询、AI Agent、流程引擎、跨服务聚合。注解就是配置面，元数据 = UI = API = LLM Tool。</p>
    <div class="topic-card__meta">
      <span>2026-05-25</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/annotation-vs-canvas">
  <div class="topic-card__index">#02</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Design Philosophy</div>
    <h3 class="topic-card__title">@Erupt × DataProxy × Handler：为什么我们没去做拖拽画布</h3>
    <p class="topic-card__desc">当钉钉宜搭、简道云、JeecgBoot 全部押注"画布"或"画布生成代码"，Erupt 仍然押注源代码本身——一行 @Erupt 注解、一个 DataProxy&lt;T&gt; 扩展点、一组 Handler 接口。这一期讲清楚为什么。</p>
    <div class="topic-card__meta">
      <span>2026-05-22</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/50-llm-a2a-memory">
  <div class="topic-card__index">#01</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI Harness</div>
    <h3 class="topic-card__title">50+ LLM × A2A × Memory：Erupt 的 AI Harness 是怎么长出来的</h3>
    <p class="topic-card__desc">17 个 provider、A2A 跨 Agent 协议、跨会话 Memory，外加一个 Java 注解就能挂上去的 Tool / MCP 调用——为什么我们认为 Java 后台不该被 ToolJet 那种"AI App Generator"叙事垄断。</p>
    <div class="topic-card__meta">
      <span>2026-05-22</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

</div>

:::tip 想投稿专题？
专题不是发版日志，也不是模块手册——它讲的是**一个想法在 Erupt 里如何落地**。
如果你在使用 Erupt 时踩出过一条独特路径，欢迎在 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 提案，被采纳的话我们会以专题形式出版。
:::

<style>
.topic-mp-qr {
  display: flex;
  gap: 20px;
  align-items: center;
  margin: 24px 0 40px;
  padding: 20px 24px;
  border: 2px solid #14120B;
  background: #FFF9EE;
  box-shadow: 5px 5px 0 #14120B;
}
.dark .topic-mp-qr {
  border-color: #F0E8D6;
  background: #201C12;
  box-shadow: 5px 5px 0 #F0E8D6;
}
.topic-mp-qr img {
  width: 120px;
  height: 120px;
  border: 1.5px solid #14120B;
  object-fit: cover;
  flex-shrink: 0;
}
.topic-mp-qr__body { flex: 1; min-width: 0; }
.topic-mp-qr__tag {
  display: inline-block;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .05em;
  padding: 2px 8px;
  background: #4FC8EC;
  color: #14120B;
  border: 1.5px solid #14120B;
  margin-bottom: 8px;
}
.topic-mp-qr__title {
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 6px;
}
.topic-mp-qr__desc {
  margin: 0 0 8px;
  color: #5C5647;
  font-size: 14px;
  line-height: 1.6;
}
.dark .topic-mp-qr__desc { color: #B0A78F; }
.topic-mp-qr__hint {
  font-size: 12px;
  color: rgba(20, 18, 11, .5);
}
.dark .topic-mp-qr__hint { color: rgba(240, 232, 214, .5); }
@media (max-width: 640px) {
  .topic-mp-qr { flex-direction: column; text-align: center; }
  .topic-mp-qr img { width: 140px; height: 140px; }
}

.topic-list__heading {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1px;
  border: none !important;
  padding: 0 !important;
  margin: 8px 0 16px !important;
}
.topic-list__heading::before {
  content: '';
  width: 8px;
  height: 8px;
  background: #4FC8EC;
  border: 1.5px solid #14120B;
  flex-shrink: 0;
}

.topic-list {
  margin: 32px 0;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.topic-card {
  display: flex;
  gap: 20px;
  padding: 24px;
  border: 2px solid #14120B;
  background: #FFFFFF;
  text-decoration: none !important;
  color: inherit;
  transition: transform .15s, box-shadow .15s;
}
.dark .topic-card {
  border-color: #F0E8D6;
  background: #201C12;
}
.topic-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 #14120B;
}
.dark .topic-card:hover {
  box-shadow: 6px 6px 0 #F0E8D6;
}
.topic-card__index {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 32px;
  font-weight: 800;
  line-height: 1;
  color: rgba(20, 18, 11, .18);
  letter-spacing: -1px;
  min-width: 64px;
}
.dark .topic-card__index { color: rgba(240, 232, 214, .22); }
.topic-card__body { flex: 1; }
.topic-card__tag {
  display: inline-block;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .05em;
  padding: 2px 8px;
  background: #4FC8EC;
  color: #14120B;
  border: 1.5px solid #14120B;
  margin-bottom: 8px;
}
.topic-card__title {
  margin: 0 0 8px;
  font-size: 18px;
  font-weight: 800;
  line-height: 1.4;
  color: var(--vp-c-text-1);
}
.topic-card__desc {
  margin: 0 0 12px;
  color: #5C5647;
  font-size: 14px;
  line-height: 1.6;
}
.dark .topic-card__desc { color: #B0A78F; }
.topic-card__meta {
  display: flex;
  gap: 8px;
  font-size: 12px;
  color: rgba(20, 18, 11, .5);
}
.dark .topic-card__meta { color: rgba(240, 232, 214, .5); }
.topic-card__meta a {
  color: inherit;
  font-weight: 700;
  text-decoration: underline;
  text-decoration-color: #4FC8EC;
  text-decoration-thickness: 2px;
  text-underline-offset: 3px;
}
</style>
