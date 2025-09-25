In typesetting, cross-references are references to other parts of the document, such as figures, tables, sections and equations.

In Quarkdown, a cross-reference is created via the **`.ref {id}`** function, where `id` is the cross-reference ID of the target element.  
The function may appear either before or after the target element.

> [!NOTE]
> Cross-referencing works best when elements are numbered. See [*Numbering*](numbering) for details.

The ID is usually set via the `{#id}` syntax, in locations that depend on the element type, as the following sections explain.  
For this guide, assume the `1.1` numbering format is used for all elements.

&nbsp;

## Sections

```markdown
Once Quarkdown is installed, check out .ref {getting-started} for a quick guide.

# Getting started {#getting-started}
```

> TODO img

> [!TIP]
> In HTML rendering, the reference ID of headings also sets the HTML `id` attribute, suitable for linking.

&nbsp;

## Figures

```markdown
.ref {logo} shows the Quarkdown logo.

![Logo](icon.svg "The Quarkdown icon") {#logo}
```

> TODO img

&nbsp;

## Tables

```markdown
As shown in .ref {data}, coffee is the most popular beverage.

| Person | Beverage |
|--------|----------|
| Alice  | Tea      |
| Bob    | Coffee   |
| Charlie| Coffee   |
{#data}
```

> TODO img

With [caption](table-caption):

```markdown
| Person | Beverage |
|--------|----------|
| Alice  | Tea      |
| Bob    | Coffee   |
| Charlie| Coffee   |
"Beverage preferences" {#data}
```

> TODO img

&nbsp;

## Equations

```markdown
Einstein's famous equation is shown in .ref {energy}.

$ E = mc^2 $ {#energy}
```

Multi-line:

```markdown
$$$ {#energy}
E = mc^2
$$$
```

> TODO img

&nbsp;

## Code blocks (listings)

~~~markdown
See the main function in .ref {main}.

```kotlin {#main}
fun main() {
    println("Hello, World!")
}
```
~~~

> TODO img

With [caption](code-caption):

~~~markdown
```kotlin "Hello World in Kotlin" {#main}
fun main() {
    println("Hello, World!")
}
```
~~~

> TODO img

&nbsp;

## Custom numbered elements

> `.numbered` elements are thoroughly explained in [*Numbering*](numbering#custom-numbered-elements).

```markdown
Example .ref {my-example} shows a custom numbered element.

.numbered {examples} ref:{my-example}
    number:
    Example .number: this is a custom numbered element.
```

> TODO img