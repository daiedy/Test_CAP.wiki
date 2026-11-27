
# Detail attributes

| Key | Value |
|---|---|
| Summary | An attribute is a kind of fact a product can carry, with its value type, unit and limits. |
| Tags | details, attributes, domain, code-list |
| Code | `db/schema.cds`, `srv/annotations/DetailAttributes.cds` |


## What it is

An attribute is a kind of fact about a product, such as Colour or Weight. One attribute can be offered for several subcategories. The list comes with the catalog and is read-only for every role. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Code**, **name**, **description**: the identifier and the texts shown in the user's language.
- **Value type**: what kind of value the attribute takes; see [Detail value types](Detail-value-types).
- **Unit**: the unit of measure shown with the value, such as kg.
- **Minimum**, **maximum**: the lowest and highest allowed number of a whole-number or decimal attribute.
- **Scale**: the number of decimal places of a decimal attribute.
- **Not below**: an attribute can name another attribute whose value in the same product it must not be below (Storage names Memory).
- **Enabled by**: the list values (see [Detail list values](Detail-list-values)) that switch the attribute on (Battery Life is enabled by the wireless connectivity values).
- **Subcategories**: where the attribute is offered; see [Subcategory attributes](Subcategory-attributes).
- **Values**: the allowed choices of a list attribute; see [Detail list values](Detail-list-values).

## Rules

- [Code lists are readable by every signed-in user](Code-lists-are-readable-by-every-signed-in-user): the list is read-only for every role.
- [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required): a number outside the minimum and maximum is refused.
- [Storage is not below memory](Storage-is-not-below-memory) (BR-DETAILS-009).
- [Battery life is available only for a wireless device](Battery-life-is-available-only-for-a-wireless-device) (BR-DETAILS-010).
- [Memory is a power of two](Memory-is-a-power-of-two) (BR-DETAILS-011).

## Related

- [Detail value types](Detail-value-types), [Detail list values](Detail-list-values), [Subcategory attributes](Subcategory-attributes), [Product details](Product-details)
- [Glossary](Glossary)
