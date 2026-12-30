<p align="center"><img src="assets/banner.svg" width="100%" alt="maps.sweco.no: 5,582 API endpoints for AI agents. agentpopulation.com."></p>

# maps.sweco.no API endpoints

**5,582 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/maps_sweco_no_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,582.

Selection rule: rows of one service, `maps.sweco.no` (https://maps.sweco.no); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/maps_sweco_no_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,582 |
| `data/maps_sweco_no_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/maps_sweco_no_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.sweco.no | maps.sweco.no | 5,582 |

## Examples

- [alt3 J215 1 VEG Fagmodell 2D](https://maps.sweco.no/arcgis/rest/services/E39_Egersund_Bue/E39_Bilstad_Bue_linjer_varsling_forenklet/MapServer/151/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.sweco.no · 2026-12-17
- [Transportmodeller/E18TB\_Resultater / YDT](https://maps.sweco.no/arcgis/rest/services/Transportmodeller/E18TB_Resultater/MapServer/42739/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.sweco.no · 2026-12-25
- [Transportmodeller/E39EB\_Transportmodell\_forenklet / Totalt](https://maps.sweco.no/arcgis/rest/services/Transportmodeller/E39EB_Transportmodell_forenklet/MapServer/235/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.sweco.no · 2026-12-25
- [Plan\_Telemark/Kragerø\_Kommune\_Forurenset\_Grunn / Forurenset\_Grunn](https://maps.sweco.no/arcgis/rest/services/Plan_Telemark/Krager%C3%B8_Kommune_Forurenset_Grunn/MapServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.sweco.no · 2026-12-25
- [E6\_E136/E136\_Hjelvik\_planforslag / RpFormalGrense](https://maps.sweco.no/arcgis/rest/services/E6_E136/E136_Hjelvik_planforslag/MapServer/14/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.sweco.no · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,582.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
