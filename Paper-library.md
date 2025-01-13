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

## Titled blocks