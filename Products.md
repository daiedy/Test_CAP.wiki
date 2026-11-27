
# Products

| Key | Value |
|---|---|
| Summary | A product is the one thing the catalog holds, with a name, a price in a currency, a stock, a category, a subcategory and its details. |
| Tags | products, domain |
| Code | `db/schema.cds`, `srv/annotations/Products.cds` |


## What it is

A product is an item sold in the catalog. Everyone who may read the catalog sees the saved version of a product in the list. A user with the CatalogEditor role creates and changes a product through a draft (see [Create a product through a draft](Create-a-product-through-a-draft) and the [Glossary](Glossary)). Every product also records who created it and who changed it last, and when. The full list of fields is in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Name**, **price**, **currency**, **stock**, **category** and **subcategory** are mandatory: a product without them cannot be saved.
- **Price** is a money amount between 0.01 and 99999999.99, without decimals in a currency that has no minor units (such as JPY). It is given in the product's **currency**, which is a code such as USD taken from the standard SAP list of currencies (ISO 4217). The catalog does not keep its own currency list: it reuses the SAP code list, which is read-only, and shows each currency with its name in the user's language.
- **Stock** is the number of units in stock, a whole number from 0 to 1000000.
- **Rating** is optional, a whole number from 0 to 5.
- **Category** and **subcategory** place the product in the catalog. The subcategory must belong to the category; see [Categories](Categories) and [Subcategories](Subcategories).
- **Name** has at least three characters and is unique in the catalog, ignoring capital letters and spaces at both ends.
- **Description** is free text, required while the stock is above 0. **Image URL** is optional and, when given, starts with https and has no spaces.
- **Details** are the typed facts of the product, one per attribute of its subcategory; see [Product details](Product-details).

## Rules

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category) (BR-PRODUCTS-001).
- [A product is created and changed through a draft](A-product-is-created-and-changed-through-a-draft) (BR-PRODUCTS-002).
- [A product needs a name, price, currency, stock, category and subcategory](A-product-needs-a-name-price-currency-stock-category-and-subcategory) (BR-PRODUCTS-003).
- [Price, stock and rating stay within their bounds](Price-stock-and-rating-stay-within-their-bounds) (BR-PRODUCTS-004).
- [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist) (BR-PRODUCTS-005).
- [The subcategory field stays disabled until a category is chosen](The-subcategory-field-stays-disabled-until-a-category-is-chosen) (BR-PRODUCTS-006).
- [Changing the category clears a subcategory that no longer fits](Changing-the-category-clears-a-subcategory-that-no-longer-fits) (BR-PRODUCTS-007).
- [A subcategory change must not leave details that do not fit](A-subcategory-change-must-not-leave-details-that-do-not-fit) (BR-PRODUCTS-008): a draft drops the rows with a warning, a direct write is refused.
- [Viewers read, editors change](Viewers-read-editors-change) (BR-ACCESS-002): only a CatalogEditor changes a product.
- [A product name has at least three characters](A-product-name-has-at-least-three-characters) (BR-PRODUCTS-009).
- [A product name is unique in the catalog](A-product-name-is-unique-in-the-catalog) (BR-PRODUCTS-010).
- [A price is above zero](A-price-is-above-zero) (BR-PRODUCTS-011).
- [A price in a currency without minor units has no decimals](A-price-in-a-currency-without-minor-units-has-no-decimals) (BR-PRODUCTS-012).
- [An image address uses https and has no spaces](An-image-address-uses-https-and-has-no-spaces) (BR-PRODUCTS-013).
- [A product in stock needs a description](A-product-in-stock-needs-a-description) (BR-PRODUCTS-014).

## Related

- [Categories](Categories), [Subcategories](Subcategories), [Product details](Product-details)
- [Find a product](Find-a-product), [Choose a category and subcategory](Choose-a-category-and-subcategory), [Import products from Excel](Import-products-from-Excel)
- [Who may do what](Who-may-do-what)
- Why it is built this way: [The catalog data follows one set of modeling rules](The-catalog-data-follows-one-set-of-modeling-rules) and [Products are edited through drafts](Products-are-edited-through-drafts).
