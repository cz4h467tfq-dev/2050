# School of 2050

Interactive 3D website for the **School of 2050** project — Collège Notre-Dame des Sœurs Antonines, Kfarchima.

**Live site:** https://cz4h467tfq-dev.github.io/2050/

## The 3D campus
- Optional AR: place the campus on your table (Safari on iPhone, Chrome on Android)
- Orbit, first-person Walk, guided Tour and a cinematic **Drone** flight
- Day/night cycle, rain, 2025 vs 2050 switch
- **Live Kfarchima mode**: the campus runs on the real local time (Asia/Beirut) and the real weather from Open-Meteo
- **Energy flow view**: animated power lines from the solar roof, tracker and wind turbine to the battery bank and the buildings, with live readings
- **Fire drill**: alarm and rooftop beacons; every person walks around the buildings to the assembly point on the court and is counted
- Ambient sound (wind, rain, birds by day, crickets at night), all synthesised in the browser
- **Présentation mode**: steps through the whole site part by part (arrow keys or Suivant) for presenting in class
- **Screensaver**: drone flight, live data and a QR code for a screen at a stand (`?kiosk`)
- **2050 Assistant**: type or say a plain command ("make it night and fly the drone", "start a fire drill", "what's the battery?") and it runs the whole site
- Realism: PBR sandstone, clay tiles, asphalt and lawn with normal maps, window heads and mullions, stone plinths, curbs, shrubs, varied tree canopies, ambient occlusion and bloom on desktop

## Smart systems
- **Face ID entrance**: the gate camera recognises a student in about 0.4 s, the barrier lifts and the entry is logged. Walkers on the street use it too.
- Solar + wind with a battery bank, AI trash bin, auto watering garden, solar tracker
- Walk-in future classroom with a live smart board

## Pages
- `index.html` — the site: 3D campus, live data dashboard (with weather, impact estimate and fire-drill tiles), student demo app, AI bin game
- `admin.html` — staff panel (demo PIN 2050): attendance, check-ins, student records, systems
- `parent.html` — parent portal (demo code 2050): today's timeline, live bus map, canteen wallet and pre-orders, messages, Face ID privacy controls (switch off, delete the template, download your data)

The student demo, admin panel and parent portal share data through the browser's local storage: a check-in in the student app appears in the admin panel and the parent portal; a parent's absence report excuses the student in the admin panel; switching Face ID off makes the student check in with the guard.

Built with Three.js and Google model-viewer. Plain HTML files, no build step.
