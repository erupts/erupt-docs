# 标签选择 TAGS

标签形式的多选组件，适合打标签、分类等场景，支持静态标签列表和动态获取。

![tags](/field-types/tags.png)

## 基础用法

```java
@EruptField(
    edit = @Edit(title = "技术栈", type = EditType.TAGS,
                 tagsType = @TagsType(tags = {"Java", "Python", "Go"}, allowExtension = false))
)
private String techStack;
```

## 动态列表 <Badge type="tip" text="MyModel 2.0.0+" />

字段声明：

```java
@EruptField(
    views = @View(title = "标签"),
    edit = @Edit(title = "标签", type = EditType.TAGS,
                 tagsType = @TagsType(
                     fetchHandler = MyTagsFetchHandler.class
                 ))
)
private String tags;
```

实现 `TagsFetchHandler<T>` 提供选项。泛型 `T` 为当前 Erupt 实体类，可通过 `model` 读取同表单其他字段值实现联动：

```java
@Component
public class MyTagsFetchHandler implements TagsFetchHandler<MyModel> {

    @Override
    public List<String> fetchTags(MyModel model, String[] params) {
        // model 为当前表单对象，可读取其他字段值进行联动过滤
        String type = model.getType();
        return tagService.findByType(type);
    }

}
```

## 绑定数组或列表 <Badge type="tip" text="v2.5.0+" />

TAGS 字段除了 `String`，还可以绑定 `String[]` 或 `List<String>`：值以 JSON 数组传输，`joinSeparator` 不再生效。在 JPA 中用 `@JdbcTypeCode(SqlTypes.JSON)` 把它存为 JSON，由数据库方言决定列类型（`jsonb`、`json`，没有 JSON 类型的数据库则使用字符列）：

```java
@JdbcTypeCode(SqlTypes.JSON)
@EruptField(
    views = @View(title = "技术栈"),
    edit = @Edit(title = "技术栈", type = EditType.TAGS, search = @Search(false))
)
private List<String> stack;
```

:::warning
JSON 列不支持 `LIKE`，因此这类字段无法按标签搜索，请设置 `search = @Search(false)`（或不配置 `search`）。
:::

## 配置项

```java
public @interface TagsType {

    String joinSeparator() default "[]"; // 存储格式：默认 "[]" 为 JSON 数组（如 ["A","B"]），可改为 "," 等字符作为分隔符

    boolean allowExtension() default true; // 是否允许用户输入自定义标签

    int maxTagCount() default 9999; // 最多可选标签数量

    String[] tags() default {}; // 静态标签列表

    String[] fetchHandlerParams() default {}; // 传递给 fetchHandler 的参数

    Class<? extends TagsFetchHandler>[] fetchHandler() default {}; // 动态标签来源

}
```

> **2.0.0+**：编辑表单中 TAGS 字段旁新增刷新按钮，可按需重新拉取动态标签列表。

