The **`.pagemargin`** function displays content on each page, in a fixed position along its [margins](page-format#content-area).

- In `paged` documents, a special area of each page is reserved for margins:  

  <img height="500" alt="Paged margin areas" src="https://github.com/user-attachments/assets/bc41b306-df24-4753-960e-486953f1adb2">
  
  > Credits: [Paged.js](https://pagedjs.org/documentation/7-generated-content-in-margin-boxes/#margin-boxes-of-a-page)

- In `plain` and `slides` documents, content set on margins could potentially overlap page content.

- In `plain` documents, where the concept of *page* does not exist, page margins are displayed once per document.

The function accepts an optional `position` and a body argument `content`:

| Parameter | Description | Accepts |
|-----------|-------------|---------|
| `position` | Page area to target. | `topleftcorner`, `topleft`, `topcenter`, `topright`, `toprightcorner`, `righttop`, `rightmiddle`, `rightbottom`, `bottomrightcorner`, `bottomright`, `bottomcenter`, `bottomleft`, `bottomleftcorner`, `leftbottom`, `leftmiddle`, `lefttop`, *`topoutsidecorner`, `topoutside`, `topinsidecorner`, `topinside`, `bottomoutsidecorner`, `bottomoutside`, `bottominsidecorner`, `bottominside`* |
| `content` | Element to display. | [Block content](markdown-content#block-content) |

```markdown
.pagemargin {topright}
    **This** is a margin content.
```

<img width="650" alt="Fixed positions" src="https://github.com/user-attachments/assets/e3f41b50-179b-4e53-a7df-8cf01c84f026" />

&nbsp;

# Scoped margins

When used in `paged` and `slides` documents, page margin content takes effect only from the page where it's declared onward. This allows for different page margin settings in different parts of the document.

```markdown
.pagemargin {topcenter}
    On all pages

# First page

# Second page

.pagemargin {topleft}
    From second page

# Third page
```

<img height="200" alt="Scoped page margins" src="https://github.com/user-attachments/assets/a6d35c33-f310-4faf-a8f0-fd9645742e45" />

&nbsp;

Overwriting the page margin again will change it from that point onward:

```markdown
...

# Third page

.pagemargin {topcenter}
    From third page
```

<img height="200" alt="Scoped page margins" src="https://github.com/user-attachments/assets/37f5ae9e-f5ef-42a6-80c8-56ed0da86938" />

&nbsp;

# Mirror positions

Along with fixed positions, such as `topright` or `bottomleft`,
there is also support for *mirror positions*, which adapt based on whether the page is left (even number) or right (odd number).

Mirror positions are marked in italics in the table above,
and refer to `outside` and `inside` areas:

```markdown
.pagemargin {topoutside}
    **This** is a margin content.
```

<img width="650" alt="Mirror positions" src="https://github.com/user-attachments/assets/b5283de2-52e7-4e71-b266-95955c51116a" />


Although they are primarily designed for `paged` documents,
mirror positions are also supported in `slides` ones.

&nbsp;

# Footer

Most layout themes associate the `bottomcenter` margin to the document footer, and style it differently - for instance, different blocks may be displayed in a row. Footers are particularly used in `slides` documents.

The **`.footer`** function is a shorthand for `.pagemargin {bottomcenter}`.

```
.theme {beaver} layout:{beamer}

.footer
    .docauthor

    **.docname**

    [GitHub](https://github.com/iamgio/quarkdown)
```

<img width="700" alt="Page footer" src="https://github.com/user-attachments/assets/2fd57bef-e6ed-48b4-a7b6-dd71a03030cd" />

&nbsp;

# Page counter

A page margin can host a page counter: see [Page counter](page-counter).