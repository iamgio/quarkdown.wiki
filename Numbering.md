The **`.numbering {headings} {figures} {tables}`** function sets the global numbering format of the document. When a numbering format is set, counters are displayed next to, respectively:
- Headings and [table of contents](table-of-contents) entries
- [Figures](figure)
- Tables

Each format parameter accepts either `none` or a string where each character represents either a counter or a fixed symbol:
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

<img width="550" alt="Latex theme numbering" src="https://github.com/user-attachments/assets/ef964554-5f43-4612-90c4-fd4c10f1a655">  

<img width="550" alt="Latex theme table of contents" src="https://github.com/user-attachments/assets/1ca513b1-ab48-4d8e-b1f5-46f38e88f75d">


&nbsp;

The default numbering format, if unspecified, is:
- For `paged` documents (can be disabled via `.numbering {none}`):
  - `1.1.1` for headings;
  - `1.1` for figures and tables.

- None for other documents

&nbsp;

[Layout themes](theme) affect the way numbers are displayed:

<img width="550" alt="image" src="https://github.com/user-attachments/assets/cc5f84b3-ae0f-4c43-9279-296aed241fbb">

<img width="550" alt="image" src="https://github.com/user-attachments/assets/86edb07c-0c1f-4258-b827-7e9d6321d200">


> `minimal` theme
