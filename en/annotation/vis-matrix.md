# MATRIX View

Pivots the records into a grid by two fields: one row per value of a field, one column per value of another, and the cell where they cross shows and edits a third field of the record there. Suits rosters, roles × permissions, product × region pricing and any other data where two dimensions pick out one record. Used with `@Vis(type = Vis.Type.MATRIX)`.

> **Supported in 2.5.0+**

![MATRIX view](/annotation/vis-matrix.png)

## Complete Example

```java
@Entity
@Table(name = "t_duty")
@Erupt(
    name = "Roster",
    vis = {
        @Vis(
            code = "matrix",
            title = "Roster Matrix",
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
        views = @View(title = "Staff"),
        edit = @Edit(title = "Staff", notNull = true, type = EditType.CHOICE,
                     choiceType = @ChoiceType(fetchHandler = StaffChoiceFetchHandler.class))
    )
    private String staff;

    @EruptField(
        views = @View(title = "Weekday"),
        edit = @Edit(title = "Weekday", notNull = true, type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "1", label = "Mon"), @VL(value = "2", label = "Tue"), @VL(value = "3", label = "Wed"),
            @VL(value = "4", label = "Thu"), @VL(value = "5", label = "Fri")
        }))
    )
    private String weekday;

    @EruptField(
        views = @View(title = "Shift"),
        edit = @Edit(title = "Shift", type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "day",   label = "Day",   color = "#52c41a"),
            @VL(value = "night", label = "Night", color = "#1677ff")
        }))
    )
    private String shift;

}
```

## @MatrixView Attributes

```java
public @interface MatrixView {

    String rowField();              // row field (required)

    String columnField();           // column field (required)

    String valueField() default ""; // cell field; empty: a cell is a checkbox

}
```

| Attribute | Description |
|-----------|-------------|
| `rowField` | Row field name (required); each of its values is a row |
| `columnField` | Column field name (required); each of its values is a column |
| `valueField` | Field shown and edited in the cells. When empty, a cell is a **checkbox**: ticking it adds a record for that row and column, unticking deletes it |

## Rows and Columns

- Rows and columns list **every option** of their field, not only the values stored: a `CHOICE` gives its `vl` items or what its `fetchHandler` returns (`dependField` included), a `BOOLEAN` gives yes / no; a combination not set yet shows as an empty cell
- A field of any other type has no option list, so its axis is the values the records hold
- A stored value that is not among the options is added at the end, so no record is left out
- The swap icon in the top-left corner swaps rows and columns

## Editing Cells

How a cell is edited depends on the type of `valueField`:

| `valueField` | Cell |
|--------------|------|
| Empty | A checkbox: whether a record of that row and column exists |
| `CHOICE` / `BOOLEAN` | A click opens a menu of the options, shown with their labels and colors |
| Any other type | A click lets you type the value |

- **Filling an empty cell** adds a record (the row field, the column field, the cell field and the fields the search pins)
- **Changing a cell** saves that one field, `valueField`
- **Clearing a cell** deletes the record; the message offers an undo
- **Whole row / column**: the menu of a row or column header sets every cell of it to one value, ticks them all, or clears them (after a confirmation)
- Changes show at once and roll back if the server refuses them
- Adding, changing and deleting follow the model's `add`, `edit` and `delete` permissions; an empty cell with no option to pick stays disabled

## One Cell, One Record

A cell names one record only while **every other required field of the form** (besides the row, column and cell fields) is pinned by the search (or the link tree). Until then the matrix says "Choose first: ..." and asks for those fields in the search bar. If the search still does not tell several records apart, the records landing in one cell are shown but not editable.

That is why a matrix opens with the search bar expanded and hides the toolbar's "Add" and "Edit as sheet" buttons: records are added and edited in the cells.

:::info
Like the board and the calendar, the matrix view loads every record of the query at once and hides the pager.
:::
