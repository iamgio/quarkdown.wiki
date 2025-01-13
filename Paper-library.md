The built-in [`paper`](https://github.com/iamgio/quarkdown/blob/main/libs/src/main/resources/paper.qmd) library is written in Quarkdown and adds support to typical elements of scientific papers in a LaTeX fashion.

The library features the following components:
- Abstract
- Titled, numbered blocks:
  - Definitions
  - Lemmas
  - Theorems
  - Proofs

> [!NOTE]
> The supported languages are aligned to ones supported by Quarkdown's core: currently English and Italian. See [*Built-in localization*](localization#built-in-localization) for further information.

&nbsp;

The first step is to [import](importing-external-libraries) the library:
```
.include {paper}
```

## Abstract

**`.abstract`** can generate the layout for a titled *abstract* block. Its content goes in its block argument:

```markdown
.abstract
    This is my *abstract*! Here goes the summary of the document.  
    .loremipsum
```

<img width="630" alt="Abstract" src="https://github.com/user-attachments/assets/d5dbaf26-c253-411a-ae3c-8118726b1bd0" />

&nbsp;

The alignment of the title defaults to center and can be changed via `.paperabstractalignment {start|center|end}`:

```markdown
.paperabstractalignment {start}

.abstract
    This is my *abstract*! Here goes the summary of the document.  
    .loremipsum
```

<img width="630" alt="image" src="https://github.com/user-attachments/assets/f6ead1e3-b121-4d3a-ae5b-509b0772a588" />

## Titled blocks