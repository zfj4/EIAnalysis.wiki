# 9 — Run Tables Analysis

Load **Salmonellosis.json** first (see [8 — Load a Sample Dataset](8-Load-a-Sample-Dataset)), then:

1. In the left sidebar, click **Tables Analysis**
2. In the **Outcome Variable** dropdown, select **`Ill`**
3. In the **Exposure Variables** list, check **`ChefSalad`** and **`EggSaladSandwich`**
4. Click **Run Analysis**

Results will appear immediately, including:

- Contingency tables for each exposure variable
- **Single Table Analysis** showing Odds Ratio (cross product and MLE), Risk Ratio, and Risk Difference with 95% confidence intervals
- Chi-square tests and exact p-values

## Expected values

| Exposure | Risk Ratio | OR (cross product) | OR (MLE) |
|---|---|---|---|
| ChefSalad | 1.2186 | 1.6338 | 1.6311 |
| EggSaladSandwich | 1.1830 | 1.5788 | 1.5765 |
