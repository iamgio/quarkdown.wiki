Quarkdown offers functions to retrieve information from files.

> [!NOTE]
> The following functions refer to a `path` parameter, which accepts the path to the target file, which may be relative to the location of the main source file, or absolute.  
> A slash (`/`) is the global path separator, agnostic to the current file system in use.

# File text content

The **`.read {path}`** function returns the string content of the given file.

An optional `lines` parameter of type [`Range`](range) is also supported, which allows for the selection of a specific range of lines (inclusive, starting from 1). An invalid or out of bounds range causes an error.  
If no range is provided, the whole file is read.

```
.read {myfile.txt} lines:{3..8}
```

> [!TIP]
> `.read` is particularly useful when used in combination with `.code` in order to load code snippets from external files:
>
> ```
> .code {java}
>   .read {Point.java}
> ```

# Table from CSV

The **`.csv {path}`** function loads a table from a CSV file. The parsing is delegated to the [kotlin-csv](https://github.com/jsoizo/kotlin-csv) library.

The first row of the CSV file is always used as the header row.

```
.csv {people.csv}
```