# MCP Server Planning: SkyNotes Weather MCP Server

**Course:** Module 5 – Planning an MCP Server for a RESTful Application
**Builds on:** Module 4, Assignment 3 – Planning a RESTful API with Fetch GET
**Author:** _Your Name_
**Date:** December 8, 2026

---

## 1. Purpose and Overview

In Module 4 I planned **SkyNotes**, a Flask RESTful API that consumes the public
[Open-Meteo](https://open-meteo.com/) weather and geocoding APIs (free, no API key) and
lets a user save favorite locations, a bit like the sticky notes in the Flask Notes API.
The browser client used `fetch()` GET requests to read the data.

This document plans the **Model Context Protocol (MCP) server** that sits between an
LLM client (for example Claude Desktop or another MCP host) and the SkyNotes REST API.
The MCP server does **not** call Open-Meteo directly. It wraps the SkyNotes REST
endpoints and exposes them through MCP's three main building blocks:

| MCP primitive | Who controls it | What it does in SkyNotes |
|---|---|---|
| **Tools** | The model (LLM decides when to call) | Actions: search a city, get current weather, get a forecast, add or remove favorites |
| **Resources** | The application (read-only context) | Data: list of favorites, weather-code lookup table, API info |
| **Prompts** | The user (chosen templates) | Ready-made workflows: daily briefing, outdoor activity planner, compare cities |

**Goal:** an AI assistant can answer "Should I bike to work in Boston tomorrow morning?"
by calling well-defined tools, without knowing anything about HTTP, URLs or the
Open-Meteo JSON format.

---

## 2. System Architecture

```
┌──────────────────────┐   MCP (JSON-RPC 2.0)  ┌───────────────────────┐   HTTP/JSON   ┌──────────────────────┐   HTTPS   ┌──────────────────┐
│  MCP Host / Client   │ ◄──────────────────► │  SkyNotes MCP Server   │ ◄──────────► │  SkyNotes Flask API  │ ◄───────► │  Open-Meteo APIs │
│ (Claude Desktop, IDE,│   stdio or            │  (Python, FastMCP)     │   GET/POST/   │  (Module 4 plan)     │   GET     │  forecast +      │
│  custom agent + LLM) │   Streamable HTTP     │  tools/resources/      │   DELETE      │  /api/...            │           │  geocoding       │
└──────────────────────┘                       │  prompts               │               │  favorites storage   │           └──────────────────┘
                                               └───────────────────────┘               └──────────────────────┘
```

**Layers and responsibilities**

1. **MCP host/client:** runs the LLM, finds the server's tools, resources and prompts,
   and asks the user for consent before tools run.
2. **SkyNotes MCP server (this plan):** turns MCP requests into REST calls, checks inputs,
   cuts the JSON down to what the model needs, and maps errors to clear messages.
3. **SkyNotes Flask API (Module 4):** the single source of truth. It handles business
   logic, caching, storage of favorites and calls to Open-Meteo.
4. **Open-Meteo:** the external public data provider.

**Why put a REST API in the middle?** The Flask API already serves the web client.
Reusing it means the MCP server and the browser get the same data, validation and caching.
The MCP server stays a thin adapter.

---

## 3. Technology Choices

| Concern | Choice | Reason |
|---|---|---|
| Language | Python 3.11+ | Same as the Flask API |
| MCP library | Official MCP Python SDK (`mcp`, using `FastMCP`) | Decorators (`@mcp.tool()`, `@mcp.resource()`, `@mcp.prompt()`) build schemas from type hints and docstrings |
| HTTP client | `httpx` (async) | Async calls to the Flask API, with timeouts |
| Validation | Type hints + Pydantic models | Automatic JSON Schema for tool inputs |
| Transport (local) | **stdio** | Simplest for Claude Desktop or a local IDE |
| Transport (remote, later) | **Streamable HTTP** | Lets the server be hosted and shared |
| Config | Environment variables (`.env`) | `SKYNOTES_API_URL`, `SKYNOTES_API_KEY`, `REQUEST_TIMEOUT` |
| Testing | `pytest`, `respx` (mock httpx), MCP Inspector | Unit tests plus interactive checking |

---

## 4. Underlying REST API (from Module 4) – Reference

These are the SkyNotes Flask endpoints the MCP server will call.

| Method | Endpoint | Description | Calls Open-Meteo? |
|---|---|---|---|
| GET | `/api/health` | Service status | No |
| GET | `/api/locations/search?name={city}&count={n}` | Turn a city name into coordinates | Yes – `geocoding-api.open-meteo.com/v1/search` |
| GET | `/api/weather/current?lat={lat}&lon={lon}&units={metric\|imperial}` | Current conditions | Yes – `api.open-meteo.com/v1/forecast?current=...` |
| GET | `/api/weather/forecast?lat={lat}&lon={lon}&days={1-7}&units=...` | Daily forecast | Yes – `api.open-meteo.com/v1/forecast?daily=...` |
| GET | `/api/favorites` | List saved locations (the "sticky notes") | No |
| GET | `/api/favorites/{id}` | Get one saved location | No |
| POST | `/api/favorites` | Save a location `{name, lat, lon, note}` | No |
| PUT | `/api/favorites/{id}` | Update a location's note | No |
| DELETE | `/api/favorites/{id}` | Remove a saved location | No |

Sample response, `GET /api/weather/current?lat=42.36&lon=-71.06&units=imperial`:

```json
{
  "location": {"lat": 42.36, "lon": -71.06},
  "time": "2026-12-08T12:00",
  "temperature": 38.4,
  "apparent_temperature": 31.9,
  "humidity": 61,
  "wind_speed": 12.1,
  "precipitation": 0.0,
  "weather_code": 3,
  "conditions": "Overcast",
  "units": {"temperature": "°F", "wind_speed": "mph", "precipitation": "inch"}
}
```

---

## 5. Mapping REST Endpoints to MCP Primitives

| REST endpoint | MCP primitive | MCP name | Notes |
|---|---|---|---|
| `GET /api/locations/search` | Tool | `search_location` | The model needs coordinates before asking for weather |
| `GET /api/weather/current` | Tool | `get_current_weather` | Accepts a city name **or** lat/lon |
| `GET /api/weather/forecast` | Tool | `get_forecast` | `days` limited to 1–7 |
| `GET /api/favorites` | Resource **and** Tool | `skynotes://favorites`, `list_favorites` | Resource for context, tool so the model can fetch it itself |
| `GET /api/favorites/{id}` | Resource template | `skynotes://favorites/{id}` | One saved location |
| `POST /api/favorites` | Tool | `add_favorite` | Changes data, so it is marked as a write |
| `PUT /api/favorites/{id}` | Tool | `update_favorite_note` | Changes data |
| `DELETE /api/favorites/{id}` | Tool | `remove_favorite` | Destructive, so the host should confirm first |
| `GET /api/health` | Resource | `skynotes://status` | Used for diagnostics |
| _(static data)_ | Resource | `skynotes://weather-codes` | WMO code → description table |

**Design rule:** GET requests that the *model* decides to make become **tools**.
Background data the *application or user* attaches becomes **resources**.
Common multi-step tasks become **prompts**.

---

## 6. Tools (Model-Controlled)

Each tool has a clear name, a docstring the LLM reads to decide when to use it,
typed inputs (turned into JSON Schema) and a short structured result.

### 6.1 `search_location`
- **Description:** "Find latitude and longitude for a city or place name. Use this before weather tools when only a place name is known and it may be ambiguous."
- **REST call:** `GET /api/locations/search?name={query}&count={limit}`
- **Input schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "query": {"type": "string", "minLength": 2, "description": "City or place name, e.g. 'Springfield'"},
      "limit": {"type": "integer", "minimum": 1, "maximum": 10, "default": 5}
    },
    "required": ["query"]
  }
  ```
- **Output:** a list of `{name, admin1, country, lat, lon, timezone}`.
- **Annotations:** `readOnlyHint: true`, `openWorldHint: true`.

### 6.2 `get_current_weather`
- **Description:** "Get the current weather for a location. Give either `city`, or both `lat` and `lon`."
- **REST call:** if `city` is given, first `GET /api/locations/search` (top match), then `GET /api/weather/current`.
- **Input schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "city": {"type": "string"},
      "lat":  {"type": "number", "minimum": -90,  "maximum": 90},
      "lon":  {"type": "number", "minimum": -180, "maximum": 180},
      "units": {"type": "string", "enum": ["metric", "imperial"], "default": "metric"}
    }
  }
  ```
- **Validation:** reject the call if neither `city` nor both `lat`/`lon` are given.
- **Output:** a short summary line plus structured fields (temperature, feels like, conditions, wind, humidity, precipitation, units, resolved location name).
- **Annotations:** `readOnlyHint: true`.

### 6.3 `get_forecast`
- **Description:** "Get a daily forecast (1–7 days) with highs, lows, chance of precipitation and conditions."
- **REST call:** `GET /api/weather/forecast?lat=&lon=&days=&units=`
- **Input:** same location fields as 6.2, plus `days` (integer 1–7, default 3).
- **Output:** a list of `{date, high, low, precipitation_probability, conditions}`.
- **Annotations:** `readOnlyHint: true`.

### 6.4 `list_favorites`
- **Description:** "List the user's saved favorite locations and their notes."
- **REST call:** `GET /api/favorites`
- **Input:** none.
- **Annotations:** `readOnlyHint: true`.

### 6.5 `add_favorite`
- **Description:** "Save a location to the user's favorites with an optional short note."
- **REST call:** `POST /api/favorites` with body `{name, lat, lon, note}`
- **Input:** `name` (string, required), `lat`/`lon` (numbers, required), `note` (string, max 200 characters, optional).
- **Output:** the created favorite, including its `id`.
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`.

### 6.6 `update_favorite_note`
- **REST call:** `PUT /api/favorites/{id}` with body `{note}`
- **Input:** `id` (integer, required), `note` (string, required, max 200 characters).
- **Annotations:** `readOnlyHint: false`, `idempotentHint: true`.

### 6.7 `remove_favorite`
- **Description:** "Permanently delete a saved favorite location by id."
- **REST call:** `DELETE /api/favorites/{id}`
- **Input:** `id` (integer, required).
- **Annotations:** `destructiveHint: true`. The host should ask the user to confirm.

---

## 7. Resources (Application-Controlled Context)

Resources are read-only data, each with a URI, that the client can list, read and attach to the conversation.

| URI | Name | MIME type | Source | Description |
|---|---|---|---|---|
| `skynotes://favorites` | Favorite locations | `application/json` | `GET /api/favorites` | Every saved location with notes |
| `skynotes://favorites/{id}` | One favorite (template) | `application/json` | `GET /api/favorites/{id}` | One saved location |
| `skynotes://weather-codes` | WMO weather codes | `application/json` | Static in the server | Maps codes (0 = clear sky, 61 = slight rain, …) to text |
| `skynotes://status` | API status | `application/json` | `GET /api/health` | Health and version of the Flask API |
| `skynotes://about` | Server guide | `text/markdown` | Static | Explains units, limits and data source credit (Open-Meteo) |

**Change notifications (later):** when `add_favorite`, `update_favorite_note` or
`remove_favorite` succeeds, the server sends `notifications/resources/updated` for
`skynotes://favorites` so subscribed clients can refresh.

---

## 8. Prompts (User-Controlled Templates)

Prompts are reusable message templates the user picks (for example as slash commands).

### 8.1 `daily_weather_briefing`
- **Arguments:** `city` (required), `units` (optional)
- **Template:**
  > "Give me a short weather briefing for {city}. Use `get_current_weather` and
  > `get_forecast` (3 days). Summarize current conditions, today's high and low,
  > and any rain or snow risk. End with one clothing tip. Use {units} units."

### 8.2 `plan_outdoor_activity`
- **Arguments:** `activity` (required, e.g. "bike ride"), `city` (required), `when` (optional, e.g. "tomorrow morning")
- **Template:**
  > "I want to go for a {activity} in {city} {when}. Check the forecast and tell me
  > whether conditions are good, acceptable or poor, and why (temperature, wind,
  > precipitation). If it's poor, suggest the best alternative day this week."

### 8.3 `compare_favorites`
- **Arguments:** none
- **Template:** includes the `skynotes://favorites` resource and asks:
  > "Compare today's weather across all my saved locations and rank them from best to
  > worst for spending time outdoors."

---

## 9. Example Interaction Flow

**User:** "Should I bike to work in Boston tomorrow morning?"

```
1. Client → Server   tools/list                         (discovery at start-up)
2. LLM picks         get_forecast {city: "Boston", days: 2, units: "imperial"}
3. Server → Flask    GET /api/locations/search?name=Boston&count=1
4. Server → Flask    GET /api/weather/forecast?lat=42.36&lon=-71.06&days=2&units=imperial
5. Flask  → Open-Meteo  (cached for 10 minutes)
6. Server → Client   {content:[{type:"text", text:"Boston, MA – Tomorrow: High 41°F / Low 29°F, 70% chance of rain…"}],
                      structuredContent:{...}}
7. LLM answers       "Tomorrow morning looks wet and cold (70% chance of rain, ~30°F). Probably not ideal for biking…"
```

JSON-RPC sample (step 2):

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "get_forecast",
    "arguments": {"city": "Boston", "days": 2, "units": "imperial"}
  }
}
```

---

## 10. Error Handling Strategy

Tool failures come back as **tool results with `isError: true`** and a readable
message, so the LLM can recover (for example by asking the user to clarify).
Only protocol problems (unknown tool, bad JSON-RPC) use JSON-RPC error codes.

| Situation | REST status | Message returned to the model |
|---|---|---|
| City not found | 200, empty list | "No location matched 'Xyzzy'. Ask the user for a more specific place name." |
| Several matches | 200, more than one | Return the top 5 and suggest calling `search_location` to pick one |
| Bad coordinates or days | 400 | "Latitude must be between -90 and 90." |
| Favorite not found | 404 | "No favorite with id 12. Call `list_favorites` to see valid ids." |
| Open-Meteo down or slow | 502 / 504 | "Weather provider is temporarily unavailable. Try again shortly." |
| Rate limited | 429 | "Too many requests; wait a minute before retrying." |
| Flask API unreachable | Connection error | "SkyNotes API is offline (check `SKYNOTES_API_URL`)." |

**Other measures:** 10-second `httpx` timeout, one retry with backoff for GET
requests only (never for POST or DELETE), and logs written to **stderr**, because
stdout carries the stdio protocol stream.

---

## 11. Security and Safety Considerations

- **Input validation:** check every tool argument against its schema before any REST call. Limit string lengths and number ranges.
- **Least privilege:** the MCP server can reach only the SkyNotes API base URL, never any URL the user supplies (no SSRF).
- **Secrets:** `SKYNOTES_API_KEY` (if the Flask API requires one) comes from environment variables. It never appears in tool output and is never committed (`.env` is in `.gitignore`).
- **Human in the loop:** write and delete tools carry annotations so the host asks for confirmation. `remove_favorite` is marked destructive.
- **Prompt-injection awareness:** favorite notes are user text. The server returns them as data and never treats them as instructions.
- **Remote transport (later):** with Streamable HTTP, require OAuth 2.1 or token authentication, use HTTPS only and check the `Origin` header.
- **Rate limiting:** the Flask API caches Open-Meteo responses for 10 minutes to respect Open-Meteo's fair-use limits.
- **Attribution:** follow Open-Meteo's license by crediting it in `skynotes://about` and in the README.

---

## 12. Planned Project Structure

```
skynotes-mcp/
├── README.md
├── mcp-server-planning.md       ← this document
├── pyproject.toml               (mcp, httpx, pydantic, python-dotenv)
├── .env.example                 (SKYNOTES_API_URL=http://localhost:5000)
├── .gitignore
├── src/skynotes_mcp/
│   ├── server.py                FastMCP instance + entry point
│   ├── api_client.py            Async httpx wrapper for the Flask API
│   ├── tools.py                 @mcp.tool() functions
│   ├── resources.py             @mcp.resource() functions
│   ├── prompts.py               @mcp.prompt() functions
│   ├── models.py                Pydantic input/output models
│   └── weather_codes.py         WMO lookup table
└── tests/
    ├── test_tools.py
    ├── test_resources.py
    └── test_errors.py
```

### Skeleton (for implementation in the next module)

```python
# src/skynotes_mcp/server.py
import os
import httpx
from mcp.server.fastmcp import FastMCP

API = os.getenv("SKYNOTES_API_URL", "http://localhost:5000")
mcp = FastMCP("skynotes-weather")

async def api_get(path: str, **params):
    async with httpx.AsyncClient(base_url=API, timeout=10) as client:
        r = await client.get(path, params=params)
        r.raise_for_status()
        return r.json()

@mcp.tool()
async def get_current_weather(lat: float, lon: float, units: str = "metric") -> dict:
    """Get the current weather for a latitude/longitude."""
    return await api_get("/api/weather/current", lat=lat, lon=lon, units=units)

@mcp.resource("skynotes://favorites")
async def favorites() -> dict:
    """All saved favorite locations."""
    return await api_get("/api/favorites")

@mcp.prompt()
def daily_weather_briefing(city: str, units: str = "metric") -> str:
    return (f"Give me a short weather briefing for {city} using get_current_weather "
            f"and get_forecast. Use {units} units and end with a clothing tip.")

if __name__ == "__main__":
    mcp.run()  # stdio transport by default
```

### Client configuration (Claude Desktop example)

```json
{
  "mcpServers": {
    "skynotes-weather": {
      "command": "python",
      "args": ["-m", "skynotes_mcp.server"],
      "env": {"SKYNOTES_API_URL": "http://localhost:5000"}
    }
  }
}
```

---

## 13. Testing Plan

| Level | What | How |
|---|---|---|
| Unit | Each tool maps arguments to the correct REST call and shapes the result | `pytest` + `respx` to mock Flask responses |
| Error paths | 400, 404, 502, timeouts and empty search produce helpful `isError` results | Mocked failures |
| Schema | `tools/list` returns valid JSON Schemas with descriptions | Snapshot test |
| Integration | MCP server ↔ running Flask API ↔ live Open-Meteo | Run Flask locally, call the tools for real |
| Interactive | Discover and call every tool, resource and prompt | **MCP Inspector** (`npx @modelcontextprotocol/inspector`) |
| End-to-end | LLM picks the right tools for natural questions | Claude Desktop with 5 scripted questions (see below) |

**Acceptance questions**
1. "What's the weather in Paris right now?" → `get_current_weather`
2. "Will it rain in Seattle this weekend?" → `get_forecast`
3. "Save Denver to my favorites with the note 'ski trip'." → `search_location` then `add_favorite`
4. "Which of my saved cities is warmest today?" → `list_favorites` plus several `get_current_weather` calls
5. "Delete my Denver favorite." → `remove_favorite` (with confirmation)

---

## 14. Milestones

| # | Milestone | Output |
|---|---|---|
| 1 | Planning (this document) | `mcp-server-planning.md` in the repository |
| 2 | API client + read-only tools | `search_location`, `get_current_weather`, `get_forecast` |
| 3 | Resources + prompts | `skynotes://favorites`, `weather-codes`, three prompts |
| 4 | Write tools + confirmations | `add_favorite`, `update_favorite_note`, `remove_favorite` |
| 5 | Tests + Inspector check | Passing `pytest`, screenshots from MCP Inspector |
| 6 | (Optional) Streamable HTTP + auth | Hosted remote server |

---

## 15. Summary

The SkyNotes MCP server is a thin, well-described adapter. It turns the Module 4
Flask REST API, which in turn uses the public Open-Meteo API, into **7 tools,
5 resources and 3 prompts** that an LLM can discover and use safely. Keeping
business logic in the REST layer and semantic descriptions in the MCP layer keeps
each system independent. It also lets the browser client and the AI client share
one source of truth.
