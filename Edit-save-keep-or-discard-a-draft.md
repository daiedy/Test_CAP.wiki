
# Edit, save, keep or discard a draft

| Key | Value |
|---|---|
| Summary | Change an existing product through a draft, then save it, leave it for later or discard it. |
| Tags | products, draft, edit |
| Code | `srv/catalog-service.cds`, `app/products/annotations/Products.cds` |


## Goal

Change a product without showing half-finished work to others, and decide what happens to the change.

## Steps

1. Sign in as a CatalogEditor; see [Who may do what](Who-may-do-what).
2. Open the product and choose Edit. The catalog makes a **draft** from the saved product (see the [Glossary](Glossary)). The saved, **active product** stays unchanged and visible to everyone while you work.
3. Change the fields. If you change the category, a subcategory that belongs to the old category is cleared without a message; choose a new one.
4. To keep the change, choose Save. The catalog checks the whole product; the draft replaces the active product only when every check passes.
5. To leave and come back later, just go back to the list. The draft stays; your row carries a Draft marker, and you can continue it with Edit.
6. To drop the change, choose Cancel and confirm. The draft is deleted and the active product is as it was.
7. While you hold a draft of a product, other users see the row as locked by you and cannot edit it.

To remove a whole product, choose Delete in the list (after selecting the row) or on the product page.

## Rules that apply

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category): a category change on a draft clears a foreign subcategory.
- [A product is created and changed through a draft](A-product-is-created-and-changed-through-a-draft): the values are checked when you save, not while you type, and a draft locks the product for other users.
- [Viewers read, editors change](Viewers-read-editors-change): a viewer cannot edit or delete.
