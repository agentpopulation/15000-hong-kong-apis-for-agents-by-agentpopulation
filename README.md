<p align="center"><img src="assets/banner.svg" width="100%" alt="Hong Kong: 15,473 API endpoints for AI agents. agentpopulation.com."></p>

# Hong Kong API endpoints

**15,473 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 46 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Hong_Kong_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 15,473.

Selection rule: rows where `country` is `HK` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Hong_Kong_API_Endpoints_AgentPopulation_part01.csv.gz` | 15,473 |
| `data/Hong_Kong_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Hong_Kong_API_Services_AgentPopulation.csv` | 46 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Geospatial Lab (ArcGIS Online) | services4.arcgis.com | 7,292 |
| Chinese International School - InSo Department (ArcGIS Online) | services1.arcgis.com | 2,002 |
| www.censtatd.gov.hk | www.censtatd.gov.hk | 1,904 |
| Lingnan University (ArcGIS Online) | services8.arcgis.com | 1,816 |
| Esri China (Hong Kong) Ltd. (ArcGIS Online) | services3.arcgis.com | 501 |
| History Department, Hong Kong Baptist University (ArcGIS Online) | services2.arcgis.com | 311 |
| TWGHs Lo Kon Ting Memorial College (ArcGIS Online) | services4.arcgis.com | 201 |
| The Hong Kong Academy for Gifted Education (ArcGIS Online) | services4.arcgis.com | 179 |
| Holy Trinity College (ArcGIS Online) | services4.arcgis.com | 173 |
| HKUGA College (ArcGIS Online) | services4.arcgis.com | 158 |

## Examples

- [List and Information of Statutory Plans Gazetted](https://www.ozp.tpb.gov.hk/api/OZPStatistic?year=2019&quarter=1&type=xml) · www.ozp.tpb.gov.hk · 2026-12-16
- [CHP target](https://services8.arcgis.com/2rQ45ntRYmuX6ms0/arcgis/rest/services/CHP_target/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Lingnan University (ArcGIS Online) · 2026-12-17
- [WFN 100 meter](https://services4.arcgis.com/Owa3iGIt9ooJFTsi/arcgis/rest/services/WFN%20100%20meter/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Geospatial Lab (ArcGIS Online) · 2026-12-17
- [2021census s2474](https://services4.arcgis.com/Owa3iGIt9ooJFTsi/arcgis/rest/services/2021census_s2474/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Geospatial Lab (ArcGIS Online) · 2026-12-17
- [Braemar Hill](https://services1.arcgis.com/NaMZSgmLjNdJw1zl/arcgis/rest/services/my_neighbourhood_FCI/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Chinese International School - InSo Department (ArcGIS Online) · 2026-12-18

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 15,256, xml 141, csv 76.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
