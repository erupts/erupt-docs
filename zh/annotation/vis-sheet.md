# 电子表格视图 SHEET

把模型的记录摊成一张可编辑的电子表格：每个单元格就是编辑表单里该字段自己的组件，改完一行点保存即可，适合字典、配置项、价目表这类需要成批录入、逐行修改的数据。配合 `@Vis(type = Vis.Type.SHEET)` 使用，无需额外配置。

> **2.5.0 及以上版本支持**

![电子表格视图](/annotation/vis-sheet.png)

## 完整示例

```java
@Entity
@Table(name = "t_price")
@Erupt(
    name = "价目表",
    vis = {
        @Vis(code = "sheet", title = "表格编辑", type = Vis.Type.SHEET)
    }
)
public class Price extends BaseModel {

    @EruptField(
        views = @View(title = "商品"),
        edit = @Edit(title = "商品", notNull = true)
    )
    private String product;

    @EruptField(
        views = @View(title = "单价"),
        edit = @Edit(title = "单价", notNull = true)
    )
    private BigDecimal price;

    @EruptField(
        views = @View(title = "状态"),
        edit = @Edit(title = "状态", type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "on",  label = "上架"),
            @VL(value = "off", label = "下架")
        }))
    )
    private String status;

    @EruptField(
        views = @View(title = "生效日期"),
        edit = @Edit(title = "生效日期")
    )
    private Date effectiveDate;

}
```

`SHEET` 没有对应的 `xxxView` 配置项，列由 `fieldVisibility` + `fields` 控制，与其他视图一致。

## 编辑与保存

- 单元格使用编辑表单的同一套组件（下拉选择、日期、开关、引用、标签、颜色等），值的校验与表单一致；正在编辑的文本框会伸出单元格显示全部内容（单行文本向右、多行文本向下覆盖相邻格），离开后恢复；行高与表格共用工具栏的[行高设置](/zh/guide/ui#行高与密度)，[OnChange 切换的控件](/zh/annotation/on-change#edit-expr)同样在单元格里生效
- 修改过的单元格会被标记，该行出现**保存 / 重置**按钮；保存时把整条记录按编辑弹窗的方式提交，因此**校验、`DataProxy` 钩子、审批流程全部照常生效**
- 末尾可直接新增行，新行在保存前只是草稿；若某个必填字段没有对应的单元格（如下文的大组件），则改为打开新增弹窗
- 页面底部栏汇总未保存的行数，提供**全部保存 / 全部重置**，并显示数据的更新时间（如「刚刚更新」），点击即可刷新
- 行、列沿用模型的权限：没有修改权限的行只读，表格的行操作按钮照常出现在操作列

### 哪些字段可以在单元格里编辑

| 类别 | 组件类型 |
|------|----------|
| 单元格内编辑 | `INPUT`、`NUMBER`、`CHOICE`、`MULTI_CHOICE`、`BOOLEAN`、`DATE`、`REFERENCE_TABLE`、`REFERENCE_TREE`、`AUTO_COMPLETE`、`TAGS`、`PASSWORD`、`COLOR`、`ICON`、`RATE`、`SLIDER`、`TEXTAREA`（单元格内显示为单行） |
| 单元格内上传 / 预览 | `ATTACHMENT` |
| 不进单元格，由该行的编辑弹窗修改 | 富文本、代码编辑器、地图等大组件，以及 `TAB_TABLE_ADD`、`TAB_TABLE_REFER`、`TAB_TREE`、`COMBINE`、`TPL` |
| 不显示 | `DIVIDE`、`GROUP`、`CALLOUT`、`EMPTY`、`HIDDEN` 等布局类组件 |

## 像电子表格一样操作

- **选区**：拖动鼠标、按住 Shift 或使用方向键选中一片单元格
- **复制 / 剪切 / 粘贴**：以 TSV 格式复制、剪切；可直接粘贴从 Excel 等表格软件复制的内容，超出最后一行的部分自动追加为新行
- **清空**：Delete 键清空选区
- **填充柄**：拖动选区右下角向下填充，数字会按序列继续递增
- **撤销 / 重做**：支持多步撤销与重做
- **固定表头**：表格铺满页面，行在固定的表头下滚动
- **拖拽排序**：模型声明了 [@DragSort](/zh/annotation/drag-sort) 时，可通过行号左侧的拖拽手柄调整顺序
- **条件着色**：工具栏的「条件着色」可按字段条件给整行或单元格上色，规则保存在当前浏览器，按模型区分

## 其他入口

- **表格编辑**：普通表格视图的工具栏有「表格编辑」按钮（需要修改权限），可把当前页切换为电子表格；勾选行后的批量操作里另有「批量设值」，用于把选中行的某个字段设为同一个值
- **电子表格菜单**：菜单类型选择「编辑表视图」（`sheet`），类型值填写 Erupt 类名，打开后整页即为电子表格，详见 [菜单管理](/zh/modules/erupt-upms/menu)。内置的**数据字典**与**字典项**菜单默认就是电子表格
- **保存的视图**：用户可在表格上把布局切换为「电子表格」并保存为视图，详见 [保存的视图](/zh/annotation/vis#保存的视图)

:::tip
电子表格沿用列表分页。为了让上百行的页面也能流畅滚动，行先以纯文本显示，接近视口时才读取完整记录、在鼠标移入或开始编辑时挂载组件；同一时间进入视口的行通过 `POST /erupt-api/data/batch/{erupt}` 一次读取。自定义 `IEruptDataService` 的数据源可覆写 `findDataByIds` 用一次查询返回多条记录，未覆写时默认逐条调用 `findDataById`。
:::
