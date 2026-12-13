# 表单校验（validate） <Badge type="tip" text="1.13.1+" />

`validate` 在新增、修改保存前触发，专用于数据校验：校验不通过时抛出 `EruptException`（或其子类 `EruptApiErrorTip`），操作将被拒绝，错误信息提示给用户。

## 代码示例

```java
@Service
public class EruptTestDataProxy implements DataProxy<EruptTest> {

    @Override
    public void validate(EruptTest model) throws EruptException {
        if ("张三".equals(model.getName())) {
            throw new EruptApiErrorTip("名称禁止为张三！");
        }
        if (model.getEndDate().before(model.getStartDate())) {
            throw new EruptApiErrorTip("结束时间不能早于开始时间");
        }
    }

}
```

## validate() 与 before* 的区别

| | `validate()` | `beforeAdd()` / `beforeUpdate()` |
|---|---|---|
| 用途 | 数据校验，不通过则拒绝操作 | 在保存前修改数据或执行业务逻辑 |
| 适用版本 | 1.13.1+ | 全版本 |
| 推荐场景 | 格式校验、业务规则校验 | 自动填充字段、调用外部服务 |

```java
@Override
public void validate(EruptTest model) throws EruptException {
    // 推荐：用于纯校验逻辑，不修改数据
    if (model.getEndDate().before(model.getStartDate())) {
        throw new EruptApiErrorTip("结束时间不能早于开始时间");
    }
}

@Override
public void beforeAdd(EruptTest model) {
    // 推荐：用于修改/补充数据
    model.setCreateBy(getCurrentUser());
}
```

## 服务端强制校验声明的限制 <Badge type="tip" text="v2.4.0+" />

2.4.0 起，编辑表单在注解里声明的限制**在服务端同样生效**（`EruptValueValidator`），不再只依赖页面控件：直接调用接口、单元格编辑、批量编辑、Excel 导入提交的值，都按同一套规则检查，不通过时提示字段名与非法值。

| 组件 | 校验内容 |
|---|---|
| `INPUT` | 长度不超过 `@InputType(length)` |
| `NUMBER` | `@NumberType(min / max)`，只在显式声明时才限制 |
| `SLIDER` | `@SliderType(min / max)` |
| `RATE` | `0 ~ count`，只有 `allowHalf = true` 才允许半星 |
| `TAGS` | 数量不超过 `maxTagCount`；`allowExtension = false` 时每个标签必须来自 `tags` 或 `fetchHandler` |
| `DATE` | `pickerMode` 为 `FUTURE` / `HISTORY` 的方向限制，以及 `min` / `max` 区间 |
| `CHOICE` / `MULTI_CHOICE` | 值必须在选项内，见 [服务端选项校验](/zh/field-types/choice#服务端选项校验) |
| `TAB_TABLE_ADD` | 每一行按子模型自身的规则检查：必填、正则、XSS、子模型的 `DataProxy.validate`，再套用上表 |

- 只检查**本次提交中出现**的字段，因此单元格编辑只检查那一个字段
- 修改时，与库中已存值相同的值直接通过：规则收紧（选项下线、上限调低）之前存的老数据不会阻塞该记录其他字段的修改
- 这层校验在字段规则与 `DataProxy.validate` 通过之后执行，业务规则仍写在 `validate` 中（顺序见下节）

```java
@EruptField(
    edit = @Edit(title = "折扣", type = EditType.NUMBER,
                 numberType = @NumberType(min = 0, max = 100))
)
private Integer discount; // 接口提交 120 同样被拒绝
```

## 一次报告所有不通过的字段 <Badge type="tip" text="v2.5.0+" /> {#field-errors}

2.5.0 起，保存被拒绝时服务端**一次性列出所有不通过的字段**，编辑表单逐个标红并把提示写在字段下方，第一个出错的字段会被滚动到可见位置（所在的步骤、分组会自动展开）；顶部提示仍然显示第一条信息，并以 `(+N)` 标出其余条数。字段值一旦修改，它的标记即消失。

### 响应结构：R.errors

```json
{
  "success": false,
  "message": "价格 不能为空",
  "errors": [
    { "field": "price", "message": "价格 不能为空" },
    { "field": "address.city", "message": "城市 不能为空" }
  ]
}
```

- `errors` 按表单顺序每个字段一条；`message` 仍是第一条，只读 `message` 的调用方不受影响；没有字段错误时 `errors` 不出现在 JSON 中
- `field` 为字段名；`COMBINE` 内部字段用点号路径（`address.city`）；`MULTI_FORM` / `TAB_TABLE_ADD` 只以表格字段本身出现一次，信息中注明第一处出错的行；`field` 为 null 表示针对整条记录的错误

### 校验顺序

1. **字段规则**：必填、正则、数字、长度、XSS 以及嵌套表单的规则，一次报告所有不通过的字段（命中 XSS 立即终止）
2. **`DataProxy.validate`**：只在字段规则全部通过后执行（跨字段规则要读其他字段），报告一个错误
3. **声明的限制**（上节 `EruptValueValidator`）：同样一次报告所有不通过的字段

同时含有第 1 类和第 3 类错误的表单，修正前者后再提交会看到后者。

### 在 validate 中指明字段：EruptFieldException

在 `DataProxy#validate` 中抛出 `EruptFieldException`，错误就会落到指定字段上，而不只是一条顶部提示：

```java
@Override
public void validate(Product model) {
    if (model.getPrice().compareTo(model.getCost()) < 0) {
        throw EruptFieldException.of(Product::getPrice, "售价不能低于成本");
    }
}
```

`EruptFieldException`（`xyz.erupt.core.exception`）继承自 `EruptException`，也可用 `new EruptFieldException("address.city", "...")` 直接写路径。抛出普通 `EruptException` / `EruptApiErrorTip` 时行为与以前相同。
