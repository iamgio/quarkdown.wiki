Iterable values are ordered lists or unordered set that can be iterated through a [loop](loops).  
Loop functions also return new iterable values by mapping the input collection through operations requested by the user.

# Markdown list

An ordered or unordered Markdown list is automatically converted to an ordered iterable.

> [!NOTE]
> This feature is currently limited:
> - The text content of each item is used as a [dynamic value](typing);
> - Nested lists are not supported.

```markdown
.var {letters}
  - A
  - B
  - C

.foreach {.letters}
  .lowercase {.1}
```
> a
>
> b
>
> c

# Range

A [`Range`](range) is a valid ordered iterable value.