
# Detail list values

| Key | Value |
|---|---|
| Summary | A list value is one allowed choice of an attribute that offers a list, with its display order. |
| Tags | details, list-values, domain, code-list |
| Code | `db/schema.cds`, `srv/annotations/DetailListValues.cds` |


## What it is

A list value is one allowed choice of an attribute whose value comes from a list, such as Black for the attribute Colour. Each attribute has its own list, and the list is read-only for every role. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Code**, **name**, **description**: the identifier and the texts shown in the user's language.
- **Attribute**: the attribute whose list the value belongs to; see [Detail attributes](Detail-attributes).
- **Position**: the display order in the list.
- **Enables**: the attribute that this value switches on while it is selected (the four wireless connectivity values enable Battery Life).

## Rules

- [A list detail value belongs to the list of its attribute](A-list-detail-value-belongs-to-the-list-of-its-attribute): a product may carry only a value of its attribute's own list; [A value of a multi-choice detail is selected once and belongs to its list](A-value-of-a-multi-choice-detail-is-selected-once-and-belongs-to-its-list) covers several choices.
- [Battery life is available only for a wireless device](Battery-life-is-available-only-for-a-wireless-device) (BR-DETAILS-010).

## Related

- [Detail attributes](Detail-attributes), [Product details](Product-details), [Product detail selections](Product-detail-selections)
- [Fill the details of a product](Fill-the-details-of-a-product)
