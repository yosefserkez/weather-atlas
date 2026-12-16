# Weather Atlas

Explore the weather on the same calendar day across decades. Pick a place and date to see how often it froze or snowed, find the hottest and wettest years, and compare individual days in the historical record back to 1940.

[Open Weather Atlas](https://tools.yosefserkez.com/weather-atlas)

[![Weather Atlas with the New York City skyline and a chart of December 8 highs and lows from 1940 to 2025](assets/weather-atlas-social.jpg)](https://tools.yosefserkez.com/weather-atlas)

## Explore the dashboard

- Start with today’s date in New York City, search for a city or ZIP code, or allow the browser to use your location. The top of the page shows current conditions independently of the historical date.
- Pick a month and day or step through dates with the arrows. February 29 compares leap years only.
- Click a record card to jump to that year in the sortable history table. Switch between temperature, precipitation and snowfall, and sunshine charts.
- Choose °F or °C to change temperature, precipitation, and wind units together. Export the table as CSV, or share a link to the location, date, units, chart, and selected year. Shared links include the location coordinates.
- Use the sun or moon button to change between light and dark mode. The first visit follows your device.

## Run locally

Weather Atlas uses HTML, CSS, and vanilla JavaScript. From a terminal with Git and Python 3 installed, run:

```sh
git clone https://github.com/yosefserkez/weather-atlas.git
cd weather-atlas
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). The static files run directly in the browser without a build step or API key.

## Where the numbers come from

**Historical weather.** The browser requests daily weather in short windows around the selected date, grouped across several years per request. Recent years appear first, and loading continues automatically back to 1940. New York City has a bundled archive. Other locations reuse windows saved in the visitor’s browser, so nearby date selections can often use data already downloaded. [Open-Meteo historical weather API](https://open-meteo.com/en/docs/historical-weather-api)

**Station fallback.** If the archive is rate-limited or unreachable, the app checks up to two NOAA stations within 50 km for missing years. NOAA rows are marked in the table, and CSV exports identify the source. A dash means the measurement is unavailable. Record cards show how many years contributed to that metric. [NOAA GHCN-Daily dataset](https://doi.org/10.7289/V5D21VHZ)

**Photography.** Location photos come from Wikimedia Commons. Open the photo’s info button for its credit and license. The bundled NYC skyline and social preview use a cropped photograph by King of Hearts. [Original photograph](https://commons.wikimedia.org/wiki/File:Lower_Manhattan_from_Jersey_City_November_2014_panorama_1.jpg) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)

## Deployment

The live site is [tools.yosefserkez.com/weather-atlas](https://tools.yosefserkez.com/weather-atlas). The `tools/` folder of the private `yosefserkez/yosefserkez` repository builds and deploys it to Cloudflare. That build copies the `main` branch of this repository. A push to `main` does not update the live site. To update it, push to `main`, then deploy from `tools/`.

GitHub Pages also publishes `main` at [yosefserkez.github.io/weather-atlas](https://yosefserkez.github.io/weather-atlas/). Each push to `main` updates that copy.

Keep all asset and data paths relative. The site must work at any base path.

The shared-link preview is a static image at [assets/weather-atlas-social.jpg](assets/weather-atlas-social.jpg). The Open Graph tags in [index.html](index.html) refer to it.

## License

The code is open source under the [MIT License](LICENSE). Photos, weather data and the bundled Chart.js library keep their own licenses.
