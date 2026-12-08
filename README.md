# Gabon — OpenStreetMap places and cities

The named places and the cities of **Gabon** (GA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 8,372 places in 1 part(s) of this repository
- 1,285 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **33 towns** and 1,232 smaller settlements, 1,285 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Akanda | city | 0.5164 | 9.3882 |
| Bitam | city | 2.0786 | 11.4944 |
| Booué | city | -0.1016 | 11.9482 |
| Franceville | city | -1.6344 | 13.5895 |
| Gamba | city | -2.7201 | 10.0189 |
| Koulamoutou | city | -1.1341 | 12.4673 |
| Lambaréné | city | -0.6943 | 10.2236 |
| Lastoursville | city | -0.8104 | 12.7304 |
| Libreville | city | 0.4087 | 9.4419 |
| Lékoni | city | -1.5846 | 14.2651 |
| Makokou | city | 0.5619 | 12.8525 |
| Mayumba | city | -3.4316 | 10.6546 |
| Moanda | city | -1.5548 | 13.2219 |
| Mouila | city | -1.8627 | 11.0587 |
| Ndjolé | city | -0.1838 | 10.7658 |
| Okondja | city | -0.6532 | 13.6793 |
| Owendo | city | 0.3208 | 9.4953 |
| Oyem | city | 1.5998 | 11.5751 |
| Port-Gentil | city | -0.7152 | 8.7788 |
| Tchibanga | city | -2.9171 | 10.9956 |
| Aboumi | town | -0.6582 | 14.1373 |
| Akam Essatouk | town | 1.8068 | 11.4261 |
| Akiéni | town | -1.1726 | 13.8753 |
| Bakoumba | town | -1.8257 | 13.0102 |
| Bifoun | town | -0.2514 | 10.4148 |
| Bongoville | town | -1.6458 | 13.8600 |
| Boumango | town | -2.2267 | 13.6135 |
| Cocobeach | town | 1.0056 | 9.5842 |
| Fougamou | town | -1.2165 | 10.5914 |
| Guiétsou | town | -2.1885 | 10.6684 |
| Iboundji | town | -1.2200 | 11.8215 |
| Kango | town | 0.1910 | 10.0870 |
| Lébamba | town | -2.2125 | 11.4706 |
| Mabanda | town | -2.8270 | 11.5300 |
| Malinga | town | -2.4552 | 12.1670 |
| Mandji | town | -1.7058 | 10.3887 |
| Mbigou | town | -1.8961 | 11.9095 |
| Medouneu | town | 1.0180 | 10.7962 |
| Mimongo | town | -1.6252 | 11.6004 |
| Minvoul | town | 2.1523 | 12.1332 |
| Mitzic | town | 0.7826 | 11.5486 |
| Moabi | town | -2.4452 | 10.9239 |
| Mounana | town | -1.3833 | 13.1565 |
| Mékambo | town | 1.0150 | 13.9565 |
| Ndendé | town | -2.3963 | 11.3581 |
| Ndougou | town | -1.6542 | 9.6663 |
| Ndzomoe | town | -0.0697 | 9.4342 |
| Ngouoni | town | -1.4963 | 13.7922 |
| Ntoum | town | 0.3913 | 9.7589 |
| Nzenzélé | town | -2.2518 | 11.7066 |
| Omboué | town | -1.5744 | 9.2606 |
| Popa | town | -1.6026 | 12.3046 |
| Sindara | town | -1.0395 | 10.6615 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
