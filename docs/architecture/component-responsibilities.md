# Component Responsibilities

This document defines the purpose, boundaries, and responsibilities of each repository in the AI Support Desk PoC. These boundaries are architectural rules that must be respected to maintain the learning value and integration patterns demonstrated by this system.

## Repository 1: ai-support-desk-infrastructure

**Location**: `ai-support-desk-infrastructure/`

**Purpose**: The local development environment and integration documentation hub for all four application repositories.

**Technology Stack**: Docker Compose, YAML, `.env` examples, Markdown documentation

### Responsibilities

1. **Docker Compose Orchestration**
   - Define and manage all five services: `frontend`, `api`, `agent`, `mcp`, `postgres`
   - Configure shared bridge network `ai-support-desk-net`
   - Define persistent volume for PostgreSQL data
   - Configure service DNS names and port mappings

2. **Health Check Configuration**
   - Define health check commands for all services
   - Configure health check intervals, timeouts, and retry policies
   - Define service startup dependencies based on health status

3. **Environment Variable Management**
   - Provide `.env.example` with all configuration variables
   - Document each variable's purpose, default value, and security considerations
   - Centralize configuration for all services

4. **Integration Documentation**
   - Maintain central architecture documentation under `docs/architecture/`
   - Document repository boundaries and integration patterns
   - Provide local development setup instructions
   - Document service URLs, ports, and networking

5. **Local Development Tooling**
   - Provide startup and shutdown scripts
   - Provide database reset or seed data scripts (optional)
   - Provide log aggregation or viewing helpers (optional)

### What This Repository Does NOT Do

- ❌ Contains NO application business logic
- ❌ Contains NO application source code
- ❌ Does NOT define DTOs or data models (only documents them)
- ❌ Does NOT implement any REST endpoints or services
- ❌ Does NOT access PostgreSQL or any other service directly

### Key Files

- `docker-compose.yml` — Service orchestration
- `.env.example` — Configuration template
- `README.md` — Quick start guide
- `docs/architecture/` — Central integration documentation
  - `overview.md` — System architecture and learning objectives
  - `integration-contracts.md` — All cross-repository contracts
  - `component-responsibilities.md` — This document
  - `local-development.md` — Setup and run instructions

---

## Repository 2: ai-support-desk-api

**Location**: `ai-support-desk-api/`

**Purpose**: Owns the data, the business rules, and every business operation exposed to the rest of the system.

**Technology Stack**: C# (.NET 8), ASP.NET Core Web API, Entity Framework Core, PostgreSQL, FluentValidation, Swagger/OpenAPI

### Responsibilities

1. **Data Ownership and Persistence**
   - Define EF Core entities: `User`, `Ticket`, `AgentLog`
   - Manage PostgreSQL connection and connection string
   - Create and apply EF Core migrations
   - Seed demo users at startup

2. **Business Logic**
   - Implement all ticket operations: create, retrieve, list, update status, update priority
   - Enforce validation rules: title/description length, enum constraints, FK constraints
   - Enforce business rules: status transitions, timestamp management
   - Maintain data consistency and referential integrity

3. **REST API Contract (versioned `/api/v1`)**
   - Expose REST endpoints for all ticket operations
   - Expose agent integration endpoint (`POST /api/v1/agent/turns`)
   - Expose agent log retrieval endpoint (`GET /api/v1/agent/logs/{conversationId}`)
   - Return consistent DTOs and error responses

4. **Agent Integration**
   - Forward `AgentTurnRequest` to Agent service over HTTP
   - Parse `AgentTurnResponse` from Agent
   - Persist one `AgentLog` row per tool invocation in response
   - Map Agent transport failures to `503 AGENT_UNAVAILABLE` error

5. **OpenAPI Documentation**
   - Generate and serve OpenAPI/Swagger document
   - Serve Swagger UI at `/swagger`
   - Document all endpoints, DTOs, enums, and error responses

6. **Authentication Middleware**
   - Validate `X-Api-Key` header on all `/api/v1` endpoints
   - Return `401 AUTH_ERROR` on missing or invalid key
   - Exempt `/health` endpoint from authentication

7. **Health Checks**
   - Implement `GET /health` returning `{"status":"healthy"}`

8. **Structured Logging**
   - Log all requests with trace correlation ID
   - Log validation failures, business rule violations, and errors
   - DO NOT log sensitive data (API keys, full credentials)

### What This Repository Does NOT Do

- ❌ Does NOT contain agent orchestration logic (that's in Agent service)
- ❌ Does NOT implement MCP tools (that's in MCP Server)
- ❌ Does NOT contain UI components (that's in Frontend)
- ❌ Does NOT call MCP Server directly (only Agent calls MCP)

### Architectural Rules

1. **Single Database Writer**: This is the ONLY repository that writes to PostgreSQL.
2. **Contract Authority**: The OpenAPI document generated by this repository is the authoritative REST contract.
3. **No Agent Logic**: Agent instructions, tool selection, and reply composition live in the Agent service.
4. **UpdatedAt Bumping**: Every mutating operation updates `UpdatedAt` timestamp.

### Key Files

- `src/Api/Program.cs` — Application entry point
- `src/Api/Controllers/` — REST endpoint controllers
- `src/Api/Data/SupportDeskDbContext.cs` — EF Core DbContext
- `src/Api/Entities/` — Entity definitions (User, Ticket, AgentLog)
- `src/Api/DTOs/` — Request/response DTOs
- `src/Api/Migrations/` — EF Core migrations
- `tests/Api.Tests/` — Unit and integration tests

---

## Repository 3: ai-support-desk-agent

**Location**: `ai-support-desk-agent/`

**Purpose**: Hosts the AI agent that turns natural language into tool invocations and natural language answers.

**Technology Stack**: Python 3.12+, Microsoft Agent Framework Python SDK, Azure OpenAI SDK, FastAPI (or similar HTTP framework)

### Responsibilities

1. **Agent Instructions (System Prompt)**
   - Define agent scope: ticket operations only (create, get, list, update status, update priority)
   - Define tone: helpful, professional IT support
   - Define tool selection guidance: map user intents to MCP tools
   - Define refusal behavior: decline out-of-scope requests politely

2. **Natural Language Understanding**
   - Accept `AgentTurnRequest` with user message
   - Call Azure OpenAI with agent instructions, conversation history, and MCP tool list
   - Parse model's tool call decision (tool name and arguments)

3. **MCP Client Integration**
   - Connect to MCP Server over Streamable HTTP at startup
   - List available tools and cache tool schemas
   - Invoke selected MCP tool with arguments from model
   - Capture structured tool result or error

4. **Tool Execution Orchestration**
   - Execute tool calls decided by the model
   - Handle tool errors gracefully
   - Call Azure OpenAI again with tool result to compose natural language reply

5. **Conversation Management**
   - Store conversation history keyed by `conversationId`
   - Retrieve and append messages to maintain context
   - In-memory storage (PoC scope; no database)

6. **Agent HTTP Endpoint**
   - Expose `POST /api/v1/agent/turns` endpoint
   - Accept `AgentTurnRequest` from API service
   - Return `AgentTurnResponse` with reply and tool invocations
   - Return `ErrorResponse` with `code: "AGENT_INTERNAL_ERROR"` on internal failures

7. **Health Checks**
   - Implement `GET /health` returning `{"status":"healthy"}`

8. **Structured Logging**
   - Log agent turns, tool selections, and tool results
   - DO NOT log full model prompts or Azure OpenAI API keys

### What This Repository Does NOT Do

- ❌ Does NOT access PostgreSQL (only API accesses database)
- ❌ Does NOT implement MCP tools (that's in MCP Server)
- ❌ Does NOT expose endpoints to Frontend (only API calls Agent)
- ❌ Does NOT contain business logic (only orchestration)

### Architectural Rules

1. **MCP Client Only**: This service consumes MCP tools; it does not expose them.
2. **No Business Rules**: Business validation lives in the API; this service only orchestrates.
3. **Conversation Isolation**: Each `conversationId` has independent history.
4. **Tool Result Trust**: Trust structured tool results from MCP Server; do not re-validate.

### Key Files

- `src/agent/main.py` — Application entry point, FastAPI server
- `src/agent/instructions.py` — Agent system prompt and instructions
- `src/agent/orchestrator.py` — Turn handling and tool orchestration
- `src/agent/mcp_client.py` — MCP client integration
- `src/agent/conversation_store.py` — In-memory conversation history
- `tests/` — Unit tests with stubbed model and MCP responses

---

## Repository 4: ai-support-desk-mcp

**Location**: `ai-support-desk-mcp/`

**Purpose**: An independent MCP Server that exposes the API's business operations as MCP tools.

**Technology Stack**: C# (.NET 8), Official MCP C# SDK, ASP.NET Core, `HttpClient`

### Responsibilities

1. **MCP Tool Exposure**
   - Define five MCP tools: `create_ticket`, `get_ticket`, `list_tickets`, `update_ticket_status`, `update_ticket_priority`
   - Provide JSON-Schema-compatible input definitions for each tool
   - Provide tool descriptions for agent discovery

2. **API Client Integration**
   - Call API REST endpoints over HTTP for each tool invocation
   - Include `X-Api-Key` header on all API calls
   - Parse API responses into structured tool results

3. **Error Mapping**
   - Map API `404` → MCP tool error `"NOT_FOUND"`
   - Map API `400` → MCP tool error `"VALIDATION_ERROR"`
   - Map transport failures → MCP tool error `"TOOL_EXECUTION_FAILED"`
   - Map API `401` → MCP tool error `"TOOL_EXECUTION_FAILED"` (config error)

4. **MCP Streamable HTTP Transport**
   - Serve MCP protocol endpoint at `/mcp`
   - Listen on `MCP_PORT` (default `32000`)
   - Support MCP tool discovery and execution

5. **Health Checks**
   - Implement `GET /health` returning `{"status":"healthy"}`

6. **Structured Logging**
   - Log tool invocations with tool name and trace ID
   - Forward API trace ID upstream for correlation
   - DO NOT log API key or sensitive tool arguments

### What This Repository Does NOT Do

- ❌ Does NOT contain business logic (only translation layer)
- ❌ Does NOT access PostgreSQL (only API accesses database)
- ❌ Does NOT implement agent orchestration (that's in Agent service)
- ❌ Does NOT validate business rules (trusts API validation)
- ❌ Does NOT fabricate data on API failures (returns errors)

### Architectural Rules

1. **No Business Logic**: This is a pure translation layer. All validation and business rules live in the API.
2. **API Exclusive**: Only calls the API; never accesses the database or other services.
3. **One Tool = One Endpoint**: Each MCP tool maps to exactly one REST endpoint.
4. **Error Transparency**: Failures are mapped and surfaced, never hidden or fabricated.

### Key Files

- `src/Mcp/Program.cs` — Application entry point
- `src/Mcp/Tools/` — MCP tool definitions and handlers
- `src/Mcp/ApiClient.cs` — HTTP client for API calls
- `src/Mcp/ErrorMapper.cs` — API error to MCP error mapping
- `tests/Mcp.Tests/` — Unit tests with mocked HttpClient

---

## Repository 5: ai-support-desk-frontend

**Location**: `ai-support-desk-frontend/`

**Purpose**: The single user-facing UI for both the ticket dashboard and the AI chat experience.

**Technology Stack**: TypeScript, React, Vite, plain CSS

### Responsibilities

1. **Ticket Dashboard**
   - Display ticket list with title, status, priority, creation date
   - Provide create ticket form (title, description, priority)
   - Provide ticket detail view (all fields)
   - Provide status and priority filter controls
   - Provide status and priority update controls

2. **AI Chat Interface**
   - Display conversation pane with message history
   - Provide message input field and send button
   - Display agent replies in chat history
   - Display tool invocations (tool name, arguments, result summary)

3. **API Client Module**
   - Typed API client for all API endpoints
   - Include `X-Api-Key` header on all requests
   - Parse and handle `ErrorResponse` structures
   - Display validation errors and other error messages

4. **State Management**
   - Manage ticket list state (fetching, filtering, updating)
   - Manage conversation state per `conversationId`
   - Handle loading and error states

5. **Styling and UX**
   - Responsive layout (desktop-focused; mobile optional)
   - Two-column layout (dashboard | chat) or tabbed navigation
   - Basic CSS styling for forms, cards, chat bubbles

### What This Repository Does NOT Do

- ❌ Does NOT call Agent or MCP Server directly (only API)
- ❌ Does NOT access PostgreSQL
- ❌ Does NOT contain business logic (only UI logic)
- ❌ Does NOT implement agent instructions or tool definitions

### Architectural Rules

1. **API Exclusive**: Only communicates with the API; never calls Agent or MCP directly.
2. **Conversation ID Management**: Frontend generates and manages `conversationId` for each chat session.
3. **Tool Invocation Visibility**: Must render `toolInvocations` array for educational transparency.

### Key Files

- `src/main.tsx` — Application entry point
- `src/App.tsx` — Root component with routing
- `src/api/client.ts` — Typed API client
- `src/components/TicketDashboard.tsx` — Ticket list and management
- `src/components/ChatPanel.tsx` — AI chat interface
- `src/components/ToolInvocationList.tsx` — Tool execution display
- `tests/` — Component tests

---

## Cross-Repository Integration Summary

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
│  Responsibilities: UI, state, API calls                      │
└────────────────────┬────────────────────────────────────────┘
                     │ REST (JSON)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                     API (C# / ASP.NET Core)                  │
│  Responsibilities: Business logic, DB, OpenAPI, Agent proxy  │
└──────┬──────────────────────────────────────────────┬───────┘
       │ HTTP REST                                     │ SQL
       ▼                                               ▼
┌──────────────────┐                            ┌──────────────┐
│  Agent (Python)  │                            │  PostgreSQL  │
│  Microsoft Agent │                            │  supportdesk │
│  Framework       │                            └──────────────┘
└────────┬─────────┘
         │ MCP (Streamable HTTP)
         ▼
┌──────────────────────────────────────────────────────────────┐
│                    MCP Server (C# / MCP SDK)                  │
│  Responsibilities: MCP tools, API translation, error mapping  │
└────────────────────┬─────────────────────────────────────────┘
                     │ REST (JSON)
                     ▼
              (back to API)
```

## Repository Boundary Rules

1. **Data Ownership**: Only `api` accesses PostgreSQL.
2. **Business Logic**: Only `api` contains business validation and rules.
3. **Tool Exposure**: Only `mcp` exposes MCP tools.
4. **Agent Logic**: Only `agent` contains agent instructions and orchestration.
5. **UI Logic**: Only `frontend` contains user interface components.
6. **Documentation Hub**: Only `infrastructure` contains central integration docs.

Violating these boundaries breaks the learning objectives and architectural patterns this PoC demonstrates.
