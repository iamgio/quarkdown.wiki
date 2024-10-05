Whereas base Markdown requires HTML code to constrain the size of an image, Quarkdown introduces a new syntax extension to achieve the same result in a more elegant and efficient way:

```markdown
!(200x150)[Alt](image.png)
```

The previous example loads `image.png` with the label `Alt` as CommonMark Markdown would do, but also adding an additional size constraint, making the visible image fit into a 200px by 150px box.

In case one of the components (width or height) is equal to `_` (underscore), it becomes automatic, meaning that component is automatically calculated in order to keep the original aspect ratio.

Examples:
- `300x100`
- `300x_` (auto height)
- `_x100` (auto width)