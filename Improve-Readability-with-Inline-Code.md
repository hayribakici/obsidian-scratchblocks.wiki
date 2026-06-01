## How to improve the readability with Inline Code

### Usage of CSS-Snippets

In the current implementation, the inline code may appear somewhat smaller than surrounding text. The reason the blocks appear smaller is that the internal scale used inline is different than the scale used for codeblocks. However, using CSS snippets, it can be partially adjusted to fit the user's font and line spacing. ([CSS snippets are described here](https://obsidian.md/help/snippets), but better managed via plugins such as [SnipDock](https://community.obsidian.md/plugins/snipdock).)

CSS such as this:

```css
.scratchblocks-inline-rendered svg {
  display:inline-block;
  height:45px; /* Adjust this to your desired overall height */
  margin-top: -15px; /* Adjust to pull text back into the line spacing */
  margin-bottom: -15px; /* top and bottom */*
  vertical-align: middle; /* makes it even */
}
```

Note that this is only a workaround, and nested text may still be smaller than desired because of necessary padding inserted by scratchblocks itself. 

### Comparison

|Type|Without Styling | With Styling |
|-----|------|---|
|Simple inline| Turns scratchblocks that are small relative to the main text<br><br><img width="501" height="46" alt="image" src="https://github.com/user-attachments/assets/08238991-3a9d-4616-b61f-b126014a964b" /> | More readable blocks<br><br><img width="671" height="46" alt="image" src="https://github.com/user-attachments/assets/a80e4024-cd02-406f-bc08-fc7c316f8812" />|
| Plain list| Text is small at all levels.<br>Note that the height gets larger.<br><br><img width="274" height="246" alt="image" src="https://github.com/user-attachments/assets/a6f43c62-f628-4eaa-96e0-69bc5b676155" />| Improved but within limits.<br> The text gets smaller the more nesting one applies while the **overall height stays the same.** <br><br><img width="305" height="237" alt="image" src="https://github.com/user-attachments/assets/dd9feb82-271f-4106-8ab0-ba398aa10b26" />|
|Paragraph | Line height varies according to height of image.<br><br><img width="1454" height="261" alt="image" src="https://github.com/user-attachments/assets/b20abbb5-c0a4-4c29-b752-0e03c53816d0" /> | Line height is consistent.<br><br><img width="1443" height="231" alt="image" src="https://github.com/user-attachments/assets/c475421b-2f7d-409c-b22b-26c3a3f7cb4f" /> |

Which is better may depend on the context.

<details>

<summary>Code of last table line</summary>

This code shows the effect on line height and font size in a paragraph.

```
Level 1 `sb not <>` with lots of extra text and stuff to get onto next line. Level 2 `sb not <not <>>` with lots of extra text and stuff to get onto next line. Level 3 `sb not <not <not <>>>` with lots of extra text and stuff to get onto next line. Level 4 `sb not <not <not <not <>>>>` with lots of extra text and stuff to get onto next line. Level 5 `sb not <not <not < not < not <> > > > >` with lots of extra text and stuff to get onto next line. Level 6 `sb not <not <not < not < not < not <> > > > > >` with lots of extra text and stuff to get onto next line. Level 7 `sb not <not <not < not < not < not < not <> > > > > > >` with lots of extra text and stuff to get onto next line. 
Level 8 `sb not <not <not < not < not < not < not < not <> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 9 `sb not <not <not < not < not < not < not < not <not <>> > > > > > > >` with lots of extra text and stuff to get onto next line.  Level 10 `sb not <not <not < not < not < not < not < not <not <not <>>> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 11 `sb not <not <not < not < not < not < not < not <not <not <not <>>>> > > > > > > >` with lots of extra text and stuff to get onto next line. Level 12 `sb not <not <not < not < not < not < not < not <not <not <not <not <>>>>> > > > > > > >` with lots of extra text and stuff to get onto next line.
```
</details>
