
# A detail number stays within the bounds of its subcategory

| Key | Value |
|---|---|
| Summary | A subcategory can narrow the bounds of a number attribute for its own products. |
| Tags | products, details, number, range, subcategory |
| Id | `BR-DETAILS-008` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R10` |
| Code | `srv/annotations/ProductDetails.cds`, `db/schema.cds`, `app/products/webapp/ext/fragment/DetailsForm.js`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_DETAIL_VALUE_OUT_OF_SUBCATEGORY_RANGE` |
| Elements | `ProductDetails.numberValue` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

The assignment of a number attribute to a subcategory can carry its own minimum and maximum. They narrow the bounds of the attribute for the products of that subcategory only. A laptop screen, for example, is between 10 and 18 inches, although the attribute allows 1 to 100 for any product.

## Why

The bounds of an attribute must suit every product it is used for, so they stay wide. A kind of product has its own sensible range, and a value outside it is almost always a typo. The attribute's own bounds remain the first guard, and this rule is a tighter second one. It tightens [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required). The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, before anything is wrong: the empty number line shows its range as a placeholder, for example 10-18, with the unit in the line description, and the line refuses a value outside the range on the client, with the framework's text.
- Object Page, in a draft, at Save and on a direct API write: a value outside the range of the subcategory is refused with its own message, so a test or an API client can tell it from the global bounds.
- Excel import: not affected, because the import creates products without detail rows.

See also:

- Tightens [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required).
- Other rules on the same number: [Storage is not below memory](Storage-is-not-below-memory), [Memory is a power of two](Memory-is-a-power-of-two).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R10). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R10). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
