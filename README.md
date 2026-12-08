# PaperTrail

**Print true-scale A4 map sheets for any route.**

Print **true-scale topographic map sheets on plain A4 paper**, straight from your browser. Plan a route, then step along it sheet by sheet, with overlap, numbering, magnetic-north lines and water sources marked. You end up with a paper map set that works when your phone doesn't.

It's one HTML file. There's no build step, no account and no API key.

> **🤖 AI-assisted project.** This tool and its documentation were written with help from Claude (Anthropic). A human reviewed every change and tested it by printing real sheets. See [AI assistance](#ai-assistance).

---

## Features

- **True scale on paper:** 1:25,000, 1:50,000 or 1:100,000 when printed at 100%.
- **A4 landscape or portrait,** with a footer showing the sheet number, title, scale, declination and date.
- **Topo or street base map:** OpenTopoMap (contours, trails) or OpenStreetMap.
- **Magnetic-north lines:** red dashed lines at your local declination, so you can take compass bearings without doing the maths.
- **Sheet stepping:** the arrow buttons move exactly one sheet with 1 cm overlap and number the sheets automatically.
- **Route builder:** a fastest driving route or a walking route through your own via points, with distance and time.
- **GPX in and out:** load a GPX track, or save the route (plus your pins as waypoints) as GPX for phone apps.
- **Springs & POIs:** springs, drinking water, wells, shelters, huts, shops and fuel from OpenStreetMap.
- **Pins:** mark your own points (a spring missing from the map, a meeting point) with a label.
- **Remembers your work:** route, pins, title and view are saved in your browser (localStorage) only.

## Quick start

**Option A: GitHub Pages (recommended)**

1. Fork this repo.
2. Go to *Settings → Pages* and deploy from the `main` branch, root folder.
3. Open `https://<your-user>.github.io/papertrail/`.

**Option B: run it locally**

```bash
git clone https://github.com/<your-user>/papertrail.git
cd papertrail
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` by double-click (`file://`) also works. Some tile servers expect a normal web origin, though, so if tiles come up blank, use one of the options above.

## Tutorial

The full walkthrough is in **[TUTORIAL.md](TUTORIAL.md)**: building routes, stepping sheets, Chrome print settings, checking the scale with a ruler, and using a compass with the magnetic-north lines.

The short version:

1. **Route row:** type `lat,lon; lat,lon; …`, pick car or foot, then click **Build route**.
2. Click **Go to route start**, then choose the scale and orientation.
3. Click **Print sheet**. Set the scale to **Custom 100** and tick **Background graphics**.
4. Press the arrow that follows the red line, then print again. Repeat until the end of the route.
5. Check the first sheet: at 1:50,000, **1 km = 2 cm**.

## Data sources and usage policies

Everything is loaded live from free community services. Please use them gently: print your sheets, don't scrape.

| What | Service | Licence / policy |
|---|---|---|
| Topo tiles | [OpenTopoMap](https://opentopomap.org) | CC-BY-SA, © OpenStreetMap contributors, SRTM |
| Street tiles | [OpenStreetMap](https://www.openstreetmap.org) | ODbL, [tile usage policy](https://operations.osmfoundation.org/policies/tiles/) |
| Place search | [Nominatim](https://nominatim.org) | [usage policy](https://operations.osmfoundation.org/policies/nominatim/) (max 1 request/s) |
| Car routing | [OSRM demo server](https://project-osrm.org) | demo use only, no heavy use |
| Foot routing | [routing.openstreetmap.de](https://routing.openstreetmap.de) | FOSSGIS, fair use |
| Springs & POIs | [Overpass API](https://overpass-api.de) (+ mirrors) | fair use; the tool only queries the current sheet |
| Map library | [Leaflet 1.9.4](https://leafletjs.com) via cdnjs | BSD-2-Clause |

The attribution line is printed in the footer of every sheet. Keep it there if you share printed maps.

## Privacy

- No accounts, no analytics, no API keys, no backend.
- Your route, pins and settings stay in **your browser's localStorage**.
- The map view is sent to the services above, as with any web map: tile coordinates, search text, route points, and the current sheet's bounding box for POIs.
- `.gitignore` excludes `*.gpx`, so your personal routes don't end up in a public repo by accident.

## Limitations

- **OpenStreetMap is incomplete.** Many village springs and fountains are unmapped, so treat POIs as a minimum and add your own pins.
- **Routing comes from free demo servers.** It can be slow or temporarily down. If **Build route** fails, retry, or plan the route in another app and use **Load GPX**.
- **Declination changes slowly over time** and varies by place. Look up your current value on NOAA's [magnetic field calculator](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml). The default of **6° E** suits Bulgaria around 2026.
- **The scale is exact only when printed at 100%** with no "fit to page". Always check one sheet with a ruler.
- **Not a substitute** for official topographic maps, local knowledge, or emergency services.

## AI assistance

This project is **AI-assisted**:

- The code (`index.html`) and docs were drafted with **Claude** (Anthropic) in a conversation, then iterated on from real print tests (layout centring, footer fit, scale checks).
- A human decided the features, ran the tool, printed and measured sheets, and reviewed the result before publishing.
- Mistakes are still possible. Issues and pull requests are welcome.

## License

[MIT](LICENSE) for the code. Map data and tiles keep their own licences (see the table above).
