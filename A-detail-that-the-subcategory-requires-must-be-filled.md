
# A detail that the subcategory requires must be filled

| Key | Value |
|---|---|
| Summary | A subcategory can mark an attribute as required, and a product of that subcategory needs a value for it. |
| Tags | products, details, required, subcategory |
| Id | `BR-DETAILS-007` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R8` |
| Code | `srv/annotations/ProductDetails.cds`, `db/schema.cds`, `app/products/webapp/ext/fragment/DetailsForm.js`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_DETAIL_VALUE_REQUIRED` |
| Elements | `ProductDetails.textValue`, `ProductDetails.numberValue`, `ProductDetails.listValue`, `ProductDetails.attribute` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

The assignment of an attribute to a subcategory says whether the attribute is required. A product of that subcategory must then have a value for the attribute, whatever its value type. Seven assignments are required: the screen size of laptops, the resolution of mice (DPI), the maximum load of seating, the power and the capacity of appliances, the capacity of drinkware and the thickness of fitness equipment.

## Why

A laptop with no screen size or a chair with no maximum load is an incomplete listing. Which attributes a kind of product cannot do without is a property of the subcategory, so it is kept with the assignment and read by the rule and by the form. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, before anything is wrong: the label of a required detail carries the required marker. The Details form has no client check of its own, so an empty required line is reported by the server.
- Object Page, in a draft: after a required value is cleared, a message appears on the line. At Save, an empty required line stops the Save with the same message.
- Direct write through the API: a required detail with no value is refused with HTTP 400. A required multi-choice attribute is checked too, but no seeded assignment uses one.
- Excel import: not affected, because the import creates products without detail rows.

See also:

- The rows come from the subcategory: [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory).
- The value must fit its type and bounds: [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R8). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R8). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
