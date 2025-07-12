The **`.css`**<sup>[[docs]](https://quarkdown.com/docs/quarkdown-stdlib/com.quarkdown.stdlib.module.Injection/css.html)</sup> function makes it possible to apply CSS styles to the document.

> [!WARNING]
> CSS styles are applied only in HTML (and HTML-PDF) documents,
> and won't have any effect in other future targets.
>
> This topic is thoroughly covered in the [HTML](HTML.md) page.

```css
.css
  body {
    background-color: green !important;
  }
  h1 {
    color: pink !important;
  }
```

CSS styles can also be loaded from a stylesheets file by means of the [`.read`](File-data.md) function:

```
.css {.read {styles.css}}
```

> [!NOTE]
> Contrary to what happens with, for example, [`.code`](Code.md), `.css` does not allow
> function calls inside the body argument, since they would be ambiguous with the
> CSS syntax.
>
> For this reason the call to `.read` must be inlined, as in the previous example.

&nbsp;

# Overriding properties

If the purpose is to *override* Quarkdown's default style, then the suggested approach is to take advantage of the **`.cssproperties`**<sup>[[docs]](https://quarkdown.com/docs/quarkdown-stdlib/com.quarkdown.stdlib.module.Injection/cssproperties.html)</sup> function.

This function takes a [dictionary](Dictionary.md) of strings, where each item is a `--qd-*` CSS property and value pair.

> **Why is this preferred over `.css`?**  
>
> Quarkdown's themes use properties for more granular control and easier overrides.
> For instance, the same property may be applied differently depending on the document type.
>
> For context, when calling functions such as [`.pageformat`](Page-format.md) or [`.paragraphstyle`](Paragraph-style.md), their effects are applied by injecting the corresponding `--qd-*` properties.
>
> Overriding a `--qd-*` property rather than its raw CSS equivalent allows for a smoother control and reduces the risk of future breaking changes.

```yaml
.cssproperties
  - background-color: green
  - heading-color: pink
  - block-margin: 12px
```

A complete list of available properties can be found in the [global theme](https://github.com/iamgio/quarkdown/blob/main/quarkdown-html/src/main/resources/render/theme/global.scss).  
Unknown properties are safely ignored.