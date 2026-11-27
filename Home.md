
# Home

| Key | Value |
|---|---|
| Summary | Entry page of the Product Catalog business-rules wiki, with its folders and how to read them. |
| Tags | home, index |


This wiki explains the Product Catalog in plain language: what the catalog holds, which rules a product follows, why each rule exists and when it changed. It is written for anyone who works with the catalog, with or without the code.

## How to read it

Each page covers one topic and starts with a one-sentence summary. Words you may not know are explained in the [Glossary](Glossary). Start with the folder that matches your question:

- You want to do something in the catalog: read a [how-to page](How-to).
- You want to know why the catalog refuses a value: read a [rule page](Business-rules).
- You want to know what a record holds: read a [domain page](Domain-model).
- You want to know why the catalog works the way it does: read a [decision page](Decisions).
- You connect another system to the catalog: read the [API page](API).

A rule page has a stable id such as `BR-PRODUCTS-001`, a status (`planned`, `active` or `retired`) and a history table with the date, the change and its source. The id never changes, so it can be quoted in a ticket.

## Folders

- [Business rules](Business-rules): one page per rule.
- [Domain model](Domain-model): one page per entity of the catalog.
- [How-to](How-to): what a user does, step by step.
- [Decisions](Decisions): the decisions behind the rules.
- [API](API): the OData API, generated from the OpenAPI document.
- [Glossary](Glossary): the words this wiki uses.

## How-to pages

- [Find a product](Find-a-product)
- [Create a product through a draft](Create-a-product-through-a-draft)
- [Edit, save, keep or discard a draft](Edit-save-keep-or-discard-a-draft)
- [Choose a category and subcategory](Choose-a-category-and-subcategory)
- [Fill the details of a product](Fill-the-details-of-a-product)
- [Import products from Excel](Import-products-from-Excel)
- [Who may do what](Who-may-do-what)

## Decision pages

The decisions that shape the product, in plain language. The [decisions folder](Decisions) lists them all, and [Pipeline decisions](Pipeline-decisions) lists the decisions about tooling and documentation.

- [The catalog data follows one set of modeling rules](The-catalog-data-follows-one-set-of-modeling-rules)
- [Code lists use stable upper-case codes](Code-lists-use-stable-upper-case-codes)
- [Fixed lists of values are chosen from a dropdown showing names](Fixed-lists-of-values-are-chosen-from-a-dropdown-showing-names)
- [Products are edited through drafts](Products-are-edited-through-drafts)
- [The catalog is open to signed-in users with a viewer or editor role](The-catalog-is-open-to-signed-in-users-with-a-viewer-or-editor-role)
- [A draft or locked product is marked in the list](A-draft-or-locked-product-is-marked-in-the-list)
- [A custom filter field replaces the standard field of its property](A-custom-filter-field-replaces-the-standard-field-of-its-property)
- [Products are imported from an Excel workbook](Products-are-imported-from-an-Excel-workbook)
- [A dependent field offers only the values of its parent field](A-dependent-field-offers-only-the-values-of-its-parent-field)
- [A field is disabled until the field it depends on is filled](A-field-is-disabled-until-the-field-it-depends-on-is-filled)
- [Product details are rows of reusable attributes](Product-details-are-rows-of-reusable-attributes)
- [Product details are typed and shown as a generated form](Product-details-are-typed-and-shown-as-a-generated-form)
- [Validation rules follow one toolkit and prevent before they refuse](Validation-rules-follow-one-toolkit-and-prevent-before-they-refuse)
- [Documentation descriptions live in doc comments and the API document is generated](Documentation-descriptions-live-in-doc-comments-and-the-API-document-is-generated)

## Rules

- [The subcategory belongs to the product's category](The-subcategory-belongs-to-the-products-category)
- [Only signed-in users reach the catalog](Only-signed-in-users-reach-the-catalog)
- [Viewers read, editors change](Viewers-read-editors-change)
- [Code lists are readable by every signed-in user](Code-lists-are-readable-by-every-signed-in-user)
- [A product is created and changed through a draft](A-product-is-created-and-changed-through-a-draft)
- [A product needs a name, price, currency, stock, category and subcategory](A-product-needs-a-name-price-currency-stock-category-and-subcategory)
- [Price, stock and rating stay within their bounds](Price-stock-and-rating-stay-within-their-bounds)
- [Category, subcategory and currency must exist](Category-subcategory-and-currency-must-exist)
- [The subcategory field stays disabled until a category is chosen](The-subcategory-field-stays-disabled-until-a-category-is-chosen)
- [Changing the category clears a subcategory that no longer fits](Changing-the-category-clears-a-subcategory-that-no-longer-fits)
- [A subcategory change must not leave details that do not fit](A-subcategory-change-must-not-leave-details-that-do-not-fit)
- [Detail rows follow the attributes of the subcategory](Detail-rows-follow-the-attributes-of-the-subcategory)
- [An attribute is used once per product and belongs to the subcategory](An-attribute-is-used-once-per-product-and-belongs-to-the-subcategory)
- [A detail value matches the value type of its attribute](A-detail-value-matches-the-value-type-of-its-attribute)
- [A number detail stays within its bounds and is whole when required](A-number-detail-stays-within-its-bounds-and-is-whole-when-required)
- [A list detail value belongs to the list of its attribute](A-list-detail-value-belongs-to-the-list-of-its-attribute)
- [A value of a multi-choice detail is selected once and belongs to its list](A-value-of-a-multi-choice-detail-is-selected-once-and-belongs-to-its-list)
- [An import creates all products or none](An-import-creates-all-products-or-none)
- [The header row names known columns once and includes the mandatory ones](The-header-row-names-known-columns-once-and-includes-the-mandatory-ones)
- [The import file is an xlsx workbook with product rows within the size limits](The-import-file-is-an-xlsx-workbook-with-product-rows-within-the-size-limits)
- [An imported product name must be new](An-imported-product-name-must-be-new)
- [Every imported row follows the rules of a product](Every-imported-row-follows-the-rules-of-a-product)

### Validation rules of #10

These rules are active since 2026-11-12 (feature products-validations); each page says what the user sees.

- [A product name has at least three characters](A-product-name-has-at-least-three-characters)
- [A product name is unique in the catalog](A-product-name-is-unique-in-the-catalog)
- [A price is above zero](A-price-is-above-zero)
- [A price in a currency without minor units has no decimals](A-price-in-a-currency-without-minor-units-has-no-decimals)
- [An image address uses https and has no spaces](An-image-address-uses-https-and-has-no-spaces)
- [A product in stock needs a description](A-product-in-stock-needs-a-description)
- [A detail that the subcategory requires must be filled](A-detail-that-the-subcategory-requires-must-be-filled)
- [A detail number stays within the bounds of its subcategory](A-detail-number-stays-within-the-bounds-of-its-subcategory)
- [Storage is not below memory](Storage-is-not-below-memory)
- [Battery life is available only for a wireless device](Battery-life-is-available-only-for-a-wireless-device)
- [Memory is a power of two](Memory-is-a-power-of-two)

## Where to edit

The source of this wiki is the folder `docs/wiki/` of the repository. The GitHub Wiki is a read-only mirror of it: a change made in the wiki is overwritten at the next sync.
