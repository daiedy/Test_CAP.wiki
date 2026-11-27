
# A list detail value belongs to the list of its attribute

| Key | Value |
|---|---|
| Summary | The value of a LIST attribute must be one of the values defined for that attribute and no other. |
| Tags | products, details, list |
| Id | `BR-DETAILS-005` |
| Status | active |
| Since | 2026-10-12 |
| Code | `srv/annotations/ProductDetails.cds` |
| Messages | `PRODUCTS_DETAIL_VALUE_NOT_IN_LIST` |
| Elements | `ProductDetails.listValue` |
| Sources | [docs/decisions/ADR-0026-product-details-composition.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0026-product-details-composition.md), [docs/decisions/ADR-0027-typed-product-details-form.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0027-typed-product-details-form.md), [docs/features/products-details-section/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md) |


## Rule

The list value of a row must exist and must belong to the row's own attribute. A value of the Colour list cannot be used in a Material row. The same holds for each selected value of a several-choice attribute.

## Why

Each list attribute has its own closed set of choices. Without the check, a value could be correct as a code and still be an answer to another question. The decisions behind it are [Product details are rows of reusable attributes](Product-details-are-rows-of-reusable-attributes) and [Product details are typed and shown as a generated form](Product-details-are-typed-and-shown-as-a-generated-form).

## Where it fires

- A list value that belongs to another attribute is refused with "Select a value from the list." on the List value field; a list value that does not exist in the code list is refused by the reference check of the field.
- The same message is shown on the selected value of a several-choice row; see [A value of a multi-choice detail is selected once and belongs to its list](A-value-of-a-multi-choice-detail-is-selected-once-and-belongs-to-its-list).
- Draft: the dropdown offers only the values of the row's attribute; the check is the guard of the API. The values are described in [Detail list values](Detail-list-values).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-12 | Introduced with the typed details form: a list value must belong to the attribute of the row. | [products-details-section](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md), [ADR-0027](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0027-typed-product-details-form.md) |
