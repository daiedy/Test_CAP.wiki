
# Battery life is available only for a wireless device

| Key | Value |
|---|---|
| Summary | The battery life of a product is enabled only while the product has a wireless connection value selected. |
| Tags | products, details, dependent, control |
| Id | `BR-DETAILS-010` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R12` |
| Code | `srv/annotations/ProductDetails.cds`, `db/schema.cds`, `app/products/webapp/ext/fragment/DetailsForm.js`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_DETAIL_VALUE_NOT_ENABLED` |
| Elements | `ProductDetails.numberValue` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

A value of a list attribute can enable another attribute. The Battery Life line of a product is enabled only while the Connectivity line has a wireless value selected (Bluetooth 5.0, Bluetooth 5.3, 2.4 GHz wireless or Wi-Fi). Without one, the line is disabled and empty.

## Why

A battery life makes sense only for a wireless device. Instead of letting the user enter a value and then refusing it, the form removes the possibility. This is a control rather than a validation; the server keeps a check as a guard for the API only. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, before anything is wrong: the Battery Life line is disabled and shows a placeholder that names the attribute it depends on. It becomes enabled, empty, as soon as a wireless value is selected.
- Object Page, when the last wireless value is deselected: the filled Battery Life value is cleared and a short message says so. A disabled line is not counted in the count of filled lines.
- Direct write through the API: a battery life on a product with no wireless value is refused with HTTP 400. This guard is not meant to be seen by users of the form, which never sends a value of a disabled line.
- Excel import: not affected, because the import creates products without detail rows.

See also:

- The line belongs to the subcategory: [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory).
- The form is described in the how-to page [Fill the details of a product](Fill-the-details-of-a-product).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R12). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R12). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
