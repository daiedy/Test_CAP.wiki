
# Every imported row follows the rules of a product

| Key | Value |
|---|---|
| Summary | Each row is written through the same checks as any product, and a row that breaks one is reported with its row number, column and reason. |
| Tags | import, excel, validation, products |
| Id | `BR-IMPORT-005` |
| Status | active |
| Since | 2026-09-29 |
| Code | `srv/catalog-service.js`, `srv/lib/products-import.js` |
| Messages | `PRODUCTS_IMPORT_ROW_INVALID` |
| Elements | - |
| Sources | [docs/decisions/ADR-0021-products-excel-import.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0021-products-excel-import.md), [docs/features/products-excel-upload/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-excel-upload/SUMMARY.md), [docs/features/products-subcategory-cascade/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-subcategory-cascade/SUMMARY.md) |


## Rule

An imported row is held to the rules of any product: the required fields are filled, price, stock and rating are within their bounds, a name has at least three characters, an image address uses https, a product in stock has a description, a price in a currency without minor units has no decimals, the category, subcategory and currency exist, and the subcategory belongs to the row's category. The category, subcategory and currency cells hold codes, not displayed names. A cell of a number column that reads as a number is taken as a number.

## Why

The import is another way to create a product, not a way around the rules. Using the checks of the product itself keeps one definition of what a valid product is. The decision behind it is [Products are imported from an Excel workbook](Products-are-imported-from-an-Excel-workbook).

## Where it fires

- Each rejected column of a row gets "Row {0}, column "{1}": {2}", where the last part is the reason text of the check, for example the framework's text for a number that is not a number. That reason stays in English in a Russian session.
- The row number counts the header as row 1.
- The rules come from [A product needs a name, price, currency, stock, category and subcategory](A-product-needs-a-name-price-currency-stock-category-and-subcategory), [Price, stock and rating stay within their bounds](Price-stock-and-rating-stay-within-their-bounds) and [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist).
- The subcategory-category pair of [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category) is checked for each row before the rows are written, because the product's own check reports no row; the mismatch is reported on the column `subcategory`.
- A rule with its own text reports that text, not the framework's generic one: a name of two letters gives the text of [A product name has at least three characters](A-product-name-has-at-least-three-characters) on the column `name`.
- The rules that the product checks only when it is saved as a whole, a description for a product in stock ([A product in stock needs a description](A-product-in-stock-needs-a-description)) and a whole price in a currency without minor units ([A price in a currency without minor units has no decimals](A-price-in-a-currency-without-minor-units-has-no-decimals)), are checked for each row before the rows are written, like the subcategory pair; they are reported on the columns `description` and `price`.
- Empty cells are left out of the row; the report is part of [An import creates all products or none](An-import-creates-all-products-or-none).

## History

| Date | Change | Source |
|---|---|---|
| 2026-09-29 | Introduced: one insert per row through the service, so the product's checks report per row. | [products-excel-upload](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-excel-upload/SUMMARY.md), [ADR-0021](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0021-products-excel-import.md) |
| 2026-10-10 | The subcategory-category pair is checked per row before the inserts. | [products-subcategory-cascade](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-subcategory-cascade/SUMMARY.md), [ADR-0021](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0021-products-excel-import.md) |
| 2026-11-12 | The rules of #10 reach the import: the project texts of the format rules and the per-row checks for the description and the minor-unit rule; every row message is built in one place. | [products-validations](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-validations/SUMMARY.md), [ADR-0028](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0028-validation-toolkit.md) |
