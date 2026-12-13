# 矩阵视图 MATRIX

把记录按两个字段透视成一张矩阵：一个字段的每个取值是一行，另一个字段的每个取值是一列，行列交叉的单元格显示并编辑该位置那条记录的第三个字段。适合排班表、角色 × 权限、产品 × 区域定价这类「两个维度确定一条记录」的数据。配合 `@Vis(type = Vis.Type.MATRIX)` 使用。

> **2.5.0 及以上版本支持**

![矩阵视图](/annotation/vis-matrix.png)

## 完整示例

```java
@Entity
@Table(name = "t_duty")
@Erupt(
    name = "排班",
    vis = {
        @Vis(
            code = "matrix",
            title = "排班矩阵",
            type = Vis.Type.MATRIX,
            matrixView = @MatrixView(
                rowField    = "staff",
                columnField = "weekday",
                valueField  = "shift"
            )
        )
    }
)
public class Duty extends BaseModel {

    @EruptField(
        views = @View(title = "员工"),
        edit = @Edit(title = "员工", notNull = true, type = EditType.CHOICE,
                     choiceType = @ChoiceType(fetchHandler = StaffChoiceFetchHandler.class))
    )
    private String staff;

    @EruptField(
        views = @View(title = "星期"),
        edit = @Edit(title = "星期", notNull = true, type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "1", label = "周一"), @VL(value = "2", label = "周二"), @VL(value = "3", label = "周三"),
            @VL(value = "4", label = "周四"), @VL(value = "5", label = "周五")
        }))
    )
    private String weekday;

    @EruptField(
        views = @View(title = "班次"),
        edit = @Edit(title = "班次", type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "day",   label = "白班", color = "#52c41a"),
            @VL(value = "night", label = "夜班", color = "#1677ff")
        }))
    )
    private String shift;

}
```

## @MatrixView 属性说明

```java
public @interface MatrixView {

    String rowField();              // 行字段（必填）

    String columnField();           // 列字段（必填）

    String valueField() default ""; // 单元格字段；为空时单元格是一个勾选框

}
```

| 属性名 | 描述 |
|--------|------|
| `rowField` | 行字段名（必填），它的每个取值是一行 |
| `columnField` | 列字段名（必填），它的每个取值是一列 |
| `valueField` | 单元格显示与编辑的字段。为空时单元格是**勾选框**：勾上即新增一条该行列组合的记录，取消即删除 |

## 行与列

- 行、列列出字段的**全部选项**，而不只是已存储的值：`CHOICE` 取 `vl` 或 `fetchHandler` 返回的选项（支持 `dependField` 联动），`BOOLEAN` 取是 / 否两项；未设置的组合显示为空单元格
- 其他类型的字段没有选项列表，行 / 列取记录中实际出现的值
- 记录中存在但不在选项里的值会追加在末尾，不会有记录被遗漏
- 矩阵左上角的「行列对调」图标可交换行与列

## 单元格编辑

单元格的编辑方式由 `valueField` 的类型决定：

| `valueField` | 单元格 |
|--------------|--------|
| 为空 | 勾选框，表示该行列组合的记录是否存在 |
| `CHOICE` / `BOOLEAN` | 点击弹出选项菜单，显示选项的标签与颜色 |
| 其他类型 | 点击后直接输入文本 |

- **填写空单元格**：新增一条记录（行字段、列字段、单元格字段加上搜索条件固定的字段）
- **修改单元格**：只保存 `valueField` 这一个字段
- **清空单元格**：删除该记录，提示中可一键撤销
- **整行 / 整列**：点击行头或列头可把整行 / 整列设为同一个值、全部勾选或全部清除（清除前会确认）
- 修改立即显示在界面上，服务端拒绝时自动恢复
- 新增、修改、删除分别受模型的 `add`、`edit`、`delete` 权限约束；没有任何选项可选的空单元格不可编辑

## 一个单元格对应一条记录

只有当表单中**除行、列、单元格字段以外的每个必填字段**都被搜索条件（或左树）固定时，一个单元格才唯一对应一条记录。在此之前，矩阵会提示「请先选择：xxx」，要求先在搜索栏选定这些字段。若搜索条件仍不能区分多条记录，落在同一单元格的多条记录只显示、不可编辑。

因此矩阵视图默认展开搜索栏，并隐藏工具栏的「新增」与「表格编辑」——记录的新增与修改都在单元格里完成。

:::info
矩阵视图与看板、日历一样，会一次性加载查询结果的全部记录并隐藏分页器。
:::
