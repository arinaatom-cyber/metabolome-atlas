# Selection and planned metabolite harmonization

## Screening

1. Deduplicate by repository accession, keeping analysis identifiers distinct.
2. Require human biological origin.
3. Select human tissues, cell lines and primary cellular material; exclude fluids, isolated QC, blanks and out-of-scope material.
4. Assess metabolomic coverage; distinguish broad metabolomics from narrow targeted panels, lipid-only studies and tracer-only data.
5. Record LC–MS/MS (DDA/IDA, DIA, SRM/MRM) or eligible GC–MS; check analysis-specific acquisition and sample-linked tandem evidence where required. Instrument model alone is not evidence of MS/MS.
6. Retain normal or cancer-related biological contexts; distinguish untreated cancer cells from healthy controls.
7. Reconcile selected biological samples with quantitative matrix columns and metadata. Record unresolved limitations; do not infer missing mappings.

## HMDB crosswalk (planned)

Preserve the source compound name, identifier, adduct, formula, stereochemical specificity and analysis context when available. Use stable identifiers and exact structure matches where supported. Name-only or fuzzy candidates require review, and one-to-many mappings remain unresolved until supported. Retain the database version and provenance of every assignment. Do not convert generic lipid species or unresolved isomers into a single exact structure without evidence. Do not merge features, isotope labels, adducts or quantities solely because names appear similar.

## Catalogue counting

The catalogue unit is accession, not a biological sample or donor. Anatomical categories are navigation groups and can overlap. Modeled lineages and multi-organ studies have separate labels. No metabolite-level coverage is reported until the crosswalk and matrices are validated.
