
# Product detail selections

| Key | Value |
|---|---|
| Summary | A selection is one chosen value of a detail row whose attribute allows several choices. |
| Tags | details, selections, domain |
| Code | `db/schema.cds`, `srv/annotations/ProductDetails.cds` |


## What it is

Some attributes let a product carry several values from a list, for example the Connectivity or the Material of a product. The detail row of such an attribute then holds one selection for each chosen value. Selections are written only through the product's draft, like the rows themselves. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Detail**: the detail row the selection belongs to; see [Product details](Product-details).
- **Value**: the chosen list value. It is mandatory, it must be one of the values of the row's attribute, and it can be chosen once per row; see [Detail list values](Detail-list-values).

## Rules

- [A value of a multi-choice detail is selected once and belongs to its list](A-value-of-a-multi-choice-detail-is-selected-once-and-belongs-to-its-list): the value must belong to the attribute's list and is chosen once per row.
- [A detail value matches the value type of its attribute](A-detail-value-matches-the-value-type-of-its-attribute): selections exist only for an attribute that allows several choices.
- [A list detail value belongs to the list of its attribute](A-list-detail-value-belongs-to-the-list-of-its-attribute): the same list rule applies to a single-choice row.

## Related

- [Product details](Product-details), [Detail list values](Detail-list-values), [Detail value types](Detail-value-types)
- [Fill the details of a product](Fill-the-details-of-a-product)
