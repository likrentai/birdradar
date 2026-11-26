# Bird radar: one night of songbird migration over Europe

An animated map of the night of 17 to 18 October 2026, when songbirds left Scandinavia at dusk and rode a cold northerly wind to the Low Countries and south west France, seen by European weather radars.

**Live pages**

Animated map: https://likrentai.github.io/birdradar/

Case study: https://likrentai.github.io/birdradar/case-study.html

Case study as PDF: https://likrentai.github.io/birdradar/case-study.pdf

## What this project shows

Weather radars record birds as well as rain. Using six weeks of bird profiles from 67 European weather radars (26 September to 7 November 2026), this project picks out the biggest night of the autumn and asks when the birds take off, where they arrive, and how much the wind decides whether they fly at all.

The short answer: on 17 October 2026 the typical radar saw 4.8 times its usual autumn night, along the western route from Sweden and Norway over Denmark and the Low Countries to Mont-de-Marsan in south west France. At 27 radars the birds took off about 15 minutes after dusk, 4.7 minutes later for every degree further west, so the departures moved west with the sunset; 14 other radars saw birds arrive 65 to 295 minutes after dusk. Across the season, nights with a headwind were 22% of all radar nights but carried only 5% of the birds; tailwind nights, just as common, carried 41%.

The page shows:

1. **Birds** as glowing particles with trails of their recent flight, brighter where a radar saw more birds than on its typical night.
2. **Wind** at about 750 m (weather model) as faint dashes sliding along the wind.
3. **Dusk** as a soft edge sweeping west; birds take off behind it.
4. **Offshore wind farms** that light up when a strong stream of birds passes, and city lights as context.
5. A chart of the share of radars with at least twice their typical night, every 15 minutes; chapters for departures, arrivals and the whole network; and a "Typical night" view for comparison.

## An honest note on the data

- Radars cannot tell species apart, or even birds from insects with certainty. The densities assume a target the size of a small songbird, so "birds" means **songbird equivalents**.
- Insect-like targets were removed with a simple test: targets must fly at least 5 m/s faster than the model wind (their own airspeed). The test is rough; some large insects pass and some slow birds are removed. 60% of the night flow was kept as bird-like, and seven radars that mostly saw insect-like targets were left out.
- Radars count on different scales, so each radar is compared with **its own typical night** (the median of its counted nights this season), not added up in absolute numbers.
- 65 of 150 radars, including almost all of France and Germany, had almost no usable bird data in the 2026 processing. The map draws birds only within about 200 km of a radar with data and leaves the rest dark rather than inventing birds; the model wind runs across the gap. Iceland and three Portuguese island radars lie outside the map and are left out of every number.
- Many radars store three scans under one 15 minute time stamp; these are averaged, not summed.
- The wind comes from the ECMWF IFS model via Open-Meteo, not from the radars. In the far north the tracks run east and south east with a strong westerly wind; the data cannot tell birds pushed off course from targets carried by a wind the model gets wrong at their height.
- City lights are shown as context only; the radars cannot measure how light affects the birds.

## Files

| Path | What it is |
|---|---|
| `00adownload.ipynb` to `00ddownload.ipynb` | Download the radar bird profiles from the Aloft bucket in four parts (5,801 daily files, about 1.1 GB), each safe to stop and restart |
| `01nights.ipynb` | Reads the profiles, removes duplicate scans, works out the flow of birds per night and each radar's typical night |
| `02night.ipynb` | The night of 17 to 18 October on the 15 minute clock: dusk, take off and peak at each radar |
| `03weather.ipynb` | Wind, rain, cloud and temperature at each radar from Open-Meteo; wind classes for every radar night |
| `03blayers.ipynb` | Wind on a 1 degree grid for the map, and offshore wind farms from EMODnet |
| `04birdcheck.ipynb` | Removes insect-like targets (own airspeed below 5 m/s) and redoes the main results on bird-like flow |
| `05basemap.ipynb` | Land, coastlines (Natural Earth) and night lights (NASA Black Marble 2016) for the map |
| `06webdata.ipynb` | Writes the JSON files the page reads (`docs/data`, 1.4 MB) |
| `07wave.ipynb` | Checks the dusk wave, the dawn burst and the drift in the far north on bird-like flow |
| `08casestudy.ipynb` | Case study charts; prints every number quoted in the text and checks it against the page data |
| `data/clean/` | Tidy tables made by the notebooks (CSV). The large profile and hourly weather tables and the map layers are not included; the notebooks rebuild them, and the map layers are in `docs/data` in their web form |
| `docs/index.html` | The animated page (plain HTML and JavaScript on a canvas, no libraries) |
| `docs/case-study.html`, `docs/case-study.pdf` | The case study |
| `docs/data/` | The data files the page reads |
| `docs/fonts/`, `docs/images/` | Fonts and case study pictures |

## How to run it

1. Create an environment with Python 3.12 and install the packages: `pip install -r requirements.txt`.
2. Run the notebooks in order, 00a to 08. They download what they need the first time: the radar profiles from the Aloft bucket (`00a` to `00d`), weather from the Open-Meteo API (`03weather`, `03blayers`), wind farms from EMODnet (`03blayers`), Natural Earth and the NASA night lights image (`05basemap`) and the chart font (`08casestudy`). Downloads are saved under `data/raw`, which is not part of this repository.
3. To view the page, run `python -m http.server 8000` in the `docs` folder and open http://localhost:8000 (opening `index.html` as a file cannot read the data). URL options for still frames: `?view=dep|arr|all&t=19:00&paused=1`.

## Credits

- Bird profiles: Aloft data repository (https://aloftdata.eu), CC0. Desmet, P., Shamoun-Baranes, J., Kranstauber, B. et al. (2025). Biological data derived from European weather radars. Scientific Data 12, 361. https://doi.org/10.1038/s41597-025-04641-5
- We acknowledge the European Operational Program for Exchange of Weather Radar Information (EUMETNET/OPERA) for providing access to European radar data, facilitated through a research-only license agreement between EUMETNET/OPERA members and ENRAM.
- Weather data by Open-Meteo.com (https://open-meteo.com/), CC BY 4.0. Zippenfenig, P. (2023). Open-Meteo.com Weather API. Zenodo. https://doi.org/10.5281/zenodo.7970649. Model: ECMWF IFS.
- Offshore wind farms: EMODnet Human Activities, Energy, Wind Farms (https://emodnet.ec.europa.eu/en/human-activities), and its primary sources.
- Land and coastlines: Made with Natural Earth (https://www.naturalearthdata.com), public domain.
- Night lights: NASA Earth Observatory images by Joshua Stevens, using Suomi NPP VIIRS data from Miguel Román, NASA GSFC (Black Marble 2016).
- Studies cited in the case study: Bauer, S. et al. (2026), Bird migration and wind-energy production across Western Europe, Nature Sustainability, https://doi.org/10.1038/s41893-026-01853-4; Van Doren, B. M. et al. (2017), High-intensity urban light installation dramatically alters nocturnal bird migration, PNAS 114, 11175.
- Fonts: Bricolage Grotesque and Newsreader, SIL Open Font License.

## Licence

Code: MIT (see `LICENSE`). Tables made by this project in `data/clean` and `docs/data`: CC BY 4.0, credit "Lik Ren Tai", as they combine Aloft data (CC0) with Open-Meteo weather data (CC BY 4.0). The wind farm outlines (`docs/data/windfarms.json`) stay under EMODnet's terms, the land and coastlines (`docs/data/basemap.json`) are public domain, and the night lights image (`docs/data/lights_europe.jpg`) follows NASA's media guidelines. The fonts stay under their own licence.

This is an independent project, not affiliated with or endorsed by Aloft, EUMETNET/OPERA, ENRAM, Open-Meteo, ECMWF, EMODnet or NASA.

Lik Ren Tai, November 2026
