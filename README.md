# bashkortostan-admin-geodata
Geospatial dataset and administrative maps of the Republic of Bashkortostan down to the selsoviet (rural settlement) level with Bashkir, Russian, and English attributes (OKTMO/OKATO).

## 📂 Repository Structure

* **`Republic_Boundary/`** & **`Districts/`** — Manually assembled and verified polygons of the Republic of Bashkortostan, 54 municipal districts, and all 779+ rural/urban settlements, cross-checked against the official OKTMO/OKATO registry.
* **`Urban_Okrug/`** — Manually assembled and verified polygons of the 9 urban okrugs.
* **`Centers/`** — Point layer of administrative centers of districts and selsoviets *(based on OpenStreetMap data)*.
* **`Settlements/`** — Point and polygon layers of populated places across the republic *(based on OpenStreetMap data)*.
* **`Roads/`** — Base transport network layer *(based on OpenStreetMap data)*.
* **`Water/`** & **`Regions_Boundary/`** — Hydrography and external administrative borders *(based on OpenStreetMap data)*.
* **`Bashkortostan.pdf`** & **`Bashkortostan.png`** — High-resolution schematic administrative map of the Republic of Bashkortostan with Bashkir labels.

## 🗂 Attribute Schema

All primary administrative layers are projected in **`EPSG:3857`** (WGS 84 / Pseudo-Mercator) and include standardized multilingual attributes:

| Field | Type | Description |
| :--- | :--- | :--- |
| `oktmo` | String | Russian Classification of Territories of Municipal Formations (ОКТМО) |
| `okato` | String | Russian Classification of Objects of Administrative Division (ОКАТО) |
| `name_ru` | String | Official name in Russian |
| `name_ba` | String | Official name in Bashkir (`Башҡортса`) |
| `name_tr_ba` | String | Latin transliteration of the Bashkir name |
| `name_eng` | String | English name / transliteration |

## 📄 Data Sources & License

* **Maps, Visualizations & Compiled Administrative Tables:** Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).
* **Base Geodata (`Roads/`, `Settlements/`, `Centers/`, `Water/`, `Regions_Boundary/`):** Derived from OpenStreetMap contributors and licensed under the Open Database License (ODbL 1.0).
