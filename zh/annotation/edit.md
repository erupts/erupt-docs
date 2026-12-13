# @Edit

配置字段在新增/编辑表单中的行为，包括组件类型、是否必填、搜索、只读等。

## 属性说明

| 属性名 | 描述 |
|--------|:----:|
| `title` | 表单标签名称 |
| `desc` | 描述说明 |
| `notNull` | 是否必填，默认 `false` |
| `show` | 是否显示，默认 `true` |
| `placeHolder` | 输入框占位提示文字 |
| `colSpan` | 字段在表单中占几列，取值 1～3，默认 `1`（2.5.0+），详见下方 [colSpan 跨列](#colspan-跨列) |
| `type` | 组件类型，默认 `AUTO`，详见下方类型表 |
| `search` | 搜索配置，详见 [@Search](/zh/annotation/search) |
| `readonly` | 只读配置，详见 [@Readonly](/zh/annotation/dynamic) |
| `ifRender` | 动态控制是否渲染（`ExprBool`），详见 [ifRender 动态渲染](/zh/annotation/if-render) |
| `dynamic` | 根据其他字段值动态控制当前组件状态，详见 [@Dynamic](/zh/annotation/dynamic) |
| `onchange` | 值变更联动（1.13.2+），详见 [OnChange](/zh/annotation/on-change) |
| `onchangeParams` | 传递给 `onchange` 处理器的参数（`String[]`），可在 OnChange 接口中读取 |
| `orderBy` | 排序规则，HQL order by 语法；仅当字段为关联对象时可用 |
| `filter` | 过滤条件，HQL where 语法；仅当字段为关联对象时可用 |
| `prompt` | AI 提示词，2.0.0 新增。erupt-ai 工具调用时注入字段级上下文，同时作为 [表单 AI 写作助手](/zh/modules/erupt-ai/writing-assistant)的字段级写作指引 |
| `cellEdit` | 是否允许在表格中直接编辑该字段，默认 `true`（2.2.0+），详见 [@Power cellEdit](/zh/annotation/power#celledit-单元格编辑) |
| `ai` | 是否为该字段提供 [表单 AI 写作助手](/zh/modules/erupt-ai/writing-assistant)，默认 `true`；仅文本类组件生效（2.2.0+） |

## colSpan 跨列 <Badge type="tip" text="v2.5.0+" />

默认布局的表单每行三列，每个字段占一列。`colSpan` 让一个字段横跨多列：`2` 占三列中的两列，`3` 占满整行。

```java
@EruptField(
    views = @View(title = "地址"),
    edit = @Edit(title = "地址", colSpan = 2)
)
private String address;

@EruptField(
    views = @View(title = "备注"),
    edit = @Edit(title = "备注", colSpan = 3)
)
private String remark;
```

列数更少的表单（窄屏，或 [`@Layout(formSize = FULL_LINE)`](/zh/annotation/layout#formsize)）中，字段最多占满一整行，不会超出。

## 组件类型（EditType）

`type` 支持 30+ 种组件类型，每种类型的详细配置项与示例见[字段类型总览](/zh/field-types/)。
