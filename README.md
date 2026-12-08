# East Timor — OpenStreetMap places and cities

The named places and the cities of **East Timor** (TL), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 7,131 places in 1 part(s) of this repository
- 2,865 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **4 cities**, **54 towns** and 2,807 smaller settlements, 2,865 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Dili | city | -8.5537 | 125.5784 |
| Gleno | city | -8.7230 | 125.4360 |
| Likisá | city | -8.5898 | 125.3409 |
| Pante-Macassar | city | -9.2033 | 124.3697 |
| Aileu | town | -8.7254 | 125.5660 |
| Ainaro | town | -8.9967 | 125.5054 |
| Alas | town | -9.0203 | 125.7893 |
| Atabae | town | -8.8153 | 125.1551 |
| Atsabe | town | -8.9246 | 125.3978 |
| Baiquenelau | town | -8.6598 | 125.2112 |
| Balibó | town | -8.9687 | 125.0406 |
| Barique | town | -8.8466 | 126.0621 |
| Batugade | town | -8.9472 | 124.9726 |
| Baucau | town | -8.4789 | 126.4527 |
| Bauro | town | -8.4422 | 127.0060 |
| Bazartete | town | -8.6261 | 125.3833 |
| Besatoko | town | -9.4420 | 124.2985 |
| Bobonaro | town | -9.0343 | 125.3240 |
| Cailaco | town | -8.8995 | 125.2839 |
| Ermera | town | -8.7521 | 125.3956 |
| Fahi-Soi | town | -8.6663 | 125.6446 |
| Fatuberliu | town | -8.9456 | 125.8800 |
| Hatu-Builico | town | -8.8934 | 125.5187 |
| Hatólia | town | -8.8119 | 125.3179 |
| Iliomar | town | -8.7101 | 126.8267 |
| Kelikai | town | -8.5467 | 126.6038 |
| Laga | town | -8.4722 | 126.5970 |
| Laklubar | town | -8.7457 | 125.9103 |
| Laleia | town | -8.5382 | 126.1641 |
| Laulara | town | -8.6037 | 125.5944 |
| Letefoho | town | -8.8340 | 125.4261 |
| Liquidoe | town | -8.6916 | 125.6368 |
| Lolotoe | town | -9.1641 | 125.2707 |
| Lospalos | town | -8.5246 | 126.9973 |
| Maliana | town | -8.9896 | 125.2083 |
| Manatutu | town | -8.5108 | 126.0120 |
| Maubara | town | -8.6130 | 125.2062 |
| Maubisse | town | -8.8377 | 125.5978 |
| Metinaro | town | -8.5297 | 125.7410 |
| Nitibe | town | -9.3450 | 124.2298 |
| Ossu | town | -8.7378 | 126.3730 |
| Oé-Silo | town | -9.3482 | 124.3793 |
| Pássabe | town | -9.4629 | 124.3448 |
| Railaco | town | -8.6671 | 125.4294 |
| Remesiu | town | -8.6155 | 125.6663 |
| Same | town | -9.0045 | 125.6481 |
| Soibada | town | -8.8605 | 125.9367 |
| Somoco | town | -8.4276 | 127.0811 |
| Suai | town | -9.3149 | 125.2555 |
| Tilomar | town | -9.3405 | 125.1145 |
| Turiscai | town | -8.6424 | 125.5932 |
| Umanaruk | town | -8.5555 | 125.9188 |
| Vemasi | town | -8.5119 | 126.2115 |
| Vikeke | town | -8.8671 | 126.3666 |
| Vila Maumeta | town | -8.2664 | 125.6041 |
| Vinilale | town | -8.6429 | 126.3786 |
| Watulari | town | -8.8220 | 126.5326 |
| Zumalai | town | -9.1576 | 125.4503 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
