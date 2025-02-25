> *[← Back to Pipeline](pipeline)*

# Lexing

> Main packages: [`core.lexer`](https://github.com/iamgio/quarkdown/tree/main/core/src/main/kotlin/eu/iamgio/quarkdown/lexer)

Lexing is like breaking down a sentence into its individual words before figuring out the meaning of the sentence. Imagine you’re reading a paragraph, and before understanding the message, you first recognize individual words like nouns, verbs, and punctuation.

In Quarkdown, the lexing process scans a source file, which is nothing but a sequence of characters, and splits it into small pieces called **tokens**. Each token represents a different element, like a headings, a paragraph, or a bold text, and stores basic information like its type, its position in the text, and its textual content (*lexeme*).

Markdown recognizes two macro-categories of tokens: **block** tokens and **inline** tokens. The difference is based on how these elements are structured in the document:

- Blocks are sections that define the outer structure of a document. For example a paragraph, a list, a heading, a code block, or a quote.

  ```markdown
  # A heading

  A paragraph

  > A quote

  - A list
  - of multiple items
  ```

  <img alt="Blocks" src="https://github.com/user-attachments/assets/9fc3a5a1-1e11-4415-a287-b1774d6914f2" width="500">

- Inlines are elements that appear inside blocks and define, most commonly, textual features such as formatting. For example bold, italics, monospaced, links, images.

  ```markdown
  A **formatted** _text_.
  ```

To accomplish this separation, [two distinct lexers are supplied](https://github.com/iamgio/quarkdown/blob/main/core/src/main/kotlin/eu/iamgio/quarkdown/flavor/LexerFactory.kt): a block lexer and an inline lexer, which extract their corresponding tokens.

**Function calls** are extracted both as blocks and inlines, with just a [few differences](syntax-of-a-function-call#block-vs-inline-function-calls) between them.

At the beginning, only the block lexer is invoked. Once the source is broken down into its outer blocks, they are passed to the parser which is delegated to search for nested information. Further details are explained in its own page.

*See next: [Parsing](pipeline%3A-parsing)*