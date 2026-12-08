# Belgium — OpenStreetMap places and cities

The named places and the cities of **Belgium** (BE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 190,531 places in 16 part(s) of this repository
- 15,584 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **15 cities**, **359 towns** and 15,210 smaller settlements, 15,584 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aalst | city | 50.9383 | 4.0392 |
| Antwerpen | city | 51.2211 | 4.3997 |
| Brugge | city | 51.2086 | 3.2268 |
| Bruxelles - Brussel | city | 50.8467 | 4.3525 |
| Charleroi | city | 50.4116 | 4.4445 |
| Gent | city | 51.0538 | 3.7250 |
| Hasselt | city | 50.9304 | 5.3378 |
| Kortrijk | city | 50.8276 | 3.2660 |
| Leuven | city | 50.8792 | 4.7012 |
| Liège | city | 50.6451 | 5.5736 |
| Mechelen | city | 51.0281 | 4.4803 |
| Mons | city | 50.4550 | 3.9520 |
| Namur | city | 50.4665 | 4.8662 |
| Oostende | city | 51.2259 | 2.9195 |
| Tournai | city | 50.6056 | 3.3878 |
| Aalter | town | 51.0839 | 3.4485 |
| Aarschot | town | 50.9843 | 4.8364 |
| Aartselaar | town | 51.1333 | 4.3870 |
| Aiseau-Presles | town | 50.4164 | 4.5712 |
| Alken | town | 50.8755 | 5.3080 |
| Amay | town | 50.5498 | 5.3241 |
| Andenne | town | 50.4894 | 5.0965 |
| Anderlecht | town | 50.8391 | 4.3296 |
| Anderlues | town | 50.4078 | 4.2701 |
| Ans | town | 50.6529 | 5.5406 |
| Anzegem | town | 50.8325 | 3.4784 |
| Arendonk | town | 51.3202 | 5.0865 |
| Arlon | town | 49.6835 | 5.8168 |
| Asse | town | 50.9094 | 4.2016 |
| Assenede | town | 51.2276 | 3.7533 |
| Ath | town | 50.6311 | 3.7769 |
| Aubange | town | 49.5672 | 5.8045 |
| Auderghem - Oudergem | town | 50.8172 | 4.4271 |
| Aywaille | town | 50.4759 | 5.6763 |
| Baarle | town | 51.4426 | 4.9309 |
| Balen | town | 51.1708 | 5.1697 |
| Bastogne | town | 50.0023 | 5.7173 |
| Beaumont | town | 50.2355 | 4.2383 |
| Beauraing | town | 50.1103 | 4.9549 |
| Beauvechain | town | 50.7809 | 4.7717 |
| Beernem | town | 51.1406 | 3.3347 |
| Beerse | town | 51.3191 | 4.8564 |
| Beersel | town | 50.7661 | 4.3079 |
| Begijnendijk | town | 51.0194 | 4.7821 |
| Berchem | town | 51.1944 | 4.4330 |
| Berchem-Sainte-Agathe - Sint-Agatha-Berchem | town | 50.8649 | 4.2947 |
| Beringen | town | 51.0490 | 5.2267 |
| Berlaar | town | 51.1179 | 4.6575 |
| Berlare | town | 51.0252 | 4.0035 |
| Bertem | town | 50.8660 | 4.6306 |
| Beveren | town | 51.2126 | 4.2578 |
| Beyne-Heusay | town | 50.6221 | 5.6534 |
| Bilzen | town | 50.8708 | 5.5181 |
| Binche | town | 50.4103 | 4.1652 |
| Blankenberge | town | 51.3113 | 3.1323 |
| Blaton | town | 50.5010 | 3.6606 |
| Blegny | town | 50.6727 | 5.7252 |
| Bocholt | town | 51.1730 | 5.5776 |
| Boechout | town | 51.1636 | 4.4964 |
| Bonheiden | town | 51.0253 | 4.5484 |

The other 314 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
