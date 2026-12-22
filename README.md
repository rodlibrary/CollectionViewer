# CollectionViewer
Prototype digital collections viewer incorporating multiple format viewing options

CollectionViewer is one discovery interface over an individual's born-digital archive: calendar entries, email, files and constituent correspondence, searched together. It uses Blacklight conventions and Rod Library branding, and grew out of [CalendarViewer](https://github.com/rodlibrary/CalendarViewer).

This repository holds the browser-only prototype: one self-contained `index.html`.

## Use it

Open `index.html` in a browser, or serve the repository with GitHub Pages. It opens with a fictional sample collection. Use **Open .pst or .ics** in the header, or drag files onto the page, to load a real one. Files are read in the browser and never uploaded.

Accepted input:

- Outlook data files (`.pst`, or `.ost` offline caches): calendar folders and mail folders
- iCalendar files (`.ics`), for example a Google Calendar export

## What it shows

**Bento results.** Every search returns one box per source, each with its count, best matches and a "See all" link:

| Source | From | Source-specific facets |
| --- | --- | --- |
| Calendar | Outlook calendar folders, `.ics` files | Entry type, Location |
| Email | Outlook mail folders, including meeting requests and responses | Sender, Folder, Attachments |
| Files | Attachments on meetings and email | File type, Capture |
| Constituent correspondence | Planned: IQ records processed in [IQViewer](https://github.com/rodlibrary/IQViewer) | |

**Shared facets.** Date (histogram, range slider and month inputs), Source, People and Subject (LCSH) filter every box at once.

**Source lists.** "See all" opens a numbered Blacklight-style list for one source, with sort, paging and that source's facets.

**Person summary.** Limiting People to one name shows a card with the person's email address, first and last appearance, and monthly activity for each source on one scale.

**Record pages.** Each record shows its fields and a **Related items** panel:

- for a meeting: email among the same people within 7 days, email with a matching subject, attached files, and other meetings with the same people
- for an email: the meeting it is about, the rest of its thread, and its attachments
- for a file: where it was attached, and other files attached there

**Restrictions.** Items marked private or confidential in their source are masked by default: researchers see only the date. Masked items never appear among related items.

## Outlook files

Outlook files are read with [pst-extractor](https://github.com/HiraokaHyperTools/pst-extractor), bundled into `index.html`, using the same converter as CalendarViewer:

- **Calendar folders** become iCalendar, then events: Windows time zones, all-day items, repeating meetings with deleted and changed occurrences, attendees and tracked responses, sensitivity, cancellations and file attachments. See the CalendarViewer README for the full mapping.
- **Mail folders** become email records: subject, sender, recipients (To and Cc), sent date, plain-text body (HTML-only messages converted to text), folder, sensitivity and attachment names and sizes.
- **Attachments** from both become file records, matched to their meeting or message.

## Sample data

The built-in collection is invented: a hydrologist's calendar for 2018–2021, with email and files generated from it to show how the sources connect. The Constituent correspondence box is empty on purpose, to show a collection without that source.

## Known limitations

- Email bodies are cut at 20,000 characters; email attachments are listed but cannot be opened.
- Every calendar item and message is held in the browser's memory, so a multi-gigabyte mailbox will be slow and may not load.
- Messages are not grouped into conversations.
- Changed occurrences of an Outlook series keep their new time, subject and location only.
- The PST library is an alpha release; password-protected and highly encrypted files are untested.
- Outlook support has been tested only on the sample `.ost` and `.pst` files in the pst-extractor repository.
- LCSH subjects come from a small keyword rule set; they are suggestions for archivist review.
- Masking happens in the browser. A public deployment must leave restricted items out entirely.

## Server version

The plan for a server version (sign-in, server-side restrictions, processing screens, large mailboxes, on the same stack as BlackLight) is in [docs/server-design.md](docs/server-design.md).

## Relationship to BlackLight

In the plan proposed for [BlackLight](https://github.com/rodlibrary/BlackLight) (`docs/calendar-collections.md`, pull request #39), BlackLight indexes each processed collection as a public collection record and hands visitors off to CollectionViewer to browse it, the way email archives hand off to ePADD Discovery. CollectionViewer stays the item-level tool, where restrictions are reviewed, and is planned to export the reviewed public batch that BlackLight ingests.

## Design

Rod Library and UNI branding over Bootstrap: Panther Purple and Goldenrod, with Campaniling and Dome from the secondary palette. Headings use Bookmania and text Proxima Nova when the library's Adobe Fonts kit is loaded, otherwise Georgia and Arial. Source colors in the bento boxes and charts are brand hues checked for color-vision-deficiency separation, with a dark-mode set.

## Dependencies

Loaded from cdnjs: Bootstrap 5.3.3 (CSS).

Bundled into `index.html`: [@hiraokahypertools/pst-extractor](https://www.npmjs.com/package/@hiraokahypertools/pst-extractor) 0.5.0-alpha.2 (MIT), with [long](https://www.npmjs.com/package/long) (Apache-2.0) and [pako](https://www.npmjs.com/package/pako) (MIT and Zlib), built with esbuild as a browser bundle.
