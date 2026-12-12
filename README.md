# Flight tracker

A live flight-tracking screen built on the [Aviation Edge Flights Tracker API](https://github.com/AviationEdgeAPI/Flights-Tracker-API).

Planes are drawn on a world map, rotated to their heading and coloured by altitude. Tap one for its route, altitude, speed, heading, vertical speed, aircraft, registration and squawk.

- Opens with simulated flights shaped like the API response.
- Paste an Aviation Edge API key and press **Fetch live flights**. The key is kept only in your browser.
- Filters: flight, airline, departure, arrival, and the area on the map (lat/lng/distance).
- Planes move between refreshes using their last speed and heading.

Everything is in `index.html`. The map outline comes from [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth, public domain).
