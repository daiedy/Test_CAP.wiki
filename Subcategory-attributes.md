
# Subcategory attributes

| Key | Value |
|---|---|
| Summary | An assignment says which attribute a subcategory offers and in which position its field appears. |
| Tags | details, subcategory, attributes, domain |
| Code | `db/schema.cds`, `srv/annotations/SubcategoryAttributes.cds` |


## What it is

An assignment links one attribute to one subcategory, so that every product of the subcategory offers a detail row for it. The list comes with the catalog and is read-only for every role. The same pair appears only once. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Subcategory**: see [Subcategories](Subcategories).
- **Attribute**: see [Detail attributes](Detail-attributes).
- **Required**: whether a product of the subcategory must have a value for the attribute (seven assignments are required).
- **Minimum**, **maximum**: optional bounds that narrow the attribute's own bounds for this subcategory (20 assignments carry them).
- **Position**: where the attribute's field stands among the details of a product; it is copied to the detail row.

## Rules

- [An attribute is used once per product and belongs to the subcategory](An-attribute-is-used-once-per-product-and-belongs-to-the-subcategory): a product's detail rows may only use attributes assigned to its subcategory.
- One assignment per subcategory and attribute pair is a constraint of the model, not a rule page.
- [A detail that the subcategory requires must be filled](A-detail-that-the-subcategory-requires-must-be-filled) (BR-DETAILS-007).
- [A detail number stays within the bounds of its subcategory](A-detail-number-stays-within-the-bounds-of-its-subcategory) (BR-DETAILS-008).

## Related

- [Subcategories](Subcategories), [Detail attributes](Detail-attributes), [Product details](Product-details)
- [Fill the details of a product](Fill-the-details-of-a-product)
