**Functions** are the key feature of Quarkdown, distinguishing it from other Markdown dialects and many other markup languages. They are loaded from external libraries, either native (e.g. [stdlib](https://github.com/iamgio/quarkdown/tree/main/stdlib/src/main/kotlin/eu/iamgio/quarkdown/stdlib)) or defined in a Quarkdown source, and come in different categories.

| Category                           | Examples                                                    |
|------------------------------------|-------------------------------------------------------------|
| Layout rules                       | `row`, `column`, `grid`, `center`                           |
| Utility views                      | `tableofcontents`, `whitespace`                             |
| Mathematical and logical operations| `sum`, `divide`, `pow`, `sin`, `isgreater`                  |
| Control structures and statements  | `if` `foreach`, `repeat`, `var`, `let`, `function`          |
| File data                          | `include`, `csv`, `read`                                    |
| Alteration of document metadata    | `docname`, `docauthor`, `doctype`, `theme`, `pageformat`    |

And more...

When called from a Quarkdown source, the function name is preceded by a `.` (dot) and each argument is wrapped in curly brackets. An argument may also expand over multiple lines.  

```
.myfunction {arg1} {arg2}
```

In the previous example, `arg1` and `arg2` refer to, respectively, the first and second parameter of the function signature, hence the name *positional argument*. An argument can also refer to a parameter by name (*named argument*) with the syntax `paramname:{arg}`.

```
.myfunction firstparam:{arg1} secondparam:{arg2}
```

Positional and named arguments can be mixed to improve readability of the function call, as long as all the arguments that follow a named argument must be named as well.

```
.multiply {6} by:{3}
```

> This is more natural and readable than `.multiply {6} {3}`


Function calls can be nested in arguments:

```
.multiply {.pow {3} to:{2}} by:{.pi}
```

# Block vs. inline functions

A **block** function is an isolated function call. For context, a *block* is a paragraph, a code snippet, a quote, etc.

```
Paragraph 1

.myfunction {arg1} {arg2}

Paragraph 2
```