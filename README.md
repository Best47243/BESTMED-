# BestMed Tower – Rooftop PV 3D Simulation (SOE ENGINEERING)

Interactive 3D simulation of the 115.7 kWp elevated PV canopy on BestMed Tower (hospital), Gulan St, Erbil
(178 × LONGi 650 W, 15° tilt, facing 161°, lowest panel edge 2.50 m, 100 kW inverter – TBC).

* `index.html` – start page: animated SOE ENGINEERING logo, then **Enter** (button or Enter key).
* `simulation.html` – the 3D simulation, six modes:
  * **Sun & power** – real sun path for any day and hour, live AC power by row, panel temperature, day chart.
  * **Shading** – every panel coloured by direct sunlight lost (3D, 144 half-cells per panel, bypass diodes, 3 sun positions per hour, every hour of the year); yearly shading map and loss by row.
  * **Energy & savings** – yearly and monthly electricity, building consumption slider, Runaki business tariff (185 IQD/kWh), bill saved, 25-year totals, payback from your project cost.
  * **Generator & backup** – grid outages, generator rating, diesel price; PV-generator controller with 30 % minimum generator load; diesel and cost saved.
  * **Structure** – frames only, labels, end frame, under the canopy, side elevation, save image.
  * **Dust & cleaning** – dust build-up by month, cleaning animation, energy and money lost.

Works on phones (bottom panel that can be hidden, touch orbit / pinch zoom, full-screen button) and computers.
Everything is static HTML/JavaScript – no build step, no server code, no internet libraries.

## Publish with GitHub Pages (same as Future City Villa)
1. On GitHub (account `best47243`) create a new **public** repository named exactly **`BestMed-Tower`**.
2. Upload **all files and folders of this zip to the root of the repository**
   (`index.html`, `simulation.html`, `README.md`, `.nojekyll`, the `js` and `assets` folders).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose **main** and **/ (root)**, **Save**.
4. After about one minute the site is live at **https://best47243.github.io/BestMed-Tower/** – the address in `BestMed_Tower_QR.png`.
   If you use another repository name, the address changes and a new QR code is needed.

Add `?lite` to the address for older phones and computers.

## Basis and open items
* Weather: Erbil typical year, Solargis-based average-day dataset (same as Future City Villa, 6 km away); GHI 1,892 kWh/m²/yr.
* Plane irradiation 2,051 kWh/m²/yr; yield 1,613 kWh/kWp; PR 78.7 %; 186,640 kWh/yr in year 1; shading loss 2.1 %.
* Roof, building and generator-room sizes are estimates from satellite imagery – **TBC by site survey**.
* Inverter make/size, generator rating, outage pattern and building consumption – **TBC**.
* Wind-load / structural check of frames, fixings, foundations and existing roof required before fabrication.
