# Sort rows

The **`.tablesort`** function sorts a table based on the values of a specific column.

| Parameter | Description | Accepts |
|-----------|-------------|---------|
| `column` | Index of the column, starting from 1. | 1 to number of columns. |
| `order` | Sorting order. | `ascending` (default), `descending` |

```
.tablesort {2} {descending}
    | Name | Age | City |
    |------|-----|------|
    | John | 25  | NY   |
    | Lisa | 32  | LA   |
    | Mike | 19  | CHI  |
```
> Result:
> ```
> | Name | Age | City |
> |------|-----|------|
> | Lisa | 32  | LA   |
> | John | 25  | NY   |
> | Mike | 19  | CHI  |
> ```

**Notes**:
- Uses column values as sorting keys.
- Works with nested/generated tables (e.g., from `csv`).

&nbsp;

# Filter rows

The **`.tablefilter`** function keeps or removes rows based on the values of a specific column.

| Parameter | Description | Accepts |
|-----------|-------------|---------|
| `column` | Index of the column, starting from 1. | 1 to number of columns. |
| `filter` | Lambda that returns whether each row should be kept, with the value of its cell in the corresponding column as input. | [Dynamic](typing)->[Boolean](boolean) [lambda](lambda) |

```
.tablefilter {2} {@lambda x: .x::isgreater {20}}
    | Name | Age | City |
    |------|-----|------|
    | John | 25  | NY   |
    | Lisa | 32  | LA   |
    | Mike | 19  | CHI  |
```
> Result:
> ```
> | Name | Age | City |
> |------|-----|------|
> | John | 25  | NY   |
> | Lisa | 32  | LA   |
> ```

&nbsp;

# Compute/aggregate columns

Computes the cells in a column and appends the result to a new row.

| Parameter | Description | Accepts |
|-----------|-------------|---------|
| `column` | Index of the column, starting from 1. | 1 to number of columns. |
| `compute` | Lambda that returns the computed value, with the collection of the cells in the column as input. | [Iterable](iterable)->[Dynamic](typing) [lambda](lambda) |

See [*Iterable*](iterable) to learn more about available operations on collections.

**Example**:
```markdown
.tablecompute {2} {@lambda x: .x::average::round}
    | Name | Age | City |
    |------|-----|------|
    | John | 25  | NY   |
    | Lisa | 32  | LA   |
    | Mike | 19  | CHI  |
```
> Result:
> ```
> | Name | Age | City |
> |------|-----|------|
> | John | 25  | NY   |
> | Lisa | 32  | LA   |
> | Mike | 19  | CHI  |
> |      | 25  |      |
> ```
