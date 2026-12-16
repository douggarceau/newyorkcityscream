# New York City editorial categories

Use these instructions when researching, selecting and filing stories or calendar entries. Route each item to an existing section. Use the finer beat as its editorial label where the template supports one.

## Local reporting

Identify the borough and, when verified, the neighborhood. Distinguish citywide policy from borough or neighborhood impacts. Include state or national developments only when a source establishes a concrete NYC consequence. Use the issuing agency, organizer or venue to verify the local connection, date and location. Group updates about the same event or decision into one story.

- Government: public meetings, agendas and votes, budgets and public services.
- Transportation: transit changes, bridge and road work, closures and detours.
- Community: public notices, neighborhood events and local organizations.
- Food & Drink: openings, closures and news from local restaurants and cafés. Use Food & Drink as the umbrella label.

## Arts, venues and live music

- Calendar: confirmed performances, with date, room and locality. Verify against the current organizer or venue listing.
- Venues: openings, closures, ownership changes and changes to a room’s programming. Use the venue section for the business or room itself.
- Bands: artist announcements and local performances. Distinguish the artist's home base from the location of the show.
- Scene and Arts: neighborhood coverage, lineups and reporting across venues. Check major rooms, small independent stages and neighborhood bars so large concerts do not crowd out local acts. Do not assume a venue has live music solely because it is a bar.

Use Seattle's venue-level detail within music coverage. Preserve the publication's broader local news, technology, events and service coverage. Only publish categories with verified local material.


## Permanent network editorial source discovery — owner directive, 2026-12-16

Read `research/local-source-discovery.json` before local-culture, event or roster research. The canonical shared version is `douggarceau/islandnewsmedia:research/local-source-discovery.json` (version 2026-12-16.1); synchronize copies across `douggarceau/seattlesinner` (Seattle), `douggarceau/New-England-News` (Boston), and `douggarceau/newyorkcityscream` (New York City). It defines 68 categories, 572 unique search phrases, and distinct 50-mile hub profiles for each city. Use the local city profile; do not transfer Seattle people, stories, locations or calendars to another city. Search every category systematically, including public social profiles of individual people and businesses in the site's existing directory lists. Official sites, announcements and calendars first; reliable secondary and community sources supplement them. Store verified public professional source records separately by hub, deduplicate and expand with new evidence; never manufacture stories, dates, sources, or credentials. Check all relevant event types, including nonmusic conventions (tattoo conventions, artist fairs, record events and festivals). Use ordinary research daily, with optional Apify at most every three days only under the existing authorized configuration and no additional expenditure. Major future concerts, festivals and conventions have their own ticket on-sale watch: capture official venue/artist/organizer and primary ticket seller URLs, confirmed presale and general on-sale dates with local time zone, event dates and ticket status; keep any resale listings distinct. Cover summer 2027 and later announced events, not only summer. Keep major touring acts separate from local-creator coverage. Preserve existing publication-specific design, local-news beats, valid data, archives, and navigation; this shared system adds discovery scope and does not impose Seattle-specific editorial quotas on Boston or New York. Use existing data schemas and authorized publishing workflows. Verify coverage and published changes honestly; do not publish filler or unverified information.


## Permanent shared site template — owner directive, 2026-12-16

New York City Scream (`douggarceau/newyorkcityscream`) is the canonical visual and functional template for all three news editions: Seattle, Boston, and New York City. Keep page widths, grids, masthead proportions, typography, colors, navigation and side-column component sizing, spacing, responsive breakpoints, search/filter behavior, link boxes, category pages, event calendar and ticket-watch component consistent. Only city branding, verified local content, local URLs, location/time zone, and explicitly approved city-specific business/editorial rules may differ. Seattle must converge back to this template instead of introducing divergent front-page styling. The shared `network-type.css`, `fpns.js`, and common design modules are versioned from the NYC reference. Do not blindly overwrite an entire city homepage or delete its stories, data, directory sources, photos, custom public routes or valid functionality to achieve visual alignment; move any city-specific presentation into shared components or an appropriate linked page. Maintain shared What I Cover navigation label at `/what-we-cover/` with all 68 category IDs. Each site must read and use the shared discovery matrix and maintain its own growing verified roster, without copying another city's people or news. Before merging any template change, diff shared asset hashes and DOM/components against NYC, check desktop and phone layouts, confirm all navigation/search/filter/calendar/deep links and event data work, and verify deployed pages. Reuse improvements in all three repos; detect and repair drift without changing content or breaking routes. Never report exact parity without rendered verification. No added vendor fees.
