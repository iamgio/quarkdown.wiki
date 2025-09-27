Welcome to Quarkdown! In this section, we'll explore the main steps and features that will help you create your first document.

This guide provides a shallow overview and won't go into the specific details of each function. Here you'll find links to other wiki pages for in-depth explanations of the features we'll be using.

&nbsp;

# Creating a document

To create a new document, run the [project creator](cli--%E2%80%90-project-creator) from your terminal:

```shell
quarkdown create MyDocument
```

This will create a new folder called `MyDocument`.
If you wish to use the working directory instead, you can omit the name.

Compile the document to ensure everything is working:

```shell
cd MyDocument
quarkdown c main.qd
```

You should see the HTML output inside the `output` directory. Great!

To export to PDF:

```shell
quarkdown c main.qd --pdf
```

See the [PDF export](pdf-export) page for more information about PDF export and its requirements.
If you installed Quarkdown via a package manager or install script,
you should be all set.