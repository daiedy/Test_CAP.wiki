
# Memory is a power of two

| Key | Value |
|---|---|
| Summary | The memory of a laptop has to be a power of two. |
| Tags | products, details, number, laptops |
| Id | `BR-DETAILS-011` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R13` |
| Code | `srv/annotations/ProductDetails.cds`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_DETAIL_VALUE_NOT_POWER_OF_TWO` |
| Elements | `ProductDetails.numberValue` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

The Memory value of a product must be a power of two: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512 or 1024. A value such as 12 is refused.

## Why

Memory comes in powers of two, so 12 is almost certainly a typo for 8 or 16. The rule is a showcase of a check on one named attribute. For laptops the bounds of the subcategory already limit the memory to 4 to 128. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, in a draft: after the Memory line is changed, a message appears on it if the value is not a power of two. There is no suggestion list; the bounds and the message are enough.
- Save, or a direct write through the API: a value that is not a power of two is refused with HTTP 400.
- Excel import: not affected, because the import creates products without detail rows.

See also:

- Storage must not be below memory: [Storage is not below memory](Storage-is-not-below-memory).
- Bounds of the same line: [A detail number stays within the bounds of its subcategory](A-detail-number-stays-within-the-bounds-of-its-subcategory).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R13). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R13). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
