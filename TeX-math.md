Quarkdown natively supports TeX math equations and formulas. When rendering to HTML, this feature is powered by [MathJax](https://www.mathjax.org).


# Inline

Inline formulas can be created by wrapping text between two `$` symbols. Both delimiters must be preceded and followed by a whitespace (or beginning/end of the line).

```markdown
Let $ \overline v = \frac {\Delta x} {\Delta t} $ be the **average velocity** of an object.
```
> <img width="450" alt="Inline result" src="https://github.com/user-attachments/assets/953f537f-7fd4-4ab8-85f1-7c6d87f701fb">


# One-line block

Block formulas are usually visually centered, and can be created as with inline ones, as long as it's isolated from other inline content:

```markdown
The following function is a **Fourier Transform**:

$ F(u) = \int^{+\infty}_{-\infty} f(x) e^{-i 2\pi x} dx $
```
> <img width="750" alt="One-line block result" src="https://github.com/user-attachments/assets/05005da4-53d8-4c2d-87e2-7f82064c1d20">

> [!NOTE]
> This syntax does **not** interrupt paragraphs, so make sure to space blocks properly. If the paragraph is not interrupted, the formula is recognized as inline, due to Markdown's *lazy lines*:
>
> ```markdown
> The following function is a **Fourier Transform**:
> $ F(u) = \int^{+\infty}_{-\infty} f(x) e^{-i 2\pi x} dx $
> ```
>> <img width="750" alt="Invalid one-line block" src="https://github.com/user-attachments/assets/e8d4e8d6-69b1-4083-8ded-68e399d8344f">
