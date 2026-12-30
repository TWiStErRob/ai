---
name: notion-ingest-golist
description: |
  Trigger when user asks to save/add/record/research/remember
  an event/performance/experience/show/festival/walk/trip/activity/etc.
  Use the skill to save or update a page in the user's Notion Go-list, even if they don't explicitly mention it.
  The input will usually be a user-provided link/URL/description of an event,
  or an attached poster/flyer/photo/screenshot depicting/describing an event.
---

# Notion Go-list Ingest

Use this skill when the user asks to add or update an event, experience, attraction, show, festival, exhibition, walk, trip idea, or similar item in their **Go-list**, using a link, description, messages, photos, or other evidence.

The goal is not merely to save the link. Research the item properly, map all supported details to the existing Go-list schema, avoid duplicates, preserve the user's existing conventions, and verify the result.

## Required tools

- Web access for researching the supplied link and official sources.
- Notion access for reading and writing the user's Go-list and Places databases.

If Notion is unavailable, do not pretend the event was added. Research the event and report that the database write could not be completed.

## Known workspace targets

These identifiers are stable hints, but always fetch the database before writing in case the schema changes.

- Go-list data source: `collection://9416746a-e6fc-4695-9731-baa1388d7652`
- Places data source: `collection://2a8bb323-2a84-4312-b49b-9ae08c2d207a`
- User person page, used for `Idea of` when the user supplies the idea:
  `https://app.notion.com/p/851c86ea26cb461db182901e558f70fd`

## Goal

Create (or update) a new page in the Go-list database, filling in all relevant properties:
- URL
- Type
- Topics
- Length
- Price
- Availability
- Hours
- Area
- Place
- Location
- Idea of
- Inspired by
- Multiple
- Tickets
- Trailer
- Map / Guide
- Previous / Next
- Related

## Workflow

1. Identify the exact item from the supplied link, description, or evidence, and inspect relevant sources.
2. Research or corroborate beyond the supplied material when useful.
   - Prefer primary sources: official organiser, official event site, official venue, official ticket page
   - For past events: use the user's relevant connected calendar, e-mail, messages, location history, tickets, receipts, statements.
   - Treat Secret London, Time Out, social posts, blogs, aggregators, newsletters, etc. as discovery sources.
3. Establish the best-supported facts:
   - official name
   - event/run dates
   - opening/event/session hours
   - normal visit/performance duration
   - venue and full useful address/postcode
   - price
   - event type
   - canonical official URL
   - official trailer/promo video if clearly relevant
   - whether the item is singular or repeatable
   - materially different missions, formats, routes, or session variants
   - a specific planned or completed Visit, when supported
   - any relevant trip or information source
4. Resolve discrepancies by the kind of fact: prefer current official sources for public details, and contemporaneous personal records for an individual's visit.
   Check dated announcements and live booking availability when published schedules conflict.
   Distinguish current facts from historical reports.
   Explain material uncertainty.
5. Fetch the current Go-list database schema before writing.
6. Search the Go-list for likely duplicates by:
   - event name
   - canonical URL
   - supplied URL
   - obvious same-event identity
   If there's ambiguity, ask if user wants to update an existing entry instead of creating a duplicate or incorrectly updating the wrong record.
7. Resolve relations:
   - Search the Places database for an appropriate existing Place relation
   - Check for a matching Trip in Holidays database where relevant,
   - Useful existing Topics pages.
   - Search for earlier/later editions and meaningfully related experiences.
8. Map only facts that are genuinely supported. Do not fill a field merely because it exists.
9. Create, or update the Go-list page while preserving unrelated existing details.
10. Fetch the resulting page after the write and verify the stored properties.
11. Report concisely what was stored, modified and any meaningful field intentionally left blank.

## Property conventions

### Read-only/computed fields

Never write formula/rollup fields such as:
- `Anytime`
- `End Time`
- `Ended`
- `Ending soon`
- `Running now`
- `Starting in (days)`
- `Starting soon`
- `State`
- `Place (Region)`

Let Notion compute them.

### What?

#### `Name`
Use the concise official event/experience name.

Include the year when:
- it is part of the official name, or
- it distinguishes an annual edition from other editions.

#### `Tagline`
Short one-liner that sums up the experience to anyone who doesn't know what this is.

#### `Type`
Choose the best existing `Type` option from the current schema.

Examples seen in the database include: Festival, Theatre, Exhibition, Light show, Interactive, Trip, Cycling, Walk, Relaxation, Eating out, City break, Friends, Immersive, Concert, Open House, Shopping, Dance, Conference.

The live schema is authoritative.

Never create a new Type option as part of this workflow. If none is a reasonable fit, leave `Type` empty and say so.

#### `Topics`
Connect the entry to existing interests or knowledge hubs when useful beyond `Type`.
Leave this relation empty when Type provides enough classification; not every event needs a Topic.

- Read the relation target from the Go-list schema and reuse the current Topic catalogue.
- Classify the defining activity or subject. Do not infer Topics from incidental movement, companions, venue, or organiser.
- Add multiple Topics when each describes a substantial aspect of the entry.
  Do not automatically add broad Topics such as Health to physical activities or Spirituality to yoga.
- Preserve existing relations and add supported matches without duplicates.
  Do not create Topics automatically; propose a genuinely useful gap and obtain approval.

Apply these distinctions using the live vocabulary:
- `Games`: board games, quizzes, scavenger hunts, escape rooms, VR games and physical challenge games.
  Physical exertion alone does not make an activity a sport; open-ended sensory interaction alone does not make it a game.
- `Comedy`: stand-up and comic improvisation, including entries typed Theatre or Festival.
- `Social`: gatherings centred on conversation and companionship, such as picnics and dinners designed to meet new people.
  Dedicated game or sport sessions do not acquire Social merely because people attend together.
- `Dating`: explicit dating events and dating-related talks; do not infer it for every outing with a date.
- `Travel`: trips and destination exploration; do not propagate it to every attraction or restaurant within a trip.

#### `URL`
The Notion property may appear through tools as `userDefined:URL`.

Store the best canonical **official** event/experience page.
This could be a Meetup/Eventbrite link if no official website exists.

Use the supplied link as `URL` only when:
- it is itself official, or
- no better official canonical page can be found

#### `Price`
This is a numeric GBP property.

Rules:
- clearly free → `0`
- clear standard/headline price → numeric GBP amount
- meaningful "from" price may be used when that is how the experience is sold
- convert non-GBP price to GBP using an approximate rate appropriate to the price's date, round to nearest whole pound; price is informative only.
- When the exact price is unavailable for a multi-priced event, estimate a mid-range ticket and disclose the assumption.
- For tickets or admissions sold per person, store the booked unit price for one person even if a single payment covers multiple tickets. If a line item gives only the subtotal for identical tickets, divide that subtotal by the quantity. For example, two £40 tickets paid together go in `Price` as £40.
- For an indivisible shared charge, such as a single restaurant bill or a private hire priced per group, store the actual total paid when known. Split it only if the user asks for a per-person amount.
- If a booking combines different ticket prices or includes separate shared extras, use the identifiable per-person ticket price for the user. If it cannot be established, ask before using the booking total.

Do not guess when:
- it is donation-based without a normal amount
- only membership pricing is shown

Store the amount in `Price` rather than duplicating bill totals or itemisations in the page body.
If left blank, mention useful pricing details in the final response.

#### `Status`
For a link the user simply asks to save, default to `Idea`.

Only use another status when the user has supplied facts supporting it:
- `Planning`
- `Planned`
- `Went`
- `Could not go`
- `Dismissed`

Do not infer planning status from event dates.
Use `Went` when the user reports participation,
not merely because a booking was made (`Planned`).

If users asks for Google Calendar event too, set it to Planning, and mark calendar event as Tentative.

#### `Status Update`
Use only to explain why `Status` is `Dismissed` or `Could not go`.
Leave it empty on new entries with other statuses. Keep visit details, evidence and ordinary notes out of this field.
Preserve existing content unless the user asks to change or clear it.

### Where?

`Area` is a broad location for grouping. `Place` is a relation to the Places database. `Location` is the detailed venue/location text.

#### `Area`
Use existing select options only, do not create a new Area option.

Current convention:
- London event → `London`
- elsewhere in the UK → `UK`
- outside the UK → `Abroad`
- `Home` only when clearly appropriate from existing convention

#### `Place`
- Prefer the most narrow place that exists in the Place database
- Use an existing broader Place such as the city/town/region, if no narrow place exists.
- For London events, normally use the existing **London** Place while `Location` contains the exact venue/address.
- Do **not** create a Place merely because the exact venue is not already a Place.
- **Never create a new Place record without asking the user first.**
- If a genuinely new Place is required:
  1. stop before creating it;
  2. tell the user the proposed Place name and type;
  3. ask permission;
  4. continue only after approval.

Do not ask for approval if a suitable existing broader Place is already correct.

#### `Location`
Use detailed, practical location text:
- venue name
- street/address
- area (~nearest tube in London)
- postcode when available

Example style:
`Westminster Cathedral, Victoria Street, Victoria, London SW1P 1LT`

This field is deliberately more specific than `Place`.
Do not label information source in this field, only physical location is relevant.

### When?
- `Availability` is when it is possible to visit.
- `Hours` breaks down what times during the `Availability` window it's possible to go.
- `Length` describes what's the expected time spent at the venue
- `Visit` records a specific planned or actual attendance, not public event availability.
- Prefer date-only `Availability` plus `Hours` for normal event schedules.
- Use datetime values for `Visit` only when the user's actual/planned visit time is known.

#### `Availability`
This is the **event/experience availability window**, not the user's personal visit.
Don't assume an experience was available only on the user's visit date.
Research its availability separately; leave it blank if unknown.
For exhibitions/plays research when the opening or relaunch date was and backdate if necessary.
For indefinitely open attraction, set the end date to the rolling booking-horizon currently available.
(This intentionally lets the entry surface near the horizon so the user can book or re-research it; extend the end date when later research shows more dates.)

Examples:
- a one-day festival → that event date
- a single show/performance → time range on the day with stand and end times.
- a theatre production → first-to-last run dates
- a long-running exhibition → opening date through known closing date

Prefer date-only values for event run dates, even for a one-day event.
For one-day events, don't use a date range, just a date.
For events with opening hours and flexible visit times do not put hours into `Availability` when `Hours` can represent them.
When there is only one fixed performance/session, store its exact local start datetime in `Availability`; do not duplicate that start time in `Hours`.

Date/time rules
- Preserve the event's local timezone.
- For London events, interpret local published times in `Europe/London`.
- Avoid UTC conversion mistakes that shift the calendar date.

#### `Hours`
Human-readable public opening/event/session hours.
If opening/starting times are not clearly listed, research using the live booking flow, but do not infer published opening/closing hours from the slot list.
Do not extrapolate public hours from a personal booking.
Notice patterns and break it down by days.
For scheduled performance-like events with multiple selectable performances/sessions, put the starting time(s) only; `Length` implies end time.
For a single fixed performance/session, leave `Hours` empty, because `Availability` records the exact timings.
For weekday names use Mon/Tue/Wed/Thu/Fri/Sat/Sun/Bank (Bank is Bank Holidays)
Always use 24 hour clock. Omit :00 in time ranges, but include when it's just a starting time.

Keep the stored schedule compact:
 * Never settle for `times vary by date` when a simplified compact pattern can be established.
 * List the opening entry range rather than listing every slot.
 * Separate opening times, entry times, admission times with clear labelling, if rule is non-trivial.
 * Break apart the range if there's a gap in the schedule, for example `Sat-Sun 10-13/15-19`
 * State the verified interval in a separate line, for example: `Entry slots every 15 minutes.`
 * Include last entry if known at the end on a separate line, for example: `Last entry 1 hour before closing.`
 * Holiday and other exceptional hours/closing times should be stated in the session response, rather than inside the property.

Follow the style already present in the database, for example:
- Short daily breakdown: `Mon-Thu 10-19, Fri 10-21, Sat 9-21, Sun 9-19, Bank 9-20` for varying opening times
- Day based: `Wed/Thu/Fri 19:30, Sat 17:00/20:30, Sun 14:00/17:30` for varying schedule
- Time based: `Sat–Sun 16:00, Wed–Sun 19:00, Thu–Sat 21:30` for emphasizing which days have special/matinée/late starting times.
- Short opening hours: `10–19` for same every day
- Season timings: `Wed–Sat evenings; 21:00 until mid-September, then 19:30`
- Exceptional description: `same as venue (...)` for hosted exhibitions, e.g. in Kew Gardens

Include relevant exceptions.

#### `Length`
The normal duration of one visit, performance, session, route, or experience.

Examples of expected styles:
- `45–90 minutes`
- `1-2 hours`
- `2 hours, 15 minute interval`
- `~50 minutes; arrive 30 minutes early`
- `1 day` for festivals/conferences
- `14km, 4-5h, 400m` for a planned walk
- `12 km; moving 2:54:07; elapsed 5:16:41; elevation 311 m` for a completed walk

Prefer a source-stated duration.

Derive duration from fixed start/end times only when it is unambiguous and useful.

#### `Visit`
Only set when the user explicitly says:
- when they plan to go,
- they booked a specific performance/session,
- or when they actually went.

Use a specific visit/performance datetime range when known; otherwise use date-only.
Corroborate via relevant connected sources when available, especially on request.

**Never copy `Availability` into `Visit` just because the event occurs on one day.**

#### `Multiple`
Interpret this as whether the entry represents a repeatable/selectable experience that materially differs on subsequent visits, not simply whether an event lasts more than one day.

Use `YES` when:
- attending multiple times would give a materially different experience, for example Standup Comedy ensemble events where the headliners change every time.
- Generic events like games ("Escape Room", "Bowling", "Activate"), sports ("Padel")

Use `NO` when:
- there are multiple selectable performances/sessions/dates for essentially the same experience
- it is just an ongoing attraction
- it is a singular event/edition, even if that event spans multiple days

If ambiguous, assume NO, and call out it end report.

### Page content

Make best effort to keep it minimal, oftentimes empty; only use when other structured properties cannot represent the details presented.
Avoid research logs, repeating property values like date/hour/duration/location, exhaustive price examples, routine caveats, and duplicated source lists.

Only record different missions or variants in the page body, if they're not materially different enough to warrant creating multiple pages.
For repeatable experiences, briefly describe materially different missions, games, routes or session variants and the booking notes needed to choose among them.
Include useful optional add-ons and their costs without copying every bundle from original source.

### Metadata

#### `Idea of`
Who proposed to go, it could be someone who doesn't necessarily attend in the end: like a friend can suggest that the user goes.
Do not treat `Idea of` as `Attendees`.
Never create a new `People` record automatically. If one appears necessary, ask first.

#### `Inspired by`
When the user supplied a secondary discovery source such as:
- Secret London / Time Out
- Instagram / Facebook / TikTok
- another article/blog/guide

Add a link to that source in `Inspired by`.

When the user supplies photo/image of a poster:
Upload the file, if the Notion connector supports writing the property's existing file/source format.
If the connector cannot safely write `Inspired by`, do not fabricate a file value, call it out in final summary.

#### `Previous` / `Next`
Use these directional relations for successive editions of the same event or experience series.

- Next and Previous are symmetric properties, setting one will automatically set the other: `A.Next = B` ≡ `B.Previous = A`.
- Link each edition to the nearest confirmed existing earlier/later edition, in chronological order.
- Do not fabricate missing editions or create placeholders for cancelled or unannounced editions merely to complete a chain.
- Research and create an absent historical edition only when the user requests it and treat each edition as an independent event, do not copy properties unless substantiated.
- Preserve existing links unless need to be meaningfully replaced to insert into a chain. (e.g. inserting a 2025 event into a 2024 -> 2026 existing relation)
- Avoid duplicates and self-links.

#### `Related`
Use this non-directional relation for a meaningful connection between distinct experiences.

- Related is a symmetric property, setting one will automatically set the other: `A.Related = B` ≡ `B.Related = A`.
- Link the relevant entries across series without merging their `Previous`/`Next` chains.
- Do not link every edition indiscriminately or infer a relationship solely from a shared venue or organiser.
- Preserve existing unrelated relations
- Avoid duplicates and self-links.

#### `Schedule` / `Part of`
Use this directional relation for confirmed parent-child relationships.

- These are reciprocal properties, setting one will automatically set the other: `Parent.Schedule = Child` ≡ `Child.Part of = Parent`.
- Use `Schedule` to list separately bookable/attendable events.
- Each individual entry points to its parent through `Part of` property.
- For entries during a trip, link the relevant (matching location, date) existing (only create when asked) `City break` as a `Part of` parent, alongside its `Trip` and `Place` relations.
- Preserve existing unrelated relations
- Avoid duplicates and self-links.

Note: `Festival Performances` is a legacy relation to a separate festival-performances database, pending migration. Preserve existing values; do not use it for new Go-list parent–child links or migrate it unless explicitly requested.

#### `Discounts`
Use an existing matching discount relation only when it clearly applies.
Never create a Discount record just to fill this property.

### `Trailer`
Add only a clearly official or directly relevant trailer/promo video.
Do not add generic reviews, unrelated clips, or random coverage videos.

### `Map / Guide`
Use only when there is a directly relevant:
- event map
- festival guide
- route map
- official guide PDF
- route/activity source fitting the existing field convention

Try to upload as image/PDF file, only link to external sources as last resort, call out if cannot upload.
Do not genearte an artificial attachment, only from official sources.

### Booking details

Personal/planning fields: do not infer. These fields describe the user's plans/history, not public event facts.

#### `Attendees`
Only set people the user explicitly says are attending or planned to attend.
Include the user and every named companion when the user says they are going with someone.
Preserve other existing attendees and avoid duplicates.
Do not infer attendees from `Idea of`.

#### `Tickets`
Only actual user ticket files/artifacts belong here.
Attach the original ticket PDFs and barcode images when available, including QR images embedded in a booking email.
As a backup when available, add a link to an external page or booking email, showing actual ticket.
When there are multiple attendees or parts, multiple attachments are fine.
A public ticket-sales URL does not belong in `Tickets`.

#### `Trip`
Only relate when the conversation or reliable records link the experience to an existing trip.
Verify the dates and itinerary, so another journey to the same place is not confused with it.
Do not create a new `Trip` unless explicitly asked.


## Quality checks before finishing

Confirm all of the following:

- Relevant supplied links, descriptions and evidence were inspected.
- Suitable public or personal sources were checked where useful.
- A duplicate search was performed.
- The current Go-list schema was fetched.
- `Availability` and `Visit` were not conflated; dates and course ranges were reconciled with their sources.
- `Hours` contains event/opening hours when known, except for a single fixed performance/session whose start datetime is stored in `Availability`.
- `Length` was researched and stored when a reliable duration is available.
- Surprising restrictions or conflicting schedules were checked against current booking evidence and dated sources where available.
- `Location` is as precise as the evidence permits, while `Place` uses an existing broader relation.
- No new Place was created without explicit user approval.
- No new select options were invented.
- Read-only/formula fields were not written.
- `URL` is canonical/official when available.
- Secondary discovery source was preserved in `Inspired by` when feasible.
- The final page was fetched after writing and the stored properties were verified.
- After any unintended write, overwrite, update or partially incorrect creation, STOP IMMEDIATELY, and avoid any further destructive mutations and tell the user exactly what changed.

## Final response

Keep the completion response concise.

State:
- a clear link to each affected page (ideally in the table heading)
  - Use `https://www.notion.so/<username>/<page-id>` format for best cross-platform experience.
- whether an entry was created or updated,
- a table of all the affected properties, each on separate rows
  - their values and potential remarks
  - show original and updated value when entry was updated
  - show new value when entry was updated or created
  - Do not claim a property was stored unless the post-write fetch confirms it.

Exceptional cases:
- List any important property left blank because the source was ambiguous or the connector could not safely represent it.
- If `Availability` ends at a booking horizon rather than a confirmed closing date, record that distinction in a short note.
- Discuss skill improvements when a concrete foreseeable recurring problem warrants a brief suggestion.
