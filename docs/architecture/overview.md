# AI Support Desk PoC - Architecture Overview

## Introduction

AI Support Desk is a small educational Proof of Concept that demonstrates how independent software components built with different technologies cooperate as one logical application. The application is an IT Support Desk: users create, list, filter, and update support tickets through a React UI, and can also ask an AI agent in natural language to perform the same operations. The AI path exercises the Microsoft Agent Framework (Python), the Model Context Protocol (MCP), and REST integration between processes.

## Learning Objectives

This PoC is designed to teach developers the following integration patterns:

1. **Multi-repository microservices architecture**: Five independent git repositories, each with its own lifecycle, dependencies, and documentation
2. **Microsoft Agent Framework**: Building an AI agent that orchestrates tool execution based on natural language understanding
3. **Model Context Protocol (MCP)**: Exposing business operations as MCP tools and consuming them from an agent
4. **Contract-first REST integration**: Versioned REST APIs with OpenAPI documentation across service boundaries
5. **Cross-language integration**: C# (API + MCP), Python (Agent), TypeScript (Frontend) working together
6. **Docker Compose orchestration**: Local development environment with health checks, networking, and dependency management

## System Architecture

```mermaid
graph TD
    subgraph Client
        FE["ai-support-desk-frontend<br/>React + TypeScript + Vite<br/>Chat UI + Ticket Dashboard"]
    end

    subgraph APIRepo["ai-support-desk-api (C#)"]
        API["ASP.NET Core Web API<br/>REST /api/v1<br/>Business logic, validation,<br/>EF Core migrations"]
    end

    subgraph AgentRepo["ai-support-desk-agent (Python)"]
        AGENT["Agent Service<br/>Microsoft Agent Framework<br/>Azure OpenAI<br/>MCP Client"]
    end

    subgraph MCPRepo["ai-support-desk-mcp (C#)"]
        MCP["MCP Server<br/>Official MCP C# SDK<br/>Streamable HTTP transport"]
    end

    DB[("PostgreSQL<br/>supportdesk database")]

    FE -- "1. HTTP REST (JSON)" --> API
    API -- "2. HTTP REST (JSON)<br/>agent integration endpoint" --> AGENT
    AGENT -- "3. MCP protocol (Streamable HTTP)" --> MCP
    MCP -- "4. HTTP REST (JSON)" --> API
    API -- "5. SQL via EF Core" --> DB

    INFRA["ai-support-desk-infrastructure<br/>Docker Compose, env files,<br/>networking, health checks, docs"]
    INFRA -.-> FE
    INFRA -.-> API
    INFRA -.-> AGENT
    INFRA -.-> MCP
    INFRA -.-> DB
```

## Architectural Rules

The system enforces strict architectural boundaries:

1. **Single Database Writer**: Only the API accesses PostgreSQL directly. No other service has database credentials or connection strings.

2. **Unidirectional Dependencies**: 
   - Frontend → API (only)
   - API → Agent (for agent turns)
   - Agent → MCP Server (for tool execution)
   - MCP Server → API (for business operations)
   - API → PostgreSQL (for persistence)

3. **No Business Logic in MCP Server**: The MCP Server is purely a translation layer between MCP tool calls and REST API calls. All business rules live in the API.

4. **Contract-First Integration**: Each service boundary is defined by an explicit contract (REST OpenAPI, Agent HTTP contract, MCP tool schemas). Changes to contracts require coordination.

5. **Independent Repository Lifecycle**: Each of the five repositories can be developed, tested, and versioned independently, as long as contracts are respected.

## Communication Flows

### Flow A: Natural-Language Ticket Creation (AI Path)

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant FE as Frontend (React)
    participant API as API (C#)
    participant AG as Agent (Python)
    participant MCP as MCP Server (C#)
    participant AO as Azure OpenAI
    participant PG as PostgreSQL

    U->>FE: "I cannot connect to the VPN. Please create a high-priority ticket."
    FE->>API: POST /api/v1/agent/turns {conversationId, userId, message}
    API->>AG: POST /api/v1/agent/turns (Agent HTTP contract)
    AG->>AO: model call with agent instructions + MCP tool list
    AO-->>AG: tool call decision: create_ticket(title, priority="High")
    AG->>MCP: MCP tools/call create_ticket (Streamable HTTP)
    MCP->>API: POST /api/v1/tickets {title, description, priority:"High", userId}
    API->>PG: INSERT Ticket (EF Core)
    PG-->>API: ticket row (UUID)
    API-->>MCP: 201 Created + TicketResponse
    MCP-->>AG: structured MCP tool result (ticket summary)
    AG->>AO: model call with tool result to compose the reply
    AO-->>AG: "Ticket T-… created with High priority."
    AG-->>API: AgentTurnResponse {reply, toolInvocations[]}
    API->>PG: INSERT AgentLog (one row per tool invocation)
    API-->>FE: AgentTurnResponse (+ traceId)
    FE-->>U: chat reply + visible tool invocation details
```

### Flow B: Direct Ticket Operations (Dashboard Path)

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant FE as Frontend (React)
    participant API as API (C#)
    participant PG as PostgreSQL

    U->>FE: open dashboard, filter status=Open, priority=High
    FE->>API: GET /api/v1/tickets?status=Open&priority=High
    API->>PG: SELECT tickets (EF Core, filtered query)
    PG-->>API: rows
    API-->>FE: TicketListResponse
    U->>FE: change ticket status to InProgress
    FE->>API: PATCH /api/v1/tickets/{id}/status {"status":"InProgress"}
    API->>PG: UPDATE ticket (UpdatedAt bumped)
    PG-->>API: updated row
    API-->>FE: TicketResponse
```

## Repository Structure

The system consists of five independent git repositories:

```
AI-Support-Desk/
├── ai-support-desk-infrastructure/   # Docker Compose + architecture docs
├── ai-support-desk-api/              # C# REST API + PostgreSQL
├── ai-support-desk-mcp/              # C# MCP Server
├── ai-support-desk-agent/            # Python Agent + Azure OpenAI
└── ai-support-desk-frontend/         # React TypeScript UI
```

Each repository contains:
- `.kiro/` workspace configuration (or similar project structure)
- `requirements.md`, `design.md`, `tasks.md` (spec documents)
- `README.md` (local development instructions)
- Language-specific dependency management files
- Independent git history and version control

## Implementation Order

Repositories should be implemented in dependency order:

1. **ai-support-desk-infrastructure** — Docker Compose skeleton, environment variable examples, documentation hub
2. **ai-support-desk-api** — Database schema, entities, REST endpoints, OpenAPI contract
3. **ai-support-desk-mcp** — MCP tools wrapping the API (depends on running API)
4. **ai-support-desk-agent** — Agent with MCP client (depends on running MCP Server)
5. **ai-support-desk-frontend** — UI consuming the API (depends on API contract)

## Service Endpoints

| Service | Port | Key Endpoints |
|---------|------|---------------|
| **Frontend** | 5173 | UI accessible at http://localhost:5173 |
| **API** | 8080 | `/api/v1/tickets`, `/api/v1/agent/turns`, `/health`, `/swagger` |
| **Agent** | 8000 | `/api/v1/agent/turns`, `/health` |
| **MCP** | 32000 | `/mcp` (MCP Streamable HTTP), `/health` |
| **PostgreSQL** | 5432 | Database: `supportdesk` |

## Technology Stack

| Repository | Languages/Frameworks |
|------------|---------------------|
| **infrastructure** | Docker Compose, YAML, Markdown |
| **api** | C# (.NET 8), ASP.NET Core, EF Core, PostgreSQL, FluentValidation, Swagger |
| **mcp** | C# (.NET 8), Official MCP C# SDK, ASP.NET Core |
| **agent** | Python 3.12+, Microsoft Agent Framework, Azure OpenAI SDK, FastAPI |
| **frontend** | TypeScript, React, Vite, CSS |

## Security Considerations (Local Development)

This PoC uses simplified security suitable only for local development:

- **Static API Key**: Single `DEV_API_KEY` shared via environment variables
- **No User Authentication**: Demo users are pre-seeded in the database
- **Internal Network Only**: Agent and MCP endpoints are not exposed outside Docker network
- **Environment Variables**: All secrets configured via `.env` file (never committed)

**Warning**: This authentication model is NOT suitable for production use. It is designed for local learning and development only.

## Out of Scope

The following are explicitly excluded from this PoC:

- Production-grade authentication/authorization
- Multi-tenancy or organization management
- User management CRUD operations
- Kubernetes or cloud deployment
- Message queues or event streaming
- Caching layers
- Streaming chat responses
- LangChain/LangGraph frameworks
- Mobile applications

## Next Steps

For detailed information on specific aspects of the architecture, see:

- [Integration Contracts](./integration-contracts.md) — All REST, Agent HTTP, and MCP tool contracts
- [Component Responsibilities](./component-responsibilities.md) — Detailed responsibilities of each repository
- [Local Development Guide](./local-development.md) — Step-by-step setup instructions
