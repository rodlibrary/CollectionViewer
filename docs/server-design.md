# Server version (design)

Draft for review, December 2026. Decisions recorded 22 December 2026; ePADD, Preservica and sign-in details added the same day.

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

## Decisions

| Question | Decision | Effect on the design |
| --- | --- | --- |
| Users | Staff, reading-room researchers and remote researchers | All three roles in [Access](#access) are built; remote access is approved per collection |
| Hosting | Campus server first, then AWS alongside BlackLight's S3 and IIIF | Everything runs in containers with no campus-only dependencies (see [Deployment](#deployment)) |
| Sign-in | UNI single sign-on, through the library's Security Request System | Identity and permissions come from the Security Request System; CollectionViewer keeps no user lists or passwords (see [Access](#access)) |
| Stack | Whatever is best long term and for performance | Blacklight 9 on Rails for the web app, Python for processing (see [Stack](#stack)) |
| Email | ePADD's Delivery Module package | Restrictions on email are decided once, in ePADD (see [Reading the sources](#reading-the-sources)) |
| Access copies | Preservica creates them for the collections' file formats | CollectionViewer previews only what Preservica cannot render |
| Retention | Long term | Preservica holds every file; CollectionViewer keeps its database and index, and only a cache of access copies (see [Files and Preservica](#files-and-preservica)) |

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
    FS[(Cache of Preservica<br/>access copies)]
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
  P -- access copies --> FS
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
| Files | Preservica holds originals and access copies; CollectionViewer keeps a cache that can be emptied and refilled | Preservica Entity API (see [Files and Preservica](#files-and-preservica)) |
| Solr core | Full text, facets, bento counts per source, related-item queries | BlackLight's configset as a starting point |
| Processing screens | Archivist workflow (below) | New |
| Researcher interface | Bento results, facets, source lists, records, related items, person summaries, dashboard | Prototype design as Blacklight views and components; the bento view is custom |
| Job queue | Long imports and reindexing in the background, with progress | RQ or Celery (Python) |

## Reading the sources

| Source | Library | Notes |
| --- | --- | --- |
| Outlook `.pst`/`.ost` | [libpff](https://github.com/libyal/libpff) (Python bindings `pypff`) | Calendar folders converted to iCalendar first, with the mapping in the CalendarViewer README; mail folders to messages. libpff is labelled experimental by its author; test against donor files before relying on it, and compare with `readpst` (libpst) for any file it rejects |
| `.ics`, Google Takeout | `icalendar` + `recurring-ical-events` | Replaces the prototype's own parser |
| Email | ePADD Processing Module exports | Restrictions are decided once, in ePADD. See below |
| Constituent correspondence | IQViewer output | Phase 5 |

Each source reader produces the same item records, so the rest of the system
does not depend on where an item came from.

**Email from ePADD.** Email is processed in ePADD as it is now, and
CollectionViewer imports the **Delivery Module package** that the Processing
Module exports. Messages with a restriction label are left out of that export,
so restricted email never reaches CollectionViewer.

The package is ePADD's own working format, not an interchange format: a folder
of message blobs, attachments, search indexes and session files, which ePADD's
documentation warns may change between releases and which stops working if
its files are renamed or normalized. So CollectionViewer does not parse it
directly. Instead:

1. A small **ePADD reader** command is added to UNI's ePADD fork,
   [rodlibrary/ePADD](https://github.com/rodlibrary/ePADD), which is based on
   the ePADD 11.1.6 release and builds with Java 11, Maven and Ant. It opens the
   package the way the Delivery Module does and writes JSON lines: messages,
   attachments, labels, correspondents (the address book) and entities.
2. Living in the fork, it is built and released with the same ePADD code that
   made the package, so the two cannot drift apart; when UNI updates the fork
   from upstream ePADD, the reader's tests run with it.
3. The original package is preserved in Preservica unchanged; the JSON is a
   derivative that can be regenerated.

A first version is in [rodlibrary/ePADD pull request #1](https://github.com/rodlibrary/ePADD/pull/1) (`edu.stanford.epadd.collectionviewer.DeliveryExport`, documented in `docs/collectionviewer-export.md` there); it still needs a build and a test against a real package. It uses these parts of the fork:

| Need | Already in the fork |
| --- | --- |
| Open a package without the web interface | `ArchiveReaderWriter.readArchiveIfPresent(dir, mode)` loads the archive from its session file; `edu.stanford.epadd.StandaloneIngestion` is an existing headless command to model the reader on |
| Messages and bodies | `Archive.getAllDocs()` (each an `EmailDocument`) and `Archive.getContents(doc, originalContentOnly)` |
| Attachments | `Archive.getBlobStore()` and `getContentsOfAttachment(name)` |
| Correspondents | `Archive.getAddressBook()` |
| Labels | `Archive.getLabelManager()`; label definitions are already kept as `label-info.json` with a document-to-label CSV |

The session file is a serialized Java object and the message text sits in
Lucene indexes, which is why the reader has to use ePADD's own classes rather
than read the files directly.

| From the package | Becomes |
| --- | --- |
| Messages | Email items, with folder, sender, recipients, date, body and labels |
| Attachments | File records linked to their message, with the access copy fetched from Preservica |
| Correspondents (address book) | People, with ePADD's merged names and addresses, so calendar attendees match the same people |
| Entities | Suggested subjects and mentioned people |
| Labels other than restriction labels | Facet values, and possibly access levels (see open questions) |

Building and testing the reader is the first task of phase 1, since the rest
of the email import depends on it. If it proves impractical, the fallback is
the Processing Module's MBOX and correspondent exports from the same
processing session, which carry the same restriction decisions.

Outlook files in a collection are still read directly for their **calendar**
folders, since ePADD handles email messages, not calendar items; their mail
folders are skipped so email has one source.

## Files and Preservica

Preservica keeps every file for the long term; CollectionViewer does not keep
its own permanent copies.

- The original `.pst`, `.ics` and ePADD exports are ingested into Preservica
  as part of the accession, before processing.
- Attachments and documents are stored in Preservica as assets with an
  **Access** representation (PDF, image or audio-visual access copy) beside
  the preservation master. Preservica already creates access copies for the
  file formats in these collections.
- CollectionViewer retrieves access copies through the Preservica Entity
  API: an asset's representations, then its content objects, generations and
  bitstreams, then the bitstream content. The `pyPreservica` library wraps
  these calls. BlackLight already signs in to the same APIs.
- Retrieved copies go into a cache (local disk on campus, S3 on AWS) and are
  served only through CollectionViewer after the permission check. The cache
  can be emptied at any time and refilled from Preservica.
- The Content API's download returns files only from storage that is near-line
  or faster, so access copies should be kept on such storage.
- Where Preservica has no access copy for a format, CollectionViewer makes a
  preview (LibreOffice to PDF) into its cache. Adding those previews back to
  Preservica as Access representations is possible but writes to the
  repository, so it is an option for the archivists to approve, not a default.

Preservica accounts:

| Account | Sees | Used by |
| --- | --- | --- |
| BlackLight's (exists) | Public security tags only | BlackLight ingest |
| CollectionViewer reader (new, requested through the Security Request System) | The security tags of collections being processed or opened to researchers | CollectionViewer workers and file cache |

CollectionViewer keeps for the long term only what Preservica does not: the
database (people merges, approved headings, restrictions, review history,
audit log) and the Solr index, which can be rebuilt from the database.

## Data model (PostgreSQL)

| Table | Key fields |
| --- | --- |
| `collection` | id, title, creator, accession number, ArchivesSpace ref, Preservica ref, status (loading, processing, approved), default restriction policy |
| `source_file` | id, collection, file name, sha256, kind (pst, ics, mbox), calendar or folder names, ingest run |
| `item` | id, collection, source (calendar, email, file, iq), title, start, end, all-day, time zone, body text, source record (raw VEVENT or message headers), series id, is_override, status |
| `person` | id, collection, display name, emails[], authority URI (empty in version 1), review state |
| `participation` | item, person, role (organizer, attendee, sender, recipient, cc, mentioned), response |
| `file` | id, collection, name, media type, size, sha256, Preservica asset ref, representation, content object, generation, bitstream, cache key, extracted-text key, capture (embedded, attachment, Takeout, ePADD, not captured) |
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

## Stack

**Blacklight 9 on Rails for the web app, Python for processing.**

- **Long term:** one web framework shared with BlackLight, so the same staff,
  components (breadcrumbs, media preview, map) and Solr knowledge serve both
  sites. Blacklight is maintained by a large library community; a custom
  Python web app would be maintained by UNI alone.
- **Performance:** search speed comes from Solr, not the web framework; both
  sites use the same Solr version and tuning. The heavy work (reading
  mailboxes, extracting text, building previews) runs in Python workers off
  the web request path, using the same libraries as BlackLight and IQViewer.
- **Sign-in:** Rails connects to single sign-on through OmniAuth, which
  supports both SAML and OpenID Connect, whichever the Security Request System
  uses.
- **Custom parts:** the bento results page, processing screens and person
  pages are Rails components over Solr queries; Blacklight has no bento view
  of its own.

## Access

Sign-in and permissions come from the library's **Security Request System**,
which already creates user permissions and handles single sign-on alongside
Preservica. CollectionViewer asks it who a user is and what they may see, and
keeps no user lists, roles or passwords of its own.

| Role | Granted in the Security Request System as | Sees |
| --- | --- | --- |
| Archivist | Staff permission for CollectionViewer | Everything; processing screens; restriction and export controls |
| Reading-room researcher | Reading-room permission, used from reading-room network addresses | `open` and `reading_room` items; restricted ones as date-only "Restricted entry" |
| Remote researcher | Per-collection approval | `open` items in the approved collections only |
| Public | | Nothing here; uses BlackLight |

**Connection: the sign-in carries the permissions.** When a user signs in
through the Security Request System, the sign-in response itself tells
CollectionViewer their roles and approved collections (as SAML attributes or
OpenID Connect claims, whichever the system uses). CollectionViewer reads
them at every sign-in and keeps them only for the session, so:

- there is no separate permissions lookup, sync job or copy of user data;
- a role or approval granted or removed in the Security Request System takes
  effect at the user's next sign-in, and sessions are kept short (a few hours)
  so a removed approval does not linger;
- the audit log records the identity and roles exactly as the sign-in gave them.

What has to be agreed with the Security Request System's maintainers:

| Item | Proposed |
| --- | --- |
| User identifier | The stable campus ID, not the email address |
| Roles | `collectionviewer-staff`, `collectionviewer-readingroom`, `collectionviewer-remote` |
| Approved collections | A list of collection identifiers for remote researchers (the ArchivesSpace resource identifiers, so both systems use the same names) |
| Approval end date | Included where the system records one, so access stops on that date even mid-session |

Rules:

- Restrictions are applied in Solr filters and again when files are served.
- Facet counts and related-item lists are computed after filtering, so a count of 1 never points to a hidden item.
- Every view of a restricted item by staff, and every change to a restriction, is written to the audit log, with the user identity from the Security Request System.
- Attendee and correspondent email addresses are hidden from researchers unless a collection's policy allows them.
- When a remote researcher's approval ends in the Security Request System, their access ends at their next sign-in, or on its end date if the sign-in carries one.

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

The same containers run in both places: `web` (Rails), `worker` (Python jobs),
`solr`, `postgres`, `tika`, `libreoffice`. A reindex command rebuilds Solr from
PostgreSQL. Collections are processed one at a time; reprocessing one leaves
the others untouched.

| | Campus server (first) | AWS (later, alongside BlackLight) |
| --- | --- | --- |
| Containers | Docker Compose, like BlackLight | Amazon ECS, or Docker Compose on EC2 to begin with |
| Database | PostgreSQL container, nightly backups | Amazon RDS for PostgreSQL |
| Search | Solr container | Solr on EC2, sharing the version and configset approach with BlackLight |
| File cache | Local disk | S3 bucket next to BlackLight's access copies, private |
| Sign-in | Security Request System single sign-on | Same; only the service address registered with it changes |
| Preservica | Entity API over the internet | Same |
| Reading-room limit | Campus reading-room network addresses | Same addresses, checked in the app |

To make the move simple, nothing depends on the campus server itself:
settings come from environment variables, the file cache is replaceable, and
the database moves with a dump and restore. The move is a phase of its own.

## Phases

| Phase | Scope | Done when |
| --- | --- | --- |
| 1. Ingest and storage | ePADD reader (first), calendar readers, PostgreSQL, Preservica retrieval and file cache, Solr core, ingest report, reindex | Event counts match the donor accounts and message counts match ePADD for two real collections |
| 2. Processing and restrictions | Processing screens, people merges, subject review, restrictions, audit | An archivist processes one collection end to end, and no restricted item appears in researcher search, counts or downloads |
| 3. Researcher interface | Security Request System sign-in and permissions, reading-room and remote roles, bento, source lists, records, related items, person pages, dashboard | Usability tests with three researchers, including a remote one; WCAG 2.1 AA audit, as for BlackLight |
| 4. BlackLight export | Public batch and hand-off links (BlackLight pull request #39) | A processed calendar appears in BlackLight with a working "Browse this calendar" link |
| 5. Move to AWS | Containers, database, Solr and file cache moved beside BlackLight | Same tests as phases 1 to 3 pass on AWS; campus server retired |
| 6. More sources | Constituent correspondence (IQViewer), other files | Chosen after phase 3 |

## Open questions

- [ ] How often is the fork (based on ePADD 11.1.6) updated from upstream ePADD? The reader's tests should run at each update.
- [ ] Should the reader go on its own branch of the fork, or into the fork's main line so it ships with every ePADD build UNI makes?
- [ ] Can ePADD labels carry reading-room and remote access levels, or are those set in CollectionViewer for email too?
- [ ] Does the Security Request System sign in with SAML or OpenID Connect, and can it send the attribute names, roles and collection identifiers proposed under [Access](#access)?
- [ ] Can the Security Request System record per-collection approvals for remote researchers, and who grants them?
- [ ] Who requests the CollectionViewer reader account in Preservica through the Security Request System, and which security tags it may see?
- [ ] Is the storage holding Preservica's access copies near-line or faster, as the Content API download requires?
- [ ] Should previews CollectionViewer makes be added back to Preservica as Access representations?
