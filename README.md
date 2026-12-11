# Travis and Kes Travel

A personal world map for places to visit, things to do and things worth remembering.
Click a country to open its page, save entries with photos, notes, tags and links, and
keep a library of inspiration you can filter and search.

It is a static site (HTML, CSS and JavaScript only) hosted on GitHub Pages. Everything you
save is stored in your browser on that device. Built from the Travel World Map starter.

## Features

- **World map**: every country with clear borders. Drag to pan, scroll or pinch to zoom,
  use the + / − / reset buttons. Countries with saved entries glow purple, and entries
  with coordinates show as coloured markers (one colour per type).
- **Country pages**: click a country (or search for it) to open its page with everything
  saved there, filterable by type and tag. The map zooms to the country beside the page.
- **Entries**: four types (Place to visit, Thing to do, Worth remembering, Inspiration),
  each with a title, country, place name, map marker, notes, tags, links and photos.
  - Set the marker by typing `lat, lng`, pasting a Google Maps / OpenStreetMap link,
    searching by name (**Find**), or clicking the exact spot (**Pick on map**).
  - Photos can be uploaded, dropped, pasted or added by image address. Uploads are
    resized to 1600 px. The first photo is the cover.
- **Library**: every entry in one grid. Paste a link and press Enter to save it instantly;
  links without a country stay in Inspiration until you assign one. Filter by type,
  region, country and tag; sort by date, name or country.
- **Quick save from any site**: in the Library, drag **＋ Save to map** to your bookmarks
  bar. Clicking it on any page opens this site with that page’s link and title filled in.
- **Search**: press `/` anywhere to search countries, saved entries and tags (accents
  don’t matter, so “sao paulo” finds São Paulo).

## Countries we want to visit

`assets/data/wishlist.json` lists countries by choice: `first` (green on the map),
`second` (blue) and `third` (red). Codes are ISO 3166-1 numeric, as in
`assets/data/countries-meta.json` (e.g. `404` Kenya). The legend sits in the corner of the
map and hovering a country shows its choice. Countries with saved entries but no choice get
a quiet blue fill.

## Saving (in your browser)

Entries and photos are saved in the browser you use (IndexedDB), straight away and with no
sign-in. Each device and browser keeps its own map, so what you save on a laptop doesn't show
on a phone. Clearing the browser's site data deletes it, so export a backup now and then.

- **⋯ → Export backup** downloads everything (photos included) as one JSON file.
- **⋯ → Import backup** adds a backup file to the map in this browser, e.g. to move entries
  to another device.
- **Show entries to everyone:** entries in `assets/data/entries.json` are published with the
  site and show for every visitor. To publish, put the entries from a backup in that file and
  push. Editing or deleting a published entry on the site only changes it in that browser.
- A private window may block saving; the menu then says changes last only until the tab closes.

## Publish on GitHub Pages

1. On GitHub open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose
   `main` and `/ (root)`, then **Save**.
3. After a minute the site is live at
   `https://travisdebruyninternships-max.github.io/Travis-and-Kes-Travel/`.

## Run it on your computer

The map data is loaded with `fetch`, which browsers block for files opened directly
from disk. Serve the folder instead:

```bash
cd Travis-and-Kes-Travel
python3 -m http.server 8000
# then open http://localhost:8000
```

## Entry format

Each entry (in a backup or in `assets/data/entries.json`) looks like this (`country` is the ISO 3166-1
numeric code, e.g. `724` Spain; `type` is `place`, `activity`, `memory` or `inspiration`):

```json
{
  "id": "e-1a2b3c", "type": "place", "title": "Example place",
  "country": "724", "location": "Region", "lat": 40.4168, "lng": -3.7038,
  "notes": "", "tags": [], "links": [],
  "images": [{ "src": "assets/images/uploads/example.jpg" }],
  "createdAt": 1792933200000, "updatedAt": 1792933200000
}
```

## Files

```
index.html                       page shell
assets/css/styles.css            all styling (navy and blue theme, layout, responsive rules)
assets/js/app.js                 routing, country pages, library, editor, search, backups
assets/js/map.js                 world map: canvas drawing, zoom, highlights, markers, pick-on-map
assets/js/store.js               saving in the browser (IndexedDB, memory if blocked)
assets/data/entries.json         entries published with the site (shown to every visitor)
assets/data/wishlist.json        countries by choice: first (green), second (blue), third (red)
assets/data/countries-50m.json   country borders (Natural Earth 1:50m, via world-atlas)
assets/data/countries-meta.json  names, flags and regions per country
assets/vendor/                   D3 v7 and topojson-client, included so no CDN is needed
```

## Credits

Country borders: [Natural Earth](https://www.naturalearthdata.com/) via
[world-atlas](https://github.com/topojson/world-atlas). Country names, flags and regions:
[world-countries](https://github.com/mledoze/countries). Map rendering:
[D3](https://d3js.org/). Place search uses
[OpenStreetMap Nominatim](https://nominatim.org/).
