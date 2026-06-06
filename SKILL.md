---
name: tomtom
version: 1.0.0
description: TomTom Maps MCP integration — search, routing, traffic, maps, POIs, and EV via hosted endpoint
category: maps
---

# TomTom Maps — MCP Tool Reference

Complete reference for the TomTom Maps MCP tools exposed by the remote server at `https://mcp.tomtom.com/maps`. Registered in Hermes as `mcp_tomtom_tomtom_*`.

**API Key**: `${TOMTOM_API_KEY}` from `~/.hermes/.env` — never hardcode.

**Coordinate convention**: All tools use GeoJSON order — `[longitude, latitude]`.

---

## Search & Geocoding

### tomtom-geocode

Convert street addresses to coordinates with interactive map UI.

**Key parameters**:
- `query` *(string, required)* — full address, e.g. `"1600 Pennsylvania Ave, Washington DC"`
- `countries` *(array)* — ISO alpha-2 codes, e.g. `["US"]`
- `limit` *(number, 1–100, default 5)*
- `language` *(string)* — IETF tag, e.g. `"en-US"`
- `position` *(array [lon, lat])* — center for location bias
- `radius` *(number)* — search radius in meters (requires position)
- `boundingBox` *(array [minLon, minLat, maxLon, maxLat])*
- `show_ui` *(boolean)* — interactive map widget
- `response_detail` *("compact" | "full")*

**Example**: Geocode `"Eiffel Tower, Paris, France"` → coordinates + map.

---

### tomtom-reverse-geocode

Convert coordinates to addresses with interactive map UI.

**Key parameters**:
- `position` *(array [lon, lat], required)* — e.g. `[4.89707, 52.377956]`
- `radius` *(number)* — search radius in meters, default 100
- `language`, `countries`, `show_ui`, `response_detail`

**Example**: `position: [4.897, 52.378]` → "Amsterdam, Netherlands"

---

### tomtom-fuzzy-search

Typo-tolerant search for addresses, POIs, and geographies.

**Key parameters**:
- `query` *(string, required)* — natural language, tolerates misspellings
- `countries`, `limit`, `language`, `position`, `radius`, `boundingBox`, `show_ui`, `response_detail`

**Example**: `"restarants near central park"` — finds restaurants despite the typo.

---

### tomtom-poi-search

Search for a specific business by name, or browse an entire POI category.

**Key parameters**:
- `query` *(string, required)* — business name or category
- `poiCategories` *(array)* — category IDs from `tomtom-poi-categories`
- `countries`, `limit`, `language`, `position`, `radius`, `boundingBox`, `show_ui`, `response_detail`

**Example**: `"Starbucks"` or `"hotels near JFK"`

---

### tomtom-nearby

Find places close to a specific point.

**Key parameters**:
- `position` *(array [lon, lat], required)* — center point
- `query` *(string)* — what to search for
- `radius` *(number)* — search radius in meters
- `limit`, `language`, `show_ui`, `response_detail`

**Example**: `position: [-73.45, 41.39], query: "coffee"` — coffee shops near Danbury.

---

### tomtom-poi-categories

Look up POI category codes from natural language.

**Key parameters**:
- `language` *(string)* — IETF language tag

**Example**: Query `"restaurant"` → returns category ID for filtering in `tomtom-poi-search` or `tomtom-area-search`.

---

### tomtom-area-search

Find all POIs within a strict geographic boundary — polygon, bounding box, or circle.

**Key parameters**:
- `query` *(string, required)* — what to search for
- One of `polygon`, `boundingBox`, or `circle` *(required)*
- `poiCategories`, `limit`, `language`, `show_ui`, `response_detail`

**Example**: All gas stations within a polygon around a downtown area.

---

### tomtom-ev-search

Find EV charging stations with real-time availability, connector types, and power levels.

**Key parameters**:
- `position` *(array [lon, lat])* or `boundingBox` *(required)*
- `connectorTypes` *(array)* — filter by connector type
- `minPowerKw` / `maxPowerKw` *(number)* — power range filter
- `status` *(string)* — availability status
- `limit`, `language`, `show_ui`, `response_detail`

**Example**: `position: [-73.45, 41.39], minPowerKw: 50` — fast chargers near Danbury.

---

## Routing

### tomtom-routing

Calculate optimal routes through an ordered list of locations.

**Key parameters**:
- `locations` *(array of [lon, lat] arrays, required, min 2)* — origin, waypoints, destination
- `routeType` *("fast" | "short" | "efficient" | "thrilling")*
- `traffic` *("live" | "historical")*
- `avoid` *(array)* — `"tollRoads"`, `"motorways"`, `"ferries"`, `"unpavedRoads"`, `"carpools"`, `"alreadyUsedRoads"`
- `departAt` / `arriveAt` *(string)* — ISO 8601 timestamp
- `maxAlternatives` *(0–5)*
- `show_ui`, `response_detail`

**Example**: `locations: [[-73.45, 41.39], [-72.86, 41.67]], traffic: "live"` → route with real-time delay data.

---

### tomtom-search-along-route

Find POIs (gas, restaurants, hotels) along a calculated route.

**Key parameters**:
- `origin` *(array [lon, lat], required)*
- `destination` *(array [lon, lat], required)*
- `query` *(string, required)* — what to search for
- `limit` *(number)*, `language`, `show_ui`, `response_detail`

**Example**: `origin: [-73.45, 41.39], destination: [-73.99, 40.76], query: "coffee"` → coffee shops ordered by detour distance from the route.

---

### tomtom-reachable-range

Determine the area reachable within a specified time or driving distance.

**Key parameters**:
- `origin` *(array [lon, lat], required)*
- `timeBudgetInSec` *(number)* or `distanceBudgetInMeters` *(number)*
- `routeType`, `traffic`, `show_ui`, `response_detail`

**Example**: `origin: [-73.45, 41.39], timeBudgetInSec: 1800` → polygon of everywhere reachable in 30 minutes from Danbury.

---

### tomtom-ev-routing

Plan long-distance EV routes with automatic charging stop optimization.

**Key parameters**:
- `locations` *(array of [lon, lat], required, min 2)*
- `currentChargeInkWh` *(number, required)*
- `maxChargeInkWh` *(number, required)*
- `constantSpeedConsumptionInkWhPerHundredkm` *(string, required)* — e.g. `"50,8.2:130,21.3"` (speed:consumption pairs)
- `vehicleEngineType: "electric"`, same route options as `tomtom-routing`
- `show_ui`, `response_detail`

**Example**: Plan a 300-mile EV trip with automatic charging stops.

---

## Traffic & Maps

### tomtom-traffic

Find and display traffic incidents in an area on an interactive map.

**Key parameters**:
- `bbox` *(array [minLon, minLat, maxLon, maxLat], required)*
- `categoryFilter` *(string, comma-separated)* — `0` Accident, `1` Fog, `2` Dangerous Conditions, `3` Rain, `4` Ice, `5` Lane Restrictions, `6` Lane Closure, `7` Road Closure, `8` Road Works, `9` Wind, `10` Flooding, `11` Detour, `14` Cluster
- `timeValidityFilter` *("present" | "future")*
- `language`, `show_ui`, `response_detail`, `fields`

**Example**: `bbox: [-73.6, 41.3, -72.7, 41.8], categoryFilter: "0,7,8"` → accidents, road closures, and road works along I-84.

---

### tomtom-dynamic-map

Render a custom map image with markers, routes, polygons, and area overlays.

**All parameters optional** — map auto-calculates bounds from content:

- `bbox` *(array [minLon, minLat, maxLon, maxLat])* — geographic bounds
- `center` *(object {lat, lon})* — center point
- `zoom` *(0–22)* — 3=continent, 6=country, 10=city, 15=neighborhood, 18=street
- `width` / `height` *(100–2048 px)* — image dimensions
- `markers` *(array)* — `{lat, lon, label, color, priority}` (priority: critical/high/normal/low)
- `routePlans` *(array)* — `{origin: {lat, lon}, destination: {lat, lon}, label, routeColor, routeWeight}`
- `routes` *(array)* — straight-line paths between coordinates
- `polygons` *(array)* — shapes and circles to overlay
- `showLabels` *(boolean)* — show text labels on markers/routes
- `detail` *("compact" | "full")* — image quality
- `show_ui` *(boolean)* — interactive MCP visualization

**Example**: Route map with markers at origin and destination, labeled, with route plan rendered on the basemap.

---

### tomtom-data-viz

Visualize custom GeoJSON data on an interactive TomTom basemap.

**Key parameters**: GeoJSON feature collection, styling options, `show_ui`

**Example**: Render territory boundaries, heatmap overlays, or custom geographic datasets on a TomTom basemap.

---

## Internal (App-Facing)

### tomtom-get-api-key

Retrieve the configured TomTom API key. Used by apps to fetch the key for direct API calls.

**No parameters**. Returns the API key string.

⚠️ Returns the key to any caller — do not invoke in untrusted contexts.

---

### tomtom-get-viz-data

Retrieve cached visualization data by `viz_id`. Used by MCP apps to fetch map widget data after a `show_ui: true` call.

**Key parameters**:
- `viz_id` *(string, required)* — returned in the `_meta` of visualization responses

---

## Common Patterns

### Route with Live Traffic
```
tomtom-routing: locations=[[-73.45, 41.39], [-72.86, 41.67]], traffic="live"
→ Returns travel time with current traffic delays factored in.
```

### Coffee Along a Route
```
tomtom-search-along-route: origin=[-73.45, 41.39], destination=[-73.99, 40.76], query="coffee"
→ Coffee shops ordered by detour distance from route.
```

### Traffic Incidents in an Area
```
tomtom-traffic: bbox=[-73.6, 41.3, -72.7, 41.8], categoryFilter="0,7,8"
→ Accidents, road closures, and road works in the bounding box.
```

### Visual Route Map
```
tomtom-dynamic-map:
  markers=[{lat: 41.39, lon: -73.45, label: "Start"}, {lat: 41.67, lon: -72.86, label: "End"}]
  routePlans=[{origin: {lat: 41.39, lon: -73.45}, destination: {lat: 41.67, lon: -72.86}}]
  showLabels=true, show_ui=true
```

---

## Pitfalls

- **API key exposure**: `tomtom-get-api-key` exposes the key to any caller.
- **Free tier**: Standard plan covers Search, Routing, Traffic, and Maps. Advanced APIs require paid access.
- **Coordinate order**: Always `[longitude, latitude]` (GeoJSON convention). Never flip.
- **Rate limits**: 5 QPS for Search, 1 QPS for Routing on standard tier.
- **`show_ui` responses**: Include a `viz_id` for MCP app visualization. Retrieve with `tomtom-get-viz-data`.
- **`response_detail: "compact"`** is the default and saves tokens. Use `"full"` only when you need complete response data including coordinates.

---

## References

- TomTom Maps MCP Server: https://developer.tomtom.com/tomtom-maps-mcp/documentation/overview
- MCP Tools Reference: https://developer.tomtom.com/tomtom-maps-mcp/documentation/tools
- Interactive Maps: https://developer.tomtom.com/tomtom-maps-mcp/documentation/interactive-maps
- Quick Setup: https://developer.tomtom.com/tomtom-maps-mcp/documentation/quick-setup