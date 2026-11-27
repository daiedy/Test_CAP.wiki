
# Categories

| Key | Value |
|---|---|
| Summary | A category is the broad group a product belongs to, kept in a read-only list. |
| Tags | category, domain, code-list |
| Code | `db/schema.cds`, `srv/annotations/Categories.cds` |


## What it is

A category is the broad group of the catalog: Accessories, Electronics, Furniture, Kitchen, Sports or Stationery. It is a list that comes with the catalog. No role changes it through the catalog, and every signed-in user may read it. Every product has exactly one category. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Code**: the short stable identifier of the category, up to 20 characters. A product refers to its category by this code.
- **Name** and **description**: shown to the user in the user's language (English or Russian).

## Rules

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category) (BR-PRODUCTS-001) uses the category to decide which subcategories a product may carry.
- [Code lists are readable by every signed-in user](Code-lists-are-readable-by-every-signed-in-user): the list is read-only for every role.
- [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist).

## Related

- [Subcategories](Subcategories), [Products](Products)
- [Choose a category and subcategory](Choose-a-category-and-subcategory)
- Why it is built this way: [Code lists use stable upper-case codes](Code-lists-use-stable-upper-case-codes) and [Fixed lists of values are chosen from a dropdown showing names](Fixed-lists-of-values-are-chosen-from-a-dropdown-showing-names).
