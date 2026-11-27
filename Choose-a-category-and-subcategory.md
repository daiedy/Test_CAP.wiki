
# Choose a category and subcategory

| Key | Value |
|---|---|
| Summary | Pick the category first, then a subcategory that belongs to it. |
| Tags | products, category, subcategory |
| Code | `app/products/annotations/Products.cds`, `app/products/annotations/Subcategories.cds`, `srv/catalog-service.js` |


## Goal

Place a product in the right branch of the catalog.

## Steps

1. Open a product in edit mode or a new draft; see [Edit, save, keep or discard a draft](Edit-save-keep-or-discard-a-draft).
2. Choose the category from the dropdown: Accessories, Electronics, Furniture, Kitchen, Sports or Stationery. The names appear in your language.
3. Open the Subcategory field. It is disabled until a category is chosen. Then it lists only the subcategories of that category, for example Laptops, Mice and Audio for Electronics.
4. Choose one subcategory. Both fields are mandatory.
5. If you change the category later, the subcategory is cleared because it belonged to the old category. Choose a new one.
6. If the product already has details, a new subcategory on a draft keeps the details that also apply to it and removes the others; the catalog shows a warning with the number of removed values. A direct write through the API with details that do not fit is refused until they are deleted or changed. See [Fill the details of a product](Fill-the-details-of-a-product).

Terms: [Glossary](Glossary), **category** and **subcategory**. The lists are described in [Categories](Categories) and [Subcategories](Subcategories).

## Rules that apply

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category).
- [The subcategory field stays disabled until a category is chosen](The-subcategory-field-stays-disabled-until-a-category-is-chosen).
- [Changing the category clears a subcategory that no longer fits](Changing-the-category-clears-a-subcategory-that-no-longer-fits).
- [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist).
- [A subcategory change must not leave details that do not fit](A-subcategory-change-must-not-leave-details-that-do-not-fit): the draft drops the rows with a warning, a direct write is refused.
- Why the dropdowns behave this way: [A dependent field offers only the values of its parent field](A-dependent-field-offers-only-the-values-of-its-parent-field), [Fixed lists of values are chosen from a dropdown showing names](Fixed-lists-of-values-are-chosen-from-a-dropdown-showing-names) and [A field is disabled until the field it depends on is filled](A-field-is-disabled-until-the-field-it-depends-on-is-filled).
