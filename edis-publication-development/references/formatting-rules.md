# EDIS Formatting, Author Information, and AI Disclosure Rules

A quick checklist drawn from the files below. The authoritative, current versions live on the IFAS Digital Publishing SharePoint site (UF login required); see `edis-official-sources.md`.


- `edis-template-guide.md` (this folder): a distilled version of the EDIS Word template and its official instructions. It has the full style list, table and figure rules, the UF color palette, and style IDs. The template and instructions files themselves are not bundled; get the current template from the author or UF/IFAS Communications.
- `EDIS_AI_Guidelines.pdf` (this folder): *Guidelines for EDIS Authors When Using AI Tools*, Version 2.1, August 2025 (UF/IFAS Communications).

Current instructions from the responsible EDIS editor override these files.

## 1. Document order and styles

1. **Abstract** (`Abstract` style), placed *above* the title. It is a short abstract for the Ask IFAS document card. In the template this paragraph also holds the first section break, so keep that paragraph and replace only its text.
2. **Title** (`Title` style). Do not use Heading 1.
3. **Authors** (`AuthorList` style): the line under the title listing author names.
4. **Introduction** (`Heading 2` + `Normal`). It must frame the problem, identify the target audience, give the rationale, and say how the publication should be used. The optional `target-audience` and `purpose-statement` character styles can highlight those phrases.
5. **Section headings:** `Heading 2` for top-level sections, then `Heading 3`, `Heading 4`, and so on. Never skip a level going down. Never choose a heading by its look.
6. **Body:** `Normal`. Use `Strong` and `Emphasis` character styles, not direct bold or italics. `Scientific-Name` and `Citation` are optional.
7. **Lists:** format them with the Home ribbon list buttons (`List Paragraph`). Each numbered list restarts at 1.
8. **Text boxes / sidebars:** use `Text Box` paragraphs with a `Text Box Heading N` heading, one level below the surrounding section heading. Keep the box in line with the text so the reading order is correct.
9. **Key points and acknowledgements:** a short list of key points is recommended (for search), and an Acknowledgements section credits funders, institutional support, and people not credited elsewhere.
10. **References:** use the `Reference` style, with a `Heading 2` "References". Optional further reading goes under "Additional Resources".

## 2. Tables

- Put a `Table-caption` paragraph above the table, with a `table-label` run ("Table 1.") followed by the title.
- Header cells use `Table-Header`; data cells use `Table-Data`. Mark the header row to repeat.
- Use `table-source` for the source line under the table, and `table-footnote` / `table-footnote-reference` for notes.
- Refer to every table in the text.

## 3. Figures

- Use a **four-row, one-column table** with `Display-Table` paragraphs: row 1 the image (inline), row 2 the label ("Figure 1."), row 3 the caption, row 4 the credit.
- Use `Display-Table-FullWidth` for full-width images.
- Images must be at least 300 dpi and at least 1600 pixels (6 in) wide, with "Do not compress images in file" checked.
- Every image needs alt text, an image description, and a transcription of any text in it. Every table needs a summary. Follow `accessibility-text.md`.
- Refer to every figure in the text.
- Never present an illustrative or generated image as an actual field observation.

## 4. Hyperlinks and citations

- In the body, link descriptive text (Ctrl+K). In the reference list, include the bare URL or DOI.
- **The default citation style is the Chicago Manual of Style (CMOS).** Another style (for example, APA 7) may be used when it suits the audience or the author asks for it. Use one style consistently, and flag the choice for the editor.

## 5. Author information (required)

Every manuscript must carry complete author information. Never invent any of it; if something is missing, ask the author and mark it `[AUTHOR INPUT NEEDED]`.

For **each author**, collect:

- full name as it should appear;
- position or title (for example, "assistant professor", "county Extension agent", "graduate student");
- department, center, or county office;
- UF/IFAS unit or Research and Education Center, and its location if not Gainesville;
- for non-UF authors, the institution and location;
- the corresponding author's email, if the editor requests it.

**Placement:**

- Put the author names, in order, in the `AuthorList` line under the title.
- Put the author affiliation (bio) statement in the form used in published EDIS documents. List each author with title and unit, separated by semicolons, ending with the publishing unit. For example: *"Jane A. Doe, assistant professor, Department of Agricultural and Biological Engineering; and John B. Roe, county Extension agent, UF/IFAS Extension Alachua County; UF/IFAS Extension, Gainesville, FL 32611."*
- Confirm with the unit editor where the statement goes: the submission metadata, an author note in the manuscript, or both.
- Ask IFAS builds author lists dynamically, so the names must match the submission metadata exactly.

## 6. AI disclosure (EDIS AI Guidelines, v2.1)

### Writing assistance

If AI helped write content beyond grammar and spelling checking, add this statement near the end of the manuscript (before the References):

> **Declaration of Generative AI and AI-Assisted Technologies in the Writing Process**
> During the preparation of this work the author(s) used [NAME TOOL/SERVICE] in order to [REASON]. After using this tool/service, the author(s) reviewed and edited the content as needed and take(s) full responsibility for the content of the publication.

Other rules for writing assistance:

- The test: disclose any AI contribution that would need a citation or acknowledgment if a person had made it.
- Grammar, spelling, and reference checkers do not need disclosure.
- Using AI as a *subject* of the publication or in the research methods is described in the text. That alone does not need the statement, unless AI also helped with the writing.
- Do not use AI to write personal anecdotes in the author's voice, or expressions of gratitude, apology, sympathy, or other human connection.
- The authors are responsible for the accuracy of any AI output, including hallucinated facts.

### Quoting AI-generated text

- Name the tool, the prompt, and the date. For example: (Microsoft Copilot, response to "Explain how to peel a mango," Microsoft, June 4, 2024, copilot.microsoft.com).
- Say if the text was edited (for example, "edited for style and content").
- Do not list AI tools in the reference list.
- Do not cite login-only chat URLs.

### AI-generated images and figures (guidelines, page 2)

- **Caption, or nearby text:** add a sentence such as "This image was created with the assistance of [tool]," or "This image was generated with the assistance of AI."
- **Credit row:** give the AI tool, the prompt in quotation marks, and the date generated. Use this pattern: *Credit: AI-generated image using [Tool] ([Company]) and the prompt, "[prompt]," [Month Day, Year].*
- Use the prompt that was actually used, written as natural English. If it has to be reworded for clarity, keep its meaning and tell the author.
- Name tools as the platform brands them (for example, "Designer with DALL-E 3 in Copilot" or "Microsoft Copilot").

### Data and tools

- Entering data into a public AI tool is the same as making it public.
- No generative AI tool is approved for sensitive or restricted data.
- UF GPT/Microsoft Copilot (with GatorLink login) is the only tool approved by UF Integrated Risk Management. Note this when a publication recommends AI tools.
- For UF communications use, see the UF Generative AI Guidelines (brandcenter.ufl.edu/genai-guidelines).

## 7. Building the Word file

- Start from the current official EDIS Word template, which the author supplies or downloads from UF/IFAS Communications. If the template holds sample content, remove the body but keep the `Abstract` paragraph (it carries the first section break) and the final section properties.
- If no template is available, build a clean .docx that uses the same style names (see the style ID table in `edis-template-guide.md`). Tell the author it must be pasted into the official template before submission.
- Apply the styles above by name. Add new numbering instances for each numbered list so each restarts at 1.
- Use reviewer comments in Word for unresolved items (`[AUTHOR INPUT NEEDED]`, `[EDITORIAL DECISION NEEDED]`, and so on), rather than leaving bracketed flags in the final text.
- Render the file to PDF and check every page before delivering it.
- Do not invent publication numbers, dates, licenses, DOIs, or approval statements.
