
# A product name is unique in the catalog

| Key | Value |
|---|---|
| Summary | A product name has to be new in the catalog, ignoring capital letters and spaces at both ends. |
| Tags | products, name, unique |
| Id | `BR-PRODUCTS-010` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R2` |
| Code | `srv/annotations/Products.cds`, `db/schema.cds`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_NAME_DUPLICATE` |
| Elements | `Products.name` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

No two products may have the same name. The comparison ignores capital letters and spaces at both ends, so "Backpack" and "backpack " count as the same name.

## Why

Two listings with the same name cannot be told apart in the list or in a search. The Excel import already refuses a duplicate name; the Object Page and the API do not, so this rule closes the gap. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, in a draft: after the name is changed, the Name field shows that the name is taken. The check cannot be made by the browser alone, so there is no preventing control; the message appears when the draft messages are read after the change.
- Save, or a direct write through the API: a name that already belongs to another product is refused with HTTP 400.
- Excel import: unchanged. [An imported product name must be new](An-imported-product-name-must-be-new) already covers it.

See also:

- The same check on the import path: [An imported product name must be new](An-imported-product-name-must-be-new).
- The length of the name: [A product name has at least three characters](A-product-name-has-at-least-three-characters).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R2). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R2). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
