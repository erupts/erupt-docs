# OnChange 字段联动 <Badge type="tip" text="1.13.2+" />

根据用户在表单中的输入实时联动其他字段：既可以**修改其他字段的值**，也可以**动态调整其他字段的 `@Edit` 注解配置**（如标题、描述、必填等）。

## 基础用法

在字段的 `@Edit` 注解中通过 `onchange` 属性绑定处理类：

```java
@Erupt(name = "DEMO")
@Table(name = "t_demo")
@Entity
@Getter
@Setter
public class Demo extends BaseModel {

    @EruptField(
        views = @View(title = "Text"),
        edit = @Edit(title = "Text", onchange = DemoInputChange.class)
    )
    private String input;

    @EruptField(
        views = @View(title = "Text 2"),
        edit = @Edit(title = "Text 2", readonly = @Readonly)
    )
    private String input2;

}
```

```java
public class DemoInputChange implements OnChange<Demo> {

    // 通过表单 A 的变化，动态修改表单 B 的值
    @Override
    public Map<String, Object> populateForm(Demo demo, String[] params) {
        Map<String, Object> map = new HashedMap<>();
        map.put(LambdaSee.field(Demo::getInput2), demo.getInput());
        return map;
    }

    // 通过表单 A 的变化，动态修改表单 B 的注解配置
    @Override
    public Map<String, String> buildEditExpr(Demo demo, String[] params) {
        return Map.of(LambdaSee.field(Demo::getInput2),
                "edit.title = '" + demo.getInput() + "';" +
                    "edit.desc = '" + demo.getInput() + "';");
    }
}
```

## OnChange 接口定义

```java
public interface OnChange<MODEL> {

    // 根据用户输入联动其他表单，Key 表单字段名
    Map<String, Object> populateForm(MODEL model, String[] params);

    // 根据用户输入动态调整不同的字段的 @Edit 注解配置，可用变量：edit，语法 JS
    Map<String, String> buildEditExpr(MODEL model, String[] params);

}
```

## 综合示例：字段显隐 + 数据联动

选择订单类型后，自动填充折扣率，并按类型显示 VIP 等级或团购人数：

```java
@Erupt(name = "订单")
@Table(name = "t_order")
@Entity
@Getter
@Setter
public class Order extends BaseModel {

    @EruptField(
            views = @View(title = "订单类型"),
            edit = @Edit(
                    title = "订单类型",
                    type = EditType.CHOICE,
                    choiceType = @ChoiceType(vl = {
                            @VL(value = "normal", label = "普通订单"),
                            @VL(value = "vip", label = "VIP 订单"),
                            @VL(value = "group", label = "团购订单")
                    }),
                    notNull = true,
                    onchange = OrderTypeOnChange.class
            )
    )
    private String orderType;

    @EruptField(
            views = @View(title = "商品名称"),
            edit = @Edit(title = "商品名称", notNull = true)
    )
    private String productName;

    @EruptField(
            views = @View(title = "数量"),
            edit = @Edit(title = "数量", type = EditType.NUMBER, notNull = true)
    )
    private Integer quantity;

    @EruptField(
            views = @View(title = "VIP 等级"),
            edit = @Edit(title = "VIP 等级", type = EditType.CHOICE,
                    choiceType = @ChoiceType(vl = {
                            @VL(value = "1", label = "银卡"),
                            @VL(value = "2", label = "金卡"),
                            @VL(value = "3", label = "钻石卡")
                    })
            )
    )
    private String vipLevel;

    @EruptField(
            views = @View(title = "团购人数"),
            edit = @Edit(title = "团购人数", type = EditType.NUMBER)
    )
    private Integer groupSize;

    @EruptField(
            views = @View(title = "折扣率"),
            edit = @Edit(title = "折扣率", type = EditType.NUMBER, readonly = @Readonly)
    )
    private BigDecimal discount;

}
```

```java
@Component
public class OrderTypeOnChange implements OnChange<Order> {

    @Override
    public Map<String, Object> populateForm(Order order, String[] params) {
        // 根据订单类型自动填充折扣率
        BigDecimal discount = switch (String.valueOf(order.getOrderType())) {
            case "vip" -> new BigDecimal("0.85");
            case "group" -> new BigDecimal("0.80");
            default -> BigDecimal.ONE;
        };
        return Map.of(LambdaSee.field(Order::getDiscount), discount);
    }

    @Override
    public Map<String, String> buildEditExpr(Order order, String[] params) {
        // 根据订单类型控制字段显隐：判断在服务端完成，只把 true / false 拼进表达式
        String type = order.getOrderType();
        return Map.of(
                LambdaSee.field(Order::getVipLevel), "edit.show = " + "vip".equals(type) + ";",
                LambdaSee.field(Order::getGroupSize), "edit.show = " + "group".equals(type) + ";"
        );
    }
}
```

## 按其他字段切换控件 EditExpr <Badge type="tip" text="2.5.0+" /> {#edit-expr}

一个字段的控件可以跟着另一个字段变：例如配置项选「数字」时值用数字框，选「颜色」时用取色器，选「列表」时用标签输入。`xyz.erupt.core.util.EditExpr` 生成对应的表达式，`buildEditExpr` 直接返回即可，无需手写 JS：

| 方法 | 作用 |
| --- | --- |
| `EditExpr.type(EditType.NUMBER)` | 换成该类型的控件，使用该类型的默认配置 |
| `EditExpr.like(Shapes::getAmount)` | 换成另一个字段声明的控件：类型以及该类型的配置（如 `dateType`、`tagsType`），该字段可以属于任意类，只用来描述控件 |
| `EditExpr.like(edit)` | 同上，直接传入一个 `@Edit` |
| `EditExpr.desc("...")` | 改写字段下方的提示文字（按原样显示，需已是用户的语言） |
| `EditExpr.all(...)` | 依次应用多个表达式 |

```java
public class ValueShape implements OnChange<Setting> {

    // 只用来描述控件的字段，不需要是实体
    @EruptField(edit = @Edit(title = "值", type = EditType.TAGS, tagsType = @TagsType(joinSeparator = ",")))
    private String many;

    @Override
    public Map<String, String> buildEditExpr(Setting setting, String[] params) {
        String expr = "LIST".equals(setting.getType())
                ? EditExpr.like(ValueShape::getMany)
                : EditExpr.type(EditType.INPUT);
        return Map.of(LambdaSee.field(Setting::getValue), expr);
    }
}
```

- 表单与[表格视图 SHEET](/zh/annotation/vis-sheet) 都会原地换掉控件；因为旧值属于旧控件，切换后该字段会被清空。打开已有记录时保留原值，并直接以记录对应的控件显示
- 字段本身仍是一列文本：数字、开关、日期、标签按各自控件的写法存储，键值对存为 JSON
- [Erupt Config](/zh/modules/erupt-config#配置项) 的配置项与 erupt-iam 数据权限的[字段条件](/zh/modules/pro/erupt-iam/#字段条件)就是这样实现的

:::warning
- `buildEditExpr` 返回的表达式会在浏览器中以 JS 执行，不要把用户输入直接拼进表达式，应在服务端完成判断后只拼接确定的值（如上例的 `true` / `false`）。
- 使用 `buildEditExpr` 控制字段显隐时，不要对同一字段再使用 [@Dynamic](/zh/annotation/dynamic)，否则可能导致前端循环触发 onchange 请求。
:::

:::tip 相关能力
- 下拉选项级联过滤见 [CHOICE 单选](/zh/field-types/choice) 的 `ChoiceFetchHandler.fetchFilter` 与 `dependField`
- 表单显隐、禁用等条件控制见 [@Dynamic 动态控制](/zh/annotation/dynamic)
:::
