# Early Termination of Clinical Trials, 2008–2017

## Why this project

Many clinical trials stop before they finish. Some stop for good reasons: the treatment works so clearly, or fails so clearly, that continuing would be unethical. Many more stop because they can't recruit enough patients, run out of money or lose the sponsor's interest. When that happens, the patients who did enrol have taken on risk for a study that may never answer its question, and the money spent is largely lost. ClinicalTrials.gov records whether each registered trial completed or was terminated. The overall termination rate shows how big the problem is. It does not show which kinds of trial are most at risk, whether the risk has changed over time, or why trials stop. Those are the questions a funder or a trial designer would actually ask, and they're what this project sets out to answer.

**Research question:** Which characteristics of a clinical trial are associated with it being terminated early, and do the trials that stop for poor recruitment differ from those that stop for other reasons?

The question is broken into four smaller questions below. Each one comes with a short guide to the method used to answer it.

## Data

ClinicalTrials.gov, the registry of clinical studies run by the US National Library of Medicine, downloaded through its public API (version 2). Each record is one registered study, from anywhere in the world. The project uses **interventional Phase 2, Phase 2/3 and Phase 3 trials that started between 2008 and 2017** whose overall status is **Completed** or **Terminated**. The outcome is `terminated` (1 = Terminated, 0 = Completed). The registry was downloaded on 10 December 2026, giving 35,177 trials after cleaning.

The start window is chosen for three reasons. Registration became a legal requirement for many US trials from late 2007, so records before 2008 are less complete. Trials started by 2017 have had at least nine years to finish, so few are still running. And most of them ended before COVID-19 disrupted trials in 2020.

**Preparing the data** (details and reasons in the README)
- Download all matching records with the API, paging through the results, and save the raw response to a file with the download date. All analysis runs on the saved file, so results don't change when the registry is updated.
- Extract one row per trial: NCT ID, overall status, `whyStopped`, start date and its type, phase, lead sponsor class, allocation, masking, intervention type, whether there is a data monitoring committee, number of sites, countries of the sites, whether healthy volunteers are accepted, and the condition MeSH terms.
- Keep trials whose start date type is blank. No trial in the download is marked Estimated; the blanks are older records registered before the registry recorded the date type, and a trial that is Completed or Terminated must have started.
- Exclude **Withdrawn** trials (stopped before the first participant enrolled) and trials with any other status, such as Unknown (past their completion date but never updated).
- Do not use **enrolment count**, **completion dates** or **trial duration** as predictors. Once a trial ends, the registry replaces the planned enrolment with the actual number, and a terminated trial enrols fewer patients and ends sooner almost by definition. Using these would give away the outcome.
- Drop **Phase 1/2** trials, which the API's phase filter also returns. Keep three phase levels: Phase 2, Phase 2/3 and Phase 3.
- Combine lead sponsor class into three levels: **Industry**; **Government** (NIH, other US federal and other government); and **Academic/other** (universities, hospitals, foundations and research networks). Drop the few trials with an Individual or Unknown sponsor class.
- Create indicators: randomised or not, blinded or not, cancer trial (any condition MeSH term under Neoplasms) and healthy volunteers accepted or not.
- Group intervention type into four levels, applied in this order: **Biological** (any biological, with or without a drug); **Drug only**; **Drug + other** (a drug with any other intervention); and **Non-drug** (no drug or biological).
- About 10% of trials don't report whether they have a **data monitoring committee**, and about 5% list **no sites**. Rather than dropping them, give each variable a third level: data monitoring committee (Yes, No, Not reported), and site type (Single site; Multi-site, one country; Multinational, meaning sites in two or more countries; Not listed). Number of sites and number of countries are combined into one site-type variable because a single-site trial is always in one country, and a separate "Not listed" level in each would describe exactly the same trials. This keeps the same trials in every question, so the adjusted results in Q3 can be compared directly with the unadjusted ones in Q1.
- Drop the trials with missing allocation, masking or healthy-volunteer status (under 1% of trials).
- For Q4, code `whyStopped` into **poor recruitment** (mentions of recruitment, accrual or enrolment) or **other reason**, using keywords. Terminated trials that give no reason are left out of Q4. Check a random sample of the coded reasons by hand and report how often the keywords get it wrong.
- For Q2, sum to one row per **phase × sponsor (Industry, Non-industry) × start year**, with the number of terminated and completed trials in each row: 3 phases × 2 sponsor groups × 10 years = 60 rows. Government is merged into Non-industry here because the Government × Phase 2/3 rows hold as few as 4 trials a year, with no terminations in half the years, which makes the saturated model unstable and the deviance goodness-of-fit test unreliable. Government keeps its own level in Q3, where each row is one trial.

---

## Q1. Are trials run by industry less likely to be terminated than trials run by universities and governments?

Industry sponsors usually have larger budgets and more experience running trials, so their trials might be expected to finish more often. But sponsor type is tied up with phase: industry runs a large share of Phase 3 trials, and the termination rate may itself differ between phases. A raw comparison of sponsors could partly be a comparison of phases.

**Guide**
- Build a 2 × 2 contingency table: sponsor (Industry, Non-industry) × terminated (Yes, No).
- Compute each group's termination rate, the relative risk $\frac{\pi_1}{\pi_2}$ and the odds ratio $\frac{\pi_1 (1 - \pi_2)}{\pi_2 (1 - \pi_1)}$, with a 95% CI for the log odds ratio. Run a Pearson chi-square test of independence.
- Fit the logistic regression `terminated ~ industry` and show that the exponentiated coefficient equals the odds ratio from the table.
- Repeat the 2 × 2 table within each phase. Check the expected counts, and use Fisher's exact test only if any are small.
- Test whether the odds ratio is the same in every phase (Breslow–Day test), and estimate the common odds ratio adjusted for phase (Mantel–Haenszel). Compare it with the unadjusted odds ratio. If they differ, explain how phase distorts the raw comparison.

## Q2. Has the termination rate changed between 2008 and 2017, and is the pattern the same for every phase and for industry and non-industry trials?

If termination has become less common, efforts to improve trial planning may be working. If it is rising for one kind of sponsor only, that sponsor needs attention. Each row of the grouped table holds dozens to hundreds of trials, so the residual deviance can be used to check goodness of fit, which isn't possible with one row per trial.

**Guide**
- Plot the termination rate by start year, one line per sponsor group (Industry, Non-industry), and one line per phase.
- Fit grouped binomial models with response `terminated + fail` (`fail` = completed trials), using phase, sponsor group and start year as explanatory variables. Treat start year as **categorical**, so the model doesn't force the change to follow a straight line:
  - Start from the saturated model `phase*industry*year` and test whether the three-way interaction can be dropped.
  - Drop two-way interactions one at a time using `drop1_glm` and `anova_nested`, keeping main effects for any variable that appears in an interaction.
  - If the year effect looks roughly linear, compare the categorical model with one that uses year as a number.
- Check the preferred model's goodness of fit by comparing the residual deviance with its degrees of freedom (`chi2.sf`).
- Plot standardised deviance residuals against the linear predictor and look for any systematic pattern by year, phase or sponsor.
- If the model still shows lack of fit but the residuals have no systematic pattern, treat the remainder as overdispersion. Estimate the dispersion parameter as $\hat{\phi} = \frac{D}{n - p}$, where $D$ is the residual deviance, multiply all standard errors by $\sqrt{\hat{\phi}}$ (quasi-likelihood), and divide deviance differences by $\hat{\phi}$ in likelihood ratio tests.
- If start year is retained, report the fitted odds of termination for each start year relative to 2008. If it is dropped, test for a straight-line trend by adding start year as a number (1 df), which is more sensitive to a steady drift than the 9-df test.
- Note that trials started in later years have had less time to finish. A long trial started in 2017 may still be running and so is left out, while a terminated one is included. Q4 checks how many terminations of 2016–2017 trials mention COVID-19.

## Q3. Which design features are associated with termination, once the others are held fixed?

Phase and sponsor are only two of the things that differ between trials. A trial can be randomised or not, blinded or not, run at one hospital or dozens, in one country or many, and in cancer or another disease. Fitting these together shows which ones still matter once the others are accounted for. That is the information a trial designer can act on, since most of these choices are made before the trial starts.

**Guide**
- Fit an individual-level logistic regression (one row per trial) with `terminated` as the response. Candidate predictors: phase, sponsor class, start year, randomised, blinded, intervention type, data monitoring committee, site type, cancer trial and healthy volunteers.
- Start from all candidate predictors as main effects plus the phase × sponsor interaction, the one interaction with prior evidence from Q1 and Q2. Testing all two-way interactions would add hundreds of parameters and is likely to turn up significant terms by chance. Remove terms one at a time by likelihood ratio tests with `drop1_glm` and `update_glm` (α = 0.05), obeying the hierarchy principle.
- Report odds ratios with 95% CIs for the final model. Write each as a sentence: "Given the other predictors fixed, the estimated odds of termination for ___ are ___ times those for ___."
- If the interaction is retained, report the sponsor odds ratio within each phase, combining the main effect and interaction coefficients (using the variance–covariance matrix for the CIs). Compare these with the unadjusted odds ratios from Q1 and Q2.
- Explain why the residual deviance from this model can't be used for a goodness-of-fit test. Group the trials into covariate patterns (combinations of all predictors in the final model) and refit the model to the grouped counts; the estimates should be identical. Check whether the patterns are large enough for the deviance test to be valid. If most are small, check fit informally instead, using standardised deviance residuals for the patterns with at least 5 expected terminations and 5 expected completions.
- If the residuals show more variation than the binomial model allows, adjust the tests for overdispersion as in Q2, with $\hat{\phi} = \frac{D}{n - p}$, and note that this estimate is approximate when most groups are small.
- Predict the termination probability for three or four contrasting trials (for example, a single-site, unblinded Phase 2 cancer trial run by a university, against a multinational, randomised, double-blind Phase 3 trial run by industry).

## Q4. Among terminated trials, which ones stopped because they couldn't recruit enough patients?

Termination covers very different events. A trial stopped early because the drug clearly works is a success; one stopped because only a handful of patients enrolled is a waste. Poor recruitment is the one reason that better planning can most directly prevent, so it is worth knowing which trials are most exposed to it. This question narrows the data to terminated trials only and asks a second binomial question: was the reason poor recruitment, or something else?

**Guide**
- Describe the reasons for termination: the share coded as poor recruitment overall, by sponsor class and by phase. Report the error rate from the hand-checked sample.
- Read the reasons given by industry Phase 2/3 terminations, the group with the unexpected reversal in Q1–Q3, and group them by hand (business decision, efficacy or futility, recruitment, other).
- Count reasons that mention COVID-19 by start year, to check the higher termination rate for trials started in 2017 seen in Q2.
- Fit a logistic regression with `poor_recruitment` as the response, among terminated trials only, starting from the same predictors and interaction as Q3, and select terms by backward elimination with likelihood ratio tests, as in Q3.
- Report odds ratios with 95% CIs, written as in Q3.
- Compare the Q4 model with the Q3 model. A feature can raise the chance of termination overall without raising the chance of termination for poor recruitment, or the other way round. Point out where the two models disagree, for example whether industry trials stop more often for business reasons than for recruitment.

---

## Answering the research question

Bring Q1–Q4 together in plain English, written for someone who funds or designs trials rather than a statistician: which trials are most likely to stop early, whether that has changed over time, and which of the risk factors are linked specifically to failing to recruit.

**Limitations to state**
- ClinicalTrials.gov is filled in by sponsors and investigators. Fields can be missing, out of date or inconsistent between records.
- The registry changes over time, so the results apply to the snapshot downloaded on 10 December 2026.
- Trials with an Unknown status, or still running, are left out. Long trials started near the end of the period are more likely to be excluded, which may partly explain a higher termination rate for the latest start years.
- Planned sample size, one of the strongest known predictors of termination, can't be used, because the registry replaces it with the actual enrolment once a trial ends. The number of sites may similarly reflect the sites that actually opened rather than those planned.
- Sponsor class is coarse. A small biotech company and a large pharmaceutical company are both Industry. Q2 goes further and combines Government with Academic/other.
- Termination is not always bad. Trials stopped early for clear benefit or harm are counted the same as those stopped for lack of funding, except in Q4.
- This is observational data, so the associations are not causal. A design feature linked to termination may stand in for something else, such as the size or experience of the team running the trial.
- Overdispersion in the trial-level models is handled only approximately, because most covariate patterns are small. Conclusions that depend on borderline p-values should be read with caution.
- About one in eight terminated trials gives no reason for stopping, so Q4 covers only those that do. If trials that stop for poor recruitment are more or less likely to leave the reason blank, Q4's results are biased.
- `whyStopped` is free text, and the keyword coding misclassifies a small share of reasons, mostly where enrolment is mentioned as the action taken (for example, "halt enrollment") rather than the cause.
