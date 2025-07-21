The [`.doctype`](document-metadata) function defines the type of document based on different use cases. Each document type has its own set of features and limitations.

&nbsp;

# Plain (`plain`)

The layout of a plain document is linear, with no page breaks, and the content flows continuously.

It resembles the style of knowledge management tools, such as Notion or Obsidian.

The document is composed of three main elements:
- A central content area;
- Two side margin areas.

TODO img

### Margin content

[Page margin content](page-margin-content) is displayed in a fixed position, not affected by scrolling.

### Footnotes

[Footnotes](footnotes) are rather sidenotes in this document type, as they are displayed in the right margin area, next to their first reference.

### PDF

When exporting to PDF:
- The output artifact is composed of a single page;
- The left side margin is removed;
- The right side margin is removed unless footnotes are used.

&nbsp;

# Paged (`paged`)

A paged document is a traditional document with content divided into pages.

Page breaks happen either [explicitly](page-break) or implicitly in case of long content.

TODO img

### Margin content

[Page margin content](page-margin-content) is displayed on each page in a dedicated area.

### Footnotes

[Footnotes](footnotes) are displayed at the bottom of the first reference's page, in a dedicated area.

&nbsp;

# Slides (`slides`)

A slides document is designed for presentations, with a layout optimized for displaying content one slide at a time.

Line breaks are only triggered [explicitly](page-break).

### Margin content

[Page margin content](page-margin-content) is displayed on each slide, but not in a dedicated area. It could potentially overlap actual content.

### Footnotes

[Footnotes](footnotes) are displayed at the bottom of the first reference's slide, but not in a dedicated area.

### PDF

When exporting to PDF:
- Each slide is a page of the output artifact;
- Each [fragment](slides-fragment) state is displayed on a separate page.