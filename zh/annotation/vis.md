# @Vis 多视图

`@Vis` 允许在同一个 Erupt 实体上挂载多个视图，以 Tab 形式并排展示。通过 `visRawTable` 控制是否保留默认表格，`vis` 数组添加额外视图。

> **1.13.2 及以上版本支持**

## 基础用法

```java
@Erupt(
    name = "任务管理",
    visRawTable = true,
    vis = {
        @Vis(title = "卡片", type = Vis.Type.CARD, cardView = @CardView),
        @Vis(title = "甘特图", type = Vis.Type.GANTT,
             ganttView = @GanttView(startDateField = "startDate", endDateField = "endDate"))
    }
)
@Entity
public class Task extends BaseModel { ... }
```

## @Vis 属性说明

| 属性名 | 描述 |
|--------|------|
| `code` | 视图唯一标识，可选 |
| `title` | Tab 标签名称（必填） |
| `desc` | 视图描述 |
| `type` | 视图类型，默认 `TABLE`，见下方枚举 |
| `fieldVisibility` | 字段可见性模式：`INCLUDE`（仅显示）/ `EXCLUDE`（排除），默认 `EXCLUDE` |
| `fields` | 配合 `fieldVisibility` 使用的字段名列表 |
| `filter` | 该视图独立的数据过滤条件（`@Filter`） |
| `orderBy` | 该视图独立的排序规则（`@Sort`） |
| `show` | 动态控制 Tab 是否显示（`ExprBool`） |
| `cardView` | 卡片视图配置，`type = CARD` 时生效，详见 [卡片视图](/zh/annotation/vis-card) |
| `ganttView` | 甘特图配置，`type = GANTT` 时生效，详见 [甘特图](/zh/annotation/vis-gantt) |
| `calendarView` | 日历视图配置，`type = CALENDAR` 时生效，详见 [日历视图](/zh/annotation/vis-calendar)（2.0.0+） |
| `boardView` | 看板视图配置，`type = BOARD` 时生效，详见 [看板视图](/zh/annotation/vis-board)（2.0.0+） |
| `tableView` | 表格分组配置，`type = TABLE` 时生效，见下方 [TABLE 视图：分组](#table-视图分组)（2.4.0+） |
| `timelineView` | 时间线配置，`type = TIMELINE` 时生效，详见 [时间线视图](/zh/annotation/vis-timeline)（2.4.0+） |
| `mapView` | 地图配置，`type = MAP` 时生效，详见 [地图视图](/zh/annotation/vis-map)（2.4.0+） |
| `matrixView` | 矩阵配置，`type = MATRIX` 时生效，详见 [矩阵视图](/zh/annotation/vis-matrix)（2.5.0+） |
| `cubeView` | 指标图表配置，`type = CUBE` 时生效，详见 [指标图表视图](/zh/annotation/vis-cube)（2.4.0+） |
| `tplView` | 自定义模板配置，`type = TPL` 时生效，详见 [自定义视图](/zh/annotation/vis-tpl) |

### Type 枚举

| 值 | 描述 |
|----|------|
| `TABLE` | 表格视图（可配合字段过滤与 `tableView` 分组） |
| `CARD` | 卡片/网格视图，详见 [卡片视图](/zh/annotation/vis-card) |
| `GANTT` | 甘特图，详见 [甘特图](/zh/annotation/vis-gantt) |
| `CALENDAR` | 日历视图，配合 `calendarView` 使用，详见 [日历视图](/zh/annotation/vis-calendar)（2.0.0+） |
| `BOARD` | 看板视图，配合 `boardView` 使用，详见 [看板视图](/zh/annotation/vis-board)（2.0.0+） |
| `TIMELINE` | 时间线视图，按日期字段排列的垂直信息流，配合 `timelineView` 使用，详见 [时间线视图](/zh/annotation/vis-timeline)（2.4.0+） |
| `MAP` | 地图视图，把记录渲染为地图标记，配合 `mapView` 使用，详见 [地图视图](/zh/annotation/vis-map)（2.4.0+） |
| `SHEET` | 电子表格视图，每个单元格是表单组件、逐行保存，无需额外配置，详见 [电子表格视图](/zh/annotation/vis-sheet)（2.5.0+） |
| `MATRIX` | 矩阵视图，按两个字段把记录透视成行列、在交叉单元格中编辑，配合 `matrixView` 使用，详见 [矩阵视图](/zh/annotation/vis-matrix)（2.5.0+） |
| `CUBE` | 指标图表视图，基于 `@EruptCube` 的图表网格，配合 `cubeView` 使用，详见 [指标图表视图](/zh/annotation/vis-cube)（2.4.0+，需 erupt-cube） |
| `TPL` | 自定义模板视图，配合 `tplView` 使用，详见 [自定义视图](/zh/annotation/vis-tpl) |

:::info
`BOARD`、`CALENDAR`、`MAP`、`MATRIX`、`CUBE` 五种视图会一次性加载查询结果的全部记录并隐藏分页器；其余视图沿用列表分页。
:::

## visRawTable

`visRawTable = false` 时隐藏默认表格，仅显示 `vis` 中定义的视图：

```java
@Erupt(
    name = "任务看板",
    visRawTable = false,
    vis = {
        @Vis(title = "卡片", type = Vis.Type.CARD, cardView = @CardView)
    }
)
```

## TABLE 视图：字段过滤

`type = TABLE`（默认）时，通过 `fieldVisibility` + `fields` 对列进行筛选，无需额外定义实体类：

```java
@Erupt(
    name = "员工管理",
    vis = {
        @Vis(
            code = "summary", title = "摘要视图",
            fieldVisibility = Vis.FieldVisibility.INCLUDE,
            fields = {"name", "status"}          // 只展示这两列
        ),
        @Vis(
            code = "internal", title = "内部视图",
            fieldVisibility = Vis.FieldVisibility.EXCLUDE,
            fields = {"salary"}                  // 隐藏薪资列
        )
    }
)
```

## TABLE 视图：分组 <Badge type="tip" text="v2.4.0+" />

`type = TABLE` 时还可以通过 `tableView` 按某个字段把行拆成可折叠的分组：每组有一个带条数的组头，组头与表格底部分别显示小计与合计。

![分组表格：组头条数、小计与合计](/annotation/vis-table-group.png)

```java
@Erupt(
    name = "订单",
    vis = {
        @Vis(
            code = "byChannel", title = "按渠道",
            type = Vis.Type.TABLE,
            tableView = @TableView(groupField = "channel", collapsed = true)
        )
    }
)
public class Order extends BaseModel {

    @EruptField(
        views = @View(title = "渠道"),
        edit = @Edit(title = "渠道", type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "online",  label = "线上"),
            @VL(value = "offline", label = "线下")
        }))
    )
    private String channel;

    @EruptField(
        views = @View(title = "金额", statistic = View.Statistic.SUM),
        edit = @Edit(title = "金额")
    )
    private BigDecimal amount;

}
```

```java
public @interface TableView {

    String groupField() default "";    // 分组字段；为空时渲染普通表格

    boolean collapsed() default false; // 初始时是否折叠所有分组

}
```

| 属性名 | 描述 |
|--------|------|
| `groupField` | 分组字段名。相邻且该字段值相同的行归为一组，组头显示该值与组内条数；`CHOICE`、`REFERENCE_TREE` / `REFERENCE_TABLE` 等字段按展示值分组 |
| `collapsed` | 初始是否把所有分组折叠起来，默认 `false`；点击组头可展开 / 折叠 |

- 声明了 `@View(statistic = ...)` 的列在每个组头显示该组的小计，表格底部显示整个查询结果的合计，详见 [@View statistic 列统计](/zh/annotation/view#statistic-列统计)
- 分组视图仍按列表分页，分组只作用于当前页的行；配合 `orderBy` 按分组字段排序可避免同一个值被分页拆开

## 保存的视图 <Badge type="tip" text="v2.5.0+" />

除了开发者用 `@Vis` 声明的视图，用户还可以在表格页面上把自己调好的样子保存为**视图**，无需改代码。工具栏的「视图」菜单列出「默认视图」（模型声明的样子）、「共享视图」与「我的视图」，点选即可切换。

一个视图保存的内容：

- 当前所在的 `@Vis` 标签页
- 排序、搜索条件
- 列的显示 / 隐藏与顺序
- 可选的**布局**（见下文）

切换到某个视图后再做的修改只属于当前用户，工具栏会提示「视图有未保存的修改」，可选择「保存当前视图」覆盖原视图，或「另存为新视图」。「视图设置」中可重命名、切换共享与设置布局。

### 私有与共享

| | 谁能看到 | 谁能保存覆盖、重命名、删除 |
|---|---|---|
| 私有视图 | 仅创建者 | 创建者、超级管理员 |
| 共享视图 | 所有能打开该模型的用户（他人共享的视图旁显示创建者） | 创建者、超级管理员 |

- 视图按模型保存在 `e_upms_table_view` 表中，需要引入 erupt-upms；多租户下按租户隔离，一个租户看不到另一个租户的视图
- 链接带上 `?view=<视图 id>` 即打开到该视图；浏览器还会记住每个模型上次使用的视图

### 视图自带布局

视图可以带一个自己的布局，替代模型声明的视图展示数据。可选布局：

| 布局 | 对应 `@Vis` 类型 |
|------|------------------|
| 表格（可分组） | `TABLE` + `tableView` |
| 卡片 | `CARD` |
| 看板 | `BOARD` |
| 日历 | `CALENDAR` |
| 甘特图 | `GANTT` |
| 时间线 | `TIMELINE` |
| 地图 | `MAP` |
| 电子表格 | [`SHEET`](/zh/annotation/vis-sheet) |

- 布局的设置项与对应 `xxxView` 注解的属性一致（如看板的分组字段、泳道字段，日历的日期字段），由服务端按模型字段校验：只能选用户**可读**的字段；会被回写的字段（看板的分组 / 泳道字段、日历与甘特图的日期字段）必须是表单中用户**可修改**的字段
- 运行代码或跨模型的设置项不开放：甘特图的树形与依赖、自定义模板、指标图表
- 在这类布局上拖动看板卡片、移动日历或甘特图条目同样会回写数据，写入前校验行权限，与 `@Vis` 声明的视图一致
- 布局只在菜单打开的表格页面上可设置；erupt-cloud 节点上的模型可以保存视图，但不能设置布局
