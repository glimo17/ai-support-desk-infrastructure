# AI Support Desk PoC - Infrastructure Repository

This repository contains the Docker Compose orchestration and central architecture documentation for the AI Support Desk Proof of Concept.

## Overview

The AI Support Desk PoC is an educational demonstration of how five independent repositories built with different technologies cooperate as one application. This infrastructure repository provides:

- **Docker Compose orchestration** for local development
- **Central architecture documentation** describing all integration contracts
- **Environment configuration templates** for all services
- **Local development setup instructions**

## Quick Start

### Prerequisites

Install the following on your local machine:

- **Docker Desktop** (or Docker Engine + Docker Compose)
- **.NET 8 SDK** (for API and MCP repositories)
- **Python 3.12+** (for Agent repository)
- **Node.js LTS** (for Frontend repository)
- **Azure OpenAI resource** with a deployed model

### Setup Steps

1. **Clone all five repositories** side by side in the same parent directory:

   ```bash
   mkdir AI-Support-Desk
   cd AI-Support-Desk
   
   git clone <infrastructure-repo-url> ai-support-desk-infrastructure
   git clone <api-repo-url> ai-support-desk-api
   git clone <mcp-repo-url> ai-support-desk-mcp
   git clone <agent-repo-url> ai-support-desk-agent
   git clone <frontend-repo-url> ai-support-desk-frontend
   ```

2. **Configure environment variables**:

   ```bash
   cd ai-support-desk-infrastructure
   cp .env.example .env
   ```

3. **Edit `.env` and add your Azure OpenAI credentials**:

   ```bash
   # Required: Configure your Azure OpenAI credentials
   AZURE_OPENAI_ENDPOINT=https://YOUR_RESOURCE_NAME.openai.azure.com/
   AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o-mini
   AZURE_OPENAI_API_KEY=your_azure_openai_api_key
   
   # Recommended: Change the default passwords
   POSTGRES_PASSWORD=your_secure_password
   DEV_API_KEY=your_local_dev_api_key
   ```

4. **Start all services**:

   ```bash
   docker-compose up --build
   ```

   This will:
   - Build Docker images for all five services
   - Start PostgreSQL and initialize the database
   - Run database migrations and seed demo users
   - Start API, MCP Server, Agent, and Frontend
   - Wait for all health checks to pass

5. **Verify the installation**:

   - **Frontend**: Open `http://localhost:5173` in your browser
   - **API Swagger**: Open `http://localhost:8080/swagger`
   - **Health checks**:
     ```bash
     curl http://localhost:8080/health  # API
     curl http://localhost:8000/health  # Agent
     curl http://localhost:32000/health # MCP
     ```

## Repository Structure

```
ai-support-desk-infrastructure/
├── docs/
│   └── architecture/
│       ├── overview.md                    # System architecture and learning objectives
│       ├── integration-contracts.md       # All REST, Agent HTTP, and MCP contracts
│       ├── component-responsibilities.md  # Per-repository responsibilities
│       └── local-development.md          # Detailed setup and troubleshooting
├── scripts/                               # Optional helper scripts (future)
├── docker-compose.yml                     # Docker Compose orchestration
├── .env.example                          # Environment variable template
├── .gitignore                            # Git ignore rules
└── README.md                             # This file
```

## Service Endpoints

Once running, the following services are available:

| Service | URL | Description |
|---------|-----|-------------|
| **Frontend** | http://localhost:5173 | React UI with ticket dashboard and AI chat |
| **API** | http://localhost:8080 | C# REST API with Swagger UI at `/swagger` |
| **Agent** | http://localhost:8000 | Python Agent service (internal use only) |
| **MCP** | http://localhost:32000 | C# MCP Server (internal use only) |
| **PostgreSQL** | localhost:5432 | Database (credentials in `.env`) |

## Usage

### Starting Services

```bash
# Start all services (builds on first run)
docker-compose up --build

# Start in detached mode (background)
docker-compose up -d

# Start specific service
docker-compose up api
```

### Stopping Services

```bash
# Graceful shutdown
docker-compose down

# Remove volumes (resets database)
docker-compose down -v
```

### Viewing Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f api
docker-compose logs -f agent

# Last 100 lines
docker-compose logs --tail=100 api
```

### Testing the Integration

**Create a ticket via dashboard:**
1. Open http://localhost:5173
2. Fill in the create ticket form
3. Submit and verify the ticket appears in the list

**Create a ticket via AI chat:**
1. Open the chat panel in the frontend
2. Send a message: `"I cannot connect to the VPN. Please create a high-priority ticket."`
3. Verify the agent creates a ticket and displays tool invocations

**Test via API directly:**
```bash
# Create a ticket
curl -X POST http://localhost:8080/api/v1/tickets \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: local-dev-key" \
  -d '{
    "title": "Test ticket",
    "description": "Testing the API",
    "priority": "Medium",
    "userId": "<seeded-user-id>"
  }'

# List tickets
curl http://localhost:8080/api/v1/tickets \
  -H "X-Api-Key: local-dev-key"
```

## Architecture

The system consists of five independent git repositories:

```
┌─────────────┐
│   Frontend  │  React + TypeScript
│   (UI)      │
└──────┬──────┘
       │ REST
       ▼
┌─────────────┐
│     API     │  C# / ASP.NET Core / PostgreSQL
│  (Business) │  (owns database and business logic)
└──┬─────────┬┘
   │ HTTP    │ SQL
   ▼         ▼
┌─────┐  ┌─────────┐
│Agent│  │PostgreSQL
└──┬──┘  └─────────┘
   │ MCP
   ▼
┌─────┐
│ MCP │  C# / Official MCP SDK
│Server
└─────┘
```

**Key architectural rules:**
- Only the API accesses PostgreSQL
- Frontend only calls API (never Agent or MCP directly)
- Agent orchestrates tool execution via MCP Server
- MCP Server translates MCP tool calls to REST API calls

## Documentation

For detailed information, see the architecture documentation:

- **[Architecture Overview](docs/architecture/overview.md)** — System design, diagrams, learning objectives
- **[Integration Contracts](docs/architecture/integration-contracts.md)** — All REST, Agent HTTP, and MCP tool contracts
- **[Component Responsibilities](docs/architecture/component-responsibilities.md)** — Detailed responsibilities of each repository
- **[Local Development Guide](docs/architecture/local-development.md)** — Step-by-step setup, troubleshooting, and testing

## Common Issues

### Services fail to start

- **Solution**: Check logs with `docker-compose logs <service>`
- Verify all prerequisites are installed
- Verify `.env` file exists and contains valid Azure OpenAI credentials

### Azure OpenAI authentication errors

- **Solution**: Verify credentials in `.env`:
  - `AZURE_OPENAI_ENDPOINT` matches your Azure resource
  - `AZURE_OPENAI_DEPLOYMENT_NAME` matches your deployed model
  - `AZURE_OPENAI_API_KEY` is correct

### Port conflicts

- **Solution**: Change ports in `.env`:
  ```bash
  API_PORT=8081
  AGENT_PORT=8001
  MCP_PORT=32001
  FRONTEND_PORT=5174
  ```

### Database connection errors

- **Solution**: 
  - Wait for PostgreSQL to be healthy (check logs)
  - Verify `POSTGRES_PASSWORD` in `.env`
  - Reset database: `docker-compose down -v && docker-compose up`

## Development Workflow

### Making changes to a service

1. Stop the service: `docker-compose stop <service>`
2. Make your code changes in the repository
3. Rebuild and restart: `docker-compose up --build <service>`

### Resetting the database

```bash
# Remove volumes and restart
docker-compose down -v
docker-compose up
```

### Running services individually (without Docker)

See the [Local Development Guide](docs/architecture/local-development.md#option-b-running-services-individually-development) for instructions on running each service natively.

## Testing

For comprehensive end-to-end testing instructions, see **[TESTING_GUIDE.md](TESTING_GUIDE.md)**.

The testing guide includes:
- Step-by-step verification of all services
- API endpoint testing with curl examples
- MCP tool discovery and invocation tests
- Frontend workflow testing
- Full integration flow scenarios
- Troubleshooting common issues

## Related Repositories

- **ai-support-desk-api** — C# REST API with PostgreSQL
- **ai-support-desk-mcp** — C# MCP Server
- **ai-support-desk-agent** — Python Agent with Microsoft Agent Framework
- **ai-support-desk-frontend** — React TypeScript UI

Each repository has its own README with service-specific instructions.

## Security Notice

⚠️ **Local Development Only**: This configuration uses simplified security suitable only for local development:

- Static API key shared via environment variables
- Pre-seeded demo users with no authentication
- Services exposed on localhost
- No HTTPS/TLS encryption

**Do NOT use this configuration in production.**

## Clean Up

To completely remove all containers, networks, and volumes:

```bash
# Remove everything
docker-compose down -v

# Also remove images
docker-compose down --rmi all -v
```

## Support

For questions or issues:

1. Check the [Local Development Guide](docs/architecture/local-development.md) for troubleshooting
2. Review the [Architecture Documentation](docs/architecture/)
3. Check individual repository READMEs for service-specific help

## License

[Add your license information here]
