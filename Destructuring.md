# Destructuring

Destructuring is the operation that splits an element into its bare components. For instance, a [pair](iterable#pair) has two components, while a generic [iterable](iterable) has many.

If the called function supports destructuring and the target type is destructurable, the operation is performed on the element's components rather than the element itself.

The following functions currently support destructuring:
- [`.foreach`](loops)

The following types are destructurable:
- [`Iterable`](iterable) (including [`Pair`](iterable#pair))
- [`Dictionary`](dictionary) (as it is adapted to an iterable of pairs)

For instance, when iterating via `.foreach`, if the elements are yet other iterables, using more than 1 lambda parameter lets the element be destructured into its components.  

In the following example we define a [Dictionary](dictionary) and iterate over its destructured key-value components:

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
