# Early Termination of Clinical Trials, 2008–2017

A categorical data analysis of which clinical trials are terminated early, and why, using Phase 2 and Phase 3 trials registered on ClinicalTrials.gov.

**Data:** ClinicalTrials.gov, the registry of clinical studies run by the US National Library of Medicine, downloaded through its public API (version 2) on 10 December 2026.

**Notebook:** `TerminateClinicalTrial.ipynb` is shared for reading, with all outputs saved. It uses helper functions provided in the NUS ST5213 course, which are not included in this repository, so it will not run as-is.

**Problem statement:** `PROBLEM.md` sets out the research question, the four sub-questions and the methods used for each.

## Files

| File | Contents |
|---|---|
| `TerminateClinicalTrial.ipynb` | Download, cleaning and analysis (Q1–Q4), with outputs |
| `PROBLEM.md` | Research question, sub-questions and methods |
| `trials_extracted.csv` | One row per trial, with the fields taken from the registry (40,185 trials) |
| `trials_clean.csv` | The cleaned data used in the analysis (35,177 trials) |
| `requirements.txt` | Python packages and versions used |

The raw download (`trials_raw_2026-12-10.json`, about 600 MB) is not included because of its size. The notebook's download cell recreates it from the API, but the registry is updated continually, so a new download will differ slightly from the 10 December 2026 snapshot.

## Selecting the trials

The API query keeps interventional trials in Phase 2 or Phase 3, with a start date between 1 January 2008 and 31 December 2017, and an overall status of Completed or Terminated. This returned 40,185 trials.

- **Start window.** Registration became a legal requirement for many US trials from late 2007, so earlier records are less complete. Trials started by 2017 have had at least nine years to finish, and most ended before COVID-19 disrupted trials in 2020.
- **Status.** Withdrawn trials (stopped before the first participant enrolled) and trials with an Unknown status (past their completion date but never updated) are excluded, so every trial has a final outcome.
- **Start date type.** 23,969 trials have no start date type recorded. None of the 40,185 is marked as an estimated date, and the blanks are concentrated in the earliest years (3,826 of 4,386 trials started in 2008, falling to 37 of 3,694 in 2017), consistent with the field not being recorded for older registrations. A Completed or Terminated trial must have started, so these trials are kept.

## Cleaning

| Step | Trials removed | Trials remaining |
|---|---|---|
| Downloaded | | 40,185 |
| Phase 1/2 trials removed (also returned by the API's phase filter) | 4,743 | 35,442 |
| Sponsor class Individual or Unknown, or missing allocation, masking or healthy-volunteer status | 265 | 35,177 |

**Outcome.** `terminated` is 1 for Terminated trials and 0 for Completed trials. 5,342 of the 35,177 trials (15.2%) were terminated.

**Phase.** Three levels: Phase 2, Phase 2/3 and Phase 3.

**Sponsor.** The lead sponsor class is grouped into **Industry**; **Government** (NIH, other US federal and other government); and **Academic/other** (universities, hospitals, foundations and research networks).

**Data monitoring committee.** 3,434 trials do not report whether they have one. Rather than dropping them, the variable has three levels (Yes, No, Not reported). The not-reported group turns out to differ from both other groups, so the missing information is not random.

**Site type.** Number of sites and number of countries are combined into one variable: Single site; Multi-site, one country; Multinational (sites in two or more countries); and Not listed (1,935 trials with no sites listed). A single-site trial is always in one country, and keeping the two variables separate would give two identical "Not listed" columns.

**Intervention type.** Trials can list several intervention types (145 combinations). These are grouped in order: **Biological** (any biological, with or without a drug); **Drug only**; **Drug + other**; and **Non-drug**. Registrants often list a placebo as "Other", so some "Drug + other" trials are drug-versus-placebo trials.

**Other indicators.** Randomised, blinded (any masking), cancer trial (any condition term under the MeSH heading Neoplasms) and healthy volunteers accepted.

**Not used as predictors.** Enrolment count, completion dates and trial duration. Once a trial ends, the registry replaces the planned enrolment with the actual number, and a terminated trial enrols fewer patients and ends sooner almost by definition, so these would give away the outcome.

**Grouped data for Q2.** Q2 uses one row per phase × sponsor group × start year. Government trials are combined with academic/other trials here, because the Government × Phase 2/3 rows contain as few as 4 trials a year, with no terminations in half the years.

**Reasons for stopping (Q4).** 705 terminated trials (13.2%) give no reason and are excluded from Q4. The remaining reasons are coded as poor recruitment if they mention recruitment, accrual or enrolment. Hand checks of a random sample and of all industry Phase 2/3 reasons suggest roughly 3–6% are misclassified, mostly where enrolment is mentioned as the action taken ("halt enrollment") rather than the cause.

## Conclusions

Of the 35,177 Phase 2 and Phase 3 trials that started between 2008 and 2017, 15.2% were terminated early. This rate did not change meaningfully over the ten years. Trials started in 2017 were terminated slightly more often, partly because some were still running when COVID-19 disrupted trials in 2020.

At first glance, industry-sponsored trials look less likely to be terminated than trials run by universities, hospitals and governments (13.4% vs 16.9%). Most of this difference comes from how industry trials are designed rather than from who runs them. Once design is taken into account, industry and academic Phase 2 trials are terminated at the same rate. Industry Phase 3 trials are still terminated somewhat less often, while industry trials that combine Phase 2 and Phase 3 are terminated more often. The evidence that the sponsor effect differs between phases is moderate rather than strong.

The design features linked most strongly to termination are:

- **Trials that accept healthy volunteers** are much less likely to be terminated, with less than half the odds of other trials.
- **Cancer trials** are more likely to be terminated, with about 1.6 times the odds of trials in other conditions.
- **Trials with a data monitoring committee** are more likely to be terminated, because such committees exist to stop trials early when safety concerns arise or the answer is already clear.
- **Single-site trials** are more likely to be terminated than trials run at several sites.
- **Blinded trials and trials of non-drug interventions** are somewhat less likely to be terminated.

About two in five terminated trials stopped because they could not recruit enough patients. The reason for stopping depends mainly on the sponsor: about half of academic and government terminations were due to poor recruitment, compared with a quarter of industry terminations. Industry trials stop more often for business decisions, lack of efficacy or safety. Multinational trials rarely stop for poor recruitment, while cancer trials stop for poor recruitment more often than trials in other conditions.

For anyone planning or funding a trial, the most exposed trials are academic, single-site cancer trials, which have about a one-in-four chance of being terminated, mostly because too few patients enrol. Running a trial across several countries does not reduce the overall chance of termination, but it makes poor recruitment a much less likely cause.

## Limitations

- ClinicalTrials.gov is filled in by sponsors and investigators. Fields can be missing, out of date or inconsistent between records.
- The results apply to the snapshot downloaded on 10 December 2026.
- Trials with an Unknown status, or still running, are excluded. Long trials started near the end of the period are more likely to be excluded, which may partly explain the higher termination rate for trials started in 2017.
- Planned sample size, a known predictor of termination, cannot be used, because the registry replaces it with the actual enrolment once a trial ends. The number of sites may similarly reflect sites that actually opened rather than those planned.
- Sponsor class is coarse: a small biotech company and a large pharmaceutical company are both Industry.
- Termination is not always a failure. Trials stopped early because the answer was already clear are counted in the same way as trials stopped for lack of funding, except in Q4.
- This is observational data, so the associations are not causal.
- The trial-level models show overdispersion, handled only approximately because most covariate patterns are small. The design-feature results are robust to this, but the phase × sponsor interaction should be read as moderate evidence, and the Q4 model was not adjusted.
- Q4 excludes the 13.2% of terminated trials that give no reason, and its keyword coding misclassifies roughly 3–6% of reasons.
