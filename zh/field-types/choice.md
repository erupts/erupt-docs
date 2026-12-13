# 单选 CHOICE

下拉单选框，支持静态枚举值和动态从后端获取选项。

![choice-select](/field-types/choice-select.png)
![choice-radio](/field-types/choice-radio.png)

## 基础用法

```java
@EruptField(
    edit = @Edit(
        title = "选择器",
        type = EditType.CHOICE,
        choiceType = @ChoiceType(
            vl = {
                @VL(label = "字母A", value = "A", color = "#0f0"),
                @VL(label = "字母B", value = "B", disable = true),
                @VL(label = "字母C", value = "C"),
            }
        )
    )
)
private String choice;
```

## 枚举字段即下拉框 <Badge type="tip" text="v2.4.0+" />

字段类型是 Java 枚举时，不写 `type` 也不写 `vl`，Erupt 直接把它推断为 `CHOICE`，选项为枚举常量：存储值是常量名，显示文本是常量名经 i18n 翻译后的结果。

```java
public enum OrderStatus { PENDING, PAID, SHIPPED }

@EruptField(
    views = @View(title = "状态"),
    edit = @Edit(title = "状态") // 推断为 CHOICE，选项 PENDING / PAID / SHIPPED
)
private OrderStatus status;
```

`@ChoiceType` 声明了 `vl` 或 `fetchHandler` 时以声明为准，枚举常量不再参与。其他类型的推断规则见 [自动推测 AUTO](/zh/field-types/auto#按-java-类型推断)。

## 动态列表 <Badge type="tip" text="MyModel 2.0.0+" />

实现 `ChoiceFetchHandler<T>` 接口，从数据库或任意来源动态生成选项。泛型 `T` 为当前 Erupt 实体类（约定命名为 `MyModel`），可在 `fetchFilter` 方法中读取同表单其他字段的值实现联动：

```java
@EruptField(
    edit = @Edit(title = "城市", type = EditType.CHOICE,
                 choiceType = @ChoiceType(fetchHandler = CityFetchHandler.class))
)
private String city;
```

```java
@Component
public class CityFetchHandler implements ChoiceFetchHandler<MyModel> {

    @Override
    public List<VLModel> fetch(String[] params) {
        // 页面初始加载时调用，返回全量选项
        return cityService.findAll().stream()
            .map(c -> new VLModel(c.getCode(), c.getName()))
            .collect(toList());
    }

    @Override
    public List<VLModel> fetchFilter(MyModel model, String[] params) {
        // dependField 指定的字段值变化时触发，model 为当前整个表单对象
        String province = model.getProvince();
        return cityService.findByProvince(province).stream()
            .map(c -> new VLModel(c.getCode(), c.getName()))
            .collect(toList());
    }

}
```

:::tip
- `fetch` 在下拉框初始化时调用
- `fetchFilter` 在 `dependField` 指定的字段值变化时触发，`model` 为当前整个表单对象，可访问任意字段
- 通过 `@ChoiceType(dependField = "province")` 声明监听的联动字段
:::

### 子表行跟随主表字段 <Badge type="tip" text="2.5.0+" /> {#parent-depend}

一对多子表（`TAB_TABLE_ADD`）里某一行的选项，也可以跟随**子表所在表单**的字段：在字段名前加 `ChoiceType.PARENT`（即 `$parent.`），并重写带 `parent` 参数的 `fetchFilter`，`parent` 是主表单当前的对象：

```java
// 明细行的「产品」随订单的「门店」过滤
@EruptField(edit = @Edit(title = "产品", type = EditType.CHOICE,
        choiceType = @ChoiceType(fetchHandler = ProductFetch.class, dependField = ChoiceType.PARENT + "store")))
private String product;
```

```java
public class ProductFetch implements ChoiceFetchHandler<OrderItem> {

    @Override
    public List<VLModel> fetch(String[] params) {
        return productService.all();
    }

    @Override
    public List<VLModel> fetchFilter(OrderItem item, Object parent, String[] params) {
        return parent instanceof Order order ? productService.ofStore(order.getStore()) : List.of();
    }
}
```

主表单的该字段变化时，每一行的选项随之刷新；服务端[校验选项](#服务端选项校验)时同样带上主表单。`choice-item-filter` 等组件接口的请求体中，主表单以 `$parent: {erupt, data}` 随行数据一起提交。

## 字典选项

`erupt-upms` 内置了两个基于**字典管理**的 `ChoiceFetchHandler` 实现，无需自行编写 Handler 即可将字典项作为下拉选项，通过 `fetchHandlerParams` 传入字典编码：

| Handler | 选项存储值（value） | 选项显示文本（label） |
|---|---|---|
| `DictChoiceFetchHandler` | 字典项 **id** | 字典项名称 |
| `DictCodeChoiceFetchHandler` | 字典项 **编码 code** | 字典项名称 |

```java
@EruptField(
    views = @View(title = "学历"),
    edit = @Edit(title = "学历", type = EditType.CHOICE,
                 choiceType = @ChoiceType(
                     fetchHandler = DictCodeChoiceFetchHandler.class,
                     fetchHandlerParams = "education" // 字典编码
                 ))
)
private String education;
```

:::tip
- `fetchHandlerParams[0]`：字典编码（必填），对应字典管理中的 `code`
- `fetchHandlerParams[1]`：可选，缓存时长（毫秒），默认 `3000`，如 `fetchHandlerParams = {"education", "60000"}`
- 选项按字典项的 `sort` 字段排序，结果走 LRU 缓存
- 建议优先使用 `DictCodeChoiceFetchHandler`，以编码存储的值不受字典项 id 变化影响
:::

## 配置项

```java
public @interface ChoiceType {

    Type type() default Type.SELECT; // 展示方式

    VL[] vl() default {};            // 静态选项列表

    String[] fetchHandlerParams() default {}; // 传递给 fetchHandler 的参数

    Class<? extends ChoiceFetchHandler>[] fetchHandler() default {}; // 动态选项来源

    String dependField() default ""; // 联动字段名（本表字段）

    boolean validate() default true; // 服务端校验提交值是否在选项内（2.4.0+）

    enum Type {
        SELECT, // 下拉选择（默认）
        RADIO,  // 单选按钮组
    }

}
```

## 服务端选项校验 <Badge type="tip" text="v2.4.0+" />

`erupt.choice-validate` **默认开启**：新增、修改、单元格编辑与 Excel 导入时，服务端会把每个 `CHOICE` / `MULTI_CHOICE` 字段的提交值与**用户实际能看到的选项**比对，不在其中的值被拒绝，并提示字段名与非法值。所谓能看到的选项，即 `vl`、枚举常量、`fetchHandler.fetch` 的返回，以及 `dependField` 联动时用提交表单调用 `fetchFilter` 的返回。

- 修改时，与库中已存值相同的值直接通过：旧记录里已下线的选项不会卡住其他字段的修改
- `disable = true` 的选项不能作为新值提交
- 没有声明任何选项（无 `vl`、无 `fetchHandler`、也不是枚举）的字段不做校验

个别字段确实会存选项之外的值时，按字段关闭：

```java
@EruptField(
    edit = @Edit(title = "来源", type = EditType.CHOICE,
                 choiceType = @ChoiceType(validate = false, vl = {
                     @VL(value = "web", label = "网页"),
                     @VL(value = "app", label = "App"),
                 }))
)
private String source; // 还会由接口写入其他来源码
```

全局关闭在 `application.yml` 中设置 `erupt.choice-validate=false`，见 [配置项](/zh/guide/configuration)。

## @VL 选项属性

`@VL` 注解用于在 `ChoiceType.vl` / `MultiChoiceType.vl` 中静态声明选项，`VLModel` 是其对应的动态返回类型。

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `value` | `String` | 必填 | 选项存储值 |
| `label` | `String` | 必填 | 选项显示文本 |
| `color` | `String` | `""` | 选项颜色（十六进制，如 `#f00`） |
| `disable` | `boolean` | `false` | 是否禁用该选项（不可选择） |
| `desc` | `String` | `""` | 选项描述（鼠标悬停提示） |
| `extra` | `String` | `""` | 自定义扩展值，可在 `VLModel.extra` 中读取 |

`VLModel` 动态构建示例：

```java
new VLModel("1", "启用")                          // value + label
new VLModel("2", "禁用", true)                    // 禁用选项
new VLModel("3", "待审核", "等待管理员审核")        // 带描述
new VLModel("4", "已拒绝", "审核不通过", "#f00", false) // 完整构造
```

