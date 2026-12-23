# TransiTrack

**A real-time GIS tracking dashboard for UP Diliman campus jeepneys.** TransiTrack shows live jeepney positions, routes, and onboard passenger counts, so students and commuters can plan their trips.

TransiTrack was my undergraduate thesis at the University of the Philippines Diliman. It was built by a team of five Computer Science students as the capstone project for the Systems Series (CS 20, 21, 140, 145). The project explores how IoT devices can support **UN Sustainable Development Goal 11: Sustainable Cities and Communities**.

## Problem

Commuters on the UP Diliman campus have no easy way to see where the jeepneys on a route are, how full they are, or where people usually board and get off. Operators and researchers also lack a simple view of historical ridership.

## Solution

An IoT device on board each jeepney sends its location, passenger count, and sensor readings to a cloud database. TransiTrack is the web dashboard that reads that data and shows it on an interactive map, in real time and as historical views. A Python simulator replays jeepney movement along campus routes so the dashboard can be developed and tested without hardware.

## Architecture & stack

```
IoT device on jeepney ─┐
                      ├─> Cloud Firestore ──> Flutter web dashboard (Mapbox map)
Python simulator ─────┘   (jeeps_realtime,      desktop + mobile layouts
                           jeeps_historical)
```

| Layer | Technology |
|---|---|
| Dashboard | Flutter (Dart), responsive desktop and mobile layouts |
| Maps | Mapbox GL (`mapbox_gl`), with Google Maps Geocoding for reverse-geocoding jeepney locations into addresses |
| Database | Firebase Cloud Firestore: a `jeeps_realtime` collection for current state and `jeeps_historical/{device}/timeline` for history |
| Simulation | Python script using the Firebase Admin SDK |
| UI libraries | Provider, fl_chart, shimmer loading states, CSV export |

Each jeepney record stores the device ID, timestamp, location, route, speed, bearing, passenger count, remaining slots, boarding/alighting flags, and sensor readings (accelerometer, gyroscope, ambient temperature, air quality).

## Key features

- **Live map:** jeepneys on the selected route update in real time from Firestore. Each jeepney icon rotates to its bearing, and its passenger count is color-coded by how full it is.
- **Five campus routes:** Ikot, Toki, Katipunan, Philcoa, and SM North Edsa. Each route is drawn on the map with its operating hours listed in the side menu.
- **Jeepney details:** click a jeepney to see its passenger count, remaining slots, speed, air quality, temperature, accelerometer and gyroscope readings, timestamp, and approximate address.
- **Route capacity:** shows capacity utilization for the selected route.
- **Historical data:** replay where jeepneys were at a chosen date and time, stepping backward or forward by 5 or 30 seconds.
- **Pick-up and drop-off heatmaps:** show where passengers boarded and alighted within a chosen time range, with adjustable radius and intensity.
- **CSV export:** download heatmap data and historical jeepney data for analysis.
- **Responsive UI:** separate desktop and mobile layouts, shimmer loading states, and a "Meet the Team" page.

## My role

I built the mobile-responsive website and its visual assets. I also made sure sensor data reached the cloud database and was received and processed by the website in real time. *(Source: my role description on the project's Meet the Team page.)*

The repo history shows the dashboard moving from Google Maps to Mapbox, live Firestore updates on the map, route lines, clickable jeepneys, mobile responsiveness, the heatmaps tab, historical-data playback, CSV export, and the simulation script.

## Repository layout

```
transitrack_web/      Flutter web dashboard
  lib/
    widgets/          dashboard and map
    components/       info cards, heatmaps, legends, CSV export, team page
    models/           jeepney and heatmap data models
    config/           route coordinates, map keys, responsive helpers
simulation/
  jeep2.py            Python simulator that writes jeepney data to Firestore
```

## Running locally

```bash
cd transitrack_web
flutter pub get
flutter run -d chrome
```

The dashboard needs a Firebase project and Mapbox/Google Maps API keys. Keys are not included in this README.

## Team

Raynor Chavez (hardware prototype and IoT firmware), Denver Bugaoisan (exhibit design, sensor calibration), Zedec Pacaldo (responsive website, assets, cloud data pipeline), Cjay Coronel Jr. (final IoT device, packet analysis), Vann Vedasto (documentation and pitch).
