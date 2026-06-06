---
name: tomtom
version: 1.0.0
description: TomTom Maps MCP integration — search, routing, traffic, maps, POIs, and EV via the hosted MCP endpoint
category: maps
---

# TomTom Maps — MCP Tool Reference

Complete reference for the 16 MCP tools exposed by the TomTom Maps MCP server at `https://mcp.tomtom.com/maps`. These tools are registered as Hermes tools with the `mcp_tomtom_tomtom_` prefix.

**API Key**: `${TOMTOM_API_KEY}` from `~/.hermes/.env` — never hardcode.

---

## Search & Geocoding

### tomtom-geocode

Convert street addresses to coordinates with interactive map UI.

**Required**: `query` (string) — full address, e.g. `"1600 Pennsylvania Ave, Washington DC"`

**Key optional**:
- `countries` (array) — ISO alpha-2 codes, e.g. `["US"]`
- `limit` (number, 1–100, default 5)
- `language` (string) — IETF tag, e.g. `"en-US"`
- `position` (array [lon, lat]) — center for location bias
- `radius` (number) — search radius in meters (requires position)
- `boundingBox` (array [minLon, minLat, maxLon, maxLat]) — geographic constraint
- `show_ui` (boolean) — interactive map widget
- `response_detail` (`"compact"` | `"full"`)

**Example**: Geocode "Eiffel Tower, Paris, France" → coordinates + map.

### tomtom-reverse-geocode

Convert coordinates to addresses.

**Required**: `position` (array [lon, lat])

**Key optional**: `radius`, `language`, `countries`, `returnSpeedLimit`, `show_ui`, `response_detail`

**Example**: `position: [4.89707, 52.377956]` → "Amsterdam, Netherlands"

### tomtom-fuzzy-search

Typo-tolerant search for addresses, POIs, and geographies.

**Required**: `query` (string)

**Key optional**: `countries`, `limit`, `language`, `position`, `radius`, `boundingBox`, `show_ui`, `response_detail`

**Best for**: Vague or misspelled queries — "restarants near central park"

### tomtom-poi-search

Search for a specific business or browse a POI category.

**Required**: `query` (string) — business name or category

**Key optional**: `countries`, `limit`, `language`, `position`, `radius`, `boundingBox`, `poiCategories`, `show_ui`, `response_detail`

**Best for**: "Starbucks near me", "hotels near JFK", category browsing

### tomtom-nearby

Find places close to a specific point.

**Required**: `position` (array [lon, lat])

**Key optional**: `query`, `radius`, `limit`, `countries`, `language`, `show_ui`, `response_detail`

**Best for**: "coffee shops near me" when you have exact coordinates

### tomtom-poi-categories

Look up POI category codes from natural language.

**Key optional**: `language`

**Use before**: `tomtom-poi-search` or `tomtom-area-search` to get the right category IDs.

**Example**: "restaurant" → category code for filtering.

### tomtom-area-search

Find all POIs within a strict geographic boundary — polygon, bounding box, or circle.

**Required**: `query` (string) + one of `polygon`, `boundingBox`, or `circle`

**Key optional**: `poiCategories`, `limit`, `language`, `show_ui`, `response_detail`

**Best for**: Comprehensive POI enumeration within an exact area (not just nearest).

### tomtom-ev-search

Find EV charging stations with real-time availability, connector types, and power levels.

**Required**: `position` (array [lon, lat]) or `boundingBox`

**Key optional**: `connectorTypes`, `minPowerKw`, `maxPowerKw`, `status`, `limit`, `show_ui`, `response_detail`

---

## Routing

### tomtom-routing

Calculate optimal routes through an ordered list of locations.

**Required**: `locations` (array of [lon, lat] arrays, minimum 2)

**Key optional**:
- `routeType` (`"fast"` | `"short"` | `"efficient"` | `"thrilling"`)
- `traffic` (`"live"` | `"historical"`)
- `avoid` (array) — `"tollRoads"`, `"motorways"`, `"ferries"`, `"unpavedRoads"`, `"carpools"`, `"alreadyUsedRoads"`
- `departAt` / `arriveAt` (ISO 8601 timestamp)
- `maxAlternatives` (0–5)
- `show_ui`, `response_detail`

**Example**: `locations: [[-73.45, 41.39], [-72.86, 41.67]]` with `traffic: "live"` → route with real-time delays.

### tomtom-search-along-route

Find POIs (gas, restaurants, hotels) along a calculated route.

**Required**: `origin` (array [lon, lat]), `destination` (array [lon, lat]), `query` (string)

**Key optional**: `limit`, `language`, `show_ui`, `response_detail`

**Best for**: "Find gas stations on my route from Boston to NYC"

### tomtom-reachable-range

Determine the area reachable within a specified time or driving distance.

**Required**: `origin` (array [lon, lat])

**Key optional**: `timeBudgetInSec` or `distanceBudgetInMeters`, `routeType`, `traffic`, `show_ui`, `response_detail`

**Best for**: "How far can I drive in 30 minutes?"

### tomtom-ev-routing

Plan long-distance EV routes with automatic charging stop optimization.

**Required**: `locations` (array), `currentChargeInkWh` (number), `maxChargeInkWh` (number), `constantSpeedConsumptionInkWhPerHundredkm` (string)

**Key optional**: `vehicleEngineType: "electric"`, same route options as `tomtom-routing`, `show_ui`, `response_detail`

---

## Traffic & Maps

### tomtom-traffic

Find and display traffic incidents in an area.

**Required**: `bbox` (array [minLon, minLat, maxLon, maxLat])

**Key optional**: `categoryFilter` (comma-separated: `0` Accident, `1` Fog, `2` Dangerous Conditions, `3` Rain, `4` Ice, `5` Lane Restrictions, `6` Lane Closure, `7` Road Closure, `8` Road Works, `9` Wind, `10` Flooding, `11` Detour, `14` Cluster), `timeValidityFilter` (`"present"`, `"future"`), `language`, `show_ui`, `response_detail`, `fields`

**Best for**: "Any accidents on I-84?"

### tomtom-dynamic-map

Render a custom map image with markers, routes, polygons, and area overlays.

**All parameters optional** (map auto-calculates bounds from content):

- `bbox` (array [minLon, minLat, maxLon, maxLat]) — geographic bounds
- `center` (object `{lat, lon}`) — center point
- `zoom` (0–22) — 3=continent, 6=country, 10=city, 15=neighborhood, 18=street
- `width` / `height` (100–2048 px) — image dimensions
- `markers` (array) — `{lat, lon, label, color, priority}`
- `routePlans` (array) — `{origin: {lat, lon}, destination: {lat, lon}, label, routeColor, routeWeight}`
- `routes` (array) — straight-line paths between coordinates
- `polygons` (array) — shapes and circles to overlay
- `showLabels` (boolean) — show text labels on markers/routes
- `detail` (`"compact"` | `"full"`) — image quality
- `show_ui` (boolean) — interactive MCP app visualization

**Best for**: Visualizing routes, POI clusters, geofences, any geographic data.

### tomtom-data-viz

Visualize custom GeoJSON data on an interactive TomTom basemap.

**Key parameters**: GeoJSON feature collection, styling options, `show_ui`

**Best for**: Rendering custom geographic datasets — territory boundaries, heatmaps, custom overlays.

---

## Internal (App-Facing)

### tomtom-get-api-key

Retrieve the configured TomTom API key. Used by apps to fetch the key for direct API calls.

**No parameters**. Returns the API key string.

⚠️ **Security note**: This tool exposes the API key to any caller. Do not invoke in untrusted contexts.

### tomtom-get-viz-data

Retrieve cached visualization data by `viz_id`. Used by apps to fetch map widget data after a `show_ui: true` call.

**Required**: `viz_id` (string) — returned in the `_meta` of visualization responses.

---

## Common Patterns

### Route with Traffic Check

```
tomtom-routing: locations=[[-73.45, 41.39], [-72.86, 41.67]], traffic="live"
→ Returns travel time with current traffic delays factored in.
```

### Coffee Along a Route

```
tomtom-search-along-route: origin=[-73.45, 41.39], destination=[-73.99, 40.76], query="coffee"
→ Returns coffee shops ordered by detour distance from the route.
```

### Traffic Incidents in an Area

```
tomtom-traffic: bbox=[-73.6, 41.3, -72.7, 41.8], categoryFilter="0,7,8"
→ Returns accidents, road closures, and road works in the bounding box.
```

### Map with Route and Markers

```
tomtom-dynamic-map: 
  markers=[{lat: 41.39, lon: -73.45, label: "Start"}, {lat: 41.67, lon: -72.86, label: "End"}]
  routePlans=[{origin: {lat: 41.39, lon: -73.45}, destination: {lat: 41.67, lon: -72.86}}]
  showLabels=true, show_ui=true
```

---

## Pitfalls

- **API key exposure**: `tomtom-get-api-key` returns the key to any caller. Restrict in untrusted environments.
- **Free tier**: Standard plan covers Search, Routing, Traffic, and Maps. Fuel Prices, Parking, and analytics APIs require paid access.
- **Coordinate order**: Always `[longitude, latitude]` (GeoJSON convention). Do not flip.
- **Rate limits**: 5 QPS for Search, 1 QPS for Routing on standard tier.
- **`show_ui` responses**: When `show_ui: true`, the response includes a `viz_id` for MCP app visualization. Use `tomtom-get-viz-data` to retrieve the cached data.

---

## References

- TomTom Maps MCP Server: https://developer.tomtom.com/tomtom-maps-mcp/documentation/overview
- MCP Tools Reference: https://developer.tomtom.com/tomtom-maps-mcp/documentation/tools
- Interactive Maps: https://developer.tomtom.com/tomtom-maps-mcp/documentation/interactive-maps
- Quick Setup: https://developer.tomtom.com/tomtom-maps-mcp/documentation/quick-setup