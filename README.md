# Singapore local itinerary

A one-page trip planner for Singapore. It builds a day-by-day plan of mostly local places, marks the touristy ones, compares taxi and public transport for each trip, and saves the plan as a PDF.

Everything is in `index.html`, apart from the PDF tool in `vendor/`. There is no build step and no server. `version.txt` holds the same code as `BUILD` near the end of `index.html`. Change both together when you edit the page, and open copies reload themselves.

## Change the places

Open `index.html` and find `const DO` (things to do) and `const EAT` (food). Each line is one place, and the comment above each list explains the fields. `SRC` lists the sources.

## Put it online with GitHub Pages

In the repository, open Settings, then Pages. Choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Good to know

- Travel times and fares are estimates.
- "Who's planning?" sets the starting choices for visitors and people who live in Singapore. They are in `const FIRST`, and the line under the question is in `const WHO`. Anything a person has already changed is left alone.
- Singapore Tourist Pass prices are in two places: the "Getting around" tab and `const TP`, which feeds the tip visitors see above their plan.
- Google ratings, prices and opening hours were gathered in December 2026 and do not update themselves.
- `ad` is a place's street address and `st` its stall numbers, checked in December 2026. They show under "Edit and details" and in the PDF. Parks, streets and areas have none.
- Food crazes are the places in `EAT` with `tr` (the month added) and `trend` in `f`. They show as "Trending", not "Local pick". Plans get one afternoon snack from this list per trip, or one a day if "Trending" is ticked. Take out ones that have faded or closed.
- Station and hawker centre positions come from LTA and NEA open data on data.gov.sg.
- Hotel names come from the Singapore Tourism Board's list of licensed hotels on data.gov.sg (`const HOTELS`).
- Last train times are in `const LAST`, gathered in December 2026. Last bus times are a general cut-off at 11.15pm, not per route. The later trains on 24 and 31 December follow the 2026 operator notices.
- Clubs open, move and close often. The ones listed were checked in December 2026.
- Must-visit places: `CHAINS` lists chain branches and `MORE` lists extra malls, museums, parks and sights. Their positions are © OpenStreetMap contributors (ODbL). Chain hours and prices are rough.
- "Search the map" uses OpenStreetMap's free Nominatim service, which allows light use only (one search a second across the whole site). If the site gets busy, switch to a paid place search.
- The "Getting around" tab (cards, passes, taxi apps) was checked on 23 December 2026. Its text is near the end of the page markup, in `<div id="around">`. The MRT map button links to the Land Transport Authority, whose terms ask sites to get written permission before linking.
- Picks credited to The Smart Local, ieatishootipost, Eatbook, Seth Lui and Miss Tam Chiak were read in December 2026. `GUIDES` lists these sources, and their local picks come up more often.
- "Suggest a place" opens a Google Form. Its address is in `index.html` twice, so change both. Answers are private to the form's owner and nothing reaches the site automatically.
- "Closed or moved? Tell us" under "Edit and details" opens a second Google Form with the place filled in (`REPORT`). Reports are private to the form's owner. Check that a report is true, and get the owner's approval, before changing or removing a place.

## Add a place that visitors suggested

- A place needs suggestions from at least 3 different people, or the owner's own choice. A mention in one of the local guides in `GUIDES` counts as one.
- Skip suggestions for places already on the site. Bedok 85 was the owner's own pick, added in December 2026.
- Leave out repeats, adverts, rude entries, places that have closed, and anything from someone who owns, works at or promotes the place.
- The owner approves the list before it goes on the site.
- In `DO` or `EAT`, `by:'Tampines'` shows "Suggested by a Tampines local". Use `by:'Singapore'` if someone who lives in Singapore didn't name an area. Never add nicknames.
- `CHECKED` is when all places were last checked. It also sets the "Last refreshed" date on the "About & sources" tab, so change it only after going through every place. `ck:'January 2027'` on a place overrides it.
- Use `s:[]` if no guide or article recommends the place.
- PDFs are made with jsPDF 4.2.1 (MIT licence), kept in `vendor/` so the site does not depend on an outside service for it. Check now and then for a newer release with security fixes.
- Visitor counting is off until a GoatCounter site code is put in `const COUNTER` near the end of `index.html`.
- Sources in `SRC` should be travel or food guides that cover several places. Do not use a venue's own website or an article about a single restaurant or bar.
