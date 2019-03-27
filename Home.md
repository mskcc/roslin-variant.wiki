## Accessing and Using Data

If you received data stored under `smb://bic.mskcc.org/[LABNAME]` (`\\bic.mskcc.org\[LABNAME]` on a PC) and cannot access it, [click here](https://bic.mskcc.org/bic/resources/how-to-access-your-results) for some steps to troubleshoot.

If a colleague at MSKCC needs access, and you would like to share it, have them [click here](https://bic.mskcc.org/bic/services/request/bic-shared-folder-request-form) to fill out a form to request access. The colleague or collaborator will need to have an `@mskcc.org` email address.

If the data you received was Roslin pipeline results, then [click here](https://github.com/mskcc/roslin-variant/wiki/Roslin-Results-v2.4) for usage documentation relevant to data analysts.

Please also [click here](https://bic.mskcc.org/bic/resources/data-retention-policy-and-charges) to read our Data Retention Policy and Storage Charges.

## About Roslin

Roslin is a **cancer informatics pipeline** maintained by the [Platform Informatics](https://ilab.mskcc.org/service_center/show_external/4165) group at the [Center for Molecular Oncology](https://www.mskcc.org/research-programs/molecular-oncology) (CMO). Its [workflow for targeted-variants](https://github.com/mskcc/roslin-variant) is capable of variant calling, annotation, and analysis of data from 341, 410, or 468 gene MSK-IMPACT assays [1], IMPACT+, HemePACT, and various exome capture kits. Additional workflows for xenograft, cell-free DNA, whole genome, and RNA-seq are planned for 2019.

Roslin builds on prior work by the [Bioinformatics Core](https://www.mskcc.org/research-advantage/core-facilities/bioinformatics), [Clinical Bioinformatics](https://www.mskcc.org/msk-impact), and [Computational Oncology](https://www.mskcc.org/departments/epidemiology-biostatistics/computational-oncology) groups, and continues to rely on their accumulated experience and expertise, with emphasis on these features:

**Modular** - Easily addon or replace sequence aligners, variant callers, false-positive filters, functional/clinical annotation, and analysis modules for manuscript-ready plots/tables.

**Reproducible** - Retain all older versions and documentation in sufficient detail to reproduce published results, with zero dependencies on proprietary software or obfuscated methods.

**Portable** - Install Roslin and process new datasets with minimal fuss on laptops, workstations, local compute clusters, or cloud compute servers.

Most of these goals are accomplished using [UCSC's Toil](https://cgl.genomics.ucsc.edu/toil) [2], a cross-platform workflow management system that uses the [Common Workflow Language](https://www.commonwl.org) (CWL), a workflow definition standard promoted by the [Global Alliance for Genomics and Health](https://www.ga4gh.org) (GA4GH).

1. Cheng, D. T., Mitchell, T. N., Zehir, A., Shah, R. H., Benayed, R., Syed, A., ... & Brannon, A. R. (2015). Memorial Sloan Kettering-Integrated Mutation Profiling of Actionable Cancer Targets (MSK-IMPACT): a hybridization capture-based next-generation sequencing clinical assay for solid tumor molecular oncology. The Journal of molecular diagnostics, 17(3), 251-264.
2. Vivian, J., Rao, A. A., Nothaft, F. A., Ketchum, C., Armstrong, J., Novak, A., … Paten, B. (2017). Toil enables reproducible, open source, big biomedical data analyses. Nature Biotechnology, 35(4), 314–316. http://doi.org/10.1038/nbt.3772