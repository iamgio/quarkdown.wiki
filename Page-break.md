A page break is a forced interruption of the page flow, so that content that follows the break will appear on the next page.  
Page breaks do not affect `plain` documents, except for printing.

> [!NOTE]
> The word *page* is exchangeable with *slide* in the context of a `slides` document.

# Manual break

A page break can be triggered by a line containing only a sequence of 3 (or more) `<` characters.  

```
Page 1

<<<

Page 2
```

This pattern does not interrupt the current block, and thus might be seen as plain text if the criteria of closing a block, such as an empty line for paragraphs, are not satisfied. The following example does not trigger a page break:

```
Page 1
<<<
Page 2
```
> Page 1 <<< Page 2

# Automatic break