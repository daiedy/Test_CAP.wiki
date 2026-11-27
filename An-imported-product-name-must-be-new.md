
# An imported product name must be new

| Key | Value |
|---|---|
| Summary | A row is refused when its name equals the name of an active product or of an earlier row of the same file. |
| Tags | import, excel, name, duplicates |
| Id | `BR-IMPORT-004` |
| Status | active |
| Since | 2026-09-29 |
| Code | `srv/catalog-service.js` |
| Messages | `PRODUCTS_IMPORT_DUPLICATE_NAME` |
| Elements | - |
| Sources | [docs/decisions/ADR-0021-products-excel-import.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0021-products-excel-import.md), [docs/features/products-excel-upload/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-excel-upload/SUMMARY.md) |


## Rule

The name of an imported row may not equal, ignoring letter case and surrounding spaces, the name of a product already in the catalog or the name of an earlier row of the same file. The first row with a name is accepted; later rows with the same name are refused.

## Why

Importing the same file twice, or a file with a repeated line, would double the catalog. The catalog itself does not forbid equal names, so this protection exists only for the import. The decision behind it is [Products are imported from an Excel workbook](Products-are-imported-from-an-Excel-workbook).

## Where it fires

- Each refused row gets "Row {0}, column "name": a product named "{1}" already exists in the catalog or earlier in the file." The check runs before any row is written and is reported together with the other problems; see [An import creates all products or none](An-import-creates-all-products-or-none).
- Only saved products count; a product that is still a draft does not. A product created on the screen or through the API can still take a name that already exists.

## History

| Date | Change | Source |
|---|---|---|
| 2026-09-29 | Introduced: duplicate names are row errors, checked against the catalog and the file. | [products-excel-upload](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-excel-upload/SUMMARY.md), [ADR-0021](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0021-products-excel-import.md) |
