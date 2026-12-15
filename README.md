# EDIS Publication Development Skill

A Claude skill for planning, drafting, reviewing, and formatting UF/IFAS Extension (EDIS) publications, such as fact sheets, bulletins, circulars, and management guides. It works through a four-stage workflow, keeps track of evidence and open questions, and builds the final Word manuscript from the EDIS template. That manuscript includes the author information and the AI disclosure items required by the EDIS AI Guidelines.

## What the skill does

| Stage | What you ask for | What you get |
|---|---|---|
| 1. Plan | "Plan an EDIS fact sheet on …" | Purpose, audience, publication type, title options, outline, figure and table plan, evidence inventory, and a list of gaps. It pauses for your approval. |
| 2. Draft | "The outline is approved. Draft it." | A full draft with author information, citations, figure and table captions with credits and alt text, and an unresolved-items list. |
| 3. Review | "Review this draft as a skeptical EDIS reviewer." | A ranked review report and a revised manuscript. |
| 4. Finalize | "Prepare this for EDIS submission." (attach the official EDIS Word template) | A Word file built from your template, with open items as Word comments, plus a submission checklist. |

The skill never invents references, data, author details, or approvals. Anything it cannot confirm is marked `[NEEDS EVIDENCE]`, `[NEEDS VERIFICATION]`, `[AUTHOR INPUT NEEDED]`, or `[EDITORIAL DECISION NEEDED]`.

## Repository contents

```
edis-publication-development/
├── SKILL.md                                # skill instructions (workflow and rules)
└── references/
    ├── formatting-rules.md                 # short checklist: manuscript order, author bios,
    │                                       #   citations, AI disclosure, building the .docx
    ├── edis-template-guide.md              # distilled EDIS Word template + instructions:
    │                                       #   all styles, figures, tables, links, colors, style IDs
    └── EDIS_AI_Guidelines.pdf              # Guidelines for EDIS Authors When Using AI Tools, v2.1 (Aug 2025)
edis-publication-development.skill          # the same folder, zipped for upload
```

## Install

### Claude (claude.ai web, desktop, or mobile)

1. Download `edis-publication-development.skill` from this repository.
2. In Claude, open **Settings → Capabilities → Skills** (the location may differ by app version) and upload the `.skill` file.
3. Turn the skill on.

If your organization manages skills centrally, ask your admin to add it.

### Claude Code

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/AgDataIntel-Lab/IFAS-edis-publication-skill.git
mkdir -p ~/.claude/skills
cp -r IFAS-edis-publication-skill/edis-publication-development ~/.claude/skills/
```

For one project only, use `<project>/.claude/skills/` instead.

### OpenAI Codex (CLI, IDE extension, or app)

Codex uses the same skill format (a folder with a `SKILL.md` file), so the skill works without changes. Install the folder, not the `.skill` file, which is for Claude only:

```bash
git clone https://github.com/AgDataIntel-Lab/IFAS-edis-publication-skill.git
mkdir -p ~/.agents/skills
cp -r IFAS-edis-publication-skill/edis-publication-development ~/.agents/skills/
```

- For a single project, copy the folder into `<project>/.agents/skills/` instead.
- If Codex does not list the skill, try `~/.codex/skills/` (an older location in some Codex docs).
- Restart Codex after installing.
- To use the skill, run `/skills` or type `$edis-publication-development` in your prompt. Codex can also choose it on its own when a request matches the skill's description.

Notes for Codex:

- Word (.docx) files are built on your own computer, so Python or Node needs a Word library such as `python-docx` or `docx`.
- If Codex cannot read `EDIS_AI_Guidelines.pdf`, the key rules are already in `references/formatting-rules.md`.

See the [Codex Agent Skills documentation](https://developers.openai.com/codex/skills) for current install locations.

### Rebuild the `.skill` file after editing

```bash
zip -r edis-publication-development.skill edis-publication-development
```

## How to use it

Start a chat and describe the publication. You can name the skill directly (for example, `/edis-publication-development`) or simply ask for an EDIS publication. Examples:

- "Plan an EDIS fact sheet for county agents on interpreting soil moisture sensor readings. Source files attached."
- "Outline approved. Draft the fact sheet."
- "Review this draft as an EDIS reviewer."
- "Convert the draft into the EDIS template and prepare it for submission."

### Give it this information up front

- **Authors:** for each author, give the full name, position or title, department or county office, and UF/IFAS unit and location. The skill uses these for the author list and the author affiliation (bio) statement, and asks for anything missing.
- **Audience:** who the publication is for.
- **Sources:** research papers, data, earlier EDIS publications, and your own field notes. Say which findings are unpublished.
- **Citation style:** Chicago (the EDIS default) unless you ask for another style, such as APA 7.
- **AI use:** which AI tools helped with writing or images, so the disclosure statement and image credits can be written correctly.
- **The EDIS Word template:** attach the current official template when you want a Word file. The template is not included in this repository; get it from UF/IFAS Communications. Without it, the skill builds a clean .docx with matching style names, which you then move into the template.

## Formatting rules built in

- The manuscript order follows the template: Abstract (above the title), Title, author list, Introduction, Heading 2 sections, Summary, References.
- The skill uses the template's named styles throughout, including `Abstract`, `Title`, `AuthorList`, `Table-caption`, `Table-Header`, `Table-Data`, `Display-Table`, `Text Box`, and `Reference`.
- Each figure goes in a four-row, one-column table (image, label, caption, credit) at 300 dpi or higher, with alt text.
- **Author information:** a complete affiliation statement for every author, never guessed.
- **AI disclosure** (EDIS AI Guidelines v2.1):
  - The "Declaration of Generative AI and AI-Assisted Technologies in the Writing Process" is added when AI helped write the text.
  - Every AI-generated image gets a caption sentence ("This image was created with the assistance of …") and a credit line with the tool, the prompt in quotation marks, and the date.
  - AI tools are not listed as references.

## Keeping the reference files current

The EDIS template, its instructions, and the AI guidelines change over time. When UF/IFAS Communications releases new versions, update `edis-template-guide.md` and `formatting-rules.md`, and replace `EDIS_AI_Guidelines.pdf`. Instructions from your unit's EDIS editor always override these files.

## Limits

This skill supports authors; it does not replace UF/IFAS peer review, departmental or Extension approval, or editorial acceptance. Check every reference, number, and recommendation before submission.

## Credits and licenses

- `EDIS_AI_Guidelines.pdf`: prepared by Diana Hagan and Chris Vivian, UF/IFAS Communications. © UF/IFAS, released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- `edis-template-guide.md` summarizes the *EDIS Template Instructions* by UF/IFAS Communications. The template and instructions files themselves are not redistributed here. Questions about the template: edis-submissions@ifas.ufl.edu.
- Skill instructions: Ziwen Yu, AgDataIntel Lab, University of Florida.
