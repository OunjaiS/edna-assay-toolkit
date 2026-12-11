# eDNA Assay Toolkit

Computational workflows for environmental DNA (**eDNA**) primer/probe design and **qPCR / dPCR** Limit of Detection (LOD) and Limit of Quantification (LOQ) calculation.

**Author:** Sarawut Ounjai, PhD ([ORCID: 0000-0002-9961-8825](https://orcid.org/0000-0002-9961-8825))

---

## Repository Structure

```text
edna-assay-toolkit/
├── Primer_Probe_Design/               # Species-specific eDNA primer & probe design workflow
│   ├── 1_NCBI_pull_sequences.ipynb    # Automated sequence & metadata retrieval from NCBI GenBank
│   ├── 2_Alignment_fasta_mafft.ipynb  # Multiple sequence alignment & filtering with MAFFT
│   ├── 3_PP_design.ipynb              # Candidate primer/probe region selection & specificity checks
│   └── data/                          # Reference FASTA alignments & metadata for Thai freshwater fish
│
└── LOD_LOQ_Calculator/                # Statistical LOD & LOQ modeling in R
    ├── dPCR/
    │   ├── dPCR_LOD_LOQ_calculatorV2.R
    │   └── example_data/
    └── qPCR/
        ├── qPCR_LOD_LOQ_calculator.R
        └── example_data/
```

---

## Key Modules

1. **Primer & Probe Design (`Primer_Probe_Design/`)**
   - Automated retrieval of target and sympatric non-target fish sequences from GenBank.
   - Sequence curation, MAFFT alignment, and diagnostic conserved/variable region identification for hydrolysis probe assays.
2. **LOD & LOQ Statistical Calculators (`LOD_LOQ_Calculator/`)**
   - R pipelines for estimating curve-fitted Limit of Detection (LOD) and Limit of Quantification (LOQ) across serial dilution standards for both quantitative PCR (**qPCR**) and digital PCR (**dPCR**) assays.

---

## Related Publications

- Osathanunkul, M., **Ounjai, S.**, Osathanunkul, R., & Madesis, P. (2026). Catching common carp with eDNA in Thailand's rivers. *iScience*, 29(2), 114583. https://doi.org/10.1016/j.isci.2025.114583
- Osathanunkul, M., Osathanunkul, K., **Ounjai, S.**, Jutagate, T., & Suwannapoom, C. (2026). Tracing the rise of silver carp (*Hypophthalmichthys molitrix*) in Thailand with eDNA. *NeoBiota*, 105, 209–228. https://doi.org/10.3897/neobiota.105.165755

---

## License

Released under the [MIT License](LICENSE).
