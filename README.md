# Spain mosquito nowcast: data

Daily estimates of the probability that the tiger mosquito (*Aedes albopictus*) is reported through Mosquito Alert in
Spain, for Spain as a whole, for each autonomous community and province, and for each municipality where the species is
recorded, from 2018 on, and the files of the site's maps by municipality and at 1 km. This repository holds every
estimate published by the site [labs.mosquitoalert.com/spain-nowcast](https://labs.mosquitoalert.com/spain-nowcast/).
The site's own code is in [Mosquito-Alert/spain-nowcast](https://github.com/Mosquito-Alert/spain-nowcast). The site is
a preview: it is still being built, and the files below may change. They are written again every day. AEMET's station
record runs a few days behind, so the days after its last day, and the six days ahead, are provisional: they are
estimated from the municipal forecasts of the Agencia Estatal de Meteorología (AEMET) until the record reaches them, and
they are in a file of their own. The model is fitted again every week, on Sunday evenings, with the newest reports and
sampling effort; each new fit recalculates the estimates of every year since 2018, so earlier values can change slightly
from one week to the next.

This is the second generation of Mosquito Alert's estimates for Spain. The first, made with another model, stays at
[labs.mosquitoalert.com/MosquitoAlertES](https://labs.mosquitoalert.com/MosquitoAlertES/).

The estimates come from a model of the reports of Mosquito Alert's participants across Spain since 2018 (the
mainland, the Balearic and Canary Islands, Ceuta and Melilla), built as the Mosquito Alert model of the article *Nowcasting,
Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making* (Palmer et al., [preprint](https://doi.org/10.64898/2026.12.19.775505)) and
of the Girona mosquito nowcast, with the weather in it. Each report of the tiger mosquito, identified by
the project's experts or, with high confidence, by its AI, and counted at most once per participant, municipality and
week, is set against places and days drawn in proportion to the participants' expected sampling effort (where and when
they are expected to be using the app). The model weighs the land cover of each place (CORINE Land Cover 2018, 100 m),
its municipality and its neighbours, its province in each year, the week of the year, and the weather: the day's mean
temperature and relative humidity, and the mean temperature, relative humidity and rain of the 30 days to that day,
each from the nearest of AEMET's stations that measured it that day, at the centre of each municipality's built-up
areas. A municipality's daily value is the mean over its built-up 100 m squares (over all of them where it has none);
a province's, an autonomous community's and Spain's are the means over their municipalities with a value, weighted by
their built-up areas. Each value has a 90% interval from 100 draws of the model's posterior distribution.

## The files

Everything is plain CSV or JSON, but for the maps' images (PNG) and GeoTIFFs. Dates are days in Spain. Values are
rounded to three significant digits.

| File | What it holds |
|---|---|
| `data/latest.json` | What the files hold: the model (`variant`), the day they were written (`issue_date`), the last day with an estimate from the station record (`last_day`), the provisional days (`provisional`: their first and last days, `first_day` and `last_day`, the source of their weather, `source`, and the day the newest forecast used was issued, `forecast_issued`; null when there are none), the years (`years`), the years with each municipality's days (`muni_daily_years`), the day the model was fitted (`fitted`) and the last day of the reports it was fitted to (`reports_to`). |
| `data/areas.csv` | The areas, by code (`area`), with their kind (`type`: `spain`, `ccaa` or `province`) and name (`name`): Spain (`ES`); the autonomous communities and the autonomous cities of Ceuta and Melilla, by their NUTS 2 codes; and the provinces, by their NUTS 3 codes, the Balearic Islands as three islands (Mallorca, Menorca, and Eivissa i Formentera) and the Canary Islands as seven (El Hierro, Fuerteventura, Gran Canaria, La Gomera, La Palma, Lanzarote and Tenerife). |
| `data/series_areas_YYYY.csv` | The days of one year for each area (`area`, `date`): the probability of a report, the mean over the area's municipalities where the tiger mosquito is recorded that year, weighted by their built-up areas (`presence_mean`), with its 90% interval (`presence_q05`, `presence_q95`), and the number of those municipalities (`municipalities`). One file for each year since 2018. |
| `data/provisional_areas.csv` | The provisional days for each area, in the columns of `series_areas_YYYY.csv`: the days after the last day of the station record, to six days ahead, estimated from AEMET's municipal forecasts (for a day already past, the forecast issued that day), each municipality's forecasts corrected by their median difference from its stations over the record's last 14 days. Replaced every day; absent when there are none. |
| `data/series_municipalities_YYYY_NUTS.csv` | The days of one year, since 2026, for each municipality where the tiger mosquito is recorded, by its code (`muni`, INE's five digits), one file per province, named by the province's NUTS 3 code (Barcelona's: `series_municipalities_2026_ES511.csv`): the probability of a report over the municipality's built-up areas (`presence_mean`), with its 90% interval (`presence_q05`, `presence_q95`). A past year's files stay as they were in the middle of the following January. |
| `data/municipalities_YYYY.csv` | Every municipality of Spain (and the territories shared by several municipalities), by its code (`muni`), with its name, its province (`comarca`, the column's name on the Girona site) and the year (`year`): whether the tiger mosquito is recorded there by the end of the year (`in_range`), by a report confirmed by Mosquito Alert's experts (`confirmed_by`), and the year of its first such report (`first_year`); the probability of a report over the municipality's built-up areas, the mean over the year's days (`presence_mean`, with its 90% interval `presence_q05`, `presence_q95`), and over all of it (`presence_all_mean`, `presence_all_q05`, `presence_all_q95`); the number of reports since 2018 (`reports`); and two flags, for a value that rests on fewer than 10 reports (`few_reports`) or on the reports of one or two participants (`few_participants`). A municipality where the tiger mosquito is not recorded has no value. The columns `first_year_reports` and `status`, used on the Catalonia and Girona sites, are empty here. One file for each year since 2018; a new year's is added in June. |
| `data/municipalities.csv` | The newest of those files. |
| `data/geo/municipalities.geojson` | The municipalities' outlines, simplified by up to 200 m, with their codes, names and provinces (`muni`, `name`, `comarca`) (Instituto Geográfico Nacional, CC BY 4.0). |
| `data/map_1000m_YYYY.png` | The 1 km map of each year since 2018 (a new year's is added in June), as the site draws it (Web Mercator), on one colour scale for every year; its bounds and colour scale are in `data/spatial.json`. |
| `data/map_1000m_YYYY.tif` | The 1 km map of each year since 2018 (a new year's is added in June), as a GeoTIFF (ETRS89 / LAEA Europe, on the European Environment Agency's 1 km grid): the probability of a report for each 1 km square, the mean over the year's days (band `presence_mean_YYYY`), the mean of the model's 100 m squares in it that lie in municipalities where the tiger mosquito is recorded that year; no value elsewhere. |
| `data/canarias/map_1000m_YYYY.png`, `data/canarias/map_1000m_YYYY.tif` | The same maps of the Canary Islands, in files of their own, so that no image spans the ocean between the islands and the rest of Spain; the site draws them in an inset. Their bounds are under each year's map in `data/spatial.json` (`insets`). A year in which no municipality of the islands is in the known range has no such files (so far, none: Mosquito Alert has no confirmed report of the tiger mosquito there). |
| `data/spatial.json` | What the municipalities' and the maps' files are, for each year (`by_year`; the newest year also at the top): the day the model was fitted, the days averaged, the last day of the reports and the colour scales; and, for the inset of the Canary Islands, its area (`insets`) and that of the rest of Spain (`main_bounds`). |

**The probability of a report**: the probability that a tiger mosquito is reported through Mosquito Alert at a place
on a given day, for the same participation everywhere (the sampling effort held constant). The article and the
[Barcelona mosquito nowcast](https://labs.mosquitoalert.com/barcelona-nowcast/) call it the probability of presence,
in the sense of a presence in Mosquito Alert's records, and it is on the same scale; the files keep that name
(`presence_*`). It is not the probability that there are any tiger mosquitoes at a place at all, and it is not a count
of mosquitoes: it is best used to compare places, days and seasons. A municipality has a value from the year of its
first report confirmed by Mosquito Alert's experts; the others have none, which does not mean that the mosquito is
absent. As more municipalities are added from year to year, an area's values compare best within a year. As in the
article, each year's overall level of reporting is left out: the years differ by their weather and season and by the
differences between provinces, not by their participation.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). The reports and the sampling effort are [Mosquito Alert](https://www.mosquitoalert.com/)'s. The
weather is that of the stations of the Agencia Estatal de Meteorología (© AEMET), from AEMET OpenData. The land cover
is CORINE Land Cover 2018 (© European Union, Copernicus Land Monitoring Service, European Environment Agency). The
municipalities' outlines are those of the Instituto Geográfico Nacional (© Instituto Geográfico Nacional, CC BY 4.0).

## How to cite

Mosquito Alert. Spain mosquito nowcast (preview). [labs.mosquitoalert.com/spain-nowcast](https://labs.mosquitoalert.com/spain-nowcast/).
The model follows the Mosquito Alert model of Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J,
Michaelakis A, Molina I, Bartumeus F. Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public
Health Decision-Making. Preprint, bioRxiv: [doi:10.64898/2026.12.19.775505](https://doi.org/10.64898/2026.12.19.775505).

## Funding

This project has received funding from the European Research Council (ERC) under the European Union’s Horizon 2020
research and innovation programme (Grant agreement No. 853271), and from the European Union's Horizon Europe
programme (E4Warning, 101086640). The content of this website represents the views of the author only and is his
sole responsibility. The European Commission does not accept any responsibility for the use that may be made of the
information it contains.
