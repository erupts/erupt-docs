根据 Git 提交记录，为 Erupt 框架生成格式规范的升级日志。

## 升级日志位置

`/guide/changelog.md`

## 涉及仓库

| 仓库               | 分支        | 用途                              |
|------------------|-----------|---------------------------------|
| `erupt`（后端）      | `develop` | 核心功能、API 变更                     |
| `erupt-web`（前端）  | `develop` | UI 交互、前端修复                      |
| `erupt-site`（官网） | `master`  | 功能描述参考、新模块确认；发版后同步新增 / 调整产品页（步骤 12） |
| `erupt-cube`     | `master`  | 核心功能、API 变更、BUG 修复              |
| `erupt-flow`     | `master`  | 核心功能、API 变更、BUG 修复              |
| `erupt-iam`      | `master`  | 商业模块（身份与访问），核心功能、API 变更、BUG 修复 |
| `erupt-start`    | `main`    | 快速下载 erupt 项目，需要更新对应版本号与最新的项目结构（步骤 11） |
| `erupt-demo`     | `master`  | 截图环境：本地启动后由 erupt-web dev（`localhost:4200`）代理访问（步骤 10） |

仓库均位于 `/Users/yp.li/code/<仓库名>`。新增商业 / 开源模块仓库时补进此表。

## 执行步骤

1. **确定起始时间**：读取 `/guide/changelog.md`，找到最新版本的发布日期，以该日期作为 `git log` 的 `--after` 参数。

2. **拉取提交记录**：在上表每个仓库中分别执行（先 `git pull`）：
   ```bash
   git log --format="%h %ad %s" --date=short --after="<date>" <branch>
   ```
   过滤掉纯内部提交（Merge、typo、README、style 微调、版本号 bump）。

3. **参考 erupt-site 补充描述**：`erupt-site/master` 的 `i18n.csv` 和各页面往往包含新功能的官方中文描述，可直接引用或参考措辞。

4. **归类整理**：将提交按以下类别分组（沿用现有 emoji 风格）：
    - 🌟 新功能 / 重要改进
    - 🐞 Bug 修复
    - 🧩 模块增强 / 体验优化
    - 🦞 开源发布（新模块、新插件）

5. **文档链接处理**：
    - 每条值得链接的功能，附上文档链接：`[功能名](/path/to/doc#anchor)`
    - 检查对应文档页是否存在（`Glob` 或 `Read`）；**不存在则新建文档章节或文件**
    - 新功能文档优先追加到最相关的现有 `.md` 文件末尾，而非新建独立页面
    - 新建页面时，同步在 `.vitepress/config.mts` 的对应 sidebar 组中添加条目，并更新 `AGENTS.md` 中 `/modules/` 分组表
    - **zh / en 双语同步**：每个新建或修改的文档页、每条 changelog / upgrade 内容都要两种语言各一份
    - 新模块的文档路径以代码里写死的文档链接为准（例如 erupt-iam 代码指向 `modules/pro/erupt-iam/`，文档就建成 `pro/erupt-iam/index.md`），不要另起路径
    - 顺带检查已有文档里被本版本改动影响的描述（菜单移动后的菜单路径、模块最低版本要求、被移除的皮肤 / 选项等），一并改掉
    - 只属于某个模块配套能力的小功能不单列一条，合并进该模块的条目里一句话带过（如「运行时扩展字段」写进 erupt-iam 条目）
    - 文档工作量大时可按主题拆给多个并行 sub agent 编写，但它们共享 `.vitepress/.temp`，最终必须由主流程自己跑一次 `yarn docs:build` 验证

6. **识别数据库字段调整**：扫描各仓库 JPA 实体类的变更，凡是会改变表结构的提交都要产出 SQL：
   ```bash
   git log --after="<date>" -p --format="== %h %s" <branch> -- '*/model/*.java' '*/entity/*.java' \
     | grep -E '^(==|[+-]\s+(private |@Column|@Lob|@Table|@JoinColumn|@JoinTable|@ManyToOne|@OneToOne|@ManyToMany|@Enumerated))'
   ```
    - 需要关注的变化：新增 / 删除字段、字段重命名、`@Column(length/nullable/unique)` 调整、`@Lob` 增减、关联字段（`@ManyToOne` 生成 `<字段>_id` 外键列，`@ManyToMany` 生成中间表）、`@Table(name)` 改名
    - 表名取 `@Table(name = "e_xxx")`，未标注时取类名的 snake_case；列名取 `@Column(name)`，未标注时取字段名的 snake_case（`encryptType` → `encrypt_type`）
    - 只涉及 `@EruptField` 展示配置、`transient` 字段、`@Transient` 字段的改动不产生 SQL
    - 统一使用 **MySQL 语法**，其他数据库由用户自行转换；有变更时在 changelog 版本块末尾追加 `### 数据库变更` 小节，同时同步到 `/guide/upgrade.md` 的对应版本章节（zh / en 双语）：

   ````markdown
   ### 数据库变更

   :::info
   表结构变更由 JPA / Hibernate 在启动时自动执行，仅当项目禁用了自动 DDL（`spring.jpa.hibernate.ddl-auto=none` 或 `validate`）时才需手动执行。
   :::

   #### `e_upms_user` 表新增字段

   ```sql
   ALTER TABLE e_upms_user ADD COLUMN salt         VARCHAR(64)  COMMENT '密码盐';
   ALTER TABLE e_upms_user ADD COLUMN encrypt_type VARCHAR(20)  COMMENT '加密方式';
   ```
   ````

    - MySQL 语句模板（一张表一个 `####` 小标题，列名与类型对齐）：

   | 变更类型 | MySQL 语法 |
   |---------|-----------|
   | 新增字段 | `ALTER TABLE t ADD COLUMN c TYPE [DEFAULT x] [COMMENT '说明'];` |
   | 修改类型 / 长度 | `ALTER TABLE t MODIFY COLUMN c TYPE;` |
   | 字段重命名 | `ALTER TABLE t CHANGE COLUMN old_c new_c TYPE;` |
   | 删除字段 | `ALTER TABLE t DROP COLUMN c;` |
   | 新增索引 / 唯一索引 | `ALTER TABLE t ADD [UNIQUE] INDEX idx_t_c (c);` |
   | 新增外键列 | `ALTER TABLE t ADD COLUMN xxx_id BIGINT;` + `ALTER TABLE t ADD CONSTRAINT fk_t_xxx FOREIGN KEY (xxx_id) REFERENCES e_xxx (id);` |
   | 表重命名 | `RENAME TABLE old_t TO new_t;` |
   | 新增中间表 | `CREATE TABLE a_b (a_id BIGINT NOT NULL, b_id BIGINT NOT NULL, PRIMARY KEY (a_id, b_id));` |

    - Java 类型 → MySQL 类型对照（Hibernate 6 在 MySQL 下的默认映射）：

   | Java 类型 | MySQL 类型 |
   |----------|-----------|
   | `String` | `VARCHAR(255)`，有 `@Column(length = n)` 时为 `VARCHAR(n)` |
   | `String` + `@Lob` | `LONGTEXT` |
   | `Integer` / `int` | `INT` |
   | `Long` / `long` | `BIGINT` |
   | `Boolean` / `boolean` | `BIT(1)` |
   | `Double` | `FLOAT(53)` |
   | `Float` | `FLOAT(24)` |
   | `BigDecimal` | `DECIMAL(38,2)` |
   | `Date` / `LocalDateTime` | `DATETIME(6)` |
   | `LocalDate` | `DATE` |
   | `LocalTime` | `TIME(6)` |
   | 枚举（默认 `ORDINAL`） | `TINYINT`，`@Enumerated(STRING)` 时为 `VARCHAR(255)` |
   | `@ManyToOne` / `@OneToOne` | `BIGINT`，列名 `<字段名>_id` |

    - 删除字段、重命名字段属于**破坏性变更**，除 SQL 外还需在升级指南中说明数据迁移方式（先 `ADD` 新列、`UPDATE` 迁移数据、再 `DROP` 旧列）

7. **生成日志条目**：在 `/guide/changelog.md` 顶部插入新版本块，格式示例：
   ```markdown
   ## 1.x.x（YYYY-MM-DD） <Badge type="tip" text="Spring Boot x.x.x" />

   🌟 新增 [erupt-xxx](/modules/erupt-xxx) 模块，一句话说明用途

   🐞 修复 `@SomeAnnotation` 在特定场景下的问题描述
   ```
    - 每条独占一行，条目间空一行
    - 语言：**中文**，一行内说完，聚焦用户可感知的变化
    - 版本号与发布日期不确定时，先询问用户；发布日期可以是未来日期（如「下周一」），按实际发版日填写
    - 版本块顶部用 `:::warning` 指向 `/guide/upgrade` 对应章节；🦞 新模块条目放最前，其后 🌟 / 🧩 / 🐞
    - 插入新的 `### 数据库变更` 后，changelog 与 upgrade 中已有的 `#数据库变更-N` / `#database-changes-N` 锚点序号整体 +1，保证旧链接仍指向原版本
    - 同时在 `/guide/upgrade.md` 新增 `## V x.x.x 升级指南` 章节（zh / en）：环境要求、升级步骤、破坏性 / 行为变更逐条说明、默认值变化、数据库变更摘要（链接 changelog 锚点）、检查清单

8. **同步侧边栏**：若 `.vitepress/config.mts` 的 `/guide/` sidebar 中缺少 changelog 条目，补充进去；新建的文档页也都要进 sidebar（zh / en），新功能可加 `<span class="VPBadge tip">new</span>`。

9. **更新架构图**：`.vitepress/theme/EruptArch.vue`（zh / en 文案都在其中），为新能力 / 新模块补芯片，更新列表类芯片（如皮肤列表、视图类型），去掉已移除的项。

10. **补真实截图**：新功能文档要配真实界面截图，不用示意图。
    - 环境：本地 erupt-demo 已引入本版本全部模块，erupt-web `yarn start` 后访问 `http://localhost:4200`；登录用的测试账号由用户在对话里提供，不写进任何文件或回复
    - 工具：在 scratchpad 里 `npm i playwright@1`，`chromium.launch({channel:'chrome'})` 驱动系统 Chrome；先登录一次保存 `storageState`，之后每张图复用
    - 规格：视口 **1920×1080**（24 寸显示器效果），**界面语言英文**（`newContext({locale:'en-US'})`），zh / en 文档共用同一张图
    - 截图前先整理 demo：站点设置里的标题 / Logo 文字 / 页脚改成正常名称（如 Erupt），关闭水印；不要往 demo 写入多余业务数据
    - 需要交互才有内容的页面（先选模型、先选用户、点开单元格）要模拟操作后再截，空状态页面不要用
    - 先拼一张缩略图总览快速检查，再逐张确认
    - 存放：`public/<模块名>/xxx.png`，按章节插到对应文档（`![说明](/模块/xxx.png)`），替换旧图时确认没有其他页面引用
    - 路由对照（erupt-web `erupt.util.ts` 的 `joinPath`）：table → `#/build/table/{值}`，sheet → `#/build/sheet/{值}`，tree → `#/build/tree/{值}`，form → `#/build/form/{值}`，tabs → `#/build/tabs/{code}`，cube → `#/cube/{值}`，bi → `#/bi/{值}`，router 菜单直接用菜单值（如 `/iam/access`、`/flow/approval`）；视图可带参数 `?vis=<code>`；菜单清单可通过监听 `/erupt-api/menu` 响应获取
    - 皮肤截图：在 `addInitScript` 里给 localStorage 写入各皮肤 class 的 `"true"/"false"` 开关（键见 erupt-web `theme.util.ts` 的 `SKIN_CLASS`）

11. **更新 erupt-start**（`/Users/yp.li/code/erupt-start`）：`index.html` 中 `ERUPT_VER` 改为新版本；新开源模块加模块卡片（`tag: 'NEW'`）并在 `viz.js` 补对应 `VIZ['erupt-xxx']` 动画；新商业模块加 PRO 卡片，`proUrl` 指向官网对应产品页（如 `#!/iam`），同样要补 `VIZ` 动画。每个模块卡片都必须有 VIZ，改完用 `node -e` 加载 `viz.js` 与 `MODULES` 对比，确认没有缺的。`nodes.js` 中的多语言框架版本与 erupt-cloud 无关，不要跟着改。

12. **同步 erupt-site 官网**（`/Users/yp.li/code/erupt-site`，先读其 `AGENTS.md`，样式用 `erupt-blueprint` skill）：
    - 新商业模块新建产品页 `page/<name>/`：路由、`productGroups`（`b: 'PRO'`）、`index.html` 脚本、`llms.txt`、`<noscript>` 摘要、`i18n.csv` 中英文案
    - 已有产品页（flow、cube、pro、designer、data、home 等）按本版本 changelog 补新章节 / 更新列表与数量，不重写页面
    - 截图复用 erupt-docs `public/` 下的真实截图，复制到 `images/`
    - 文档链接用 `https://docs.erupt.xyz/{zh|en}/...`
    - 用本地静态服务 + Playwright 截 zh / en 检查无缺失 key、无布局问题；`i18n.csv` 需保持可解析
    - 新页面与页面调整互不重叠时可拆给两个并行 sub agent，共享文件（`i18n.csv`、`index.html`、`app.js`、`llms.txt`）要求编辑前重读、小范围 Edit

13. **验证**：`yarn docs:build` 通过（会顺带同步 `public/openapi/erupt.json`，保留即可）；用脚本核对 changelog / upgrade 新章节里的每个链接与锚点在 `.vitepress/dist` 中真实存在（`ignoreDeadLinks: true`，构建不会报死链）。

## Emoji 约定

| Emoji | 含义               |
|-------|------------------|
| 🌟    | 新功能、性能大幅提升、重要新能力 |
| 🐞    | Bug 修复           |
| 🧩    | 模块增强、配置新增、体验优化   |
| 🦞    | 新模块/插件开源发布       |

## 注意事项

- 跳过纯内部重构、typo 修复、CI 配置、依赖小版本 bump 等用户无感知的提交。
- 依赖大版本升级（如 Spring Boot、langchain4j）值得记录。
- 贡献者 PR 合并后，格式参考：`感谢 [用户名](https://github.com/用户名) 贡献的代码`。
- 破坏性变更（API 改动、配置重命名、数据库表变更）单独列为升级指南章节。
- 数据库字段调整的 SQL 统一使用 MySQL 语法，参考步骤 6；无表结构变更的版本不写 `### 数据库变更` 小节。
- 不是 `@Entity` 的配置类（如以 JSON 存在某张表里的设置）、测试模块里的模型不产生 SQL；只需在「新增表」中列出新表名。
- 发现代码与文档不一致（如枚举 / 选项列表遗漏、i18n 缺失、命名不统一）时，在最终汇报里列给用户，不擅自改代码仓库。
- 所有仓库的改动只留在工作区，**不要提交**；用户明确说「提交」后再按全局提交策略走。
