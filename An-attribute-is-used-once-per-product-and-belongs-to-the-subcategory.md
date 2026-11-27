
# An attribute is used once per product and belongs to the subcategory

| Key | Value |
|---|---|
| Summary | A detail row names an attribute that its product's subcategory offers, and a product has at most one row per attribute. |
| Tags | products, details, attributes, mandatory |
| Id | `BR-DETAILS-002` |
| Status | active |
| Since | 2026-10-12 |
| Code | `srv/annotations/ProductDetails.cds` |
| Messages | `PRODUCTS_DETAIL_ATTRIBUTE_NOT_ASSIGNED`, `PRODUCTS_DETAIL_ATTRIBUTE_DUPLICATE` |
| Elements | `ProductDetails.attribute` |
| Sources | [docs/decisions/ADR-0026-product-details-composition.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0026-product-details-composition.md), [docs/features/products-details-section/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md) |


## Rule

Every detail row names an attribute, the attribute must be one that the product's subcategory offers, and a product has no second row for the same attribute.

## Why

The subcategory decides which facts are asked for. A row for an attribute it does not offer, or two rows for the same attribute, would give a product two answers or an answer to a question nobody asked. The decision behind it is [Product details are rows of reusable attributes](Product-details-are-rows-of-reusable-attributes).

## Where it fires

- A row without an attribute is refused. An attribute that is not assigned to the subcategory is refused with "The attribute is not available for the subcategory of the product." A second row for the same attribute is refused with "The product already has a row for this attribute." The messages are on the Attribute field of the row.
- Draft: the rows are generated from the subcategory (see [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory)), so the screen cannot produce either mistake. The checks stay as the guard of the API, where rows are written directly.
- The attribute must also exist among the attributes; see [Detail attributes](Detail-attributes).

## History

| Date | Change | Source |
|---|---|---|
| 2026-10-12 | Introduced with the details of a product: assignment and uniqueness are checked on every path, kept as the API guard once the draft generates the rows. | [products-details-section](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/products-details-section/SUMMARY.md), [ADR-0026](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0026-product-details-composition.md) |
