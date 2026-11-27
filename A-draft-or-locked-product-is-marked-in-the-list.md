
# A draft or locked product is marked in the list

| Key | Value |
|---|---|
| Summary | The product list marks a row that has a draft or is locked by another user, through the name column and without any custom code (ADR-0015). |
| Tags | products, draft, list |
| ADR | `ADR-0015` |
| Sources | [docs/decisions/ADR-0015-list-report-draft-marker.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0015-list-report-draft-marker.md) |


## Decision

The marker in the product list is produced by one presentation setting: the product name is declared as the "semantic key" of the product. The platform then draws the draft or lock marker next to the name in the list and writes the text itself. No custom column, formatter or screen code is used. The name is deliberately not made unique: the platform only uses the semantic key to choose the marker column, while the identity of a product and the whole draft procedure run on the technical key. A uniqueness rule would be a new business rule, with its own tests, text and migration question, and would forbid legitimate duplicates; if a real business key is wanted, it is a separate feature. The marker of a draft is tested automatically; the "locked by another user" case is checked by hand, because one test session cannot create another user's draft.

## Why

Once products are edited through drafts, a user needs to see in the list which products have an unsaved draft or are being edited by somebody else.

## What it means for the application

- A product with a draft shows a draft marker beside its name, and a product that someone else is editing shows a lock marker. See [Edit, save, keep or discard a draft](Edit-save-keep-or-discard-a-draft).
- At the time of this decision two products may still have the same name; a rule that forbids it was added later (feature products-validations): [A product name is unique in the catalog](A-product-name-is-unique-in-the-catalog).
- The marker belongs to the draft procedure described in [Products are edited through drafts](Products-are-edited-through-drafts) and the rule [A product is created and changed through a draft](A-product-is-created-and-changed-through-a-draft).

## Source

[ADR-0015: Draft and lock marker in the List Report row via @Common.SemanticKey](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0015-list-report-draft-marker.md)
