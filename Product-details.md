
# Product details

| Key | Value |
|---|---|
| Summary | A detail row holds one attribute of a product and its typed value, such as the colour Black. |
| Tags | details, products, domain |
| Code | `db/schema.cds`, `srv/annotations/ProductDetails.cds` |


## What it is

A detail row is one fact about one product: an attribute (for example Colour) and its value (Black). A product has one row for each attribute of its subcategory, in a fixed order. The rows are created for you when you choose the subcategory on a draft, and you fill in the values; you do not add or remove rows. The values are optional, except those that the subcategory requires. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Attribute**: which fact the row is about; see [Detail attributes](Detail-attributes). It must be one that the product's subcategory offers, and a product has it once.
- **Position**: the display order of the row, taken from the subcategory; nobody edits it.
- **Text value**, **number value**, **list value**: three places for the value. The attribute's value type (see [Detail value types](Detail-value-types)) says which one is used; a value in the wrong place is refused.
- **Selections**: for an attribute with several choices, the chosen values; see [Product detail selections](Product-detail-selections).

## Rules

- [An attribute is used once per product and belongs to the subcategory](An-attribute-is-used-once-per-product-and-belongs-to-the-subcategory): the attribute must be assigned to the product's subcategory and used once per product.
- [A detail value matches the value type of its attribute](A-detail-value-matches-the-value-type-of-its-attribute): a value must fit the attribute's value type.
- [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required): a number stays within the attribute's minimum and maximum, and a whole-number attribute takes no decimals.
- [A list detail value belongs to the list of its attribute](A-list-detail-value-belongs-to-the-list-of-its-attribute): a list value must belong to the attribute's list.
- [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory): the rows follow the subcategory.
- [A detail that the subcategory requires must be filled](A-detail-that-the-subcategory-requires-must-be-filled) (BR-DETAILS-007).
- [A detail number stays within the bounds of its subcategory](A-detail-number-stays-within-the-bounds-of-its-subcategory) (BR-DETAILS-008).
- [Storage is not below memory](Storage-is-not-below-memory) (BR-DETAILS-009).
- [Battery life is available only for a wireless device](Battery-life-is-available-only-for-a-wireless-device) (BR-DETAILS-010).
- [Memory is a power of two](Memory-is-a-power-of-two) (BR-DETAILS-011).

## Related

- [Products](Products), [Detail attributes](Detail-attributes), [Detail list values](Detail-list-values), [Product detail selections](Product-detail-selections)
- [Fill the details of a product](Fill-the-details-of-a-product)
- Why it is built this way: [Product details are rows of reusable attributes](Product-details-are-rows-of-reusable-attributes) and [Product details are typed and shown as a generated form](Product-details-are-typed-and-shown-as-a-generated-form).
