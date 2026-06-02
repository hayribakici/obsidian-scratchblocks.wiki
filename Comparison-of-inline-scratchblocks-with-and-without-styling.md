[CSS snippets](https://obsidian.md/help/snippets) can be used to improve the styling of scratchblocks code. Applicability depends on the context.

Adjust inline scratchblocks with the css such as (note, that adjustments are likely needed to fit individual situations):

```css
.scratchblocks-inline-rendered svg {
  display:inline-block;
  height:45px;               /* Adjust this to your desired overall height */
  margin-top: -15px;         /* Adjust to pull text back into the line spacing */
  margin-bottom: -15px;      /* top and bottom */
  vertical-align: middle;    /* makes it even */
  width: auto;               /* necessary as well */
}
```


|Type|Without Styling | With Styling |
|-----|------|---|
|Simple inline| Scratchblock text is small relative to the main text.<br><br><img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/08238991-3a9d-4616-b61f-b126014a964b" /> | Scratchblock text is closer to size of main text.<br><br><img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a80e4024-cd02-406f-bc08-fc7c316f8812" />|
| Plain list| Text is small at all levels.<br>Overall Height increases.<br><br><img width="45%" height="auto" alt="image" src="https://github.com/user-attachments/assets/a6f43c62-f628-4eaa-96e0-69bc5b676155" />| Text is smaller with more nesting.<br> Overall height stays the same. <br><br><img width="60%" height="auto" alt="image" src="https://github.com/user-attachments/assets/dd9feb82-271f-4106-8ab0-ba398aa10b26" />|
|Paragraph | Line height varies according to height of image.<br><br><img width="90%" height="auto" alt="image" src="https://github.com/user-attachments/assets/b20abbb5-c0a4-4c29-b752-0e03c53816d0" /> | Line height is consistent across lines.<br><br><img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/c475421b-2f7d-409c-b22b-26c3a3f7cb4f" /> |



<details>
<summary>Markdown used for testing</summary>

The following Markdown is useful for testing the effect of the CSS on line height and font size in a paragraph.

```markdown
Level 1 `sb not <>` with lots of extra text and stuff to get onto next line. Level 2 `sb not <not <>>` with lots of extra text and stuff to get onto next line. Level 3 `sb not <not <not <>>>` with lots of extra text and stuff to get onto next line. Level 4 `sb not <not <not <not <>>>>` with lots of extra text and stuff to get onto next line. Level 5 `sb not <not <not < not < not <> > > > >` with lots of extra text and stuff to get onto next line. Level 6 `sb not <not <not < not < not < not <> > > > > >` with lots of extra text and stuff to get onto next line. Level 7 `sb not <not <not < not < not < not < not <> > > > > > >` with lots of extra text and stuff to get onto next line. 
Level 8 `sb not <not <not < not < not < not < not < not <> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 9 `sb not <not <not < not < not < not < not < not <not <>> > > > > > > >` with lots of extra text and stuff to get onto next line.  Level 10 `sb not <not <not < not < not < not < not < not <not <not <>>> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 11 `sb not <not <not < not < not < not < not < not <not <not <not <>>>> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 12 `sb not <not <not < not < not < not < not < not <not <not <not <not <>>>>> > > > > > > >` with lots of extra text and stuff to get onto next line.
```
</details>
