Iterable values are ordered lists or unordered set that can be iterated through a [loop](loops).

# Markdown list

An ordered or unordered Markdown list is automatically converted to an ordered iterable.

> [!NOTE]
> This feature is currently limited:
> - The text content of each item is used as a [dynamic value](typing), allowing it to be adapted to any other type as invocation time;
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

# Pair

A pair is an iterable of two values.

It may be created via **`.pair {first} {second}`** or retrieved from a [Dictionary](dictionary)'s entry.

# Range

An integer [`Range`](range) is a valid ordered iterable value.