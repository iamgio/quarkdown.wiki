Iterable values are ordered lists or unordered set that can be iterated through a [loop](loops).

# Types 

## Markdown list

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

## Pair

A pair is an iterable of two values.

It may be created via **`.pair {first} {second}`** or retrieved from a [Dictionary](dictionary)'s entry.

## Dictionary

When used in a function which requires an iterable, a [Dictionary](dictionary) value is used as a list of key-value pairs.

## Range

An integer [`Range`](range) is a valid ordered iterable value.

&nbsp;

# Destructuring

When iterating via [`.foreach`](loops), if the elements are yet other iterables, using more than 1 lambda parameter lets the element be destructured into its components.  
In the following example we iterate over a dictionary, which is an iterable of pairs (which are iterables):

```markdown
.var {x}
  .dictionary 
    - a: 1
    - b: 2
    - c: 3

.foreach {.x}
    key value: <!-- 2 lambda parameters, one per pair component -->
    **.key** has value **.value**
```

<img width="650" alt="Destructuring" src="https://github.com/user-attachments/assets/e0b6e812-04cf-4d38-8241-e77c74e5f848" />
