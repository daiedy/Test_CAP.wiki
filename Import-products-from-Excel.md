
# Import products from Excel

| Key | Value |
|---|---|
| Summary | Create many products at once from an .xlsx workbook, all or nothing, with every bad row reported. |
| Tags | products, import, excel |
| Code | `srv/catalog-service.js`, `srv/annotations/Products.cds` |


## Goal

Create many products in one step instead of one draft each.

## Steps

1. Sign in as a CatalogEditor; see [Who may do what](Who-may-do-what).
2. Prepare an Excel workbook (.xlsx). The data is on the first sheet. The first row is a header with these column names, in any order and in any letter case, each at most once: `name`, `description`, `price`, `currency`, `stock`, `category`, `subcategory`, `rating`, `imageUrl`.
3. Fill the columns `name`, `price`, `currency`, `stock`, `category` and `subcategory` in every row; they are mandatory. The others are optional.
4. Write codes, never the displayed names, in `category`, `subcategory` and `currency`: for example `ELECTRONICS`, `LAPTOPS` and `USD`. See [Choose a category and subcategory](Choose-a-category-and-subcategory) for the pairs that are allowed.
5. Keep the file within 1,000 product rows, and keep the unpacked workbook under 10 MB.
6. In the product list choose Import from Excel, pick the file in the field "Excel File (.xlsx)" and confirm.
7. On success the catalog tells you how many products were created. On failure nothing is written: the catalog lists every bad row with its row number and column (the header is row 1), and you fix the file and import it again.

The fields of a product are described in [Products](Products).

A sample file with three correct rows is `test/fixtures/products-import-valid.xlsx`. The products are created as active products without details; open one and edit it to fill the details.

## Rules that apply

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category): checked for every row before anything is written.
- [An import creates all products or none](An-import-creates-all-products-or-none): if anything is wrong, nothing is written and every problem is listed.
- [The import file is an xlsx workbook with product rows within the size limits](The-import-file-is-an-xlsx-workbook-with-product-rows-within-the-size-limits): an .xlsx workbook with at least one product row, at most 1,000 rows and 10 MB unpacked.
- [The header row names known columns once and includes the mandatory ones](The-header-row-names-known-columns-once-and-includes-the-mandatory-ones): unknown, repeated or missing columns are rejected.
- [An imported product name must be new](An-imported-product-name-must-be-new): a name already in the catalog or earlier in the file is rejected.
- [Every imported row follows the rules of a product](Every-imported-row-follows-the-rules-of-a-product): each row follows the rules of a product.
- [A price in a currency without minor units has no decimals](A-price-in-a-currency-without-minor-units-has-no-decimals) (BR-PRODUCTS-012).
- [A product in stock needs a description](A-product-in-stock-needs-a-description) (BR-PRODUCTS-014).
- Why the import works this way: [Products are imported from an Excel workbook](Products-are-imported-from-an-Excel-workbook).
