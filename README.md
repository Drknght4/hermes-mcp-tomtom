# hermes-mcp-tomtom

TomTom Maps MCP server integration for [Hermes-Agent](https://github.com/NousResearch/hermes-agent). Wire TomTom's full search, routing, traffic, and mapping capabilities into your Hermes instance via the Model Context Protocol — no local server to run, just configure and go.

## What This Gives You

16 MCP tools registered as first-class Hermes tools — geocoding, fuzzy search, POI discovery, routing, EV routing, traffic incidents, interactive maps, and more. All powered by TomTom's hosted MCP endpoint at `https://mcp.tomtom.com/maps`.

| Tool | Description |
|------|-------------|
| `tomtom-geocode` | Address → coordinates (+ interactive map) |
| `tomtom-reverse-geocode` | Coordinates → address (+ interactive map) |
| `tomtom-fuzzy-search` | Typo-tolerant search for addresses, POIs, geographies |
| `tomtom-poi-search` | Search by business name or browse POI categories |
| `tomtom-nearby` | Find places close to a specific point |
| `tomtom-poi-categories` | Look up POI category codes from natural language |
| `tomtom-area-search` | Find all POIs within a geographic boundary (polygon/bbox/circle) |
| `tomtom-ev-search` | Find EV charging stations with real-time availability |
| `tomtom-search-along-route` | Find POIs (gas, restaurants, hotels) along a route |
| `tomtom-routing` | Calculate optimal routes through ordered locations |
| `tomtom-reachable-range` | Area reachable within specified time or distance |
| `tomtom-ev-routing` | Plan EV routes with automatic charging stop optimization |
| `tomtom-traffic` | Display traffic incidents in an area on an interactive map |
| `tomtom-dynamic-map` | Render custom map images with markers, lines, polygons, overlays |
| `tomtom-data-viz` | Visualize custom GeoJSON data on a TomTom basemap |
| `tomtom-get-api-key` | Internal — retrieve the configured API key |
| `tomtom-get-viz-data` | Internal — retrieve cached visualization data by viz_id |

## Setup

### 1. Get a TomTom API Key

Sign up at [developer.tomtom.com](https://developer.tomtom.com/) and create an API key with the following products enabled:

- Search API
- Routing API
- Traffic API
- Map Display API
- MCP Server access

### 2. Configure Hermes

Add your API key to `~/.hermes/.env`:

```bash
echo 'TOMTOM_API_KEY=your_key_here' >> ~/.hermes/.env
```

Then add the MCP server block to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  tomtom:
    url: https://mcp.tomtom.com/maps
    headers:
      tomtom-api-key: ${TOMTOM_API_KEY}
    timeout: 120
    connect_timeout: 60
```

### 3. Restart the Gateway

```bash
hermes gateway restart
```

### 4. Verify

```bash
hermes mcp list
# Should show: tomtom  https://mcp.tomtom.com/maps  all  ✓ enabled
```

All 16 tools will appear with the `mcp_tomtom_tomtom_` prefix (e.g., `mcp_tomtom_tomtom_routing`) and are available to your agent immediately.

## Orbis Maps (Optional)

TomTom's next-gen Orbis Maps platform can be selected by adding the `tomtom-maps-backend` header:

```yaml
mcp_servers:
  tomtom:
    url: https://mcp.tomtom.com/maps
    headers:
      tomtom-api-key: ${TOMTOM_API_KEY}
      tomtom-maps-backend: tomtom-orbis-maps
    timeout: 120
    connect_timeout: 60
```

Defaults to classic TomTom Maps when the header is omitted.

## Common Tool Parameters

All search/geocoding tools accept these optional parameters:

- `show_ui` (boolean): Set `true` for interactive map widget visualization
- `response_detail`: `"compact"` (default, saves tokens) or `"full"` (complete response)
- `language`: IETF language tag (e.g., `"en-US"`, `"fr-FR"`, `"es-ES"`)
- `countries`: Array of ISO alpha-2 codes (e.g., `["US"]`, `["FR", "GB"]`)
- `limit`: Max results 1–100, default 5

## Coordinate Convention

All tools use **GeoJSON convention**: `[longitude, latitude]`. This applies to `locations` in routing, `position` in reverse geocode, `origin`/`destination` in search-along-route, and marker coordinates in dynamic maps.

## Pitfalls

- **API key exposure**: The `tomtom-get-api-key` tool returns the key to any caller. Do not expose it in untrusted contexts.
- **Free tier limits**: Standard tier allows 5 QPS for Search, 1 QPS for Routing. Check your dashboard.
- **Rate limits**: Heavy usage (e.g., batch geocoding) may hit QPS limits — add delays between calls.
- **`${TOMTOM_API_KEY}` interpolation**: The Hermes MCP loader resolves `${VAR_NAME}` from `~/.hermes/.env` at connection time. Never hardcode the key in `config.yaml`.

## Skill Reference

See [`SKILL.md`](./SKILL.md) for the full tool reference with parameters, usage patterns, and integration notes.

## License

MIT