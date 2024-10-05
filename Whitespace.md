Blank space can be added anywhere via the **`.whitespace`** function, which accepts optional `width` and `height` numeric arguments.

- If none is set, a simple whitespace character is rendered (`&nbsp;`), useful to add blank lines.
- If at least one is set, a rectangle of that size is rendered. This might not always work if it's outside of [layout functions](stack-layout-functions).