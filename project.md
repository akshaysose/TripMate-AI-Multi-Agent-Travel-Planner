# TripMate AI — Project and System Architecture

## Project summary

TripMate AI is a web-based travel-planning assistant. A user submits a natural-language trip request, and a LangGraph workflow checks whether it is travel-related, selects relevant specialist agents, gathers travel information through MCP tools, and creates a draft itinerary. The workflow pauses for a human to approve the draft or provide revision feedback, then generates a final travel plan.

The application is a demonstration of supervisor-driven agent orchestration, MCP integrations, an LLM-based input guardrail, persistent workflow state, and human-in-the-loop (HITL) review. It does not book flights or hotels.

## High-level architecture

```mermaid
flowchart LR
    Traveler[Traveler]
    Browser[Browser UI<br/>HTML, CSS, JavaScript]
    API[FastAPI application<br/>app.py]
    Graph[LangGraph workflow<br/>backend.py]
    State[(TravelState)]
    Checkpointer[(PostgreSQL<br/>LangGraph checkpoints)]
    LLM[Groq ChatGroq<br/>Llama 3.3 70B]
    MCP[MCP client<br/>mcp_client.py]
    Tavily[Tavily MCP<br/>Streamable HTTP]
    Aviation[AviationStack MCP<br/>uvx stdio subprocess]
    Weather[Weather MCP server<br/>Python stdio subprocess]
    OpenWeather[OpenWeather API]

    Traveler <-->|Trip request, draft, review, final plan| Browser
    Browser <-->|HTTP JSON| API
    API -->|Start or resume thread| Graph
    Graph <-->|Read and update| State
    Graph <-->|Checkpoint by thread_id| Checkpointer
    Graph <-->|Prompts and completions| LLM
    Graph -->|Specialist data requests| MCP
    MCP <-->|Search requests/results| Tavily
    MCP <-->|Airport and airline requests/results| Aviation
    MCP <-->|Weather tool calls/results| Weather
    Weather <-->|Current conditions and forecast| OpenWeather
```

## Main components

| Component | Responsibility |
|---|---|
| Browser UI (`templates/index.html`, `static/script.js`, `static/style.css`) | Accepts a trip prompt, displays supervisor routing and agent selections, presents the draft for approval or revision, and displays the final answer. It stores the current thread ID in browser `localStorage`; it also supports copying and downloading the displayed plan as a PDF. |
| FastAPI app (`app.py`) | Serves the UI and static assets, validates API request models, exposes the travel and approval endpoints, and returns workflow results as JSON. |
| LangGraph workflow (`backend.py`) | Holds the travel state, runs the guardrail and supervisor, routes through selected specialist agents, creates a draft, pauses for review, and generates the final response. |
| MCP client (`mcp_client.py`) | Connects to the remote Tavily MCP service and launches/connects to AviationStack and the local weather MCP server. Exposes helper functions used by the agents. |
| Weather MCP server (`custom_weather_mcp_server.py`) | Exposes `get_current_weather` and `get_forecast` tools backed by the OpenWeather API. It runs over stdio when launched by the MCP client. |
| Groq LLM | The `ChatGroq` client uses `llama-3.3-70b-versatile` for guardrail classification, supervisor decisions, destination extraction, analysis, draft generation, and final response generation. |
| PostgreSQL | Stores LangGraph checkpoints through `PostgresSaver`, allowing the workflow to pause and resume using a thread ID. |
| External MCP/data services | Tavily provides web search, AviationStack MCP provides airport and airline data, and OpenWeather provides current weather and forecast data. |

## Workflow and routing

The graph is defined in `backend.py`. Specialist agents execute sequentially in this fixed order when selected: flight, hotel, weather, budget, then itinerary. The itinerary agent is always included.

```mermaid
flowchart TD
    Start([Start]) --> Supervisor[Supervisor and input guardrail]
    Supervisor -->|Not travel-related or blocked| Blocked[Return guardrail response]
    Blocked --> EndBlocked([End])
    Supervisor -->|Allowed; select required specialists| Flight{Flight agent selected?}
    Flight -->|Yes| FlightAgent[Flight agent]
    Flight -->|No| Hotel{Hotel agent selected?}
    FlightAgent --> Hotel
    Hotel -->|Yes| HotelAgent[Hotel agent]
    Hotel -->|No| Weather{Weather agent selected?}
    HotelAgent --> Weather
    Weather -->|Yes| WeatherAgent[Weather agent]
    Weather -->|No| Budget{Budget agent selected?}
    WeatherAgent --> Budget
    Budget -->|Yes| BudgetAgent[Budget agent]
    Budget -->|No| Itinerary[Itinerary agent]
    BudgetAgent --> Itinerary
    Itinerary --> Draft[Create draft itinerary]
    Draft --> Pause[[Pause for human review]]
    Pause -->|Approve| Final[Final response agent]
    Pause -->|Reject with feedback| Final
    Final --> End([End])
```

### Node responsibilities

1. **Supervisor and input guardrail**
   - Uses the LLM to classify whether a request is about travel planning/information or is clearly unrelated or harmful.
   - A blocked request is routed to a response node and then ends without invoking specialist agents.
   - For an allowed request, a second LLM prompt selects relevant specialists and extracts trip constraints: destination, origin, duration, budget, travel style, and preferences.
   - Selected specialists are normalized to the supported set and execute in the fixed order above. The itinerary specialist is always added.
   - If the supervisor response cannot be parsed, the implementation falls back to the full specialist workflow. If guardrail parsing/model execution errors, the current implementation fails open and allows the request.

2. **Flight agent**
   - Requests airport and airline data from AviationStack MCP (`list_airports` and `list_airlines`).
   - Uses the LLM to produce route guidance, likely airports, airlines, typical duration, estimated airfare range, seasonal warning, and booking advice.
   - This is guidance, not a flight booking or guaranteed live fare lookup.

3. **Hotel agent**
   - Sends a destination-oriented hotel search to Tavily MCP (`tavily_search`).
   - If that search is unavailable, the agent records a message asking the downstream plan to use clearly labeled general, non-live accommodation advice.

4. **Weather agent**
   - Uses the LLM to extract the destination, then calls the weather MCP server for current conditions and a forecast.
   - The local MCP server calls OpenWeather. If live weather is unavailable, the agent records a fallback advising the traveler to verify conditions before departure.

5. **Budget agent**
   - Uses the user request, parsed trip constraints, and collected flight, hotel, and weather results to assess estimated costs, risks, savings, and feasibility.
   - Estimates are to be labeled approximate when exact live prices are unavailable.

6. **Itinerary agent**
   - Combines the user request, constraints, and available specialist results into a practical draft itinerary.

7. **Human approval node**
   - Uses LangGraph `interrupt()` to pause the graph with the draft and approval instructions.
   - The browser displays the draft and offers approval or a revision-feedback field.
   - The approval/revision decision resumes the same graph thread. Revision feedback is passed to the final-response agent; it does not rerun specialist agents or recreate the draft.

8. **Final response agent**
   - Uses the approval decision, revision feedback (if any), draft, constraints, and specialist results to create a polished response.
   - The intended response sections are trip summary, flight information, hotel suggestions, weather, day-by-day itinerary, estimated budget, and recommendations.

## MCP integrations and transports

| MCP server | Transport and launch method | Tools used by this project | Underlying service |
|---|---|---|---|
| Tavily | Remote Streamable HTTP MCP endpoint | `tavily_search` | Tavily search |
| AviationStack | `stdio`; started by running the `aviationstack-mcp` package with `uvx` | `list_airports`, `list_airlines` | AviationStack data |
| Weather MCP | `stdio`; started with the active Python interpreter and `custom_weather_mcp_server.py` | `get_current_weather`, `get_forecast` | OpenWeather current weather and forecast endpoints |

The MCP client loads the requested server/tool when an agent needs it. Required API keys and the `uvx` executable are checked when the corresponding integrations are used.

## Request and approval sequence

```mermaid
sequenceDiagram
    actor Traveler
    participant UI as Browser UI
    participant API as FastAPI
    participant Graph as LangGraph
    participant DB as PostgreSQL checkpointer
    participant Agents as Supervisor and selected agents
    participant MCP as MCP services
    participant LLM as Groq LLM

    Traveler->>UI: Enter trip request
    UI->>API: POST /api/travel {message, thread_id?}
    API->>Graph: Start graph invocation
    Graph->>DB: Save/retrieve checkpoint for thread
    Graph->>Agents: Run guardrail and supervisor
    Agents->>LLM: Classify, plan, and generate content
    opt Travel data required
        Agents->>MCP: Search or fetch travel data
        MCP-->>Agents: Tool results
    end
    Agents-->>Graph: Draft itinerary
    Graph-->>DB: Persist paused graph state
    Graph-->>API: Draft and requires_approval=true
    API-->>UI: Draft, thread ID, routing information
    UI-->>Traveler: Show draft and approval controls
    Traveler->>UI: Approve or provide revision feedback
    UI->>API: POST /api/travel/approve
    API->>Graph: Resume same thread with decision
    Graph->>DB: Load checkpoint and persist resumed state
    Graph->>LLM: Generate final response using decision/feedback
    Graph-->>API: Final travel plan
    API-->>UI: Final answer
    UI-->>Traveler: Display final plan
```

## API endpoints

### `POST /api/travel`

Starts a travel-planning workflow, or accepts an optional existing thread ID.

Request:

```json
{
  "message": "Plan a 7-day trip to Japan from Bangladesh within my budget",
  "thread_id": null
}
```

The response includes `success`, `thread_id`, `answer`, `requires_approval`, the draft and approval request when paused, selected agents, trip constraints, supervisor reasoning, guardrail status, and available specialist results.

### `POST /api/travel/approve`

Resumes a workflow paused for review.

Request:

```json
{
  "thread_id": "user_<generated-id>",
  "approved": false,
  "feedback": "Reduce hotel costs and include one free day."
}
```

When `approved` is false, non-empty feedback is required. The endpoint resumes the checkpointed thread and returns the final response.

### Other endpoints

- `GET /` serves the TripMate AI web UI.
- `GET /health` returns basic API status and a list of supported feature labels.
- `GET /favicon.ico` returns an empty JSON response.

## State and persistence

The LangGraph `TravelState` carries the user query, chat messages, guardrail result/reason, selected agents, extracted trip constraints, supervisor reasoning, specialist results, draft itinerary, approval request, approval decision, human feedback, final response, and LLM call count.

PostgreSQL is configured through `DATABASE_URL` and used by LangGraph's PostgreSQL checkpointer. Each workflow uses a `thread_id` in LangGraph's configurable context. A new ID is generated when the caller does not provide one; the UI stores the active ID in `localStorage` and reuses it for approval/resume.

## Configuration and runtime dependencies

The application reads configuration from environment variables, with `.env` loading in the Python modules:

- `GROQ_API_KEY` — required for the LLM.
- `DATABASE_URL` — required PostgreSQL connection string for the graph checkpointer; SSL mode is added if not present.
- `TAVILY_API_KEY` — used for Tavily MCP.
- `AVIATION_STACK_API_KEY` or `AVIATIONSTACK_API_KEY` — accepted names for the AviationStack MCP key.
- `OPENWEATHER_API_KEY` — used by the weather MCP server.
- `uvx` — required to launch the AviationStack MCP package.

The app is built with Python, FastAPI, Uvicorn, LangGraph, LangChain, Groq, `langchain-mcp-adapters`, MCP, and Psycopg. The Dockerfile uses Python 3.11, installs `requirements.txt`, and starts Uvicorn on port 8000, listening on `0.0.0.0`.

## Diagram notes and boundaries

- Show the browser, FastAPI, LangGraph workflow, PostgreSQL checkpointer, Groq LLM, MCP client, three MCP integrations, and OpenWeather as separate components.
- Show the human as an external actor who reviews the draft; the workflow pauses and resumes with the same thread ID.
- The supervisor routes to selected specialists serially, not in parallel.
- The project has no separate authentication, user-account, payment, reservation, or booking subsystem in the described request flow.
- Tavily hotel results and AviationStack airport/airline data are used as information sources; the system generates recommendations rather than performing bookings.
- The input guardrail is an LLM step in the graph, not a standalone API gateway or separate guardrail service.
