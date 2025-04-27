The **`.xychart`** function allows plotting charts in a pure, flexible Quarkdown fashion.

All its parameters, except for `values`, are optional.

| Parameter   | Description                                                                | Accepts                 |
|-------------|----------------------------------------------------------------------------|-------------------------|
| `lines`     | Whether to draw lines (defaults to true).                                  | [Boolean](boolean)      |
| `bars`      | Whether to draw bars (defaults to false).                                  | [Boolean](boolean)      |
| `x`         | Label for the X axis.                                                      | String                  |
| `xrange`    | Numerical range for the X axis. Can be open-ended. Incompatible with `xtags`. | [Range](range) |
| `xtags`     | Categorical tags for the X axis. Incompatible with `xrange`.               | [Iterable](iterable)    |
| `y`         | Label for the Y axis.                                                      | String                  |
| `yrange`    | Range for the Y axis. Can be open-ended.                                   | [Range](range)          |
| `caption`   | Caption. If present, the chart is [numbered](numbering) as a figure.       | String                  |
| `values`    | Y values to plot. | <ul><li>[Iterable](iterable) of points (single line)</li><li>Iterable of iterables of points (multiple lines)</li></ul> |

&nbsp;

# Possible input sources

## From static list

`values` can be represented by a Markdown list, just like all iterables.

```
.xychart bars:{yes}
  - 250
  - 500
  - 350
  - 200
```

TODO img

In case of nested lists (iterable of iterables), multiple lines will be plotted:

```
.xychart
  - - 250
    - 500
    - 350
    - 200

  - - 400
    - 150
    - 250
    - 450
```

TODO img

&nbsp;

## From CSV/table

[Table manipulation](table-manipulation) functions such as [`.tablecolumn`](table-manipulation#retrieve-columns) can extract values from the columns of a table as iterables.

```
.xychart
    .tablecolumn {2}
        .csv {data.csv}
```

In case multiple columns must be accessed from the same table, consider calling `.tablecolumns`, which returns a collection of columns, for efficiency.
Any [`Iterable`](iterable) operation can then be performed.

In the following example, the chart displays two lines: one for the second and one for the third column of the CSV.
Additionally, the first column of the table is used as a set of categorical tags for the X axis.

```
.var {columns}
    .tablecolumns
        .csv {data.csv}

.xychart xtags:{.columns::first}
    .columns::second
    .columns::third
```

TODO img

&nbsp;

## From iterations

Quarkdown [loops](loops) return an iterable with the result of each iteration, making them a suitable input for `values`, especially in combination with [math](math) functions.

```
.xychart
    .repeat {.n}
        .1::pow {2}::divide {100}
    
    .repeat {.n}
        .1::logn::multiply {10}
```

TODO img

&nbsp;

# Numerical ranges

`xrange` and `yrange` define the boundaries of the visible area of the chart, via the usual `x..y` [Range](range) syntax.

The range may also be open on either end, or both.
- If open on the left end, the range starts from the minimum value among the plotted points.
- If open on the right end, the range ends at the maximum value among the plotted points.

For instance, `..` (infinite) is the default range, which shows the area between the minimum and maximum values.