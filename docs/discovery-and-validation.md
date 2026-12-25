# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the CatalogEnrichmentMesh product concept. It is not an approved execution plan, technical specification, architecture, catalog standard, or release gate.

## Users and product-onboarding workflow

- Who is the primary buyer and day-to-day user?
- Which seller types and product categories should be considered first?
- Which parts of product onboarding require the most repeated manual entry?
- What inputs do sellers currently provide: images, video, voice, packaging text, or written descriptions?
- What makes a product record complete enough to prepare a listing draft?

## Input formats, permissions, and provenance

- Which image, video, voice, packaging, and text formats are in scope?
- Who owns each submitted asset, and what rights exist to process, transform, or reuse it?
- What notice, consent, or other permissions are required for voice and other personal information?
- How should the system record the origin of each extracted or inferred detail?
- What happens when inputs are missing, inaccessible, low quality, or contradictory?

## Structured attributes, variants, and categories

- Which product attributes are needed for the initial product categories?
- How should variants and product-family relationships be represented?
- Which category taxonomies or channel-specific fields matter?
- Which details must be explicitly provided by the seller rather than inferred from media?
- How should conflicting values across image, packaging, voice, and text be resolved?
- What validation rules are appropriate for each attribute?

## Follow-up and missing information

- Which missing details should trigger a follow-up question?
- How should questions be prioritized so sellers are not overwhelmed?
- How should ambiguous answers or conflicting corrections be handled?
- When is there enough verified information to prepare a listing draft?
- How should the system avoid filling gaps with fabricated product facts?

## Channel listings and review

- Which sales channels and listing formats are in scope?
- What channel-specific attributes, image rules, and content constraints apply?
- Who reviews product details and listing drafts before publication?
- How should rejected or corrected attributes be recorded?
- What evidence is needed before claiming marketplace-format compliance?

## Quality, rights, privacy, and trust

- How should extraction quality be evaluated by input type and attribute?
- How should low-confidence or unsupported claims be surfaced?
- What security, access, tenant boundaries, retention, and deletion expectations apply?
- How are seller-provided images and voice recordings protected?
- What restrictions apply to using or redistributing submitted product information and media?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative seller inputs, the described product workflow should produce the intended structured product record and identify missing required information.
2. Extracted or inferred attributes should be traceable to relevant submitted media or text and distinguishable from seller-confirmed facts.
3. Missing, malformed, unauthorized, stale, or contradictory inputs should be surfaced rather than silently converted into invented product facts.
4. Variant and category outputs should be reviewable against representative product examples.
5. Listing drafts should remain drafts until an authorized seller or catalog operator confirms them.
6. Asset permissions, customer boundaries, retention, and deletion expectations should be testable.
7. Attribute quality should be evaluated separately by product category, input type, and field.

## Evidence required before claims are made

Do not claim product-attribute accuracy, variant recognition quality, category accuracy, supported language coverage, image or media rights clearance, marketplace compliance, listing conversion improvement, or production readiness without evidence appropriate to the exact claim and context.

Useful evidence may eventually include authorized seller examples, human-reviewed attribute records, packaging-text cases, voice and video samples, conflicting-input scenarios, variant fixtures, channel-listing checks, asset-rights tests, and feedback from intended users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose a technology stack, visual or language model, media-processing pipeline, product-data schema, attribute taxonomy, variant algorithm, category system, marketplace integration, database, API, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, seller permissions, product-category scope, and measurable evidence requirements rather than being inferred from this discovery note.
