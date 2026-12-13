# 搜索 @Search

`@Search` 注解配置字段是否出现在列表页顶部搜索栏中，以及搜索的匹配方式。

## 使用方法

```java
@EruptField(
    views = @View(title = "名称"),
    edit = @Edit(title = "名称", search = @Search)
)
private String name;
```

## 配置项

```java
public @interface Search {

    boolean value() default true; // 是否开启搜索

    boolean notNull() default false; // 是否为必填搜索项

    // 默认查询操作符（2.0.2+），当搜索条件未显式指定操作符时生效
    // AUTO 表示按组件类型自动解析（如 INPUT 默认 LIKE、NUMBER 默认 EQ）
    QueryExpression operator() default QueryExpression.AUTO;

    // 锁定操作符（2.1.1+）：前端隐藏操作符选择器，后端强制使用 operator 配置的操作符
    // 忽略客户端传入的任何操作符，防止构造请求绕过查询限制
    boolean lockOperator() default false;

    // 从搜索条件填充新增表单（2.5.0+）：在列表页点「新增」时，用搜索栏中该字段的「等于」条件预填新记录
    boolean fillAdd() default false;

}
```

**指定默认操作符示例（2.0.2+）：**

```java
@EruptField(
    views = @View(title = "名称"),
    edit = @Edit(title = "名称", search = @Search(operator = QueryExpression.EQ))
)
private String name;
```

**锁定操作符示例（2.1.1+）：**

```java
@EruptField(
    views = @View(title = "状态"),
    edit = @Edit(title = "状态", search = @Search(operator = QueryExpression.EQ, lockOperator = true))
)
private String status;
```

:::tip
`vague` 属性已在 2.0.0 中移除，高级搜索（范围查询、模糊匹配等）现为各组件的默认行为，无需额外配置。
:::

## fillAdd 从搜索条件填充新增 <Badge type="tip" text="v2.5.0+" />

字段标记 `fillAdd = true` 后，若搜索栏中该字段有一个**等于（`EQ`）**条件，在列表页点「新增」时，新记录的该字段会预先填入这个值——按某个值筛选出的列表里新增的记录，天然就带上这个值。

```java
@EruptField(
    views = @View(title = "渠道"),
    edit = @Edit(title = "渠道", type = EditType.CHOICE,
                 choiceType = @ChoiceType(vl = {
                     @VL(value = "online",  label = "线上"),
                     @VL(value = "offline", label = "线下")
                 }),
                 search = @Search(fillAdd = true))
)
private String channel;
```

- 只取「等于」条件，范围、模糊、`IN` 等其他操作符的条件不会填入
- 预填的值覆盖在字段默认值之上，用户仍可在表单中修改
- 填充完全在前端完成，服务端只下发这个开关

## notNull 必填搜索项

`notNull = true` 的字段必须带搜索条件才能查询，未填写时提示「xxx 必填」。

- 2.5.0 起，「为空（`NULL`）/ 不为空（`NOT_NULL`）」条件本身不带值，也算作已填写
- 多选条件（如 `IN`）选了空集合同样视为未填写；提示以消息（而非错误）形式出现
- 2.5.0 起，必填条件尚未填写时，进入页面或刷新不会发起查询、也不提示，只有用户主动查询时才提示

## 颜色字段搜索 <Badge type="tip" text="v2.5.0+" />

`EditType.COLOR` 字段现在也可以开启 `@Search`，搜索栏中使用颜色选择器作为条件。

## 多选搜索 IN / NOT_IN <Badge type="tip" text="v2.1.1+" />

选择类字段（`CHOICE`）、引用类字段（`REFERENCE_TABLE`、`REFERENCE_TREE`）在搜索栏中选择 `IN` / `NOT_IN` 操作符后，支持多选取值，一次查询命中多个选项。

## QueryExpression 搜索操作符

`QueryExpression` 枚举用于 `DataProxy.beforeFetch` 中构造 `Condition` 对象，也是前端搜索条件传至后端时使用的操作符类型。

![搜索操作符](/annotation/search-operators.png)

| 操作符 | 说明 |
|--------|------|
| `EQ` | 等于 |
| `NEQ` | 不等于 |
| `GT` | 大于（2.0.0+） |
| `GTE` | 大于等于（2.0.0+） |
| `LT` | 小于（2.0.0+） |
| `LTE` | 小于等于（2.0.0+） |
| `LIKE` | 模糊匹配（包含） |
| `NOT_LIKE` | 不包含 |
| `RANGE` | 范围查询（区间） |
| `IN` | 在集合中 |
| `NOT_IN` | 不在集合中（2.0.0+） |
| `NULL` | 为空 |
| `NOT_NULL` | 不为空 |

**在 `beforeFetch` 中使用示例：**

```java
@Override
public String beforeFetch(List<Condition> conditions) {
    // 过滤掉特定状态
    conditions.add(new Condition("status", "deleted", QueryExpression.NOT_IN));
    return null;
}
```
