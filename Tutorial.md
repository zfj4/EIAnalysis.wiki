# Tutorial: Investigating a Salmonella Outbreak

The EIAnalysis application serves as an interface for the <a href="https://github.com/Epi-Info/epiinfo">epiinfo</a> Python package and provides much of the data management and analysis functionality as the <a href="https://github.com/Epi-Info/Epi-Info-Community-Edition">Epi Info 7</a> Analysis Dashboard.

This tutorial is based on an old CDC Epi Info course. (That is why the date in Step 6 is in 2012.) It demonstrates many of the features of EIAnalysis by working through a real epidemiologic investigation scenario. We will use **Salmonellosis**, one of Epi Info's classic sample datasets, which describes a fictional Salmonella outbreak at a company picnic. Our goal is to identify which food was responsible for making people ill.

Along the way we will load data, run descriptive analyses, create new variables, and use regression tools — the same steps an epidemiologist would take in a real outbreak investigation.

---

## Step 1 — Start the Application

When you first open EIAnalysis, the application displays the **Load Data File** screen. No data has been loaded yet.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/Start.jpg" width="700" alt="EIAnalysis at startup, showing the Load Data File screen">

The interface is simple: a **Choose file** button to select a JSON data file from your computer, and a **Load File** button to load it into the working dataset. Once data is loaded, the analysis tools become available in the left sidebar.

---

## Step 2 — Load the Salmonellosis Dataset

Click **Choose file**. Your operating system's file picker will open. Navigate to the `sample_data` folder inside the EIAnalysis project directory and select **Salmonellosis.json**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FileNavigator.jpg" width="700" alt="File picker showing Salmonellosis.json selected in the sample_data folder">

After selecting the file, its name appears next to the **Choose file** button, confirming your selection.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FileChosen.jpg" width="700" alt="Load Data File screen with Salmonellosis.json chosen">

Click **Load File**. The application loads the dataset and displays the **File Summary**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/DataLoaded.jpg" width="700" alt="EIAnalysis after loading Salmonellosis.json, showing the File Summary and sidebar">

The File Summary shows that Salmonellosis.json contains **309 rows** and **86 columns**. All 86 variable names are displayed as tags so you can quickly see what data is available — demographic variables like `Age`, `Sex`, and `DOB`; illness indicators like `Ill`, `Fever`, `Diarrhea`, and `Vomiting`; and a food exposure variable for each item served at the picnic, such as `ChefSalad`, `EggSaladSandwich`, `GrilledChickenSandwich`, and many more.

The left sidebar is now populated with two sections:

- **Management** — tools for filtering rows and creating or updating variables
- **Analyses** — Frequencies, Tables, Means, Linear Regression, Logistic Regression, and Log-Binomial Regression

We are ready to begin the investigation.

---

## Step 3 — How Many People Were Ill?

Before looking at food exposures, we want a basic picture of the outbreak: how many of the 309 picnic attendees became ill?

Click **Frequencies Analysis** in the left sidebar. The Frequencies Analysis form appears. In the **Frequency Of** list, scroll down and select **Ill**. Leave **Stratify By** and **Weight Variable** at their defaults (none) — stratification is useful when you want to break results down by a third variable, and weighting adjusts for unequal sampling, but neither is needed here. Click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FrequenciesMenu.jpg" width="700" alt="Frequencies Analysis form with Ill selected in the Frequency Of list">

The results show the frequency distribution of the `Ill` variable.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/IllFrequenciesResults.jpg" width="700" alt="Frequencies Analysis results for Ill, showing 116 not ill and 193 ill">

Of the 309 attendees in the dataset, **193 (62.5%) were ill** and **116 (37.5%) were not ill**. The Wilson 95% confidence limits confirm this is a substantial attack rate — between 57% and 68% of attendees became ill.

This high attack rate is consistent with a common-source foodborne outbreak. The next step is to look at which foods were associated with illness.

---

## Step 4 — Counting the Ill Using a Filter

The Frequencies Analysis above told us how many attendees were ill. Another way to answer the same question is with a **Filter**. A filter restricts the working dataset to rows that match a condition — all subsequent analyses then run on only those rows. This is useful when you want to focus a series of analyses on a specific subgroup.

Click **Filter** in the left sidebar. The Filter Data form appears with a **Variable** dropdown, a **Condition** dropdown, and a **Value** field.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FilterMenu.jpg" width="700" alt="Filter Data form with no selections made">

Select **Ill** as the Variable. The Condition defaults to **is equal to**. Select **1** as the Value, then click **Filter**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/IllFilterSelections.jpg" width="700" alt="Filter Data form with Ill is equal to 1 selected">

The filter is applied and the results confirm **193 rows** remain in the working dataset — the 193 ill attendees, matching the count from the Frequencies Analysis.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/IllFilterResults.jpg" width="700" alt="Filter Applied showing Ill is equal to 1 with 193 rows in working dataset">

Any analysis run now would operate on only those 193 ill attendees. For this tutorial we want to keep the full dataset, so click **Clear Filters**. The working dataset is restored to all 309 rows.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/IllFilterCleared.jpg" width="700" alt="Filters Cleared showing all filters cleared and 309 rows restored">

Filters can be stacked and combined with OR conditions, making them a powerful tool for focusing analyses on any subgroup of interest. We will use filters again later in this tutorial.

---

## Step 5 — Is Age Associated with Illness?

A natural first question is whether age plays a role: were older or younger attendees more likely to get sick? We can test this with **Means Analysis**, which computes descriptive statistics for a numeric variable and, when a cross-tabulation variable is provided, compares the means between groups using a t-test and ANOVA.

Click **Means Analysis** in the sidebar. Select **Age** as the **Means Of** variable and **Ill** as the **Cross-tabulate** variable, then click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansMenu.jpg" width="700" alt="Means Analysis form empty">

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansAgeIllSelections.jpg" width="700" alt="Means Analysis form with Age and Ill selected">

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansAgeIllResults.jpg" width="700" alt="Means Analysis results for Age by Ill, showing only 10 observations">

The results reveal a problem: only **10 of the 309 rows** have a value for `Age` — 1 in the not-ill group and 9 in the ill group. The remaining 299 rows have missing age data. With a sample this small, no meaningful conclusion can be drawn and no valid t-test can be run for the not-ill group (a group of 1 has zero variance).

The `Age` variable is missing for nearly all attendees, but the dataset does include `DOB` (date of birth). In the next step we will use **Add/Update Variable** to compute `Age` from `DOB`, giving us a complete age variable for the full dataset.

---

## Step 6 — Compute Age from Date of Birth

The dataset includes `DOB` (date of birth) for every attendee. We can use **Add/Update Variable** to compute `Age` as the difference in years between `DOB` and the date of the picnic — May 5, 2012, the date used in the original Epi Info training dataset.

Click **Add/Update Variable** in the sidebar. The form shows an **Assignment Type** dropdown and a **New Variable Name** field.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AddUpdateMenu.jpg" width="700" alt="Add/Update Variable form with no assignment type selected">

Open the **Assignment Type** dropdown. Two options are available: **Assigned Expression** (for arithmetic and logical expressions) and **Difference between Two Dates**. Select **Difference between Two Dates**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AddUpdateSelectDateDiff.jpg" width="700" alt="Assignment Type dropdown open showing Assigned Expression and Difference between Two Dates">

Additional fields appear for the date calculation. Fill them in as follows:

- **Units** — select **Years**
- **Start Date — Variable** — select **DOB**
- **End Date — Or Literal Value** — type `05/05/2012`
- **New Variable Name** — type `Age`

Then click **Add/Update Variable**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AddUpdateFormComplete.jpg" width="700" alt="Add/Update Variable form complete with DOB, 05/05/2012, Years, and Age filled in">

The application confirms that variable `Age` has been updated across all 309 rows.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AddUpdateAgePopulated.jpg" width="700" alt="Variable Updated confirmation showing Age updated for 309 rows">

Because `Age` already existed in the dataset (with nearly all values missing), the tool has overwritten it — filling in a computed age for every row that has a valid `DOB`. We are now ready to rerun the Means Analysis with a complete dataset.

---

## Step 7 — Age Comparison with Complete Data

Now that `Age` is populated for all 309 attendees, run **Means Analysis** again with **Age** as the Means Of variable and **Ill** as the Cross-tabulate variable.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansAgeIllSimpleStats.jpg" width="700" alt="Means Analysis results for Age by Ill with all 309 observations">

This time both groups have complete data: **116 not-ill** attendees (Ill=0) and **193 ill** attendees (Ill=1). The not-ill group has a mean age of **35.6 years** and the ill group a mean age of **31.7 years** — a difference of nearly 4 years. The standard deviations are nearly identical (≈11.3), suggesting the spread of ages is similar in both groups.

Scrolling down, the **T-Test** and **ANOVA** results confirm that this difference is statistically significant.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansAgeIllTTestANOVA.jpg" width="700" alt="T-Test and ANOVA results showing significant age difference between ill and not ill">

Both the pooled t-test (p = 0.0039) and the Satterthwaite t-test (p = 0.0040) reject the null hypothesis of equal means. The ANOVA F-statistic (8.46, p = 0.0039) agrees. The 95% confidence interval for the mean difference (pooled method: 1.25 to 6.50 years) does not include zero, further confirming the finding.

The **Bartlett's Test** and **Kruskal-Wallis** results round out the picture.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/MeansAgeIllBartlettWilcoxon.jpg" width="700" alt="Bartlett's test and Kruskal-Wallis results">

Bartlett's test for unequal variances is not significant (p = 0.994), confirming that the two groups have homogeneous variances and that the pooled t-test and ANOVA were appropriate. The non-parametric Mann-Whitney / Wilcoxon test (Kruskal-Wallis H = 10.90, p = 0.001) also finds a highly significant difference, corroborating the parametric results without relying on a normality assumption.

**Conclusion from this step:** Ill attendees were significantly younger on average than those who did not become ill (mean 31.7 vs. 35.6 years, p = 0.004). While age is associated with illness, this alone does not identify the source — we still need to examine the food exposures.

---

## Step 8 — Which Food Was Responsible?

With 14 food items served at the picnic, we need an efficient way to screen all of them for an association with illness. **Tables Analysis** is ideal for this: it produces a 2×2 contingency table and a full set of statistics — odds ratio, risk ratio, risk difference, chi-square tests — for each exposure variable against the outcome. Selecting all 14 foods at once produces individual tables for each food and a sortable summary table at the end.

Click **Tables Analysis** in the sidebar. Select **Ill** as the **Outcome Variable**. In the **Exposure Variables** checklist, select all 14 picnic menu items: `CaesarSalad`, `ChefSalad`, `ChocolateChipCookies`, `EggSaladSandwich`, `GardenSalad`, `GrilledCheese`, `GrilledChickenSandwich`, `HamCheese`, `IcedTea`, `PBJ`, `PeanutButterCookies`, `PotatoChips`, `Reuben`, and `Water`. Click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/TablesMenu.jpg" width="700" alt="Tables Analysis form with Ill as outcome and food exposure variables checked">

The results page shows a 2×2 table and statistics for each food in turn. The first is **CaesarSalad**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/TablesSingleTableAnalysis.jpg" width="700" alt="Contingency table and Single Table Analysis for Ill by CaesarSalad">

Of the 68 attendees who ate Caesar salad, 46 (68%) became ill. Of the 241 who did not, 147 (61%) became ill. The odds ratio is 1.34 and the risk ratio is 1.11 — a modest positive association, but the 95% confidence intervals for both include 1.0, indicating no statistically significant association.

The chi-square tests confirm this.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/TablesChiSquare.jpg" width="700" alt="Chi-square tests for Ill by CaesarSalad, all non-significant">

All p-values are well above 0.05 (uncorrected χ² p = 0.32, Fisher exact 2-tail p = 0.40). Caesar salad does not appear to be the vehicle.

The same pattern repeats for most foods individually. Rather than reading through 14 tables, scroll to the top where the **Summary** table compares all 14 exposures side by side, sorted alphabetically by default.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/TablesSummary.jpg" width="700" alt="Summary table showing odds ratios and risk ratios for all 14 food exposures, sorted alphabetically">

The summary shows odds ratios and risk ratios with their 95% confidence intervals for every food at a glance. Most risk ratios are clustered near 1.0 and all confidence intervals include 1.0. Click the **Risk Ratio** column header to sort by descending risk ratio, which immediately brings the strongest candidates to the top.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/TablesSummarySorted.jpg" width="700" alt="Summary table sorted by Risk Ratio descending, with ChefSalad and EggSaladSandwich at the top">

Sorted by risk ratio, **ChefSalad** (RR 1.22, 95% CI 0.97–1.52) and **EggSaladSandwich** (RR 1.18, 95% CI 1.00–1.40) rise to the top. Both confidence intervals nearly exclude 1.0 — EggSaladSandwich's lower bound is 0.997, just touching it. Both foods contain eggs, which is a notable pattern. At the other end, **HamCheese** (RR 0.78) and **Water** (RR 0.80, 95% CI 0.67–0.95) have risk ratios below 1.0, with Water's interval actually excluding 1.0 — suggesting that drinking water was associated with *lower* risk of illness, which may reflect that those who avoided water chose other beverages (some of which may have been vehicles).

No single food is a clear, statistically significant winner from this unadjusted screening — but the egg-containing items (ChefSalad, EggSaladSandwich) are the strongest candidates and warrant further investigation with regression methods that can adjust for other exposures simultaneously.

---

## Step 9 — Combining the Egg-Containing Foods

The Tables Analysis screening identified ChefSalad and EggSaladSandwich as the two foods most strongly associated with illness — and both contain eggs. Rather than analyzing them separately, we can create a single combined variable, `AteEggs`, that is `True` for any attendee who ate either food. This collapses the egg exposure into one variable with more statistical power and a clearer epidemiologic interpretation.

Click **Add/Update Variable** and select **Assigned Expression** as the Assignment Type. Enter the expression:

```
ChefSalad = True OR EggSaladSandwich = True
```

Set the **New Variable Name** to `AteEggs` and click **Add/Update Variable**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AteEggsAdd.jpg" width="700" alt="Add/Update Variable form with the AteEggs expression entered">

The application confirms that the new variable has been created across all 309 rows.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AteEggsAdded.jpg" width="700" alt="Variable Created confirmation for AteEggs">

Now run **Tables Analysis** with **Ill** as the Outcome Variable and **AteEggs** as the sole Exposure Variable.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AteEggsTables.jpg" width="700" alt="Contingency table and Single Table Analysis for Ill by AteEggs">

The 2×2 table tells a striking story. Of the **299 attendees** who ate chef salad, egg salad sandwich, or both, **192 (64.2%) became ill**. Of the only **10 attendees** who ate neither, just **1 (10%) became ill**. The odds ratio is **16.1** and the risk difference is **54 percentage points** — those who ate eggs were 54 points more likely to become ill than those who did not.

The confidence intervals are wide because the unexposed group is so small (only 10 people), but the association is unmistakable. The chi-square tests confirm it.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/AteEggsTablesChiSq.jpg" width="700" alt="Chi-square tests for Ill by AteEggs, all highly significant">

Every test is highly significant: uncorrected χ² p = 0.0005, Yates-corrected p = 0.0016, Fisher exact (2-tail) p = 0.0008. The egg-containing foods are clearly the vehicle for this outbreak.

The near-universal exposure (299 of 309 attendees ate eggs in some form) also explains the high overall attack rate observed in Step 3: with 97% of attendees exposed to the vehicle, the outbreak was almost guaranteed to be large.

---

## Step 10 — Building a Complex Filter with OR and AND

The Filter tool supports combining conditions using both OR (within a single filter definition) and AND (between separate filter definitions). This lets you construct expressions like **(ChefSalad = True OR EggSaladSandwich = True) AND Ill = 1** — which should isolate exactly the 192 attendees in the top-left cell of the AteEggs × Ill table from Step 9.

Click **Filter** in the sidebar. Select **ChefSalad** as the Variable, **is equal to** as the Condition, and **True** as the Value. Before clicking Filter, click **+ Add OR condition**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/ComplexFilterA.jpg" width="700" alt="Filter Data form with ChefSalad is equal to True and the + Add OR condition link visible">

A second set of condition fields appears below an **— OR —** divider. Select **EggSaladSandwich** as the Variable, **is equal to** as the Condition, and **True** as the Value. Now click **Filter**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/ComplexFilterB.jpg" width="700" alt="Filter Data form with ChefSalad OR EggSaladSandwich both equal to True">

The filter is applied. The Active Filters panel shows both conditions joined by **or**, and the working dataset is reduced to **299 rows** — everyone who ate chef salad, egg salad sandwich, or both. This matches the total row of the exposed group in the AteEggs table.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/ComplexFilterC.jpg" width="700" alt="Filter Applied showing ChefSalad or EggSaladSandwich is equal to True with 299 rows">

Now click **← Add another filter** in the top-right corner. The current active filter is displayed at the top, and a fresh filter form appears below it. Select **Ill** as the Variable, **is equal to** as the Condition, and **1** as the Value. Click **Filter**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/ComplexFilterD.jpg" width="700" alt="Add another filter form showing the active OR filter above and the new Ill = 1 condition below">

The second filter is applied with AND logic — a row must satisfy the first filter definition *and* the second. The Active Filters panel now shows the full expression:

> **ChefSalad** is equal to True
> or **EggSaladSandwich** is equal to True
> AND
> **Ill** is equal to 1

The working dataset is reduced to **192 rows**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/ComplexFilterE.jpg" width="700" alt="Filter Applied showing the full compound filter with 192 rows in working dataset">

192 is exactly the count in the top-left cell of the Step 9 contingency table — exposed attendees who became ill. The filter has reproduced that subgroup precisely.

This illustrates the two levels of filter logic: **OR conditions** are added within a single filter definition using **+ Add OR condition**, and **AND conditions** are added between separate filter definitions using **← Add another filter**. The structure is `(condition1 OR condition2 ...) AND (condition3 OR condition4 ...) AND ...`.

Before moving on, click **Clear Filters** to restore the full 309-row dataset.

---

## Step 11 — Logistic Regression: Adjusted Odds Ratios

The Tables Analysis in Step 8 examined each food separately. **Logistic Regression** lets us model both ChefSalad and EggSaladSandwich simultaneously, producing **adjusted odds ratios** — the association of each food with illness after accounting for the other. This is important because many attendees ate both foods, and unadjusted estimates may conflate the two exposures.

Click **Logistic Regression** in the sidebar. Select **Ill** as the Outcome Variable and check both **ChefSalad** and **EggSaladSandwich** as Exposure Variables. Leave the Match Variable at none (this option is for matched case-control studies). Click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LogisticA.jpg" width="700" alt="Logistic Regression form with Ill as outcome and ChefSalad and EggSaladSandwich selected">

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LogisticB.jpg" width="700" alt="Logistic Regression results showing adjusted odds ratios for ChefSalad and EggSaladSandwich">

After adjusting for each other, both foods remain independently and highly significantly associated with illness:

- **ChefSalad**: adjusted OR 3.14 (95% CI 1.60–6.15, p = 0.0008)
- **EggSaladSandwich**: adjusted OR 2.83 (95% CI 1.53–5.25, p = 0.0009)

The model converged in 4 iterations on all 309 cases. The Model Tests confirm the overall fit is highly significant.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LogisticC.jpg" width="700" alt="Logistic Regression model tests showing Score and Likelihood Ratio tests both significant">

Both the Score test (p = 0.0006) and Likelihood Ratio test (p = 0.0004) reject the null that neither food is associated with illness. Each egg-containing food independently more than doubles the odds of becoming ill, even after adjusting for the other.

---

## Step 12 — Log-Binomial Regression: Adjusted Risk Ratios

With a binary outcome and a common event (62.5% of attendees were ill), odds ratios can substantially overestimate risk ratios. **Log-Binomial Regression** models the same relationship but produces **adjusted risk ratios** directly — which are generally easier to communicate to non-technical audiences ("eating chef salad was associated with 40% higher risk of illness" is more intuitive than an odds ratio of 3.1).

Click **Log-Binomial Regression**. Select the same variables — **Ill** as Outcome, **ChefSalad** and **EggSaladSandwich** as Exposures — and click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LogBinomialA.jpg" width="700" alt="Log-Binomial Regression form with Ill as outcome and ChefSalad and EggSaladSandwich selected">

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LogBinomialB.jpg" width="700" alt="Log-Binomial Regression results showing adjusted risk ratios for ChefSalad and EggSaladSandwich">

The model converged in 7 iterations on all 309 cases. Both exposures are again independently significant:

- **ChefSalad**: adjusted RR 1.40 (95% CI 1.12–1.76, p = 0.0037)
- **EggSaladSandwich**: adjusted RR 1.33 (95% CI 1.13–1.58, p = 0.0009)

Comparing to the Logistic Regression: the odds ratios (3.14 and 2.83) are substantially larger than the risk ratios (1.40 and 1.33). This divergence is expected and well understood — when the outcome is common, the odds ratio is a poor approximation of the risk ratio and always overstates it. The log-binomial risk ratios are the more appropriate and interpretable measure here.

**Overall conclusion:** After adjusting for each other, eating chef salad was associated with 40% higher risk of illness and eating egg salad sandwich with 33% higher risk. Both egg-containing foods were independently implicated as vehicles in this outbreak.

---

## Step 13 — Linear Regression with a Different Dataset

Linear Regression requires a continuous outcome variable. The Salmonellosis dataset does not provide a good example, but **BabyBloodPressure.json** — another Epi Info sample dataset — does. It records systolic blood pressure, age in days, and birthweight for a small group of infants.

To load a new dataset, click **EIAnalysis** in the top-left header (or simply refresh the page in your browser). This returns you to the Load Data File screen and clears the current working dataset. Load **BabyBloodPressure.json** from the `sample_data` folder.

Click **Linear Regression** in the sidebar. Select **SystolicBlood** as the Outcome Variable and check both **AgeInDays** and **Birthweight** as Exposure Variables. Click **Run Analysis**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LinearA.jpg" width="700" alt="Linear Regression form with SystolicBlood as outcome and AgeInDays and Birthweight selected">

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/LinearB.jpg" width="700" alt="Linear Regression results for SystolicBlood predicted by AgeInDays and Birthweight">

The results show a model with an excellent fit:

- **r² = 0.88** — the two predictors together explain 88% of the variance in systolic blood pressure.
- **AgeInDays**: coefficient 5.89 (95% CI 4.42–7.36, p < 0.000001) — each additional day of age is associated with approximately 5.9 mmHg higher systolic blood pressure, holding birthweight constant.
- **Birthweight**: coefficient 0.13 (95% CI 0.05–0.20, p = 0.003) — each additional gram of birthweight is associated with 0.13 mmHg higher systolic blood pressure, holding age constant.

The ANOVA table confirms the overall model is highly significant (F = 48.08 on 2 and 13 degrees of freedom). Both predictors are independently and significantly associated with systolic blood pressure.

---

## Summary

This tutorial walked through a complete epidemiologic investigation of a Salmonella outbreak using EIAnalysis:

1. **Loaded** the Salmonellosis dataset and explored its 86 variables
2. **Frequencies Analysis** established the overall attack rate (62.5%)
3. **Filter** demonstrated restricting the dataset to a subgroup and building compound OR/AND conditions
4. **Means Analysis** revealed that ill attendees were significantly younger, and showed how Add/Update Variable can repair missing data by computing Age from DOB
5. **Tables Analysis** screened all 14 food exposures simultaneously and used the sortable Summary table to identify ChefSalad and EggSaladSandwich as the strongest candidates
6. **Add/Update Variable** (Assigned Expression) created the combined `AteEggs` variable, which showed a striking and highly significant association with illness
7. **Logistic Regression** and **Log-Binomial Regression** confirmed that both egg-containing foods were independently associated with illness after adjusting for each other, and illustrated the practical difference between odds ratios and risk ratios
8. **Linear Regression** on the BabyBloodPressure dataset demonstrated modeling a continuous outcome

The investigation concluded that the egg-containing foods — chef salad and egg salad sandwich — were the vehicles responsible for the outbreak.
