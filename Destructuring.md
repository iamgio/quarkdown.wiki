# Destructuring

Destructuring is the operation that splits a [lambda](lambda) parameter into its bare components. For instance, a [pair](iterable#pair) has two components, while a generic [iterable](iterable) has many.

The following types are destructurable:
- [`Iterable`](iterable) (including [`Pair`](iterable#pair))
- [`Dictionary`](dictionary) (as an iterable of pairs)

A value is destructured into `N` components if all the following conditions are met:
- Its type is destructurable;
- The lambda expects a single argument (such as [`.foreach`](loops));
- `N > 1` lambda parameters are supplied.

When the lambda argument is destructured, the operation is performed on its components rather than the element itself.

In the following example we define a [Dictionary](dictionary) and iterate over its destructured key-value components:

```markdown
.var {mydictionary}
  .dictionary 
    - a: 1
    - b: 2
    - c: 3

.foreach {.mydictionary}
    key value: <!-- 2 lambda parameters = each pair is destructured into its 2 components -->
    **.key** has value **.value**
```

<img width="650" alt="Destructuring" src="https://github.com/user-attachments/assets/e0b6e812-04cf-4d38-8241-e77c74e5f848" />
