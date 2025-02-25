*(This page is work-in-progress)*

When an input file is supplied to Quarkdown, it undergoes a process of elaboration to transform it into an output resource, such as an HTML document that the browser can display. Under the hood, this process is represented by a **sequential pipeline**, in which the output of one stage becomes the input of the next one.

1. [**Lexing**](pipeline%3A-lexing)
2. [**Parsing**](pipeline%3A-parsing)
3. **Function call expansion**
4. **Document tree traversal**
5. **Rendering**
6. **Post-rendering**