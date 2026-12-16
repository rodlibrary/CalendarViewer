# CalendarViewer

Calendar viewer for .ics calendars and Outlook .pst files.

CalendarViewer is a discovery interface for archival researchers exploring an individual's calendar, exported from Google Calendar as iCalendar (.ics) or kept in an Outlook data file (.pst or .ost). It does for calendars what [ePADD](https://www.epaddproject.org/home) does for email and [IQViewer](https://github.com/rodlibrary/IQViewer) does for Intranet Quorum (SCDIF) data. The interface follows Blacklight conventions: a search bar with field selection, a "Limit your search" facet sidebar, numbered results, record pages, and bookmarks.

This repository currently holds the browser-only prototype: one self-contained `index.html`.

## Use it

Open `index.html` in a browser, or serve the repository with GitHub Pages. It opens with a fictional sample calendar. Use **Open .ics, .zip or .pst** (or drag files onto the page) to load your own export. Files are read in the browser and never uploaded.

Accepted input:

- One or more `.ics` files
- A Google Calendar or Google Takeout `.zip` containing `.ics` files
- Outlook data files: `.pst`, or `.ost` offline caches

Files of different kinds can be opened together; each calendar folder becomes a value in the Calendar facet.

## Outlook .pst and .ost files

Outlook files are read in the browser with [pst-extractor](https://github.com/HiraokaHyperTools/pst-extractor), bundled into `index.html`. The file is read in pieces, so large mailboxes are not loaded whole, but every calendar item is held in memory once read. Each calendar folder (for example `Calendar` and `Calendar/United States holidays`) is converted to iCalendar and then handled exactly like an .ics file:

| Outlook data | Becomes |
| --- | --- |
| Start and end time, with the appointment's Windows time zone (`PidLidAppointmentTimeZoneDefinitionStartDisplay`, else `PidLidTimeZoneStruct`) | `DTSTART`/`DTEND` as wall-clock time, labelled with the Windows zone name and UTC offsets |
| All-day flag (`PidLidAppointmentSubType`) | `VALUE=DATE` dates |
| Recurrence pattern (`PidLidAppointmentRecur`): daily, weekdays, weekly, monthly by day or by "second Tuesday", yearly, end by date, count or never | `RRULE` |
| Deleted occurrences | `EXDATE` |
| Changed occurrences (new time, subject or location) | `RECURRENCE-ID` events |
| Organizer, attendees (required, optional, resources) and their tracked responses | `ORGANIZER`, `ATTENDEE` with `PARTSTAT` |
| Sensitivity: private, confidential | `CLASS:PRIVATE`, `CLASS:CONFIDENTIAL` (masked by default) |
| Cancelled meetings, free/busy, categories | `STATUS:CANCELLED`, `TRANSP`, `CATEGORIES` |
| File attachments up to 20 MB | Embedded `ATTACH`, shown in the attachment viewer |
| Folder, node ID, message class, Outlook's own recurrence text | `X-PST-*` properties, shown in the record's source view |

The record page shows the converted VEVENT, labelled as converted from an Outlook data file.

## Features

**Search and facets**

- Field search: all fields, title, people, subject, description
- Facets: Date (histogram, range slider and month inputs), People, Subjects (LCSH), Keywords, Locations, Attachments, Entry type, Visibility, Calendar
- Facet counts update with the other active filters; "more »" opens the full list with A–Z and numerical sort
- Applied constraints with remove buttons and Start Over
- Sort by relevance, date or number of attendees; 10, 20, 50 or 100 per page

**Records**

- Full record page: date and time zone, location, organizer, video-call link, LCSH subjects linked to id.loc.gov, keywords, recurrence, status, visibility, created and modified dates, identifier
- Attendees with RSVP status
- Attachment viewer for files embedded in the .ics (images, text, PDF); Drive attachments are listed with their links
- Original VEVENT source
- Previous and next within the current results; Tools: bookmark, cite, copy record as JSON

**Dashboard**

- Counts: events, people, hours scheduled, recurring series, events with attachments, video calls, all-day events, restricted events
- Events per month (with table view), year × month heatmap, start time × weekday heatmap
- Top people, subjects, locations and attachment types; guest responses; meeting size
- Every chart reflects the current search and filters; clicking a label applies that facet

**Archival handling**

- Recurring events expanded (RRULE, EXDATE, RECURRENCE-ID overrides)
- Google Meet boilerplate separated from descriptions
- Events marked PRIVATE or CONFIDENTIAL are masked by default (date and "Restricted entry" only)
- Archivist term → LCSH heading mappings, kept in the browser
- Export current results as CSV

## Known limitations of the prototype

- Changed occurrences of an Outlook series keep their new time, subject and location; a changed body or attendee list for a single occurrence is not read.
- Outlook items with no time zone of their own use the first zone found in the file; if a file has none, the browser's zone is used and a warning is shown.
- Exchange-only addresses (X.500 distinguished names) are dropped, so some people appear by name without an email address.
- The PST library is an alpha release. Password-protected files, and files using Outlook's high encryption, have not been tested.
- Converted Outlook data has been tested only against the sample .ost files in the pst-extractor repository; it needs testing against donor files.
- Times are shown as wall-clock time in each event's own time zone.
- LCSH headings come from a small keyword rule set plus archivist mappings; they are suggestions for review.
- Restriction masking happens in the browser. The planned server version applies restrictions before data leaves the server.
- Bookmarks, mappings and preferences are stored in the browser's local storage only.

## Roadmap

The technical spec plans a server application and a static single-collection build sharing one ingest pipeline: Takeout capture and conversion of Drive attachments, archivist-approved LCSH headings, server-side restrictions (masked by default), and a search index for faceting at scale. Name reconciliation to authority files is deferred.

## Design

The brand layer is one `<style>` block at the top of `index.html`, so it can be replaced with one's own stylesheet when deployed.

Chart colors are adjusted brand hues checked for color-vision-deficiency separation, with a dark-mode set.

## Dependencies

Loaded from cdnjs: Bootstrap 5.3.3 (CSS) and JSZip 3.10.1 (for .zip input).

Bundled into `index.html`: [@hiraokahypertools/pst-extractor](https://www.npmjs.com/package/@hiraokahypertools/pst-extractor) 0.5.0-alpha.2 (MIT), with [long](https://www.npmjs.com/package/long) (Apache-2.0) and [pako](https://www.npmjs.com/package/pako) (MIT and Zlib), built with esbuild as a browser bundle (`--format=iife --global-name=PSTX`, `fs` replaced with an empty module).
