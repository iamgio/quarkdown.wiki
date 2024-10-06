A table of contents is a quick summary of the document, where links to headings are displayed in a visual hierarchy.

- `paged` documents also display the corresponding page number.
- `slides` documents constrain the maximum height, making it scrollable.

A ToC can be displayed through the **`.tableofcontents`** function, with the following optional parameters:

| Parameter | Description | Accepts | Default |
|-----------|-------------|---------|---------|
| `title` | Title that precedes the ToC.<br />If unset, it's automatically localized. | Inline content | Automatically localized (e.g. `Table of Contents` for English) |
| `maxdepth` | Maximum level of headings to display.<br />e.g. `maxdepth = 2` collects `# This` and `## This`, but not `### This`. | `Integer` | `3` |
| `focus` | If set, adds focus to the item with the same text as this argument.<br/>Inline style (strong, emphasis, etc.) is ignored when comparing the text content. | Inline content | (none) |