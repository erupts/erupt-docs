# Erupt Cube Metrics Platform

Inspired by Google Looker's semantic layer concept, built as a professional-grade big data analytics solution for the Java ecosystem. Data engineers focus on model construction; data analysts complete visualizations self-service based on the semantic layer — no multi-party collaboration required. Define semantic models in YAML / JSON or Java annotations, build visualizations with drag-and-drop, ready to use out of the box.

:::tip Commercial Module
**Includes**: Full source code · New versions free forever (update frequency and years of maintenance not guaranteed) · Technical support · Priority Erupt-related support · Reasonable feature requests get priority consideration
**License**: No license key needed · No project count limits · Commercial use allowed
**Limitation**: Redistribution and secondary open-sourcing are prohibited; deliver only the compiled product to clients, not the module source
:::

<a href="https://www.erupt.xyz/?utm_source=docs&utm_medium=banner&utm_campaign=pro#!/pro" target="_blank">
  <img src="/pro/cta-en.svg" width="900" alt="View Erupt Pro pricing and purchase process">
</a>

Officially produced and maintained by the open-source Erupt framework team ([GitHub 3k+ ★](https://github.com/erupts/erupt) · [Gitee 5k+ ★](https://gitee.com/erupt/erupt)). Avoids vendor lock-in and operational costs of solutions like Kylin / Looker.

Demo: [https://demo.erupt.xyz](https://demo.erupt.xyz) &nbsp; Username: `cube` Password: `cube`

:::info Documentation
[Quick Start](/en/modules/pro/erupt-cube/quick-start) · [Data Sources](/en/modules/pro/erupt-cube/datasource) · [Semantic Modeling](/en/modules/pro/erupt-cube/semantic-model) · [Cube ML Syntax](/en/modules/pro/erupt-cube/cube-ml) · [Visual Modeling](/en/modules/pro/erupt-cube/visual-modeling) · [Visual Analysis](/en/modules/pro/erupt-cube/visual-analysis) · [Charts in Model Views](/en/modules/pro/erupt-cube/vis-view) · [SQL Port](/en/modules/pro/erupt-cube/sql)
:::

---

<img src="/cube/overview.png" width="900">

<img src="/cube/semantic.png" width="900">

## What Problems Does the Semantic Model Solve?

Once data sources are connected, the semantic model (Cube) defines dimensions and measures in one place — every consumer shares the same semantics:

<img src="/cube/semantic-layer-en.svg" width="900" alt="Semantic layer architecture">

| Problem | Without Semantic Model | With Semantic Model |
| --- | --- | --- |
| Metric consistency | Everyone writes different SQL | Defined once; changes propagate everywhere |
| Usage barrier | Must know SQL | Drag-and-drop ready |
| Reusability | Logic scattered across reports | Centrally defined, reusable anywhere |
| Maintainability | Table changes require updating all SQL | Only update the model layer |

## Three Ways to Model, One Semantic Layer

The same semantic model can be written three ways. The structure is identical; all three can coexist and join each other in one project, covering every role on the team:

| Way | Target User | Highlights | Use Case |
| --- | --- | --- | --- |
| **YAML / JSON files** <Badge type="tip" text="v2.4.0+" /> | Data engineers / analysts | No Java, no compiling; a JSON Schema gives IDE completion, and files are strictly validated at startup | Core models versioned in git and code-reviewed; can be loaded from an external directory |
| **Java annotations** (most flexible) | Developers | IDE go-to / find usages / safe rename, SQL highlighting and checks for `sql` strings via language injection, class inheritance for shared dimensions and measures; share one class with an `@Erupt` entity and plug in Java extensions such as `CubeProxy` and custom functions | Models tightly bound to business code, or needing programmatic extension |
| **Visual interface** | Analysts / business users | Configure SQL, dimensions and measures in the UI | Ad-hoc / exploratory modeling, quick iteration |

> Recommended workflow: **define core models as files or annotations → business users explore through the visual interface → models that stabilize are committed as files and managed with code**.

<img src="/cube/modeling-flow-en.svg" width="900" alt="Three complementary modeling approaches">

## Charts inside the Model Page <Badge type="tip" text="v2.4.0+" />

Besides standalone dashboards and explores, cube charts can sit right in any Erupt model's view tabs: `@Vis(type = Vis.Type.CUBE)` declares a grid of charts in code, the list's search conditions are forwarded as cube filters, and the charts always describe the rows being filtered on screen.

![CUBE view inside a model page](/annotation/vis-cube.png)

See [Charts in Model Views](/en/modules/pro/erupt-cube/vis-view).

## Modeling Reference (API)

A semantic model = one YAML / JSON file or one `@EruptCube` class: it declares the base-table SQL and its exposed query views (Explores), plus dimensions and measures. Below is the same model written both ways (from `xyz.erupt.project.cube.WorkItemStatsCube`):

::: code-group

```yaml [cube/WorkItemStatsCube.yml]
# yaml-language-server: $schema=https://docs.erupt.xyz/schema/erupt-cube.schema.json
name: Work Item Statistics
sql: |
  select wi.type         as type,
         wi.status       as status,
         u.name          as assignee_name,
         wi.story_points as story_points,
         wi.due_date     as due_date
  from e_project_work_item wi
           left join e_upms_user u on wi.assignee_id = u.id
dimensions:
  assignee_name: { title: Assignee }
  status:        { title: Status }
  due_date:      { title: Due Date, type: DATE }
measures:
  work_item_count: { title: Work Item Count, sql: count(*) }
  overdue_count:
    title: Overdue Count
    sql: sum(case when status <> 'DONE' and due_date < current_date then 1 else 0 end)
  story_points: { title: Story Points, sql: sum(story_points) }
```

```java [WorkItemStatsCube.java]
@Getter
@Setter
@EruptCube(
        name = "Work Item Statistics",
        sql = """
                select wi.type         as type,
                       wi.status       as status,
                       u.name          as assignee_name,
                       wi.story_points as story_points,
                       wi.due_date     as due_date
                from e_project_work_item wi
                         left join e_upms_user u on wi.assignee_id = u.id
                """
)
public class WorkItemStatsCube {

    @Dimension(title = "Assignee", sql = "assignee_name")
    private String assigneeName;

    @Dimension(title = "Status", sql = "status")
    private String status;

    @Dimension(title = "Due Date", sql = "due_date")
    private LocalDate dueDate;

    @Measure(title = "Work Item Count", sql = "count(*)")
    private Long workItemCount;

    @Measure(title = "Overdue Count",
             sql = "sum(case when status <> 'DONE' and due_date < current_date then 1 else 0 end)")
    private Long overdueCount;

    @Measure(title = "Story Points", sql = "sum(story_points)")
    private Double storyPoints;
}
```

:::

File keys are the annotation attribute names: class-level attributes at the top level, dimensions / measures / parameters in the `dimensions` / `measures` / `parameters` maps keyed by field name. See [Semantic Modeling](/en/modules/pro/erupt-cube/semantic-model) for the full rules.

### `@EruptCube` (class level)

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | String | Model name (required) |
| `datasource` | String | Datasource key; blank uses the primary datasource |
| `description` | String | Model description |
| `sql` | String | Base-table SQL, interpreted as a sub-query or table name per `sqlType` (supports VTL templates) |
| `sqlType` | SqlType | `SUB_QUERY` (default) / `TABLE_NAME` |
| `explores` | Explore[] | Exposed query views; defaults to a single `overview` |
| `prompt` | String | Prompt supplied to the AI (markdown) |
| `tags` | String[] | Tags |
| `dataProxy` | Class&lt;? extends CubeProxy&gt;[] | Before/after query hooks |

### `@Dimension` (field level · dimension)

| Attribute | Type | Description |
| --- | --- | --- |
| `title` | String | Dimension display name (required) |
| `type` | FieldType | `AUTO` (default, inferred from field type) / `NUMBER` / `STRING` / `DATE` |
| `sql` | String | GROUP BY column expression; defaults to the field name (supports VTL) |
| `prompt` | String | AI prompt |
| `hidden` | boolean | Whether hidden |
| `tags` | String[] | Tags |

### `@Measure` (field level · metric)

| Attribute | Type | Description |
| --- | --- | --- |
| `title` | String | Metric display name (required) |
| `type` | FieldType | Same as above |
| `sql` | String | Aggregate SQL expression, e.g. `sum(amount)` (required) |
| `drillFields` | String[] | Detail dimension fields exposed when drilling down |
| `drillFilter` | String | Extra filter applied when drilling down |
| `prompt` | String | AI prompt |
| `hidden` | boolean | Whether hidden |
| `tags` | String[] | Tags |

### `@Explore` (query view)

Defines the query perspectives a cube exposes; each `code` maps to a set of available dimensions / metrics.

| Attribute | Type | Description |
| --- | --- | --- |
| `code` | String | Unique view code |
| `name` | String | View name |
| `where` | String | Fixed filter for this view |
| `dimensions` | String[] | Dimensions exposed by this view (blank = all) |
| `measures` | String[] | Metrics exposed by this view (blank = all) |
| `parameters` | ExploreParameter[] | Runtime parameters |
| `joins` | Join[] | Joins with other cubes |
| `hidden` | boolean | Whether hidden |

### `CubeProxy` (extension point)

Implement `xyz.erupt.annotation.fun.CubeProxy` and reference it via `@EruptCube(dataProxy = ...)` to hook in before the query expression is built and after results return (row-level permissions, tenant isolation, result post-processing):

```java
public interface CubeProxy {

    // Dynamically process the query expression before it is built
    default String beforeQuery(String expr, Map<String, Object> context) {
        return expr;
    }

    // Post-process the query result after it returns
    default void afterQuery(List<CubeResultRow> result, Map<String, Object> context) {
    }
}
```

## Why Not Use Looker / Metabase / Cube.dev / Build Your Own?

| Dimension | Looker (Google) | Metabase | Cube.dev | Custom SQL Stitching | **Erupt Cube** |
| --- | --- | --- | --- | --- | --- |
| Semantic Layer Definition | LookML (proprietary DSL) | Models (GUI configuration) | YAML / JS Schema | None (scattered in report SQL) | **YAML / JSON files + Java annotations + visual interface** |
| Language Ecosystem | LookML (requires separate learning) | Java / Clojure (closed-source core) | Node.js / TypeScript | Java | **Java (same stack as business project)** |
| Deployment | SaaS (closed-source) | Standalone service (Docker) | Standalone service | Integrated with business | **Integrated with business project** |
| Permission System Integration | Requires re-integration | Own user system requiring synchronization | No permissions included | Custom | **Reuses Erupt UPMS — zero cost** |
| Vendor Lock-In | Heavy (Google) | No (but community edition is limited) | No | No | **No (source code delivered)** |
| Domestic Database Support | Almost none | Fair | Fair | Depends on implementation | **Dameng / KingbaseES / OceanBase, etc.** |
| Price Range | $5,000+/month starting | Open source + enterprise edition fees | Open source + Cloud fees | 0 (excluding labor) | **One-time purchase · [View Pricing](https://www.erupt.xyz/?utm_source=docs&utm_medium=cmptable&utm_campaign=pro#!/pro)** |

## Database Support

| Type | Products |
| --- | --- |
| Analytical Data Warehouses (OLAP) | Apache Doris, StarRocks, ClickHouse, GreenPlum, Apache Hive, Presto, Trino, Impala, ADB |
| Relational Databases (OLTP) | MySQL, PostgreSQL, Oracle, SQL Server, TiDB |
| Domestic Databases | Dameng (DM), KingbaseES, OceanBase |
| Cloud-Native Data Warehouses | Redshift, Snowflake, BigQuery, Databricks, Alibaba Cloud MaxCompute, Huawei Cloud DWS |

## Relationship with Google Looker

Looker takes the semantic layer concept to the extreme with **LookML**: the core idea is that all metric logic is defined only once and all reports share the same semantic layer. Erupt Cube adds no new language: models are written in plain YAML / JSON (with JSON Schema completion and validation) or Java annotations, run embedded in the business project, and integrate deeply with Erupt's permission, menu, and tenant capabilities.

## Who Is This For?

- Mid-sized enterprise data teams (need BI but no dedicated data engineering headcount)
- Consulting firms / data delivery vendors (need to deliver dozens of dashboards per project)
- Traditional industry digital transformation teams (need OLAP but want to avoid Kylin / Looker pitfalls)
- Teams already using open-source Erupt (seamless upgrade; permissions inherited naturally)

## FAQ

**Q1 · What is the difference from the open-source Erupt?**
Open-source Erupt provides basic CRUD, forms, and simple report capabilities. erupt-cube is a commercial module that introduces a complete semantic layer + multi-data-source + drag-and-drop analysis + dashboard capabilities — this is not included in the open-source version and will not be open-sourced in the future.

**Q2 · What is the relationship between erupt-report and erupt-cube?**
- **erupt-report**: Configures charts directly with SQL; suitable for **developers with SQL skills** to quickly build fixed reports
- **erupt-cube**: A semantic layer-based BI platform; suitable for **data analysts doing self-service drag-and-drop analysis**, covering more complex OLAP scenarios

Both can be used independently or together (chart serves developers, cube serves business analysts). If the team is large with dedicated data analysts, going straight to cube is recommended.

**Q3 · How is it delivered?**
After payment, provide your GitHub username. The author will add you as a collaborator to the private repository `erupts/erupt-cube`. You can clone the source code directly, compile locally, reference as needed, and will receive an integration document.

**Q4 · Do I need to pay again for future version upgrades?**
No. New versions of a purchased module are free forever, at no extra charge; update frequency and years of maintenance are not guaranteed. Run `git pull` in the private repository to get a new version.

**Q5 · What about project count / commercial use / reselling?**
- **No project count limits**: Use it in any number of internal projects, and in any number of projects you build for clients. Deliver only the compiled product, not the module source; a client who needs the source buys their own license
- **Commercial use allowed**: Can be used in commercial products (including selling your finished product, but you may not sell the erupt-cube source code itself)
- **Reselling**: Redistribution and secondary open-sourcing are prohibited; company name or entity changes can apply for license migration

**Q6 · Trial / Refunds?**
The [online demo](https://demo.erupt.xyz) has all features available (username `cube` / password `cube`). We recommend fully exploring it first. No refunds once repository access is granted, except for quality issues or where the law provides otherwise.

---

For questions not listed above, visit the [pricing & purchase page](https://www.erupt.xyz/#!/pro) to contact the author.
