The **`.numbering {format}`** function sets the global numbering format of the document. When a numbering format is set, counters are displayed next to:
- Headings
- [Table of contents](table-of-contents) entries
- Figures (coming soon)
- Tables (coming soon)

`format` accepts a string where each character represents either a counter or a fixed symbol:
- `1` for decimal (`1, 2, 3, ...`)
- `a` for lowercase latin alphabet (`a, b, c, ...`)
- `A` for uppercase latin alphabet (`A, B, C, ...`)
- `i` for lowercase roman numerals (`i, ii, iii, ...`)
- `I` for uppercase roman numerals (`I, II, III, ...`)
- Any other character is a fixed symbol

For example, given the format `1.A.a`, the following headings are assigned these labels:
```markdown
# Title    <!--   1   -->
## Title   <!--  1.A  -->
### Title  <!-- 1.A.a -->
### Title  <!-- 1.A.b -->
## Title   <!--  1.B  -->
# Title    <!--   2   -->
## Title   <!--  2.A  -->
```

<img width="550" alt="image" src="https://github.com/user-attachments/assets/1ff0ee09-0e0d-4312-8d59-cfa12ecc567f">

&nbsp;

The default numbering format, if unspecified, is:
- `1.1` for `paged` documents (can be disabled via `.numbering {none}`)
- None for other documents

Layout themes affect the way numbers are displayed:

<img width="550" alt="image" src="https://github.com/user-attachments/assets/cc5f84b3-ae0f-4c43-9279-296aed241fbb">

> `minimal` theme
