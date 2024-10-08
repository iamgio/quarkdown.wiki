Image you want to make a row with two columns, each one with a heading and some text below. The following is what a novice might attempt:

```html
<!-- WRONG! -->
.row alignment:{center} gap:{1cm}
  ## Left
  Text on left column.
    
  ## Right
  Text on right column.
```

As mentioned in the [Stack layout functions](stack-layout-functions):

> In order to understand which elements they *[stack functions]* must handle, they rely on the strict Markdown concept of block, an isolated chunk of the document [...]

Rendering the previous snippet brings us to this (incorrect) result:

<img width="556" alt="Incorrect result" src="https://github.com/user-attachments/assets/86da7885-aa0f-4ba5-a4ef-adae47d445cb">

Some may then use columns:

```html
<!-- Could be improved -->
.row alignment:{center} gap:{1cm}
  .column cross:{start}
    ## Left
    Text on left column.
    
  .column cross:{start}
    ## Right
    Text on right column.
```

This works, but the concept isn't really correct: we don't want some *layout rule*, we just want to reset the document flow back to normal. This is what the **`.container`** layout does: grouping elements together according to the natural flow of the document.

```html
<!-- Correct! -->
.row alignment:{center} gap:{1cm}
  .container
    ## Left
    Text on left column.
    
  .container
    ## Right
    Text on right column.
```

Result:

<img width="556" alt="Correct result" src="https://github.com/user-attachments/assets/c97db6c3-c311-4177-a0be-6c1608dab86e">

(to do...)