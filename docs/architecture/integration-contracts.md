# Integration Contracts

This document is the single source of truth for all contracts between the five repositories. All contract types are expressed in TypeScript-style notation as the canonical, language-neutral reference. Each repository implements its own equivalent types in its native language, using this document as the authoritative definition.

## Contract Ownership

| Contract | Owner (authoritative definition) | Consumers |
|----------|----------------------------------|-----------|
| REST API contract (`/api/v1`) | `ai-support-desk-api` (OpenAPI document) | frontend, mcp |
| Agent HTTP contract | This document | api (client), agent (server) |
| MCP tool contracts | `ai-support-desk-mcp` (JSON Schema tool inputs) | agent |
| Shared DTOs/enums | This document | All repositories |
| Environment variables | `ai-support-desk-infrastructure` (`.env.example`) | All repositories |

**Rule**: Contracts are defined once and documented centrally. Each repository re-declares only the types it needs in its own language, with this document as the source of truth for any change.

## Shared Type Definitions

### Primitive Types

```typescript
type UUID = string; // canonical string form, e.g. "7b1f3d64-6f4a-4a6e-9d2a-2f0c1a9b8e33"
type ISODateTime = string; // ISO 8601 UTC format, e.g. "2024-01-15T10:30:00Z"
```

### Enumerations (Wire Format)

**CRITICAL**: Enum values MUST match exactly across all repositories. These are the wire-format literals.

```typescript
// Ticket status lifecycle
type TicketStatus = "Open" | "InProgress" | "Resolved" | "Closed";

// Ticket priority levels
type TicketPriority = "Low" | "Medium" | "High" | "Critical";
```

**Validation Rule**: Any service receiving an enum value not in the canonical set MUST reject it with HTTP 400 and error code `"VALIDATION_ERROR"`.

## Data Transfer Objects (DTOs)

### Ticket DTOs

```typescript
interface TicketResponse {
  id: UUID;
  title: string;
  description: string;
  priority: TicketPriority;
  status: TicketStatus;
  userId: UUID;
  createdAt: ISODateTime;
  updatedAt: ISODateTime;
}

interface CreateTicketRequest {
  title: string;          // required, 1-200 chars
  description: string;    // required, 1-4000 chars
  priority: TicketPriority; // required, default "Medium" if omitted
  userId: UUID;           // required, must reference existing User
}

interface TicketQuery {
  status?: TicketStatus;      // optional filter
  priority?: TicketPriority;  // optional filter
}

interface TicketListResponse {
  items: TicketResponse[];
}

interface UpdateTicketStatusRequest {
  status: TicketStatus;
}

interface UpdateTicketPriorityRequest {
  priority: TicketPriority;
}
```

### User DTOs

```typescript
interface UserResponse {
  id: UUID;
  name: string;
  email: string;
  role: string;
  createdAt: ISODateTime;
}
```

### Agent Turn DTOs

```typescript
interface AgentTurnRequest {
  conversationId: UUID;  // created by frontend, reused across conversation
  userId: UUID;          // references existing User
  message: string;       // required, 1-2000 chars
}

interface ToolInvocation {
  toolName: string;        // MCP tool name, e.g. "create_ticket"
  arguments: object;       // JSON object as sent to MCP tool
  resultSummary: string;   // human-readable structured outcome
}

interface AgentTurnResponse {
  conversationId: UUID;
  reply: string;                      // natural-language answer
  toolInvocations: ToolInvocation[];  // array of tool executions (may be empty)
  createdAt: ISODateTime;
}
```

### Agent Log DTOs

```typescript
interface AgentLogResponse {
  id: UUID;
  conversationId: UUID;
  toolName: string;
  arguments: object;    // persisted JSON
  result: object;       // persisted JSON
  createdAt: ISODateTime;
}

interface AgentLogListResponse {
  items: AgentLogResponse[];
}
```

### Error Response

```typescript
interface ErrorResponse {
  traceId: UUID | string;
  error: {
    code: string;          // stable machine-readable code (see Error Codes below)
    message: string;       // human-readable description
    details?: object;      // optional structured details (e.g., field validation errors)
  };
}
```

**Error Codes** (exhaustive list):
- `"VALIDATION_ERROR"` — Invalid request payload (empty required field, invalid enum, format error)
- `"NOT_FOUND"` — Requested resource does not exist
- `"AUTH_ERROR"` — Missing or invalid X-Api-Key header
- `"AGENT_UNAVAILABLE"` — Agent service is unreachable or timed out
- `"AGENT_INTERNAL_ERROR"` — Agent service experienced an internal failure
- `"TOOL_EXECUTION_FAILED"` — MCP tool execution failed due to transport or API error

### Health Check Response

```typescript
interface HealthResponse {
  status: "healthy";
}
```

## REST API Contract (HTTP)

**Base URL**: `http://api:8080` (internal Docker network) or `http://localhost:8080` (from host)

**API Version**: `/api/v1` prefix for all business endpoints

**Authentication**: All `/api/v1` endpoints require `X-Api-Key: ${DEV_API_KEY}` header. The `/health` endpoint is unauthenticated.

### Endpoints

| Method | Path | Request Body | Query Params | Success Response | Error Responses |
|--------|------|--------------|--------------|------------------|-----------------|
| `POST` | `/api/v1/tickets` | `CreateTicketRequest` | — | `201 Created`<br/>`TicketResponse` | `400` `VALIDATION_ERROR`<br/>`401` `AUTH_ERROR` |
| `GET` | `/api/v1/tickets/{id}` | — | — | `200 OK`<br/>`TicketResponse` | `404` `NOT_FOUND`<br/>`400` `VALIDATION_ERROR` (malformed UUID)<br/>`401` `AUTH_ERROR` |
| `GET` | `/api/v1/tickets` | — | `status`, `priority` (optional) | `200 OK`<br/>`TicketListResponse` | `400` `VALIDATION_ERROR` (invalid enum)<br/>`401` `AUTH_ERROR` |
| `PATCH` | `/api/v1/tickets/{id}/status` | `UpdateTicketStatusRequest` | — | `200 OK`<br/>`TicketResponse` | `404` `NOT_FOUND`<br/>`400` `VALIDATION_ERROR`<br/>`401` `AUTH_ERROR` |
| `PATCH` | `/api/v1/tickets/{id}/priority` | `UpdateTicketPriorityRequest` | — | `200 OK`<br/>`TicketResponse` | `404` `NOT_FOUND`<br/>`400` `VALIDATION_ERROR`<br/>`401` `AUTH_ERROR` |
| `GET` | `/api/v1/users` | — | — | `200 OK`<br/>`UserResponse[]` | `401` `AUTH_ERROR` |
| `POST` | `/api/v1/agent/turns` | `AgentTurnRequest` | — | `200 OK`<br/>`AgentTurnResponse` | `400` `VALIDATION_ERROR`<br/>`503` `AGENT_UNAVAILABLE`<br/>`401` `AUTH_ERROR` |
| `GET` | `/api/v1/agent/logs/{conversationId}` | — | — | `200 OK`<br/>`AgentLogListResponse` | `401` `AUTH_ERROR` |
| `GET` | `/health` | — | — | `200 OK`<br/>`HealthResponse` | — |
| `GET` | `/swagger` | — | — | Swagger UI HTML | — |

**Content-Type**: All requests and responses use `application/json` except Swagger UI.

**Validation Rules**:
- Empty required fields → `400` `VALIDATION_ERROR`
- Unknown enum values → `400` `VALIDATION_ERROR`
- Malformed UUIDs → `400` `VALIDATION_ERROR`
- Non-existent FK references (e.g., invalid `userId`) → `400` `VALIDATION_ERROR`

## Agent HTTP Contract

**Base URL**: `http://agent:8000` (internal Docker network) or `http://localhost:8000` (from host)

**Purpose**: The Agent service exposes a single endpoint consumed ONLY by the API service to forward conversational turns.

**Authentication**: None (internal network only; not exposed to frontend or external clients).

### Endpoints

| Method | Path | Request Body | Success Response | Error Responses |
|--------|------|--------------|------------------|-----------------|
| `POST` | `/api/v1/agent/turns` | `AgentTurnRequest` | `200 OK`<br/>`AgentTurnResponse` | `400` `VALIDATION_ERROR`<br/>`500` `AGENT_INTERNAL_ERROR` |
| `GET` | `/health` | — | `200 OK`<br/>`HealthResponse` | — |

**Error Mapping**: The API service maps Agent transport failures (timeout, unreachable) to HTTP 503 with error code `"AGENT_UNAVAILABLE"` when responding to the frontend.

## MCP Tool Contracts

**Transport**: MCP Streamable HTTP

**Endpoint**: `http://mcp:32000/mcp` (internal Docker network)

**Purpose**: The MCP Server exposes business operations as MCP tools. The Agent service discovers and invokes these tools via the MCP protocol.

**Authentication**: The MCP Server calls the API with `X-Api-Key` header; the MCP endpoint itself is unauthenticated (internal network only).

### Tool Definitions

All tools return a structured result object:

```typescript
interface TicketToolResult {
  success: boolean;
  ticket?: TicketResponse;      // single ticket (for create, get, update operations)
  tickets?: TicketResponse[];   // multiple tickets (for list operation)
  errorCode?: string;           // present if success=false
  errorMessage?: string;        // human-readable error
}
```

#### Tool: `create_ticket`

**Description**: Creates a new support ticket.

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "Ticket title"
    },
    "description": {
      "type": "string",
      "minLength": 1,
      "maxLength": 4000,
      "description": "Detailed description of the issue"
    },
    "priority": {
      "type": "string",
      "enum": ["Low", "Medium", "High", "Critical"],
      "description": "Ticket priority level"
    },
    "userId": {
      "type": "string",
      "format": "uuid",
      "description": "UUID of the user creating the ticket"
    }
  },
  "required": ["title", "description", "priority", "userId"]
}
```

**Output**: `TicketToolResult` with `ticket` populated.

#### Tool: `get_ticket`

**Description**: Retrieves a ticket by ID.

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "ticketId": {
      "type": "string",
      "format": "uuid",
      "description": "UUID of the ticket to retrieve"
    }
  },
  "required": ["ticketId"]
}
```

**Output**: `TicketToolResult` with `ticket` populated, or `errorCode: "NOT_FOUND"` if ticket doesn't exist.

#### Tool: `list_tickets`

**Description**: Lists tickets with optional status and priority filters.

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["Open", "InProgress", "Resolved", "Closed"],
      "description": "Filter by ticket status (optional)"
    },
    "priority": {
      "type": "string",
      "enum": ["Low", "Medium", "High", "Critical"],
      "description": "Filter by ticket priority (optional)"
    }
  }
}
```

**Output**: `TicketToolResult` with `tickets` array populated (may be empty).

#### Tool: `update_ticket_status`

**Description**: Updates a ticket's status.

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "ticketId": {
      "type": "string",
      "format": "uuid",
      "description": "UUID of the ticket to update"
    },
    "status": {
      "type": "string",
      "enum": ["Open", "InProgress", "Resolved", "Closed"],
      "description": "New status value"
    }
  },
  "required": ["ticketId", "status"]
}
```

**Output**: `TicketToolResult` with updated `ticket`, or `errorCode: "NOT_FOUND"` if ticket doesn't exist.

#### Tool: `update_ticket_priority`

**Description**: Updates a ticket's priority.

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "ticketId": {
      "type": "string",
      "format": "uuid",
      "description": "UUID of the ticket to update"
    },
    "priority": {
      "type": "string",
      "enum": ["Low", "Medium", "High", "Critical"],
      "description": "New priority value"
    }
  },
  "required": ["ticketId", "priority"]
}
```

**Output**: `TicketToolResult` with updated `ticket`, or `errorCode: "NOT_FOUND"` if ticket doesn't exist.

### MCP Error Mapping

The MCP Server maps API errors to MCP tool error results:

| API Response | MCP Tool Error Code |
|--------------|---------------------|
| `404 NOT_FOUND` | `"NOT_FOUND"` |
| `400 VALIDATION_ERROR` | `"VALIDATION_ERROR"` |
| Transport failure (timeout, unreachable) | `"TOOL_EXECUTION_FAILED"` |
| `401 AUTH_ERROR` | `"TOOL_EXECUTION_FAILED"` (config error) |

## Authentication Strategy

**Local Development Only**: This authentication model is NOT suitable for production.

### Static API Key

- **Environment Variable**: `DEV_API_KEY` (default: `local-dev-key`)
- **Header Name**: `X-Api-Key`
- **Required For**: All `/api/v1/*` endpoints on the API service
- **Exempt**: `/health` endpoint

### Clients

| Client | Sends X-Api-Key? | Purpose |
|--------|------------------|---------|
| **Frontend** | ✅ Yes | All API calls from browser |
| **MCP Server** | ✅ Yes | All API calls for tool execution |
| **API** | ✅ Yes | When calling Agent service (if Agent adds auth in future) |

### Validation

- **Missing header**: HTTP 401, `ErrorResponse` with `code: "AUTH_ERROR"`
- **Incorrect key**: HTTP 401, `ErrorResponse` with `code: "AUTH_ERROR"`

## Environment Variables

All environment variables are defined in `ai-support-desk-infrastructure/.env.example`. See that file for the complete list with descriptions.

### Critical Variables by Service

#### API Service
- `DEV_API_KEY`
- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
- `AGENT_BASE_URL`

#### Agent Service
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_DEPLOYMENT_NAME`
- `AZURE_OPENAI_API_KEY`
- `MCP_ENDPOINT_URL`
- `AGENT_PORT`

#### MCP Server
- `API_BASE_URL`
- `DEV_API_KEY`
- `MCP_PORT`

#### Frontend
- `VITE_API_BASE_URL`
- `VITE_API_KEY`

## Service URLs

### Internal Docker Network

Services communicate using Docker DNS names:

- **API**: `http://api:8080`
- **Agent**: `http://agent:8000`
- **MCP**: `http://mcp:32000`
- **PostgreSQL**: `postgres:5432`
- **Frontend**: `http://frontend:5173`

### Host Machine Access

Services are exposed to the host machine on these ports:

- **API**: `http://localhost:8080`
- **Agent**: `http://localhost:8000`
- **MCP**: `http://localhost:32000`
- **PostgreSQL**: `localhost:5432`
- **Frontend**: `http://localhost:5173`

## Contract Change Management

When a contract changes:

1. **Update this document first** (single source of truth)
2. **Notify all affected repositories** in task plan or coordination document
3. **Update each repository's types** to match the canonical definition
4. **Update integration tests** to validate the new contract
5. **Document the change** in each repository's changelog or migration guide

Breaking changes require coordinated deployment of all affected services.
