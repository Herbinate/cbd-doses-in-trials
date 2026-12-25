---
license: cc-by-4.0
language:
- en
pretty_name: "Cannabidiol doses tested in 78 randomised trials, by condition"
size_categories:
- n<1K
tags:
- cannabidiol
- cbd
- medical-cannabis
- dosing
- randomised-controlled-trials
- evidence-synthesis
configs:
- config_name: trials
  data_files: "trials.csv"
  default: true
- config_name: summary
  data_files: "summary.csv"
---

# Cannabidiol doses tested in 78 randomised trials, by condition

Which doses of oral cannabidiol (CBD) researchers gave to people with a health condition or symptom in 78 randomised trials published from 1980 to 2026. Each row gives the condition, who took part, the lowest and highest dose, how often and for how long it was taken, and the DOI of the study.

Edition 2026-12. Author: Andrew Damian. Published by [Herbinate](https://herbinate.com/). Source page: https://herbinate.com/research/cbd-doses-in-trials

## Main results

In 42 trials that gave a fixed daily dose in milligrams, the median highest dose was 300 mg of CBD a day. The highest dose in a trial ranged from 15 mg to 1,200 mg a day. In 28 of the 42 trials the highest dose was 300 mg a day or more. In 5 it was 50 mg or less.

| Condition group | Trials | Median highest daily dose | Range of highest doses |
|---|---|---|---|
| Substance use | 9 | 800 mg | 300 to 1,200 mg |
| Anxiety, mood and stress | 5 | 300 mg | 25 to 300 mg |
| Heart, gut, skin and other | 5 | 300 mg | 60 to 450 mg |
| Cancer | 3 | 300 mg | 135 to 600 mg |
| Neurology and development | 3 | 300 mg | 80 to 300 mg |
| Pain and joints | 10 | 150 mg | 20 to 800 mg |
| Sleep | 4 | 125 mg | 15 to 300 mg |

Each trial counts once, by its highest dose. Lower doses tested in the same trial are in the full table. The other 3 of the 42 trials were in psychosis (2) and epilepsy (1), too few for a row of their own.

Another 16 trials set the daily dose by body weight, mostly in children and in epilepsy. Their median highest dose was 20 mg per kilogram a day, and the highest was 50. In 17 trials people took a single dose in milligrams, with a median highest dose of 600 mg.

**This is a record of what was tested, not a dosing guide.** It does not say which doses worked or were safe for a given person. High doses of CBD can affect the liver and interact with other medicines. Talk to a doctor before taking CBD for a health problem.

## Columns in `trials.csv`

One row is one trial. One paper reported two trials, so 78 rows come from 77 papers.

- `year`, `title`, `journal`, `doi`, `source_url`, `pmid`: the published study.
- `condition`: what the participants had. `condition_group` is our grouping.
- `participants`: age group. `randomised`: number of people reported in the abstract, empty where the abstract does not give it. Some abstracts report only those who were analysed.
- `schedule`: daily, single, weekly, or four doses around an operation.
- `lowest_dose`, `highest_dose`, `dose_unit`: the range across all CBD groups in the trial, including the build-up where the abstract describes it. Doses taken two or three times a day are added up into a daily total.
- `days`: length of treatment, empty where the abstract does not give it.
- `note`: anything that changes how the row should be read.

`summary.csv` gives the median, smallest and largest highest dose for every group with at least three trials.

## How the trials were chosen

1. We searched a library of about 170,000 published papers related to cannabis for randomised trials that name CBD. That gave 711 papers.
2. A script kept 227 papers about CBD given by mouth without THC, with a dose in milligrams in the abstract. It removed animal studies, reviews, protocols and pooled analyses.
3. The dose passage of each of these abstracts was read with an AI assistant. We kept trials in people with a condition or symptom. We removed studies in healthy volunteers, products that also delivered a measured dose of THC, combinations where no group took CBD alone, and papers without a DOI.
4. Several papers on the same trial were merged into one row.
5. A script checked every dose and participant count against the abstract, and every DOI against doi.org. The number of participants in one trial, of heroin use disorder, comes from a published report on it.

No second person coded the trials independently. If a row matters for your work, open the paper. Corrections are welcome through the website.

## How to read the numbers

- **Not a systematic review.** The library is broad but not complete, and trials whose abstract gives no dose in milligrams are missing.
- **Tested is not effective.** This edition does not record results. Many of these trials found no difference from placebo.
- **Products differ.** Purified CBD, CBD-rich extracts and new formulations are absorbed differently, and so is CBD taken with food. The same number of milligrams is not the same exposure.
- **Compare like with like.** Do not mix rows with different units or schedules.

## Files

- `trials.csv`: 78 rows, 16 columns
- `summary.csv`: 16 rows, 7 columns

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source with a link:

> Andrew Damian, Herbinate (2026). Cannabidiol doses tested in 78 randomised trials, by condition. Edition 2026-12. https://herbinate.com/research/cbd-doses-in-trials https://doi.org/10.5281/zenodo.25642990
