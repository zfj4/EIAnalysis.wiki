# Run Frequencies Analysis

Load **AgeWithCount.json** first (see [Load a Sample Dataset](8-Load-a-Sample-Dataset)), then:

1. In the left sidebar, click **Frequencies Analysis**
2. In the **Frequency Of** list, select **`Age`**
3. In the **Weight Variable** dropdown, select **`Count`**
4. Click **Run Analysis**

Results will appear immediately, including:

- **Frequency table**: one row per distinct value showing Frequency, Percent, Cumulative Percent, and a percent bar
- **Confidence limits table**: Exact 95% confidence limits (lower and upper) for each value

## Expected values (Age; weighted by Count; total = 85)

| Age | Frequency | Percent | Cum. Percent |
|---|---|---|---|
| 1 | 5 | 5.88% | 5.88% |
| 2 | 11 | 12.94% | 18.82% |
| 3 | 19 | 22.35% | 41.18% |
| 4 | 17 | 20.00% | 61.18% |
| 5 | 20 | 23.53% | 84.71% |
| 6 | 6 | 7.06% | 91.76% |
| 7 | 3 | 3.53% | 95.29% |
| 8 | 2 | 2.35% | 97.65% |
| 9 | 1 | 1.18% | 98.82% |
| 10 | 1 | 1.18% | 100.00% |
| **Total** | **85** | **100.00%** | |

## Exact 95% Confidence Limits

| Age | Lower | Upper |
|---|---|---|
| 1 | 1.94% | 13.20% |
| 3 | 14.03% | 32.69% |
| 5 | 15.00% | 33.97% |
| 10 | 0.03% | 6.38% |

## Stratification

To stratify results, select a variable in the **Stratify By** dropdown. A separate frequency table will be displayed for each distinct value of the stratify variable.
