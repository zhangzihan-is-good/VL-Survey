# Virtual Life in the Age of AI: A Unifying Framework for Computational Modeling, Cross-Scale Coupling, and Validation

This repository accompanies our survey of virtual life and provides an openly accessible literature collection and a complete system coding table. We aim to make it a valuable resource for future virtual life research, supporting the discovery, comparison, testing, and integration of computational biological models across scales.

**We are committed to updating this repository regularly** as new studies and resources become available.

## Abstract

Virtual life is the computational modeling of living systems, from molecules to whole organisms, to explain biological behavior and predict responses to interventions. The field has grown rapidly, with research spanning virtual cells and tissues built largely with machine learning, mechanistic models of organs, and digital twins of patients. However, researchers from different disciplines use different names for similar models, apply the same name to models with different capabilities, and test their models in different ways. These differences limit the reuse of existing data to build other biological models, leading to wasted resources. They also make it difficult to compare models across the field. Most existing reviews focus on a single biological scale or model type. To address this gap, we used AI agents to search more than 4,000 articles published over the past 3 years and selected more than 600 for manual review and quantitative analysis. We found that algorithm choice varied with biological scale: most cell-scale systems were data-driven, whereas most organ-scale systems were mechanistic. About a third of the systems linked two modeled scales. Names correspond only loosely to capability: nearly one system in five is named for a higher scale than it models, and only 10 of 326 self-described digital twins close the loop from model-guided intervention back to measurement. We therefore propose a unifying framework for describing what each system computes. Its six model components (state, input, transition, observation, physical counterpart, and residual) and three axes (biological scale, specificity, and experimental substrate) give researchers across disciplines a common language for comparing, testing, and integrating models.

## Literature search and screening

We searched **Europe PMC, arXiv, and OpenReview** using keywords covering virtual cells, biomedical digital twins, and multiscale *in silico* biological modeling. The searches retrieved **4,486 full-text articles**. Deduplication and consolidation of versions of the same paper yielded **3,745 unique articles**.

### Literature collection: 3,745 articles

[**Browse the literature records online**](https://zhangzihan-is-good.github.io/VL-Survey/Literature_records.html)

The independent literature webpage lists every article by its stable number and title. Titles link to their DOI, or to the original source when no DOI is available. Click the arrow beside a title to view its authors and available original abstract. These article numbers match the identifiers in the Supplementary Note and remain the same across screening stages and branches.

### Two screening branches

Keyword matching in titles and abstracts formed two overlapping candidate sets. Title-and-abstract eligibility screening then selected articles for full-text assessment:

| Branch | Candidate articles | Articles retained for full-text assessment | Systems retained after full-text assessment and consolidation |
| --- | ---: | ---: | ---: |
| Virtual models | 840 | 251 | 238 |
| Digital twins | 1,297 | 351 | 326 |

Full-text assessment and consolidation grouped reports applying the same underlying model into one system, yielding **564 systems in total**. Screening and coding were assisted by Claude Opus 5.5 and GPT-6.1 Sol; the retained full-text articles were also manually read and verified, and discrepancies were adjudicated by the authors.

![Literature selection workflow: 4,486 full-text articles, 3,745 unique articles, two screening branches, and 564 retained systems](figures/literature_selection.png)

[Download the original selection-flow figure (PDF)](figures/literature_selection.pdf)

### Complete coding table: 564 systems

[**Download the complete system coding table (Excel)**](Complete_system_coding.xlsx)

The English workbook contains **564 systems and 79 columns in one worksheet**, with one system per row: **238 virtual models and 326 digital twins**. Coding from the full texts describes biological scale, specificity, model types and algorithms, cross-scale interfaces, validation evidence, credibility practices, uncertainty, counterpart data flows, and unmodeled components. Each row includes the article title, publication year, and source link so that readers can locate the corresponding research.

[**Read the column guide online**](https://zhangzihan-is-good.github.io/VL-Survey/Coding_table_guide.html) for the meaning, possible values, and applicable conditions of each field. The coding-table guide and the literature collection are separate webpages.
