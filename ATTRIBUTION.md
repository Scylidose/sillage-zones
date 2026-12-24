# Attribution

The boundary data in this repository is derived from:

- **OpenStreetMap** — hydrography (water masks), parks, and restricted areas
  (airports, military zones, prisons), queried through the Overpass API.
  © OpenStreetMap contributors, available under the
  [Open Database License](https://opendatacommons.org/licenses/odbl/) (ODbL).
- **Données ouvertes de la Ville de Montréal** — arrondissement boundaries.
- **Données Québec / Statistics Canada** — municipal boundaries.
- **NYC Open Data** (NYC Department of City Planning) — New York's 2020
  Neighborhood Tabulation Areas, and the boroughs drawn as their union.

Two files say what stands inside a territory, and come from **OpenStreetMap**
too (same licence), read from the [Geofabrik](https://download.geofabrik.de/)
extracts:

- `utilities.json.gz` — practical places: drinking water, toilets, shelters,
  benches, viewpoints, shops, cafés, restaurants, lodging, artworks, memorials,
  book exchanges and remarkable trees.
- `transit.json.gz` — public transport lines with their stops, and the metro map.

Two files describe rather than delimit, and come from Wikimedia:

- `zone-info.json` — each zone's item, names, population and area from
  **Wikidata**, available under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- `curiosities.json` — titles and coordinates of geolocated **Wikipedia**
  articles (French, English and Spanish), whose text is available under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); each entry
  links back to its article. Its `facts` (types, heritage status, state of use)
  come from **Wikidata**, under CC0.

Because these packs are a derived database of ODbL material, they are
distributed under the **ODbL** as well: you may copy, modify and redistribute
them, provided you attribute OpenStreetMap and keep any redistributed
derivative under the same licence.
