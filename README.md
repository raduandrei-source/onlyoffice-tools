# ONLYOFFICE tools

Plugins for ONLYOFFICE Desktop Editors (8.2 or newer, tested on 10), made while writing a thesis and
teaching courses: long documents, figures, styles, comments, a glossary, and presentations.

**[Download (latest release)](https://github.com/raduandrei-source/onlyoffice-tools/releases/latest)**

## Install

**All at once (Windows):** download `onlyoffice-tools-<date>.zip`, extract it, close ONLYOFFICE and
double-click `Install.cmd`. The plugins go to
`%LOCALAPPDATA%\ONLYOFFICE\DesktopEditors\data\sdkjs-plugins` (current user, no admin rights). An older
version is replaced, a newer one is kept. Only some: `.\Install.ps1 -Only "Where Was I","Book View"`.

**One at a time (any system):** download the `.plugin` file, then in ONLYOFFICE
**Plugins → Plugin Manager → Install plugin manually** (older versions: **Plugins → Settings → Add plugin**).
Documents that were already open keep the old version until they are opened again.

Background plugins start by themselves with every document; switch them on or off in
**Plugins → Background plugins**.

## The tools

### Documents

| Plugin | What it does |
|---|---|
| **Where Was I** | Remembers where you last edited each file and offers to take you back there. Alt+← / Alt+→ go back and forward after a jump (a link, the table of contents, a search). Background. [Own page](https://github.com/raduandrei-source/where-was-i) |
| **Book View** | View → Book view: two pages side by side like an open book, page 1 alone on the right, then 2\|3, 4\|5… Only the view changes. |
| **MORE STYLES** | A sidebar for paragraph styles: edit (font, indents, spacing, keep with next), update a style from the paragraph at the cursor (ruler indents included), list and delete, find the text in a paragraph or character style and convert it, chapter numbers set by the Heading styles. The panel follows style changes made in the editor. |
| **ImageStyle** | A dropped image becomes a figure with a numbered caption (SEQ field) at a set width; list of figures; Enhance and upscaling of pictures; resolution check; an image folder for editing pictures elsewhere. |
| **LinkFormat** | Formats every hyperlink at once: bold, italic, underline, colour, highlight, font, size; one-click looks. |
| **Comment Filter** | Filters comments by words, status and author; list with jump; resolves all comments of one author; deletes the filtered ones, after asking. One Ctrl+Z. |
| **Keep Superscript** | Footnote and endnote marks stay superscript when a paragraph style is applied twice. Background. |
| **Glossary Sync** | Reads the glossary from a Google Sheet (CSV or Apps Script), sorts it in Romanian order, rewrites the glossary section and links the terms in the text. |
| **Paragraph Numbers** | Shows python-docx paragraph numbers in red in the left margin, fixed when paragraphs are deleted; Hide leaves nothing behind. |
| **NONcacofon** | Underlines Romanian *cacofonii* with a wavy magenta line (*ca / că* before *ca-, că-, câ-*: ca când, că cartea, the "ca-ca" sound linguists agree on; the disputed ones can be switched on), departures from the norm with a wavy blue line (typography: *a - b* → *a – b*, straight quotes → „…”, *ş ţ* → *ș ț*, spaces; *decât* without a negation; *ca și profesor*; pleonasms; *încă odată*; *doi membrii*, *membri echipei*) and style hints with orange dots (*nici un*; clichés and repetitions, off by default). Right-click replaces a mark in one click or accepts it. A counter next to Word count: cacofonii, abateri, sugestii, greșeli, each jumping to the next one. Drawn on screen only. Background. |

### Presentations

| Plugin | What it does |
|---|---|
| **Slide Clock** | A floating clock over the slideshow; turns red and beeps at the chosen minute (47 by default). Background. |
| **Notes Columns** | Lays out the speaker notes in two columns that fit Presenter View, with the text size per slide. |

### Start screen (Windows)

**Start Page 2 Columns** (`start-page-2-columns.zip`): Recover on the left, Recent on the right, compact
rows. Not a plugin: `Apply.cmd` patches the start page of the installed ONLYOFFICE (asks for admin
rights), `Undo.cmd` puts it back exactly. Run `Apply.cmd` again after an ONLYOFFICE update.

### With Claude

**MCP Bridge** (`mcp-bridge-<version>.plugin` + `mcp-bridge-server.zip`): lets Claude read the document you
are working on, live, through a local MCP server (Node.js, 127.0.0.1 only). Not in the all-at-once
package. Register the server with
`claude mcp add --scope user onlyoffice -- node "<folder>\server\onlyoffice-mcp.mjs"`.

## Uninstall

From the Plugin Manager, or delete the plugin's `{GUID}` folder from
`%LOCALAPPDATA%\ONLYOFFICE\DesktopEditors\data\sdkjs-plugins`.

Authors: Radu Andrei & Claude.
