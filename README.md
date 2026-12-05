# Gut microbiome profiles across five selected cohorts

An exploratory, family-level comparison of gut microbiome sequencing data from projects in Austria, India, Jordan, Malawi, and Tanzania. The main question is how observed microbial family profiles differ across these selected cohorts. A focused description of the Jordanian cohort is included in the report appendix.

## Study design

The data come from the MicroBioMap compendium, loaded in R with `MicroBioMap::getCompendium()`. The analysis selects one source project per country:

| Country | Project | Runs selected before quality control |
| --- | --- | ---: |
| Austria | PRJNA390475 | 51 |
| India | PRJNA657036 | 53 |
| Jordan | PRJNA445932 | 40 |
| Malawi | PRJEB3079 | 114 |
| Tanzania | PRJNA395034 | 60 |

Projects were selected to reduce the risk of treating repeated specimens as independent and to obtain reasonably comparable cohort sizes. Unique run and sample accessions alone do not prove that participants are distinct; participant-level independence still requires checking the source studies. **Country and project are perfectly confounded** in this design. Differences in the report describe these country–project cohorts, not isolated national or geographic effects.

## Analysis workflow

1. Select the five projects using ISO country and project metadata.
2. Retain usable family assignments and aggregate taxon counts to family level.
3. Keep samples with at least 80% of original counts assigned to retained families.
4. Review sequencing depth, observed family richness, Shannon diversity, and unusually low-richness samples. Exclude one Jordanian sample with only 28 retained family counts; retain three other flagged samples pending evidence of a technical problem.
5. Check alpha diversity after subsampling eligible samples to 10,000 retained counts. This subsampling is a sensitivity check, not the input for differential abundance.
6. Describe family proportions and explore ordination on a balanced display subset of 24 depth-eligible samples per country. Bray–Curtis is the primary ordination; robust Aitchison is a ratio-based sensitivity view.
7. For differential abundance, use **all 261 depth-eligible samples** (at least 10,000 retained family counts), rather than the balanced display subset. Test families detected in at least five samples overall.
8. Test each family across all five cohorts with Kruskal–Wallis on within-sample proportions and adjust across tested families with Benjamini–Hochberg (BH). Use pairwise Wilcoxon tests with BH adjustment across the full set of family-by-country-pair tests.
9. Fit ANCOM-BC2 to raw family counts as a model-based comparison; inspect pseudocount sensitivity and compare model directions with observed proportions.

After depth filtering, sample numbers are Austria 50, India 53, Jordan 27, Malawi 107, and Tanzania 24. The 10,000-count threshold removes many Jordanian and Tanzanian samples, so this analysis set represents a selected subset of those cohorts.

## Current results and limits

The marginal analysis tests 97 families: 89 pass BH FDR < 0.05 in the global test, and 492 of 970 family-by-pair tests pass BH FDR < 0.05. ANCOM-BC2 identifies 79 robust global associations among the 97 families. These are associations among selected cohorts; the design cannot separate country from project effects.

The observed Veillonellaceae proportions illustrate why model results need checking: the median is 3.99% in Jordan and 1.48% in India, while the ANCOM-BC2 model estimates the opposite direction on its bias-corrected scale. The model estimates and the observed percentages answer different questions; this discrepancy is reported, not resolved as a biological effect.

An exploratory two-dimensional RCM fit to raw counts retained 120 samples and 70 families after its additional trimming. Its second dimension did not converge even after 2,000 iterations. Its sample and family plot should not be used as evidence of country separation. The report's RCM section is being moved to an appendix as a documented sensitivity analysis.

The major limitations are unverified participant-level independence, perfect country–project confounding, large differences in retained sequencing depth, sparse families, and the compositional nature of observed proportions. Neither the read counts nor the proportions directly measure absolute microbial load.

## Files and running the report

- [`microbiome_project_final.Rmd`](microbiome_project_final.Rmd): analysis code, figures, findings, discussion, and Jordan-focused appendix.
- `README.md`: project overview and reproduction notes.

Use R with the packages **MicroBioMap**, **mia**, **vegan**, **ANCOMBC**, **RCM**, **SummarizedExperiment**, and **rmarkdown** available. The compendium is obtained by the report's `getCompendium()` call; the full data are not bundled with this README. Run the R Markdown file from a working directory containing the report:

```r
rmarkdown::render("microbiome_project_final.Rmd")
```

The document contains exploratory RCM code that currently fits a nonconvergent two-dimensional model. For a report intended for sharing, move that diagnostic to the appendix and disable its execution or omit its plot, as discussed in the findings. Check package versions, data access, and source-project participant documentation before claiming reproducible independent-sample inference.

## Analysis status

This is an evolving learning project. Findings are updated after reviewing each output. The report is descriptive and exploratory; it is not a population-wide estimate of national microbiomes.
