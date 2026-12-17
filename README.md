<p align="center">
  <img src="screenshots/app-icon.png" width="128" alt="Manuscript Editor icon">
</p>

<h1 align="center">Manuscript Editor</h1>

<p align="center">
  <b>Manuscript development and management made simpler.</b><br>
  A native, account-free macOS app for scientific writing.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/macOS-26%2B-blue">
  <img alt="Built with" src="https://img.shields.io/badge/Swift-SwiftUI%20%2B%20AppKit-orange">
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="License" src="https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey">
</p>

---

The process of building scientific manuscripts journals is already a heavy 
process. When considering submitting to multiple journals, or simply form-
fitting the content of your research into a single journal, the lift can be 
excessive. Each journal carries its own constraints on word counts, sections, 
citation styles, spacing, more. Being able to build a manuscript that best 
captures your research and separately adapt it to fit the right journals 
should not be such a lift. Manuscript Editor keeps **one source manuscript** 
and derives journal-specific **cuts** from it. Each cut is simply an adaptation 
of the original, molding parts necessary to 

## Inspiration

I built this following my re-introduction back to academic research, where I 
experienced a series of desk rejections on a single manuscript. It eventually 
got accepted, but it cost a significant effort of administrative work without 
changing the content or purpose of the research. Coming from the tech industry, 
I wanted firstly make this an app for me and my future work, but found it 
can apply to others. It's privacy-first (so, no account required), works locally 
and remotely (with GitHub), uses your choice of AI model (local, ChatGPT, Claude,
Ollama, more). This project should be considered a seed with, and with more 
interest, I plan to expand compatibility to more users -- other OSs along with 
global web access and services.

## One manuscript, many journals

You write the paper once, as the Source, and add a journal for each place you
want to submit it. Each journal gets its own copy of the paper (a cut) that you
can edit without affecting the Source or the other journals. When the Source
changes, you choose which journals to update and when. Every journal, including
the Source, has its own saved versions, so you can go back to an earlier one.

Each journal is initialized from a **template**, which holds that journal's
instructions, required sections, submission checks, and export settings. You can
edit a template and reuse it for other manuscripts.

![Overview with journals and lineage](screenshots/overview-lineage.png)

## Compare everything side by side

Open the Source and any of your journals as tabs and view them next to each
other. You can compare the same section, checklist, or bibliography across
journals, and edit any of them right there.

You can view and edit the manuscript any format you want, but the export 
will apply what's needed for the journal (structure, font, spacing, etc.).

![Two journal cuts of the same section side by side](screenshots/editors-compare.png)

## Live submission checks

Each journal has a checklist of its requirements, such as word limits, figure
and table limits, required sections, formatting, references, and figure
resolution. It updates as you write, so you can see what passes and what still
needs work.

![PLOS ONE and Science checklists compared](screenshots/checks-compare.png)

## Data lives once

Raw data (CSV → SQLite, images) is imported once into a central Data library
and *referenced* by figures and tables through SQL. Visualizations, like a 
table, are populated by a query without mutating the original data, and can 
be reused as many times as needed.

![A data-linked table with its SQL query](screenshots/table-data.png)

Figures work in the same way: pick a chart type and palette, and the figure 
re-draws live as the SQL changes. Again, the source data remains immutable 
and can be used across multiple figures and journals.

![A chart figure driven by SQL](screenshots/figure-chart.png)

## Citations that stay live

Type `/` to cite: references, figures, tables, section tokens, and your local
Zotero library, inserted as live tokens that renumber themselves as the
manuscript changes. The bibliography tracks where each entry is cited and can
render in APA, AMA, Vancouver, MLA, Chicago, or Harvard — per journal.

![Inline citation tokens and the quick-insert menu](screenshots/editor-citations.png)

![The bibliography with cited-in tracking](screenshots/bibliography.png)

## AI assist that shows its work

Bring your own model: **Claude Code** or **Codex** on the subscription you
already have, or **Ollama** for a local model that never leaves the machine.
No API keys, nothing stored. Each manuscript chooses which model it writes
with and — row by row — what that model may read.

![Choosing a model and its context in Overview → Settings](screenshots/ai-assist-enable.png)

With Assist on, a fast-forward **adapts** each section toward the target
journal: its instructions, its boilerplate, and its checks with their current
numbers. Citations travel with the claims they support (the model sees the
reference list and cites by key), manuscript fields stay as tokens, and a
reply that invents a reference or drops a field is refused — that section
keeps its previous text and the log says why. Every request is recorded in
**Log → AI Requests** with the prompt, the raw output, and a per-section
account of what changed, and the adapted content is stamped as a new version
you can roll back.

![An assisted fast-forward in the Log, with its per-section changes](screenshots/ai-assist-ff.png)

Setting it up takes a minute — see [QUICKSTART.md](QUICKSTART.md#8-ai-assist-optional).

## Export the whole package

Each journal has its own export outline — documents, sections with per-page
margins/columns/line numbers, per-component typography and captions — and
produces a complete submission package: PDF, DOCX, RTF, or LaTeX plus figure
files. The preview renders through the real export pipeline, so what you see
is what submits.

![The export preview rendered through the real pipeline](screenshots/export-preview.png)

## Trying it out

New tester? **[QUICKSTART.md](QUICKSTART.md)** walks through everything in
about 15 minutes: install, GitHub token + identity setup, opening the shared
test manuscript, editing and syncing, journal cuts and comparison,
exporting, and turning on AI assist.

Compiled builds are published on the
[Releases](../../releases) page as drag-to-install `.dmg` images
(macOS 26 Tahoe or later). See [RELEASING.md](RELEASING.md) for how they are
produced. Release downloads are provided for personal evaluation only (see
License).

## Documentation

The complete product and engineering documentation lives in
[`MasterContext/`](MasterContext/) — start at its
[README](MasterContext/README.md). It covers the product vision, domain
model, architecture, feature acceptance criteria, design system, and
engineering standards.

## Building (copyright holder / authorized contributors only)

```
cd ManuscriptEditor
xcodebuild -scheme ManuscriptEditor -destination 'platform=macOS' build
```

No third-party dependencies; the project builds with Xcode alone.

## License

**All rights reserved.** This repository is source-visible for viewing only —
no reuse, copying, modification, redistribution, or incorporation into other
work (including ML training) is permitted. See [LICENSE](LICENSE).
