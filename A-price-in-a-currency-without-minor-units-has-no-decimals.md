
# A price in a currency without minor units has no decimals

| Key | Value |
|---|---|
| Summary | A price in a currency without minor units, such as JPY or KRW, has to be a whole amount. |
| Tags | products, price, currency |
| Id | `BR-PRODUCTS-012` |
| Status | active |
| Since | 2026-10-14 |
| Aliases | `R4` |
| Code | `srv/annotations/Products.cds`, `app/products/annotations/Products.cds`, `srv/lib/products-import.js`, `_i18n/messages.properties`, `_i18n/messages_ru.properties` |
| Messages | `PRODUCTS_PRICE_MINOR_UNIT` |
| Elements | `Products.price`, `Products.currency` |
| Sources | [docs/decisions/ADR-0028-validation-toolkit.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |


## Rule

When the currency of a product has no minor units (the Japanese yen and the Korean won are examples), the price must have no decimals. 1,500 JPY is accepted, 10.50 JPY is refused.

## Why

A currency without a minor unit has no coins below the whole unit, so a fraction cannot be paid. The price column keeps two decimals for every currency, so the catalog has to guard this case itself. The currency list of the catalog carries the number of minor units. The decision behind it is [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse).

## Where it fires

What the user sees:

- Object Page, before anything is wrong: the currency list tells the price field the minor units of the chosen currency, so the field itself refuses 10.50 with JPY on the client, with the framework text "Enter a number without decimals." and without a request to the server.
- Object Page, when the currency is changed to one without minor units after a price with decimals was entered, and on every direct API write: a message ("Enter the price as a whole number. This currency has no decimal places.") is shown on both the Price and the Currency fields, or returned with HTTP 400 for the price.
- Excel import: each row is checked before anything is written, and a row that breaks the rule is reported with its row number (see [Every imported row follows the rules of a product](Every-imported-row-follows-the-rules-of-a-product)).

See also:

- The price must also be above zero: [A price is above zero](A-price-is-above-zero).
- The currency must exist: [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-14 | Planned: the rule was approved in the specification of #10 (alias R4). | [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
| 2026-11-12 | Implemented and verified in `en` and `ru` (alias R4). | [Feature summary](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
