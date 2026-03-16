# Add/Update Variable

The Add/Update Variable tool lets you create a new variable or overwrite an existing one in the working dataset. Changes apply immediately and are reflected in all subsequent analyses.

Load any dataset first (see [Load a Sample Dataset](Load-a-Sample-Dataset)), then:

1. In the left sidebar under **Management**, click **Add/Update Variable**
2. In the **Assignment Type** dropdown, select the type of calculation
3. Fill in the type-specific inputs that appear
4. Type the name of the variable to create or update in **New Variable Name**
5. Click **Add/Update Variable**

If the variable name already exists, its values are overwritten. If it does not exist, a new variable is appended to every row.

---

## Assignment Type: Difference between Two Dates

Computes the number of days, months, or years between a Start Date and an End Date.

### Inputs

| Field | Description |
|---|---|
| **Units** | Days, Months, or Years (radio buttons) |
| **Start Date — Variable** | Select a dataset variable that contains date values |
| **Start Date — Or Literal Value** | Type a fixed date in MM/DD/YYYY format to use for every row |
| **End Date — Variable** | Select a dataset variable that contains date values |
| **End Date — Or Literal Value** | Type a fixed date in MM/DD/YYYY format to use for every row |

For each date (Start and End) you may use either a variable or a literal value — leave the other blank. If a literal value is provided it takes precedence over the variable.

### Calculation rules

- **Time is stripped** from any date value that includes a time component, so `1/1/2020 11:00 PM` and `1/2/2020 01:00 AM` differ by exactly 1 day.
- Results are **rounded down** to the nearest integer (equivalent to taking the floor).
- If a date value cannot be parsed, the result for that row is set to **missing (null)**.

### Example — compute Age from date of birth

Using `Salmonellosis.json`:

1. Select **Difference between Two Dates**
2. Set **Units** to **Years**
3. Set **Start Date — Variable** to `DOB`
4. Set **End Date — Or Literal Value** to `05/05/2012`
5. Set **New Variable Name** to `Age`
6. Click **Add/Update Variable**

This updates the `Age` variable for every row that has a valid `DOB` value.

### Supported date formats

The tool recognises these input formats automatically:

- `MM/DD/YYYY` (e.g. `05/05/2012`)
- `M/D/YYYY` (e.g. `5/5/2012`)
- `YYYY-MM-DD` (ISO 8601)
- Any of the above followed by a time component (e.g. `1/1/1980 12:00:00 AM`)
---

## Assignment Type: Assigned Expression

Evaluates an arithmetic or logical expression for each row and assigns the result to the new or existing variable.

### Inputs

| Field | Description |
|---|---|
| **Expression** | The expression to evaluate (see syntax below) |

### Supported syntax

**Arithmetic operators** — return a number:

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

**Logical / comparison operators** — return `True` or `False`:

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `!=` | Not equal to |
| `<` | Less than |
| `<=` | Less than or equal to |
| `>` | Greater than |
| `>=` | Greater than or equal to |
| `AND` | Logical and |
| `OR` | Logical or |
| `NOT` | Logical not |

**Operands:**
- Variable names — case-sensitive, must match exactly the column names in the dataset
- Number literals — e.g. `100`, `3.14`
- String literals — enclosed in single or double quotes, e.g. `'Yes'`, `"No"`
- Boolean literals — `True`, `False`
- Parentheses — for grouping, e.g. `(score + bonus) * 2`

### Evaluation rules

- The expression is evaluated independently for each row.
- If the expression cannot be evaluated for a row (missing variable, division by zero, type error, etc.) the result for that row is set to **missing (null)**.
- Variable names are **case-sensitive**.

### Example — create a derived boolean variable

Using `Salmonellosis.json`:

1. Select **Assigned Expression**
2. Enter the expression: `ChefSalad = True OR EggSaladSandwich = True`
3. Set **New Variable Name** to `AteEggs`
4. Click **Add/Update Variable**

This creates an `AteEggs` variable that is `True` for every person who ate chef salad or an egg salad sandwich, and `False` otherwise.

### Example — arithmetic

To compute a score scaled by 10:

```
score * 10
```

To flag rows where a numeric value is above a threshold:

```
age >= 65
```
