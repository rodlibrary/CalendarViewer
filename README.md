# CalendarViewer

Calendar viewer for .ics calendars.

CalendarViewer is a discovery interface for archival researchers exploring an individual's calendar, exported from Google Calendar as iCalendar (.ics). It does for calendars what [ePADD](https://www.epaddproject.org/home) does for email and [IQViewer](https://github.com/rodlibrary/IQViewer) does for Intranet Quorum (SCDIF) data. The interface follows Blacklight conventions: a search bar with field selection, a "Limit your search" facet sidebar, numbered results, record pages, and bookmarks.

This repository currently holds the browser-only prototype: one self-contained `index.html`.

## Use it

Open `index.html` in a browser, or serve the repository with GitHub Pages. It opens with a fictional sample calendar. Use **Open .ics or .zip** (or drag files onto the page) to load your own export. Files are read in the browser and never uploaded.

Accepted input:

- One or more `.ics` files
- A Google Calendar or Google Takeout `.zip` containing `.ics` files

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

- Monthly and yearly rules with positional days (for example "second Tuesday") are not fully expanded.
- Times are shown as wall-clock time in each event's own time zone.
- LCSH headings come from a small keyword rule set plus archivist mappings; they are suggestions for review.
- Restriction masking happens in the browser. The planned server version applies restrictions before data leaves the server.
- Bookmarks, mappings and preferences are stored in the browser's local storage only.

## Roadmap

The technical spec plans a server application and a static single-collection build sharing one ingest pipeline: Takeout capture and conversion of Drive attachments, archivist-approved LCSH headings, server-side restrictions (masked by default), and a search index for faceting at scale. Name reconciliation to authority files is deferred.

## Design

The interface uses Rod Library and UNI branding layered over Bootstrap: Panther Purple (#500778) and Goldenrod (#FFB500) as primary colors, with Campaniling (#2E1A47) and Dome (#E5E1E6) from the secondary palette ([UNI brand colors](https://ur.uni.edu/uni-brand/visual-identity/colors)). Type follows the [UNI font guidance](https://ur.uni.edu/brand/visual-identity/fonts): Proxima Nova and Bookmania when the library's Adobe Fonts kit is loaded, otherwise the brand fallbacks Arial and Georgia. The brand layer is one `<style>` block at the top of `index.html`, so it can be replaced with the library site's own stylesheet when deployed.

Chart colors are adjusted brand hues checked for color-vision-deficiency separation, with a dark-mode set.

## Dependencies

Loaded from cdnjs: Bootstrap 5.3.3 (CSS) and JSZip 3.10.1 (for .zip input).
