# EDIS Word Template: Distilled Guide

A summary of the UF/IFAS EDIS Word template and its official instructions (*EDIS Template Guide*, version 11.0, May 19, 2026, UF/IFAS Communications). The latest template is at https://ask.ifas.ufl.edu/template, and the guide is on the IFAS Digital Publishing SharePoint site (UF login required; see `edis-official-sources.md`). The template and instructions files are **not** bundled with this skill. To build a Word manuscript, use the current official template, from the author or from UF/IFAS Communications; questions go to edis-submissions@ifas.ufl.edu. If the author's template or editor's instructions differ from this guide, follow them.

## Why the template matters

The styles carry structure, not just looks. EDIS imports the Word file into HTML and PDF on Ask IFAS and can export it back to Word for revision. Correct styles therefore make three things work:

- import and production;
- accessibility (screen readers and reading order);
- discovery by search engines and AI tools.

Never fake a structure with direct formatting. For example, never bold a Normal paragraph to make it look like a heading.

## Document order

1. **Abstract** (`Abstract` ¶), placed above the title. It is short, and it fills the abstract field on the Ask IFAS document card. In the template, this paragraph ends the first section, so keep the paragraph and replace its text.
2. **Title** (`Title` ¶). Use it instead of Heading 1, because the title counts as the Heading 1.
3. **Author list** (`AuthorList` ¶), the line of author names under the title. Ask IFAS builds author lists dynamically from the submission. `ContributorName` (a) can tag individual names (optional). The template also defines an `Author Table` table style (no use given in the instructions).
4. **Introduction** (`Heading 2` + `Normal`). Frame the problem, identify the target audience, give the rationale, and say how the publication should be used. Optional highlight styles: `purpose-statement` (a) and `target-audience` (a).
5. **Body sections.** Use `Heading 2` for top-level sections, `Heading 3` for subsections, and so on to `Heading 6`. Never skip a level going down. Skipping levels when closing subsections is fine (an H2 may follow an H4). `H2-New Page` is a Heading 2 that starts a new page in paginated formats.
6. **Summary**, then **References**, then optional **Additional Resources / For Further Reading**.

(¶ = paragraph style; (a) = character style.)

## Body text

- Use `Normal` for all body text. ("Clear All" in the Styles pane also applies it.)
- Use the `Strong` and `Emphasis` character styles; Ctrl+B and Ctrl+I are acceptable. Never use either to imitate a heading.
- Optional character styles: `Scientific-Name` for scientific names, and `Citation` for in-text citations such as (Smith, 2024).
- Use `BlockQuote` ¶ for addresses, and `No Spacing` to tighten lists when appropriate.
- Glossaries: use `Glossary Term` ¶ and `Glossary Definition` ¶.
- **Citation style:** the Chicago Manual of Style (CMOS) is the default. Another style may be used when it suits the audience, but it must be used consistently throughout.

## Lists

- Make lists with the Home ribbon (bullets, numbering, multilevel), which applies `List Paragraph`. Do not use Word's "List Number" or "List Bullet" styles.
- Multilevel numbering follows 1 → a → i.

## Text boxes (sidebars)

- Use `Text Box` ¶. It is a "faux" text box: shading or a border that keeps the reading order.
- Give it a heading in `Text Box Heading 2`–`5`, one level below the section heading it sits under. For example, a box under a Heading 2 section takes Text Box Heading 3.
- Keep the box in line with the text. Never use a floating Word text box.

## Figures

- Use a **one-column, four-row table**, with every row in `Display-Table` ¶:
    1. the image;
    2. the label, "Figure #.";
    3. the caption;
    4. the credits.
- Use `Display-Table-FullWidth` ¶ for a figure that should span the full page width in multicolumn layouts.
- Images must be **at least 300 dpi** and, per *Developing EDIS* (August 2026), at least 1600 pixels (6 in) wide. In Word, check File > Options > Advanced > Image Size and Quality > "Do not compress images in file". If the file gets too large, set the default resolution to 330 dpi.
- Insert images **in line with text**: no wrapping, anchoring, or text boxes.
- Every informative image needs **alternative text** (right-click > View Alt Text). Any text inside the image must be explained in the alt text or in a linked long description. A purely decorative image can be marked decorative.
- Avoid text inside images. Where it is needed, use a sans serif font, large enough that a lowercase "l" displays at least 3/16 in tall.
- Check the color contrast of text and chart shading. Use UF palette colors (see below).
- Inline images and icons may be used without a display table, but most still need alt text and credit. For Adobe Stock images, give the URL or file number so UF/IFAS can license them.
- Older templates had separate styles for figure label, caption, and credit. They are gone; all rows use `Display-Table`.
- For AI-generated images, follow the caption and credit rules in `formatting-rules.md`, Section 6.

## Equations

- Use Word's equation editor (Alt+=).
- An equation set as a figure goes in a **two-row `Display-Table`**: the equation, then "Equation #.". These need no alt text, because the math code is kept.

## Tables

- Use tables only for data in a matrix. Present everything else as lists, or as headings with text.
- Avoid empty cells, and avoid merged cells outside the header rows. If a layout cannot be made accessible, offer an accessible alternative format linked from the EDIS abstract page.
- **Required styles:**
    - `Table-caption` ¶ for the whole caption paragraph above the table;
    - `table-label` (a) for "Table #." at the start of the caption;
    - `Table-Header` for header rows and columns;
    - `Table-Data` ¶ for data cells.
- **As needed:**
    - `Table-preface` ¶ for introductory context, as used in pesticide tables;
    - `table-footnote-reference` (a) for markers such as ¹, a, †, ‡, *;
    - `table-footnote` ¶ for table-width notes;
    - `table-source` ¶ for the table's source or credit.
- Images, icons, and cell shading are allowed in data cells; with shading, empty cells are acceptable.
- **Pesticide tables** use the standard templates approved by the UF/IFAS Extension regional Green Teams:
    - mark restricted-use products with `Emphasis -- restricted use warning`;
    - start each table with the standard IPM statement in `Table-preface`: "This table lists registered pesticides that should be integrated with other pest management methods. Contact your local UF/IFAS county Extension office for additional information (https://ifas.ufl.edu/, UF/IFAS Locations at the bottom of the webpage)."

## Hyperlinks

- In the body, avoid bare URLs. Put the link on descriptive text (Ctrl+K). If a bare URL is unavoidable, add a descriptive ScreenTip.
- **In reference lists, include the bare URL or DOI** when one is available.

## References

- Use the `Reference` ¶ style, which gives a hanging indent. Do not use Bibliography.
- List entries alphabetically. Use CMOS unless another style was chosen.
- Add DOIs whenever they exist; the CrossRef Simple Text Query tool can find them for a whole list.
- Cite an EDIS publication by its journal DOI. In Additional Resources, cite the Ask IFAS version.
- Additional Resources can be formatted as references, or as a bulleted list of titles with links.

## Nonnative plants: the UF/IFAS Assessment

Any UF/IFAS Extension publication that refers to specific nonnative plants must include the recommendations of the UF/IFAS Assessment of Non-native Plants in Florida's Natural Areas. That applies when it discusses their invasiveness, ecology, distribution, management, use, or value. Cite it as follows:

- **General:** University of Florida, Institute of Food and Agricultural Sciences. 2018. "Assessment of Non-native Plants in Florida's Natural Areas" (https://assessment.ifas.ufl.edu, date accessed). Gainesville, FL, 32611-4000, USA.
- **A species page:** the same citation, with the species name in the title and the species page URL.
- **The Assessment's history and process:** Lieurance, Deah, and S. Luke Flory. 2020. "The UF/IFAS Assessment of Nonnative Plants in Florida's Natural Areas: History, Purpose, and Use (SS-AGR-371/AG376, Rev. 06/2020)." EDIS 2020 (3). https://doi.org/10.32473/edis.ag376.2020

## Notes to editors

Use `Comment` ¶ for notes in the manuscript. It shows as an indented gray box and is never imported into the published article. Word review comments also work.

## Styles to avoid

Avoid these Word styles. Each is either imported as plain Normal text or adds needless complexity:

- List Number and List Bullet (use the ribbon lists instead);
- Subtitle;
- Subtle Emphasis and Intense Emphasis;
- Quote and Intense Quote;
- Subtle Reference and Intense Reference;
- Book Title;
- Bibliography (use `Reference`).

## UF color palette (for charts and graphics)

| Color | Hex | Role |
|---|---|---|
| Orange | #FA4616 | Primary |
| Blue | #0021A5 | Primary |
| White | #FFFFFF | Primary |
| Black | #000000 | Neutral |
| Cool Gray 11 | #343741 | Neutral |
| Cool Gray 3 | #C7C9C8 | Neutral |
| Warm Gray 1 | #D8D4D7 | Neutral |
| Bottle Brush | #D32737 | Secondary |
| Alachua | #F2A900 | Secondary |
| Gator | #22884C | Secondary |
| Dark Blue | #002657 | Secondary |
| Perennial | #6A2A60 | Secondary |

Check text and background combinations with a color contrast checker. See https://brandcenter.ufl.edu/colors/ for more.

## Style IDs (for building the .docx in code)

The display names above map to these Word style IDs. Character styles are marked (a); the rest are paragraph styles.

| Display name | Style ID |
|---|---|
| Title | `Title` |
| Heading 2, Heading 3 | `Heading2`, `Heading3` |
| AuthorList | `AuthorList` |
| Abstract | `Abstract` |
| List Paragraph | `ListParagraph` |
| Display-Table | `Display-Table` |
| Display-Table-FullWidth | `Display-Table-FullWidth` |
| Text Box | `TextBox` |
| Text Box Heading 2–5 | `TextBoxHeading2`–`TextBoxHeading5` |
| Reference | `Reference` |
| Comment | `Comment` |
| BlockQuote | `BlockQuote` |
| H2-New Page | `H2-NewPage` |
| Glossary Term | `GlossaryTerm` |
| Glossary Definition | `GlossaryDefinition` |
| Table-caption | `Table-caption` |
| Table-Header | `Table-Header` |
| Table-Data | `Table-Data` |
| Table-preface | `Table-preface` |
| table-footnote | `table-footnote` |
| table-source | `table-source` |
| table-label (a) | `table-label` |
| table-footnote-reference (a) | `table-footnote-reference` |
| Strong (a) | `Strong` |
| Emphasis (a) | `Emphasis` |
| Emphasis -- restricted use warning (a) | `Emphasis--restrictedusewarning` |
| Scientific-Name (a) | `Scientific-Name` |
| Citation (a) | `Citation` |
| target-audience (a) | `target-audience` |
| purpose-statement (a) | `purpose-statement` |
| ContributorName (a) | `ContributorName` |
