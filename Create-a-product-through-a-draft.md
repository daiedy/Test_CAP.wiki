
# Create a product through a draft

| Key | Value |
|---|---|
| Summary | Create a product by filling a private draft and saving it, so it appears in the catalog only when complete. |
| Tags | products, draft, create |
| Code | `srv/annotations/Products.cds`, `app/products/annotations/Products.cds` |


## Goal

Add a new product to the catalog.

## Steps

1. Sign in as a user with the CatalogEditor role. Other users do not see the Create button; see [Who may do what](Who-may-do-what).
2. In the product list, choose Create. The catalog opens an empty **draft** of a product, a private working copy that nobody else sees (see the [Glossary](Glossary)).
3. Fill the mandatory fields: name, price, currency, stock, category and subcategory. Description is required while the stock is above 0; rating and image address are optional. The name needs three characters and must be new, the price at least 0.01 (a whole amount in JPY), the image address starts with https. Fields turn red as you leave them, with a message that says what to enter. Choose the subcategory after the category; see [Choose a category and subcategory](Choose-a-category-and-subcategory).
4. Fill the details of the product if you want to; see [Fill the details of a product](Fill-the-details-of-a-product).
5. Choose Save. The catalog checks the whole product. If something is wrong it shows a message next to the field and keeps the draft, so you can fix it and save again.
6. After a successful save the draft becomes an active product and shows in the list.

To create many products at once, see [Import products from Excel](Import-products-from-Excel).

## Rules that apply

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category).
- [A product is created and changed through a draft](A-product-is-created-and-changed-through-a-draft).
- [A product needs a name, price, currency, stock, category and subcategory](A-product-needs-a-name-price-currency-stock-category-and-subcategory).
- [Price, stock and rating stay within their bounds](Price-stock-and-rating-stay-within-their-bounds): the price is between 0 and 99,999,999.99, the stock between 0 and 1,000,000, the rating between 0 and 5.
- [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist).
- [A product name has at least three characters](A-product-name-has-at-least-three-characters) (BR-PRODUCTS-009).
- [A product name is unique in the catalog](A-product-name-is-unique-in-the-catalog) (BR-PRODUCTS-010).
- [A price is above zero](A-price-is-above-zero) (BR-PRODUCTS-011).
- [A price in a currency without minor units has no decimals](A-price-in-a-currency-without-minor-units-has-no-decimals) (BR-PRODUCTS-012).
- [An image address uses https and has no spaces](An-image-address-uses-https-and-has-no-spaces) (BR-PRODUCTS-013).
- [A product in stock needs a description](A-product-in-stock-needs-a-description) (BR-PRODUCTS-014).
- Why a draft: [Products are edited through drafts](Products-are-edited-through-drafts).
