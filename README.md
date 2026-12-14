# Sunni Cancer Research Collaboration

A family-led effort to help qualified researchers review molecular evidence and identify questions worth discussing with the treating oncology team.

We are seeking help with cancer bioinformatics, HLA interpretation, neoantigen evidence, and reproducible visualization. Please open an issue with your research background, the question you can help answer, and supporting references. Do not post another person's private records or credentials.

## What is available

The [December 14 review of the revised Serova design](data/serova-board-review-2026-12-14.json) records the T1 board counts and the December 8 provider update. The revised design contains 28 windows. Serova reports retaining 14 targets from the provisional design.

The [December 4 BostonGene file inventory](data/bostongene-file-inventory-2026-12-04.json) records the assay types and file counts listed in the delivery manifest. Serova subsequently confirmed analyzing the newer BostonGene data for the revised design. File-level verification and Tempus inclusion remain open.

The December 3 release contains a limited, source-attributed summary of the Serova board reviewed December 3, 2026:

- [Board overview](data/serova-board-review-2026-12-03.json): observed counts and limitations.
- [Selected candidate labels](data/selected-candidate-labels-2026-12-03.csv): the 30 entries displayed under “In cassette”, preserving the provider's category labels. These are not 30 validated treatment targets.
- [Example evidence review](docs/example-evidence-review.md): a short paraphrased account of the displayed PKHD1 candidate and its uncertainties.
- [Research questions](docs/research-questions.md): priorities for independent review.
- [Candidate template](data/candidates-template.csv): an empty format for future authorized exports.

## Important boundaries of this release

This is not a full sequencing dataset, complete board export, independently reproduced analysis, or treatment recommendation. Raw FASTQ/BAM/VCF files, full construct sequences, clinical reports, login details and patient portal links are not included. No Tempus sequencing files have been imported or analyzed in this repository.

Provider statements are attributed to Serova and are not independently verified. A prediction of binding or immunogenicity is not proof of tumor presentation, a measured T-cell response, or clinical benefit. Clinical decisions remain with the patient and treating physicians.

## How to help

1. Identify an evidence gap from the research questions.
2. Explain what existing evidence supports your suggestion and what data would be needed to test it.
3. Distinguish published findings, computational predictions and hypotheses.
4. Propose corrections through issues or pull requests, preserving provenance and uncertainty.

Please do not claim this repository establishes eligibility for a trial or the effectiveness of a proposed vaccine. Do not contact providers on the family's behalf through this repository.

## Updates and provenance

Each snapshot records the observation date separately from specimen collection and analysis dates. Unknown values remain unknown. New data will be added in separate versioned files; comparisons must account for specimen type, assay, treatment timing and methods. The current sidebar counts should not be equated with earlier mutation or antigen-window counts without checking definitions.

This is an independent family project. No endorsement by Serova, Tempus or any treating institution is implied. No license to third-party provider materials is granted by this repository.
