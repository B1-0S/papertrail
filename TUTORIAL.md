# PaperTrail tutorial: printing a paper map set for a route

This walkthrough takes you from nothing to a numbered set of A4 sheets for a route, ready for a ziploc bag and a compass.

---

## 1. Open the tool

Open `index.html` through GitHub Pages or a local server (see the README). Chrome or Edge give the most predictable printing.

The screen has three parts:

- **Top toolbar:** search, scale, orientation, base map, sheet arrows, sheet number, title, declination, pins, GPX, POIs, print.
- **Route row:** the routing mode, your route points, **Build route** and **Save GPX**.
- **The sheet:** a white A4 page. What you see is exactly what prints.

## 2. Make the route

You can make it in the tool, or bring a GPX file from another app.

### Build it in the tool

1. Pick the mode:
   - **Paved – fastest (car):** the quickest road route.
   - **Mountain – on foot:** walking routing that prefers paths and tracks.
2. Type the points as `lat,lon`, separated by `;`, in order from start to end:
   ```
   42.6977,23.3219; 42.1354,24.7453
   ```
   Add **via points** in the middle to force the route through a pass, a valley or a village. In Google Maps, right-click any spot and click the coordinates to copy them.
3. Click **Build route**. The red line appears, with the distance and an estimated time.
4. Click **Save GPX** to keep a copy for phone apps. Your pins go in as waypoints.

> Tip: make **two routes**, a fast paved one and a back-roads or mountain one in case main roads are closed. Build, save and print each one separately.

### Or load one

Click **Load GPX route** and choose a `.gpx` file from any planning app.

## 3. Set up the sheet

| Setting | Overview set | Detailed set |
|---|---|---|
| Scale | 1:100,000 | 1:50,000 (or 1:25,000) |
| Base map | Streets (OSM) | Topo (OpenTopoMap) |
| Orientation | match the route's main direction | same |
| Springs & POIs | off | **on** |

- **Orientation:** use **Landscape** when the route runs mostly east–west and **Portrait** when it runs north–south. The right choice means fewer sheets.
- **Title:** this is printed in the footer, e.g. "Route B – mountain".
- **Decl.:** your magnetic declination in degrees east. Use a negative number for west.

Sheet coverage at each scale:

| Scale | Landscape sheet covers | 1 km on paper |
|---|---|---|
| 1:25,000 | ~6.9 × 4.5 km | 4 cm |
| 1:50,000 | ~13.9 × 9.1 km | 2 cm |
| 1:100,000 | ~27.7 × 18.1 km | 1 cm |

## 4. Step along the route

1. Click **Go to route start**. The sheet centres on the start at your chosen scale, and the sheet number resets to 1.
2. Drag the map if you want the start nearer one edge, so more of the route fits.
3. **Print** (see the next section).
4. Press the **arrow** pointing where the red line leaves the sheet. The map moves exactly one sheet, keeping **1 cm of overlap**, and the sheet number goes up by one.
5. Repeat until the end of the route.

Write the sheet numbers on a small overview (your 1:100k sheet works well) so you know which sheet comes next.

## 5. Print settings (Chrome / Edge)

| Option | Set to |
|---|---|
| Paper size | **A4** |
| Margins | Default or None (the tool centres the sheet itself) |
| Scale | **Custom → 100** (never "Fit to page") |
| Background graphics | **On** |
| Headers and footers | **Off** |

**Test first:** choose "Save as PDF", check it, then print.

## 6. Check the scale with a ruler

Every sheet has a scale bar in the bottom-left corner. On the first printed sheet:

- At 1:50,000, **1 km must measure 2 cm**, so a 2 km bar is 4 cm.
- If it's off, the printer or the browser rescaled the page. Recheck **Scale = 100** and turn off any "fit" options in the printer driver.

## 7. Springs, shelters and pins

- Click **Springs & POIs**. Dots load for the current sheet and reload when you step to the next one:
  - 🔵 **water:** springs, drinking water, wells
  - 🟤 **shelter:** shelters, huts
  - 🟢 **supplies:** shops, fuel
- If you see *"POIs failed"*, the free Overpass servers are busy. The tool already tries three mirrors, so wait a minute and click again.
- **Add pins** for anything missing: click the map and type a label. Click a pin to delete it. Pins print and are saved in your browser.

## 8. Using the magnetic-north lines with a compass

The red dashed lines point to **magnetic north**, already corrected for your declination. Grid or true north is the top of the sheet.

**To take a bearing from the map:**

1. Put the compass baseplate edge along your path, with the direction arrow pointing where you want to go.
2. Turn the compass dial until its orienting lines are **parallel to the red dashed lines**, with N toward the top of the sheet.
3. Hold the compass flat, then turn your body until the **red end of the needle** sits inside the orienting arrow.
4. Walk where the direction arrow points.

No adding or subtracting is needed, because the lines already include the declination.

**Without the lines**, with an east declination: going from map to compass, **subtract** the declination; going from compass to map, **add** it. "East is least."

## 9. Make it last

- Use a **laser printer** if you can. Inkjet runs when it gets wet.
- Keep sheets in **ziploc bags** or laminate them.
- Keep a **pencil** for notes: water found, blocked tracks.
- Keep the same route on your phone as a backup: import the GPX into your offline map app.

## Troubleshooting

| Problem | Fix |
|---|---|
| Blank tiles | Serve over http(s) (GitHub Pages or `python -m http.server`), not `file://` |
| Sheet prints shifted or cut | Scale = Custom 100; reload the page (F5) after changing orientation |
| Wrong scale on paper | Turn off "fit to page" in both the browser and the printer driver |
| Build route fails | Free demo server busy. Retry, or plan elsewhere and **Load GPX** |
| POIs failed | Overpass busy. Retry in a minute; zoom in if it says "Zoom in for POIs" |
