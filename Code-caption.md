The Quarkdown flavor introduces code captions, which can be set by adding a caption directly in the code block declaration. The caption is specified after the language identifier, wrapped in double quotes, single quotes or parentheses, exactly like the image *title* attribute
and [table captions](table-caption).

~~~
```python "Fibonacci Function"
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```
~~~

> TODO img

&nbsp;

The caption can also be wrapped in single quotes or parentheses, exactly like the image *title* attribute:

Code blocks can also be **numbered**: see [Numbering](Numbering) for further information.