# Before the site goes public

## 1. Technical

- [x] `pnpm install`, `pnpm check` and `pnpm build` run without errors (verified 2026-10-10; the only warning is the expected empty `speakers` collection).
- [ ] Deployed on Netlify and checked on a phone.
- [ ] Final domain set in Netlify and in `src/data/site.ts` (`url`).
- [ ] Contact email set in `src/data/site.ts` (`contactEmail`) and in `src/content/pages/about/contact.md`.
- [ ] Visual identity applied: `src/styles/tokens.css`, logo in the header, hero (`src/components/Ridge.astro`), favicon, a social sharing (OG) image. The hero and the OG image (`public/og-image.png`, wired up in `src/layouts/Base.astro`) now share a "sound wave becoming the Cerros Orientales" bars motif with Monserrate's sanctuary at the peak (2026-10-10), replacing the earlier church-in-the-mountains placeholder line — source artwork at `/home/jdl/Documents/Sync/Research/Conferencias y visitas académicas/PLAN ISHE 2027/Imagen ISHE 2027/ISHE2027_hero_barras.svg`. This is still a draft idea, not a confirmed final identity. Still pending: a matching logo in the header (currently text only), the favicon, and the final colour palette in `tokens.css`.
- [ ] Once a final palette is decided, confirm it can be applied by editing `src/styles/tokens.css` alone, with no colours hardcoded elsewhere in the site.
- [ ] Check that the ISHE and Universidad El Bosque logos are used correctly (size, spacing, approved colour variant) against each organisation's own brand guidelines, if they have one.
- [x] Photos added, each with a licence that allows it. None of the presentation's images were copied, because their licences are unknown. Five destination photos (Museo del Oro, Museo Botero, Monserrate, La Candelaria, Universidad El Bosque) were added from Wikimedia Commons instead, each credited and linked to its CC BY-SA licence in `social-programme.md`, `things-to-do.md` and `venue/index.md`. One more (skyline against the Cerros Orientales, public domain, by Elviper) was added to `bogota/index.md` (2026-10-20), cropped from the individual source photo behind a Wikimedia Commons montage the user liked (the montage itself is a 5-photo collage with mixed licences that does not fit the site's 3:2 photo frame; two other individual sources from the same montage were tried and dropped again after the user didn't like them). This still leaves the favicon to source separately (the hero and OG image now use original artwork drawn for the congress, see above).
- [x] ~~The flight map on "Getting here" was broken (CARTO's `DarkMatter` basemap started requiring an API key, showing an "API KEY REQUIRED" watermark) and loaded from a separate repo.~~ Fixed: `bog_flights_map.R` (in `Presentation-ISHE-2027`) no longer fetches any basemap tiles — it draws the world from bundled Natural Earth data instead, so there is nothing left to request and nothing that can start requiring a key again. The regenerated `bog_map.html` is copied into `public/` here and the iframe points to `/bog_map.html`. If the flight routes or destinations ever change, re-run `bog_flights_map.R` and copy the new `bog_map.html` over again — it is not symlinked or auto-synced.
- [ ] `indexable: true` in `src/data/site.ts`.

## 2. To agree with ISHE

- [x] Official name of the meeting. Jarka confirmed (October 2026) that it is now simply "ISHE Congress", no longer "Biennial". The 2026 meeting was the "XXVIII Biennial Congress".
- [ ] Confirm with ISHE that accommodation and registration cover for students who are first authors applies as described on the registration page. At past meetings they also paid USD 50 as a meal allowance; add that to the page only if ISHE confirms it for 2027.
- [ ] The description of ISHE on the home page and the About page (paraphrased, not the society's own wording).
- [x] Full list of organisers and the programme committee, with affiliations and a link to each person's profile. Added to `src/content/pages/about/index.md`. Academic titles were not supplied and are left out, matching the style already used for the organisers.
- [ ] Ask each member of the organisers and programme committee lists whether they want to use a different photo. The current ones in `public/committee/` are a first idea, picked and cropped without asking.
- [ ] Code of conduct: adapt the one ISHE used for its 2026 meeting in Les Eyzies, France (https://ishe.org/conferences-and-summer-institutes/), updating event and venue details for ISHE 2027. Draft text is saved as a comment in `src/content/pages/about/code-of-conduct.md`; publish it there and delete the `status: soon` line.
- [ ] Ask Jarka to review the whole site and list what needs to change.
- [ ] Whether the Monday cocktail, the poster session at Universidad El Bosque, the city tour route and the Caribbean trip can be announced as written (all marked as preliminary).

## 3. Open points

- [ ] **Inaugural cocktail day.** The site says Monday 5 July, after the opening lecture. Confirm the day.
- [ ] **Friday 9 July 2027 may be a public holiday.** Law 2578 of 2026 made 9 July a national holiday. Sources disagree on whether in 2027 it is observed on Friday 9 or moved to Monday 12, and the law is being challenged in the Constitutional Court. The site does not mention it yet.
- [ ] **Monday 5 July 2027 is a public holiday** (San Pedro y San Pablo). The site says so on the Programme and Practical information pages.

## 4. Facts to verify

Sources are given where there is one. "General knowledge" means no source was checked.

### Getting here

- [ ] "More than 100 destinations in around 30 countries" (presentation: 103 destinations, 30 countries, FlightConnections 2026).
- [ ] Visa-free entry for the EU, UK, USA and Canada. UK confirmed on gov.uk (updated 7 October 2026). The others come from the presentation.
- [ ] Reciprocity fee for Canadian citizens (general knowledge).
- [ ] Check-Mig is optional, 72 hours to 1 hour before the flight (gov.uk, October 2026). It has been mandatory in the past.
- [ ] Passport validity recommendation of six months (gov.uk).
- [ ] Yellow fever wording (gov.uk for the certificate; "Bogotá is not a risk area" is general knowledge).
- [ ] Airport distance (14 km) and driving time (30 to 60 minutes): estimates.
- [ ] Taxi fare "USD 20 at most": your figure. Add the amount in pesos.
- [ ] Uber, DiDi, Cabify and inDrive all operating in 2027, and the sentence about sitting in the front seat.
- [x] TransMilenio: M86 and K86 dual service, feeder 16-14, TuLlave card sold at the airport (bogota.gov.co, June 2026). The M86 starts at Portal El Dorado, not the airport itself (reached via the 16-14 feeder); get off at Carrera 7 – Calle 92 or Carrera 7 – Calle 94 for Parque de la 93. Hours: Monday to Saturday 4:00 am–10:00 pm, Sundays and public holidays 5:00 am–9:00 pm (official TransMilenio route finder, buscador-rutas.transmilenio.gov.co, cross-checked with sitp-bogota.com and Moovit, October 2026).
- [ ] TransMilenio journey times (feeder 10-15 min, transfer walk 5-10 min, M86 leg 30-40 min, total 45 min off-peak / 60-75 min at rush hour): estimates, not from an official source.

### Where to stay

- [ ] Hotel prices of USD 80 to 120 a night (presentation).
- [ ] VAT on accommodation for foreign visitors. The exemption was in force in July 2026, and a tax reform proposed removing it (Infobae, 22 July 2026). Current status unknown.
- [ ] Walking and driving times between areas: estimates.

### Weather and altitude

- [ ] Temperatures (presentation: 6 to 19 °C, 14.5 °C on average).
- [ ] "July is one of the drier months, and often windy" (general knowledge).
- [ ] The health advice, ideally read by someone with medical training.

### Practical information

- [ ] Tap water, tipping, SIM card registration, plug types (general knowledge).
- [ ] Ciclovía: Sundays and holidays, 7 am to 2 pm, more than 100 km, since 1974 (general knowledge).
- [ ] Sunrise and sunset times (general knowledge).

### Things to do

- [ ] El Chato topped Latin America's 50 Best in 2025 (presentation). A newer list may exist by launch.
- [ ] Museo Botero free entry, Museo del Oro figure, UNESCO City of Music since 2012, bird species, distances and times for day trips (general knowledge).

### Staying safe

- [x] Tone, and whether to name the two hospitals.

### Colombia

- [ ] Biodiversity rankings (presentation, from SiB Colombia).
- [ ] 65 Indigenous languages and two Creole languages (general knowledge).

### About

- [ ] Name of the lab ("Human Behaviour and Evolution Lab (EvoCo)", from the presentation) and the "High Quality" recognition.
- [ ] CODEC's A1 classification ("the top category for research groups in Colombia"): confirm the source (Minciencias ranking) and that it is still current.
- [ ] NIKO chatbot link (contact page): works in Zen in a private window, so the earlier "javascripterror" came from a browser extension (probably uBlock Origin), not from the chat itself. Ask Ian (ISHE webmaster) to tell us if the chat address changes.
