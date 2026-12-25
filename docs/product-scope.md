# Product scope

## Product boundary

CatalogEnrichmentMesh is intended to help sellers create structured product-catalog records and channel-ready listing drafts from multimodal seller-provided information.

The product concept covers input material, product attributes, variants, categories, listing content, and follow-up questions for missing information. Its boundary is catalog creation from seller input, not full product-information governance or ongoing enterprise catalog management.

## Input and output areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Product images | Provide visual context for product identification and attributes. | Part of the stated product concept; supported formats and image rights remain open. |
| Video | Provide additional product views or feature context. | Part of the stated product concept; formats and evaluation criteria remain open. |
| Voice | Capture seller-described product details. | Part of the stated product concept; supported languages and quality remain open. |
| Packaging text | Include visible product information and specifications. | Part of the stated product concept; product-category coverage remains open. |
| Written descriptions | Supplement media with seller-provided product information. | Part of the stated product concept; input formats and validation remain open. |
| Structured attributes | Organize product facts into reusable fields. | Intended output; attribute definitions and confidence criteria remain open. |
| Variants and categories | Relate product options and categorize catalog entries. | Intended output; taxonomy and variant rules remain open. |
| Listing drafts | Prepare titles, descriptions, and channel-oriented product content. | Intended output; supported channels and requirements remain open. |
| Follow-up questions | Request missing, unclear, or contradictory product details. | Intended capability; completeness rules and question prioritization remain open. |

## Product-level expectations

Future outputs should be:
- grounded in the seller material actually provided;
- clear about which details were stated and which were inferred;
- explicit when information is missing, uncertain, or contradictory;
- traceable to relevant source material where practical;
- reviewable and correctable by sellers or catalog operators; and
- prepared as drafts until an authorized person confirms them.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human review and publication boundary

Sellers or authorized catalog operators remain responsible for confirming product facts and reviewing listing drafts before publication.

The product concept does not establish automatic publishing authority, guaranteed marketplace compliance, or independent verification of product claims.

## Non-goals and boundaries

- **Not a full PIM platform.** The product focus is creation and enrichment from seller inputs, not ongoing enterprise catalog governance.
- **Not a master-data governance suite.** No universal product-data stewardship or enterprise-wide record authority is established.
- **Not an inventory or order system.** The concept does not establish stock, warehouse, or order-management functionality.
- **Not a marketplace.** It does not own the seller's sales channel or marketplace account.
- **Not automatically correct.** Extracted attributes, variants, and categories require validation appropriate to the product and evidence.
- **Not automatic publication.** Listing drafts require human review and confirmation.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or catalog-quality outcomes.

## Scope still to be resolved

Initial sellers and product categories; supported input formats; supported languages; attribute and variant definitions; category taxonomies; completeness requirements; follow-up question behavior; source rights and provenance; supported channels and listing formats; review and approval workflow; data retention and deletion; and measurable catalog-quality criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe visual or language models, media-processing pipelines, product databases, catalog schemas, APIs, marketplace integrations, programming languages, or deployment topology.
