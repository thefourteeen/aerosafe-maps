# AeroSafe Maps — Hyperlocal Air Quality, Clean-Air Routing & Agri-Climate Hub

**Made by Team JIVA** | Code4Climate Hackathon (December 2026)

AeroSafe Maps is an interactive, real-time web application built to turn invisible air quality risks, traffic congestion, urban tree canopy data, and downwind agricultural stress into actionable decisions on a live satellite map.

---

## Key Features

1. **Clean-Air Routing & Live Navigation**
   - Multi-mode support: **Drive**, **Cycle**, **Walk**, and **Metro / Transit**
   - Scores candidate routes using a combination of live AQI, tree canopy density, safety score, and traffic flow penalties
   - Departure window selector (`Now`, `+1h`, `+2h`, `+3h`) and priority modes (`Clean Air + Fast`, `Purest Air Only`, `Well-Lit Night Safe`)
   - Live GPS tracking with road snapping, 60fps smooth puck animation, turn-by-turn banner, voice guidance, and automatic off-route rerouting

2. **Tree-Adjusted AQI & Organized Zoom-Out Map**
   - Estimates local tree density (`trees/km²`) and canopy coverage alongside wind speed to adjust sector AQI
   - Live OpenStreetMap Overpass queries for mapped trees, parks, and forests
   - Zoom-adaptive AQI grid density (`8x8` zoomed in down to `3x3` zoomed out), dynamic circle sizing, and decluttered place labels with minimum pixel spacing

3. **Citizen Health & Pollution-Reduction Playbook**
   - Tailored advisories for **General Public**, **Elderly / Asthma**, and **Outdoor Workers**
   - Live atmospheric metrics (PM2.5, PM10, Ozone O₃, NO₂, UV Index, Heat Index, Humidity, Wind)
   - Nearest clean-air shelter & hydration point SOS routing
   - 48-hour air quality and weather forecast
   - Interactive **How to Reduce Air Pollution** daily action checklist

4. **AgriAir Shield (Agricultural Air-Climate Hub)**
   - Downwind ozone plume and crop stress monitoring across peri-urban belts (Ramanagara, Kolar, Devanahalli, Mandya)
   - Precision foliar spraying windows, drip irrigation adjustments (`ET₀`), and fungal risk alerts
   - Multilingual WhatsApp/SMS early-warning broadcast generator (**English**, **Kannada**, **Hindi**)

5. **Verified Rewards & Community Reporting**
   - Crowdsourced hazard pin dropping (smoke/burning, traffic jams, waterlogging, crop dust)
   - **Verification-first rewards flow**: Users start at `0 AeroPoints`, complete suggested events/activities, submit proof into the **Pending Verification Queue**, and unlock reward claims only after verification

6. **World Bank WDI PM2.5 Exposure Benchmarks (`EN.ATM.PM25.MC.M3`, 1990–2023)**
   - **India:** `54.05 µg/m³` (2023) vs. `51.20 µg/m³` (1990) | Series mean: `51.65 µg/m³`
   - **World Average:** `32.87 µg/m³` (2023) vs. `36.67 µg/m³` (1990) | Series mean: `35.71 µg/m³`
   - **2023 Highest:** Qatar (`107.76 µg/m³`), Saudi Arabia (`73.52 µg/m³`), Bangladesh (`69.25 µg/m³`)
   - **2023 Lowest:** Greenland (`1.64 µg/m³`), Northern Mariana Islands (`2.68 µg/m³`), Guam (`3.47 µg/m³`)

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS (CDN), Vanilla JavaScript
- **Mapping & Routing:** Leaflet.js, Esri World Imagery, CARTO Labels, OSRM Routing API
- **Data & APIs:** Open-Meteo Air Quality & Weather API (Copernicus CAMS), OpenStreetMap Overpass API, Nominatim Geocoding, optional Google Places API (New)
- **Icons & Typography:** Lucide Icons, Google Fonts (Inter)

---

## Repository Structure

```text
├── index.html          # Main AeroSafe Maps web app (ready for GitHub Pages)
├── README.md           # Project documentation & hackathon submission details
├── LICENSE             # MIT License
└── .gitignore          # Standard ignore rules
