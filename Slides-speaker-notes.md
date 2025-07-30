Speaker notes are helpful tools for remembering talking points, reminders, or extra details while presenting.

Calling the **`.speakernote`** function will add a speaker note to the current slide. It accepts a block of any kind of content, and multiple speaker notes can be added to the same slide.

```markdown
.speakernote
  This is a **speaker note** for the current slide.
```

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e5c66471-b159-4e9d-83c9-aeb0c963eaa8" />

By default, speaker notes are displayed only when the document is viewed in the **speaker view**, which can be enabled by pressing the **`S`** key while viewing the HTML presentation.

> [!NOTE]
>
> Reveal.js requires a [web server](cli%3A-webserver) in order to enable the speaker view.

## Outside of speaker view

Additionally, notes may be displayed outside of the speaker view, and also in exported PDF, by enabling `.slides speakernotes:{yes}` (see [Slides configuration](slides-configuration)).

- HTML:

  <img width="1000" alt="Notes in regular presentation" src="https://github.com/user-attachments/assets/416614b2-4d96-4575-9857-930f3e7d0293" />

- PDF:
  
  <img width="1000" alt="Notes in PDF" src="https://github.com/user-attachments/assets/c28f531a-8986-4ddf-8138-9ef6cb303e7a" />
