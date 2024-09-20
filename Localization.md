Quarkdown supports **string localization** out of the box. This feature might be widely useful to library makers.

Imagine a function `.theorem` that displays the paragraph name **`Theorem. `**, LaTeX style:

```
.function {theorem}
    **Theorem.**

.theorem This is my theorem...
```

> Output:  
> **Theorem.** This is my theorem...

<br>

This is great if you're making it for your own English document, but what if you're making a library for everyone to use? You'd need to support multiple languages.

## Localization table

The `.localization {name}` function defines a new **localization table** associated with a unique name.
Its body parameter accepts a particular Markdown unordered list that, in Quarkdown, is called a *dictionary*.

This localization dictionary exposes key-value pairs for each locale that you intend to support.  
A locale can be represented as either a case-insensitive English full name (e.g. `English`, `Italian`, `French (Canada)`) or a IETF BCP 47 language tag (e.g. `en`, `it`, `fr-CA`).

```
.localization name:{mylib}
  - English
    - theorem: Theorem
  - Italian
    - theorem: Teorema
```

### Localizing

The first step the end user (not the library) should make is set their document language.  
This can be done via **`.doclang {locale}`** and it's suggested to set it among the other document metadata (such as `.docname`, `.docauthor`, etc.).  
`locale` follows the same rules as the ones in `.localization`, hence it can be a full name or a tag.

At this point, the localized string can be accessed via `.localize {table:key}`, in this case `.localize {mylib:theorem}`.

The previous function would now look like this:

```
.function {theorem}
    **.localize {mylib:theorem}.**

.theorem This is my theorem...
```