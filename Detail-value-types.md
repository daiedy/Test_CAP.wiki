
# Detail value types

| Key | Value |
|---|---|
| Summary | A value type says what kind of value an attribute takes: text, whole number, decimal, one choice or several choices. |
| Tags | details, value-types, domain, code-list |
| Code | `db/schema.cds`, `srv/annotations/DetailValueTypes.cds` |


## What it is

A value type is one of five kinds: TEXT, INTEGER, DECIMAL, LIST (one choice from a list) and MULTI_LIST (several choices from a list). Every attribute has one, and it decides where the value of a detail row is kept. The list is fixed and read-only. The fields are in the [domain model](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/registry/DOMAIN-MODEL.md).

## Fields that matter

- **Code**: TEXT, INTEGER, DECIMAL, LIST or MULTI_LIST.
- **Name** and **description**: shown in the user's language.

## Rules

- [A detail value matches the value type of its attribute](A-detail-value-matches-the-value-type-of-its-attribute): a value must fit the attribute's value type, so a text in a number attribute is refused.

## Related

- [Detail attributes](Detail-attributes), [Product details](Product-details), [Product detail selections](Product-detail-selections)
- Why it is built this way: [Product details are typed and shown as a generated form](Product-details-are-typed-and-shown-as-a-generated-form).
