# Run Filter

The Filter tool lets you narrow the working dataset before running analyses. All analyses will run on the filtered dataset until filters are cleared.

Load any dataset first (see [Load a Sample Dataset](Load-a-Sample-Dataset)), then:

1. In the left sidebar under **Management**, click **Filter**
2. In the **Variable** dropdown, select the variable to filter on
3. In the **Condition** dropdown, select an operator
4. If a comparison value is required, enter or select it
5. Click **Filter**

The filter is applied immediately. The analysis panel shows the active filter(s) and the number of rows remaining in the working dataset.

## Operators

| Operator | Available for |
|---|---|
| is missing | All variables |
| is not missing | All variables |
| is equal to | All variables |
| is not equal to | All variables |
| less than | Numeric variables only |
| less than or equal to | Numeric variables only |
| greater than or equal to | Numeric variables only |
| greater than | Numeric variables only |

## Value input

- For **is missing** / **is not missing**: no value is needed.
- For **is equal to** / **is not equal to** when the variable has five or fewer distinct values: a dropdown of possible values is shown.
- Otherwise: a free-text input is shown.

## Applying multiple filters

Each time you click **Filter**, the new condition is applied to the already-filtered dataset (AND logic). The active filters panel shows all conditions in effect.

## Clearing filters

Click **Clear Filters** in the left sidebar under **Management** to remove all filters and restore the full original dataset.
