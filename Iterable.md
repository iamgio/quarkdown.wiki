Iterable values are ordered lists or unordered set that can be iterated through a [loop](loops).

Iterables can also be destructured: see [*Destructuring*](destructuring) for more.

## Collection

An ordered or unordered Markdown list is automatically converted to an ordered collection.

```markdown
.var {letters}
  - A
  - B
  - C

.foreach {.letters}
  .1::lowercase
```
> a
>
> b
>
> c

Nested collections can be represented by nested Markdown lists as well:

```markdown
.var {letters}
  - - A
    - B
  - - C
    - D
  - - E
    - F

.foreach {.letters}
  .1::first
```
> A
>
> C
>
> E

## Pair

A pair is an iterable of two values.

It may be created via **`.pair {first} {second}`** or retrieved from a [Dictionary](dictionary)'s entry.

## Dictionary

When used in a function which requires an iterable, a [Dictionary](dictionary) value is used as a list of key-value pairs.

## Range

An integer [`Range`](range) is a valid ordered iterable value.

# Operations

Assuming `myiterable` to be an iterable, the following operations via `.myiterable::operation` are valid. Note that indexes start at 1.
- `getat {index} {orelse?}`
- `first`
- `second`
- `third`
- `last`
- `size`
- `sumall`: the sum of all numeric elements;
- `average`: the average of all numeric elements;
- `distinct`
- `sorted {by?}`
- `reversed`
- `groupvalues`

For a complete reference and documentation, please check the [`Collection` stdlib module](https://github.com/iamgio/quarkdown/blob/main/stdlib/src/main/kotlin/eu/iamgio/quarkdown/stdlib/Collection.kt).