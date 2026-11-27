
# A product name has at least three characters

| Key | Value |
|---|---|
| Summary | A product name needs at least three characters once leading and trailing spaces are removed. |
| Tags | products, name, format |
| Id | `BR-PRODUCTS-009` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R1` |
| Code | `srv/annotations/Products.cds`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_NAME_TOO_SHORT` |
| Elements | `Products.name` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

A product name must have at least three characters after the spaces at both ends are removed. A name of one or two letters, or of spaces only, is refused.

## Why

A one- or two-letter name is not a name a customer or a colleague can search for. Requiring three characters keeps the catalog searchable. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, in a draft: right after the name is changed, the Name field turns red with a message that names the minimum length. The framework offers no input control for a minimum length, so this rule is a validation only.
- Save, or a direct write through the API: a name that is too short is refused with HTTP 400 and the same message.
- Excel import: a row with a short name is reported with its row number and the column before anything is written (see [Every imported row follows the rules of a product](Every-imported-row-follows-the-rules-of-a-product)).

See also:

- The name is mandatory already: [A product needs a name, price, currency, stock, category and subcategory](A-product-needs-a-name-price-currency-stock-category-and-subcategory).
- A name must also be new: [A product name is unique in the catalog](A-product-name-is-unique-in-the-catalog).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R1). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R1). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
