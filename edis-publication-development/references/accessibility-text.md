# Accessibility Text for Images and Tables

Every image and every table in an EDIS manuscript needs accessible text. Write it for each item when drafting (Stage 2), check it during review (Stage 3), and embed it when building the Word file (Stage 4). The author must confirm it (human checkpoint 6 in SKILL.md).

## Images: the UF prompt

Apply this prompt to every image: photographs, figures, charts, diagrams, maps, icons that carry meaning, and screenshots.

> Using the provided image, create a description and alt-text. The image description should be objective, concise, and descriptive. Descriptions should be straightforward and factual, avoiding interpretations. Begin with a general overview of what the image portrays before providing details. Not everything needs to be described if it is not contextually important. Descriptions should utilize vivid terminology to describe various features like composition, shapes, size, texture, and color. Avoid using "picture of," "image of," and "photo of" unless needed in the context of an illustration or painting type graphic. The image alt-text should be concise: a short phrase or at most a couple of sentences. Should the image or graphic contain text, add a section and transcribe all the text presented.

### What to produce for each image

```
Figure [#]: [caption]

Alt text:
[A short phrase, or at most two sentences. Lead with what the image shows that matters to the reader.]

Image description:
[Overview first, then details. Objective and factual. Describe composition, shapes, size, texture, and color only where they matter in context. No interpretation.]

Text in image:
[Transcribe ALL text in the image, in reading order: titles, labels, axis titles, tick values, legends, callouts, notes. Write "None" if the image has no text.]
```

### Rules

- **Look at the actual image before writing.** Never describe an image from its caption or file name alone. If you cannot see the image, mark the item `[AUTHOR INPUT NEEDED: image not available to describe]`.
- **Charts and graphs:**
    - In the description, state the chart type, the axes with their units and ranges, the series, and the main pattern the reader should take away.
    - Transcribe exact values only as they appear in the image.
    - Never estimate values you cannot read. Mark them `[NEEDS VERIFICATION]`.
    - Recommend linking the underlying data or giving a long description (the EDIS figure rules require one for graphs and charts).
- **Diagrams and flowcharts:** describe the elements and how they connect, in reading order.
- **Photographs of plants, animals, pests, or disease symptoms:** describe the visible features the text relies on, such as color, shape, size relative to a known object, and texture. Name the organism only if the caption or the author confirms it.
- **People:** describe actions and visible features relevant to the content. Do not guess identity, age, ethnicity, or emotions.
- **Decorative images** (no information): mark them decorative; no alt text needed.
- **AI-generated images:** the caption must also carry the AI statement and the credit required by the EDIS AI Guidelines.
- **Where it goes:**
    - Put the alt text in Word's alt text field for the image (in code: `wp:docPr` `descr`).
    - Put a long image description and the text transcription in the manuscript or a linked long description, as the editor directs. Until then, list them in the figure inventory.

## Tables

A table built as a real Word table is readable by screen readers, but it still needs the following.

```
Table [#]: [title]

Table summary (alt text):
[One or two sentences: what the table compares and its organization, e.g., "Compares four soil moisture sensor types by cost, accuracy, and maintenance; one row per sensor."]

Table description (for complex tables only):
[What the rows and columns represent, the units, how to read it, and the main takeaway. Explain any footnote markers, abbreviations, and color or symbol coding.]
```

### Rules

- **Every table** needs:
    - a `Table-caption` title;
    - a header row in `Table-Header` style, marked to repeat;
    - units in the headers;
    - no empty cells, and no merged cells outside the header rows.
- **Put the summary** in Word's table Alt Text (title and description).
- **Write a table description** when the table is large, has multi-level headers, or uses symbols, colors, or footnotes to carry meaning.
- **Do not use a table for layout.** If a list or headings would work, recommend that instead.
- **A table pasted as an image is an image:** describe it with the image prompt above, transcribe all of its text, and recommend rebuilding it as a real Word table.

## Self-check before handing to the author

- [ ] Every figure and table has alt text or a summary.
- [ ] All text in every image is transcribed.
- [ ] Descriptions open with an overview, are factual, and contain no interpretation.
- [ ] "Picture of," "image of," and "photo of" are avoided (unless the item is an illustration or painting).
- [ ] No values were guessed; anything unreadable is flagged.
- [ ] Charts have a long description or data link recommended.
