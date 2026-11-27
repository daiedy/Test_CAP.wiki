
# A detail value matches the value type of its attribute

| Key | Value |
|---|---|
| Summary | A value goes only in the place its attribute's value type allows: text for TEXT, a number for INTEGER and DECIMAL, one list value for LIST, selections for MULTI_LIST. |
| Tags | products, details, value-type |
| Id | `BR-DETAILS-003` |
| Status | active |
| Since | 2026-10-12 |
| Code | `srv/annotations/ProductDetails.cds` |
| Messages | `PRODUCTS_DETAIL_VALUE_TYPE_MISMATCH` |
| Elements | `ProductDetails.textValue` |
| Sources | [docs/decisions/ADR-0027-typed-product-details-form.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0027-typed-product-details-form.md), [docs/features/products-details-section/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md) |


## Rule

Each attribute has a value type, and the value of a row goes in the matching place: free text only for a TEXT attribute, a number only for INTEGER and DECIMAL, a list value only for LIST, selected values only for MULTI_LIST. A value in another place is refused.

## Why

A row carries one kind of fact. A text in a weight attribute, or a number in a colour attribute, cannot be compared, sorted or shown correctly, so the mismatch is stopped where it is entered. Values stay optional: an empty row is valid. The decision behind it is [Product details are typed and shown as a generated form](Product-details-are-typed-and-shown-as-a-generated-form).

## Where it fires

- Any write of a row with a value in the wrong place is refused with "The value does not match the type of this detail." The message is on the field that holds the wrong value: the text value, the number value, the list value, or the selected value.
- Draft: the form shows the input that fits the type, so a mismatch comes only from a changed attribute or the API.
- The value types are described in [Detail value types](Detail-value-types). The bounds of a number are in [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-12 | Introduced with the typed details form: each value column is checked against the value type of the attribute. | [products-details-section](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md), [ADR-0027](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0027-typed-product-details-form.md) |
