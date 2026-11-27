
# Subcategories

| Key | Value |
|---|---|
| Summary | A subcategory refines one category and decides which details a product offers. |
| Tags | subcategory, category, domain, code-list |
| Code | `db/schema.cds`, `srv/annotations/Subcategories.cds` |


## What it is

A subcategory is a narrower group inside exactly one category: Laptops, Mice and Audio belong to Electronics, for example. Like the categories, the list comes with the catalog and is read-only for every role. Every product has exactly one subcategory, and the subcategory decides which attributes the product's details offer. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Code**: the short stable identifier, up to 20 characters.
- **Name** and **description**: shown in the user's language.
- **Category**: the one category the subcategory belongs to. The product form uses it to offer only the matching subcategories.

## Rules

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category) (BR-PRODUCTS-001).
- [A subcategory change must not leave details that do not fit](A-subcategory-change-must-not-leave-details-that-do-not-fit): a draft drops the rows that do not fit, with a warning; a direct write with such rows is refused.
- [Changing the category clears a subcategory that no longer fits](Changing-the-category-clears-a-subcategory-that-no-longer-fits).
- [Code lists are readable by every signed-in user](Code-lists-are-readable-by-every-signed-in-user): the list is read-only for every role.

## Related

- [Categories](Categories), [Products](Products), [Subcategory attributes](Subcategory-attributes)
- [Choose a category and subcategory](Choose-a-category-and-subcategory)
- Why it is built this way: [A dependent field offers only the values of its parent field](A-dependent-field-offers-only-the-values-of-its-parent-field).
