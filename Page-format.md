The **`.pageformat`**<sup>[[docs]](https://quarkdown.com/docs/quarkdown-stdlib/com.quarkdown.stdlib.module.Document/pageformat.html)</sup> function configures the page format. All its parameters are **optional**, and are:

| Parameter | Description | Accepts | Supported documents |
|-----------|-------------|---------|-------------------------|
| `size` | Name of the paper format. | `A0`..`A10`, `B0`..`B5`, `letter`, `legal`, `ledger` | `paged`, `slides` |
| `width` | Page width. If `size` is set too, this value overrides its width. | [`Size`](sizes#size-single-size), e.g. `300px`, `15cm`, `5.8in` | `paged`, `slides` |
| `height` | Page height. If `size` is set too, this value overrides its height. | [`Size`](sizes#size-single-size), e.g. `300px`, `15cm`, `5.8in` | `paged`, `slides` |
| `orientation` | Whether width and height of the paper format (`size`) should be swapped. This defaults to `portrait` for `plain` and `paged` documents and to `landscape` for `slides`. | `portrait`, `landscape` | `paged`, `slides` |
| `margin` | Blank space between page borders and content. | [`Sizes`](sizes#size-group-sizes), e.g. `1cm`, `15mm 30px`, `2in 1in 3in 2in` | `plain`, `paged`, `slides` |
| `bordertop`, `borderright`, `borderbottom`, `borderleft` | Thickness of the border at each side of the content area. | [`Size`](sizes) | `paged`, `slides` |
| `bordercolor` | Color of the border around the content area. | [`Color`](color) | `paged`, `slides` |
| `columns` | Number of columns in each page.<br>If set to 2 or higher, the document has a [multi-column layout](multi%E2%80%90column-layout). | Positive integer | `plain`, `paged`, `slides` |
| `alignment` | Horizontal content and text alignment. | `start` (default in `slides`), `center`, `end`, `justify` (default in `plain` and `paged`) | `plain`, `paged`, `slides` |