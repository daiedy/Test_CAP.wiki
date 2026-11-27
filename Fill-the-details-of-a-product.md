
# Fill the details of a product

| Key | Value |
|---|---|
| Summary | Enter the typed details that the product's subcategory asks for, such as colour or weight. |
| Tags | products, details, attributes |
| Code | `app/products/webapp/ext/fragment/DetailsForm.fragment.xml`, `app/products/webapp/ext/fragment/DetailsForm.js`, `srv/annotations/ProductDetails.cds` |


## Goal

Record the extra facts that describe a product of a given subcategory, so that products of the same kind can be compared.

## Steps

1. Open a product in edit mode or a new draft, with a subcategory chosen; see [Choose a category and subcategory](Choose-a-category-and-subcategory).
2. Go to the Details section. It shows one line for each **attribute** (see the [Glossary](Glossary)) that the subcategory asks for, in a fixed order. You cannot add or remove lines yourself.
3. Fill the lines you know. Most values are optional; a line whose label carries the required marker must be filled before Save. An empty number line shows its allowed range as a hint (for a laptop screen 10–18 in). Battery Life of a wireless device stays disabled until a wireless connectivity is selected; removing the last one clears it and a short message says so. How a line is filled depends on its **value type**: free text, a whole number, a decimal number (with its unit and allowed range shown), one choice from a dropdown list, or several choices from a list.
4. Read the counter "Filled N of M" at the top of the section. It is green when every line is filled and orange otherwise; a product with unfilled optional lines can still be saved.
5. Choose Save. Wrong values are shown next to their line and block the save until fixed.

Which attributes a subcategory offers is described in [Subcategory attributes](Subcategory-attributes).

Viewers see the details in the same section as read-only text; an empty line shows an empty indicator.

## Rules that apply

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category): the subcategory decides which lines appear.
- [A detail value matches the value type of its attribute](A-detail-value-matches-the-value-type-of-its-attribute): a value must fit its line (text in a text line, a number in a number line).
- [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required): a number must be inside the minimum and maximum of the attribute, and a whole-number line takes no fraction.
- [A list detail value belongs to the list of its attribute](A-list-detail-value-belongs-to-the-list-of-its-attribute) and [A value of a multi-choice detail is selected once and belongs to its list](A-value-of-a-multi-choice-detail-is-selected-once-and-belongs-to-its-list): a list choice must come from the list of that attribute, and the same choice cannot be selected twice.
- [An attribute is used once per product and belongs to the subcategory](An-attribute-is-used-once-per-product-and-belongs-to-the-subcategory): a product has at most one line per attribute.
- [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory): the lines follow the subcategory; changing it can drop filled values, and a warning says which.
- [A detail that the subcategory requires must be filled](A-detail-that-the-subcategory-requires-must-be-filled) (BR-DETAILS-007).
- [A detail number stays within the bounds of its subcategory](A-detail-number-stays-within-the-bounds-of-its-subcategory) (BR-DETAILS-008).
- [Storage is not below memory](Storage-is-not-below-memory) (BR-DETAILS-009).
- [Battery life is available only for a wireless device](Battery-life-is-available-only-for-a-wireless-device) (BR-DETAILS-010).
- [Memory is a power of two](Memory-is-a-power-of-two) (BR-DETAILS-011).

