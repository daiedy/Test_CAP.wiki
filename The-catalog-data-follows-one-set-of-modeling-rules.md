
# The catalog data follows one set of modeling rules

| Key | Value |
|---|---|
| Summary | Every record has a generated identity and change tracking, lists of values are code lists, money and text have fixed shapes (ADR-0003). |
| Tags | modeling, code-list, price |
| ADR | `ADR-0003` |
| Sources | [docs/decisions/ADR-0003-cds-modeling-rules.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0003-cds-modeling-rules.md) |


## Decision

Every kind of record in the catalog gets a generated identity and records who created and last changed it and when. Only the small lists of codes and their translated texts use their own code as the identity. A list of values that a user picks from, such as categories, is a code list keyed by a code. A fixed enumeration is reserved for internal statuses that a user never picks. A price is stored with two decimals and sits next to a currency. Text fields always have a maximum length, and texts a user reads are translatable. The name space of the catalog stays as it is. The price had been kept as a historical exception with a narrower precision; the project withdrew that exception on 2026-10-09 and amended the decision.

## Why

Different working sessions had modelled the same situation in different ways: identity keys, enumerations against code tables, decimal precision. One way per situation keeps the catalog consistent.

## What it means for the application

- Every product, detail row and other record has a hidden generated identity plus "created" and "changed" information, which is why a record can be traced to a person and a time.
- A user picks a category, subcategory or currency from a list of values, never types free text for them. See [Categories](Categories) and [Subcategories](Subcategories).
- A price holds up to two decimals and always comes with a currency. See [Products](Products).
- Text values have a length limit, and category and subcategory names appear in the user's language.

## Source

[ADR-0003: CDS modeling rules](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0003-cds-modeling-rules.md)
