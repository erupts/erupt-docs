# SHEET View

Lays the records of a model out as an editable spreadsheet: every cell is the field's own control from the edit form, and a row is saved with one click once it is changed. Suits dictionaries, settings, price lists and any other data that is typed in by the batch and edited row by row. Used with `@Vis(type = Vis.Type.SHEET)`; it needs no further configuration.

> **Supported in 2.5.0+**

![SHEET view](/annotation/vis-sheet.png)

## Complete Example

```java
@Entity
@Table(name = "t_price")
@Erupt(
    name = "Price List",
    vis = {
        @Vis(code = "sheet", title = "Sheet", type = Vis.Type.SHEET)
    }
)
public class Price extends BaseModel {

    @EruptField(
        views = @View(title = "Product"),
        edit = @Edit(title = "Product", notNull = true)
    )
    private String product;

    @EruptField(
        views = @View(title = "Unit Price"),
        edit = @Edit(title = "Unit Price", notNull = true)
    )
    private BigDecimal price;

    @EruptField(
        views = @View(title = "Status"),
        edit = @Edit(title = "Status", type = EditType.CHOICE, choiceType = @ChoiceType(vl = {
            @VL(value = "on",  label = "On sale"),
            @VL(value = "off", label = "Off sale")
        }))
    )
    private String status;

    @EruptField(
        views = @View(title = "Effective Date"),
        edit = @Edit(title = "Effective Date")
    )
    private Date effectiveDate;

}
```

`SHEET` has no `xxxView` settings of its own; its columns are chosen with `fieldVisibility` + `fields`, as for any other view.

## Editing and Saving

- Cells use the same controls as the edit form (selects, dates, switches, references, tags, colors, ...) and validate the same way; a text control being edited grows past its cell to show all it holds (a line of text to the right, a textarea down over the rows below) and goes back once left; rows share the table's [row height](/en/guide/ui#row-height-and-density), and a [control swapped by OnChange](/en/annotation/on-change#edit-expr) is swapped in the cell too
- Changed cells are marked and the row shows **Save / Reset** buttons; saving submits the whole record the way the edit dialog does, so **validation, `DataProxy` hooks and approval flows all apply unchanged**
- New rows can be typed in at the end and stay drafts until saved; when a required field has no cell (one of the large controls below) the add dialog opens instead
- The bottom bar counts the unsaved rows, offers **Save all / Reset all**, and shows how fresh the rows are ("Updated just now"); click it to refresh
- Rows follow the model's permissions: a row the user may not edit is read-only, and the table's row operation buttons appear in the operation column as usual

### Which Fields Are Edited in a Cell

| Kind | Edit types |
|------|------------|
| Edited in the cell | `INPUT`, `NUMBER`, `CHOICE`, `MULTI_CHOICE`, `BOOLEAN`, `DATE`, `REFERENCE_TABLE`, `REFERENCE_TREE`, `AUTO_COMPLETE`, `TAGS`, `PASSWORD`, `COLOR`, `ICON`, `RATE`, `SLIDER`, `TEXTAREA` (shown as one line in the cell) |
| Uploaded / previewed in the cell | `ATTACHMENT` |
| Left to the row's edit dialog | Large controls such as rich text, code editor and map, plus `TAB_TABLE_ADD`, `TAB_TABLE_REFER`, `TAB_TREE`, `COMBINE`, `TPL` |
| Not shown | Layout types such as `DIVIDE`, `GROUP`, `CALLOUT`, `EMPTY`, `HIDDEN` |

## Working Like a Spreadsheet

- **Ranges**: pick cells by dragging, with Shift, or with the arrow keys
- **Copy / cut / paste**: copy and cut as TSV; paste straight from Excel or another spreadsheet, with rows added past the last one
- **Clear**: Delete clears the range
- **Fill handle**: drag the corner of a range down to fill it; numeric series continue
- **Undo / redo**: several steps of undo and redo
- **Sticky header**: the sheet fills the page and rows scroll under a fixed header
- **Drag sorting**: when the model declares [@DragSort](/en/annotation/drag-sort), rows are dragged by the grip left of the row number
- **Coloring**: the toolbar's "Coloring" colors a whole row or a single cell by a condition on a field; the rules are kept in the current browser, per model

## Other Entry Points

- **Edit as sheet**: the toolbar of a plain table view has an "Edit as sheet" button (edit permission required) that switches the current page into a sheet; the actions on checked rows also offer "Set value", which sets one field of the checked rows to the same value
- **Sheet menu**: pick the menu type "Sheet View" (`sheet`) with the Erupt class name as its value, and the whole page opens as a sheet, see [Menu Management](/en/modules/erupt-upms/menu). The built-in **Dictionary** and **Dictionary Item** menus are sheet menus
- **Saved views**: a user can switch the layout of a table to "Sheet" and save it as a view, see [Saved Views](/en/annotation/vis#saved-views)

:::tip
The sheet follows the list's paging. To keep a page of hundreds of rows smooth, rows first show as plain text, read the full record when they come near the viewport, and mount their controls once the pointer is on them or they are edited; the rows that come into sight together are read in one call to `POST /erupt-api/data/batch/{erupt}`. A data source with its own `IEruptDataService` can override `findDataByIds` to answer several keys with one query; by default it calls `findDataById` once per key.
:::
