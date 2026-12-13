# Form Validation (validate) <Badge type="tip" text="1.13.1+" />

`validate` is triggered before add and update operations are saved, and is dedicated to data validation: throw `EruptException` (or its subclass `EruptApiErrorTip`) to reject the operation and show the error message to the user.

## Code Example

```java
@Service
public class EruptTestDataProxy implements DataProxy<EruptTest> {

    @Override
    public void validate(EruptTest model) throws EruptException {
        if ("John".equals(model.getName())) {
            throw new EruptApiErrorTip("Name 'John' is not allowed!");
        }
        if (model.getEndDate().before(model.getStartDate())) {
            throw new EruptApiErrorTip("End date cannot be earlier than start date");
        }
    }

}
```

## validate() vs before* Methods

| | `validate()` | `beforeAdd()` / `beforeUpdate()` |
|---|---|---|
| Purpose | Data validation — reject the operation if it fails | Modify data or execute business logic before saving |
| Since | 1.13.1+ | All versions |
| Recommended for | Format checks, business rule validation | Auto-filling fields, calling external services |

```java
@Override
public void validate(EruptTest model) throws EruptException {
    // Recommended: pure validation logic, do not modify data here
    if (model.getEndDate().before(model.getStartDate())) {
        throw new EruptApiErrorTip("End date cannot be earlier than start date");
    }
}

@Override
public void beforeAdd(EruptTest model) {
    // Recommended: modify or supplement data
    model.setCreateBy(getCurrentUser());
}
```

## Server-side Enforcement of Declared Limits <Badge type="tip" text="v2.4.0+" />

Since 2.4.0 the limits an edit form declares in its annotations are **enforced on the server as well** (`EruptValueValidator`), not only by the page widgets: values arriving through a direct API call, a cell edit, a batch edit or an Excel import are checked against the same rules, and a failure names the field and the offending value.

| Component | What is checked |
|---|---|
| `INPUT` | length within `@InputType(length)` |
| `NUMBER` | `@NumberType(min / max)`, only where explicitly declared |
| `SLIDER` | `@SliderType(min / max)` |
| `RATE` | `0 .. count`, halves only with `allowHalf = true` |
| `TAGS` | no more than `maxTagCount`; with `allowExtension = false` every tag must come from `tags` or `fetchHandler` |
| `DATE` | the direction of `pickerMode` `FUTURE` / `HISTORY`, and the `min` / `max` range |
| `CHOICE` / `MULTI_CHOICE` | the value must be one of the options, see [Server-side Option Check](/en/field-types/choice#server-side-option-check) |
| `TAB_TABLE_ADD` | every row runs its sub model's own rules: required, regex, XSS, the sub model's `DataProxy.validate`, then the table above |

- Only fields **present in the submitted data** are checked, so a cell edit checks its one field
- On an edit a value equal to the stored one passes: data saved before a rule tightened (a retired option, a lowered maximum) never blocks editing the rest of that record
- This layer runs once the field rules and `DataProxy.validate` have passed; business rules still belong in `validate` (order below)

```java
@EruptField(
    edit = @Edit(title = "Discount", type = EditType.NUMBER,
                 numberType = @NumberType(min = 0, max = 100))
)
private Integer discount; // an API call submitting 120 is refused too
```

## Every Refused Field at Once <Badge type="tip" text="v2.5.0+" /> {#field-errors}

Since 2.5.0 a refused save **lists every field it refused in one answer**. The edit form marks each of them in the error colour with the message under it and brings the first on screen (opening its step or group); the toast still shows the first message, with `(+N)` for the rest. A mark goes away once the field's value changes.

### Response shape: R.errors

```json
{
  "success": false,
  "message": "Price is required",
  "errors": [
    { "field": "price", "message": "Price is required" },
    { "field": "address.city", "message": "City is required" }
  ]
}
```

- `errors` holds one entry per field, in form order; `message` still carries the first, so a caller reading only `message` is unchanged; `errors` is left out of the JSON when there are none
- `field` is the field name; an inner field of a `COMBINE` is a dotted path (`address.city`); a `MULTI_FORM` / `TAB_TABLE_ADD` is named once, by itself, with its first refused row in the message; a null `field` means the message is about the whole record

### Order of the checks

1. **Field rules**: required, regex, number, length, XSS and the rules of nested forms — every refused field reported at once (an XSS hit stops at once)
2. **`DataProxy.validate`**: runs only once every field passed (a cross-field rule reads the others) and reports one error
3. **Declared limits** (`EruptValueValidator`, above): again every refused field at once

A form with errors of both kind 1 and kind 3 shows the latter once the former are fixed.

### Naming the field from validate: EruptFieldException

Throw `EruptFieldException` from `DataProxy#validate` and the error lands on that field instead of only in a toast:

```java
@Override
public void validate(Product model) {
    if (model.getPrice().compareTo(model.getCost()) < 0) {
        throw EruptFieldException.of(Product::getPrice, "The price must be above the cost");
    }
}
```

`EruptFieldException` (`xyz.erupt.core.exception`) extends `EruptException`; `new EruptFieldException("address.city", "...")` takes a path directly. A plain `EruptException` / `EruptApiErrorTip` behaves as before.
