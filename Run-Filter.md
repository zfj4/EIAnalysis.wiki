# Run Filter

The Filter tool lets you narrow the working dataset before running analyses. All analyses will run on the filtered dataset until filters are cleared.

Load any dataset first (see [Load a Sample Dataset](Load-a-Sample-Dataset)), then:

1. In the left sidebar under **Management**, click **Filter**
2. In the **Variable** dropdown, select the variable to filter on
3. In the **Condition** dropdown, select an operator
4. If a comparison value is required, enter or select it
5. Optionally click **+ Add OR condition** to add more conditions to this filter
6. Click **Filter**

## Filter Definitions and logic

Each time you click **Filter**, you create one **Filter Definition**. The working dataset is narrowed to rows that satisfy that definition, and all subsequent analyses run on the reduced dataset.

**Within a Filter Definition** — multiple conditions are combined with **OR**: a row is kept if it satisfies *any* of the conditions.

**Between Filter Definitions** — successive definitions are combined with **AND**: each new definition is applied to the already-filtered dataset.

Example:

| Step | Action | Logic |
|---|---|---|
| 1 | Filter: `age >= 30` OR `age is missing` | Keeps rows where age ≥ 30 or age is blank |
| 2 | Filter: `outcome is equal to Yes` | Of those, keeps only rows where outcome = Yes |

Steps 1 and 2 together are equivalent to: *(age ≥ 30 OR age is missing)* **AND** *(outcome = Yes)*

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

## Clearing filters

Click **Clear Filters** in the left sidebar under **Management** to remove all Filter Definitions and restore the full original dataset.
