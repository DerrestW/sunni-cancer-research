# Questions for an authorized research review

1. Which specimen, collection date and sequencing assay underpin each board result? Which Tempus data, if any, have been incorporated?
2. What does each sidebar count represent, and which design version explains changes from earlier summaries?
3. Which targets have mutant-allele RNA support versus gene-level expression alone?
4. Which HLA alleles are retained, lost or unresolved? Separate DNA copy number, RNA abundance and experimentally measured surface presentation.
5. Which statements describe computational predictions versus actual assays? Request method versions, calibration limits and exclusion reasons.
6. What uncertainties arise from tumor purity, subclonality, archival specimens, sampling and intervening treatment?
7. Which additional analysis could change a clinical decision, and who on the clinical team will review it?

## Tempus update workflow

Obtain an authorized export, identify assay and specimen, record file checksums and reference genome, and store raw files in controlled-access storage outside Git. Keep original clinical reports separate from researcher annotations. Do not infer tissue results from a blood assay or assume a panel is whole-exome sequencing. Produce an attributed comparison only after verifying file contents. Share only the exact materials the patient approves and for which redistribution is permitted.

## Future data releases

Maintain an explicit file inventory and share only the intended materials. Never include credentials or patient portal links. Raw sequencing and private medical records belong in separately controlled storage, not public Git history. New provider exports should retain source attribution and their permitted use terms.
