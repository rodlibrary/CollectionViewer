# Server version (design)

Draft for review, December 2026.

The server version turns the browser prototype (`index.html`) into a service
that archivists use to process born-digital collections and that researchers
sign in to browse. It keeps the prototype's interface, data model and
conversion rules, and adds what a browser page cannot do: permanent storage,
sign-in and roles, restrictions enforced on the server, screens for
processing, and mailboxes too large to load in a browser.

It is built on the same stack as [BlackLight](https://github.com/rodlibrary/BlackLight):
Python ingest, Apache Solr, and Blacklight 9 on Rails. It is a **separate
deployment** with sign-in and its own Solr core, because it holds restricted
material. BlackLight stays public and receives only the reviewed public batch
described in its `docs/calendar-collections.md`.

## At a glance

```mermaid
flowchart LR
  subgraph Accession
    P[Preservica<br/>original .pst, .ics, mbox]
    U[Upload by archivist]
  end
  subgraph Processing["Processing (Python workers)"]
    I[Ingest jobs<br/>parse, expand, extract]
    T[Apache Tika<br/>attachment text]
    X[Presidio + LCSH rules<br/>suggestions]
  end
  subgraph Store
    DB[(PostgreSQL<br/>record of truth)]
    FS[(File storage<br/>S3 or local)]
    S[(Solr core<br/>search index)]
  end
  subgraph Web["Web app (Blacklight 9, Rails)"]
    A[Processing screens<br/>archivists]
    R[Researcher interface<br/>bento, records, people]
    F[Restriction filter<br/>every query and download]
  end
  B[BlackLight<br/>public site]

  P --> I
  U --> I
  I --> T --> DB
  I --> X --> DB
  I --> FS
  DB --> S
  A <--> DB
  S --> F --> R
  FS --> F
  DB -- reviewed public batch --> B
```

Every search, facet count, related-item list and file download passes through
the restriction filter, so a restricted item never reaches a researcher's
browser.

## Components

| Component | Responsibility | Built from |
| --- | --- | --- |
| Ingest jobs | Read Outlook `.pst`/`.ost`, `.ics` and (later) email exports; expand recurrence; deduplicate events across calendars; write records to PostgreSQL and files to storage; produce an ingest report | The prototype's converter rules, rewritten in Python |
| Attachment text | Extract text from attachments for search and subject suggestions | Apache Tika server, as in IQViewer |
| Previews | Convert Word, Excel and PowerPoint to PDF for viewing | LibreOffice, headless |
| Suggestions | LCSH heading suggestions; personal-data flags (emails, phone numbers, ID numbers) | Prototype keyword rules plus an indexing tool such as Annif later; Presidio, as in IQViewer |
| PostgreSQL | Items, people, headings, restrictions, review states, audit log. Solr is rebuilt from it | Data model below |
| File storage | Working copies, attachments, previews. Originals stay in Preservica | S3 (as BlackLight's digital assets) or local disk |
| Solr core | Full text, facets, bento counts per source, related-item queries | BlackLight's configset as a starting point |
| Processing screens | Archivist workflow (below) | New |
| Researcher interface | Bento results, facets, source lists, records, related items, person summaries, dashboard | Prototype design as Blacklight views and components; the bento view is custom |
| Job queue | Long imports and reindexing in the background, with progress | RQ or Celery (Python) |

## Reading the sources

| Source | Library | Notes |
| --- | --- | --- |
| Outlook `.pst`/`.ost` | [libpff](https://github.com/libyal/libpff) (Python bindings `pypff`) | Calendar folders converted to iCalendar first, with the mapping in the CalendarViewer README; mail folders to messages. libpff is labelled experimental by its author; test against donor files before relying on it, and compare with `readpst` (libpst) for any file it rejects |
| `.ics`, Google Takeout | `icalendar` + `recurring-ical-events` | Replaces the prototype's own parser |
| Email from ePADD | ePADD export (format to be confirmed) | Lets restriction decisions made in ePADD carry over (see open questions) |
| Constituent correspondence | IQViewer output | Phase 5 |

Each source reader produces the same item records, so the rest of the system
does not depend on where an item came from.

## Data model (PostgreSQL)

| Table | Key fields |
| --- | --- |
| `collection` | id, title, creator, accession number, ArchivesSpace ref, Preservica ref, status (loading, processing, approved), default restriction policy |
| `source_file` | id, collection, file name, sha256, kind (pst, ics, mbox), calendar or folder names, ingest run |
| `item` | id, collection, source (calendar, email, file, iq), title, start, end, all-day, time zone, body text, source record (raw VEVENT or message headers), series id, is_override, status |
| `person` | id, collection, display name, emails[], authority URI (empty in version 1), review state |
| `participation` | item, person, role (organizer, attendee, sender, recipient, cc, mentioned), response |
| `file` | id, collection, name, media type, size, sha256, storage key, preview key, extracted-text key, capture (embedded, attachment, Takeout, not captured) |
| `item_file` | item, file |
| `subject` | item, LCSH heading, URI, source (rule, model, archivist), review state |
| `restriction` | target (collection, item, field, file, person), reason, until date, set by |
| `public_selection` | item, approved by, approved at (events cleared for BlackLight) |
| `audit` | who, what, when, before, after |
| `ingest_run` | id, collection, started, finished, counts, warnings, tool versions |

Item ids are stable across reindexing: collection id + source + the source's
own id (UID and occurrence start for events, message id for email, sha256 for files).

## Solr fields

Following BlackLight's suffix conventions (`docs/solr-fields.md` there), so
shared code and knowledge carry over.

| Field | Meaning |
| --- | --- |
| `id`, `collection_id_ssi`, `source_ssi`, `source_ssim` | identity; source machine name and label |
| `item_type_ssi` | event, message, file, iq |
| `title_tesim`, `title_ssort`, `body_tesim`, `full_text_teim` | text; attachment text not stored |
| `date_sort_dtsi`, `year_isim`, `month_isim` | date facet and histogram |
| `event_start_dtsi`, `event_end_dtsi`, `all_day_bsi`, `series_id_ssi`, `entry_type_ssim`, `location_ssim` | calendar |
| `sender_ssim`, `recipient_ssim`, `folder_ssim`, `has_attachments_bsi`, `thread_id_ssi` | email |
| `file_type_ssim`, `capture_ssim`, `parent_ids_ssim` | files |
| `people_ssim`, `person_ids_ssim` | people facet and person pages |
| `subject_ssim` | approved LCSH headings only |
| `access_level_ssi` | `open`, `reading_room`, `staff`; every query filters on it |
| `restricted_fields_ssm` | fields removed for researchers |
| `related_ids_ssim` | related items computed at ingest |

Restricted fields are left out of the researcher-facing document altogether,
not hidden in the page. Staff searches use a second request handler that can
see everything.

## Access

| Role | Signs in with | Sees |
| --- | --- | --- |
| Archivist | UNI single sign-on | Everything; processing screens; restriction and export controls |
| Reading-room researcher | UNI single sign-on or a reading-room account, from reading-room network addresses | `open` and `reading_room` items; restricted ones as date-only "Restricted entry" |
| Remote researcher (optional) | UNI single sign-on, approved per collection | `open` items only |
| Public | | Nothing here; uses BlackLight |

Rules:

- Restrictions are applied in Solr filters and again when files are served.
- Facet counts and related-item lists are computed after filtering, so a count of 1 never points to a hidden item.
- Every view of a restricted item by staff, and every change to a restriction, is written to the audit log.
- Attendee and correspondent email addresses are hidden from researchers unless a collection's policy allows them.

## Archivist workflow

1. **Load.** Choose a collection; upload files or pick them from Preservica. Ingest runs in the background.
2. **Check.** The ingest report: items per calendar and folder, series expanded, changed occurrences, files captured or missing, parse warnings. Event counts are compared with the counts the donor's Outlook or Google account showed.
3. **People.** Merge one person's names and addresses (exact email matches merged automatically, others suggested).
4. **Subjects.** Approve or reject suggested LCSH headings in bulk, with sample items for each.
5. **Restrictions.** Default from the source (private and confidential masked); personal-data flags listed for review; set restrictions by item, field, file or person.
6. **Public selection.** Choose events to open, if any.
7. **Approve.** The collection opens to its researcher roles; the public batch for BlackLight is written.

## Reused and new

| From the prototype | New in the server version |
| --- | --- |
| Interface design, bento layout, facets, record and person pages, dashboard charts | Sign-in, roles, reading-room limits, audit log |
| Data model and item types | PostgreSQL storage and stable ids |
| Outlook conversion rules (time zones, recurrence, exceptions, sensitivity) | Python implementation over libpff; background jobs for large files |
| Related-item rules (shared people within 7 days, matching subjects, attachments) | Precomputed `related_ids`, filtered by access |
| Masking by sensitivity | Server-side restrictions at four levels |
| Sample collection | Test fixtures, plus donor files for acceptance testing |

## Deployment

Docker Compose, like BlackLight: `web` (Rails), `worker` (Python jobs), `solr`,
`postgres`, `tika`, `libreoffice`. Nightly database backups and a reindex
command that rebuilds Solr from PostgreSQL. Collections are processed one at a
time; reprocessing one leaves the others untouched.

## Phases

| Phase | Scope | Done when |
| --- | --- | --- |
| 1. Ingest and storage | Source readers, PostgreSQL, file storage, Solr core, ingest report, reindex | Event and message counts match the donor accounts for two real collections |
| 2. Processing and restrictions | Processing screens, people merges, subject review, restrictions, audit | An archivist processes one collection end to end, and no restricted item appears in researcher search, counts or downloads |
| 3. Researcher interface | Sign-in, bento, source lists, records, related items, person pages, dashboard | Usability tests with three researchers; WCAG 2.1 AA audit, as for BlackLight |
| 4. BlackLight export | Public batch and hand-off links (BlackLight pull request #39) | A processed calendar appears in BlackLight with a working "Browse this calendar" link |
| 5. More sources | Constituent correspondence (IQViewer), ePADD email, other files | Chosen after phase 3 |

## Open decisions

- [ ] Who uses it: staff only, reading-room researchers, or approved remote researchers?
- [ ] Hosting: campus servers, or AWS alongside BlackLight's S3 and IIIF pieces?
- [ ] Sign-in: UNI single sign-on, and who approves the connection?
- [ ] Staffing: a second Rails app, or a lighter Python-only web app if Rails capacity is short?
- [ ] Email: read mailboxes directly, or take ePADD's processed output so restrictions are decided once?
- [ ] Retention: how long working copies and previews are kept once a collection is approved.
