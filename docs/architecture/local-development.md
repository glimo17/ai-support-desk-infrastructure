# Local Development Guide

This guide walks you through setting up and running the complete AI Support Desk PoC on your local machine.

## Prerequisites

Before starting, ensure you have the following installed:

### Required Software

1. **Docker Engine and Docker Compose**
   - Docker Desktop (macOS/Windows) or Docker Engine + Docker Compose (Linux)
   - Minimum version: Docker 20.10+, Docker Compose 2.0+
   - Verify: `docker --version` and `docker-compose --version`

2. **.NET SDK** (for API and MCP repositories)
   - Version: .NET 8.0 LTS or later
   - Download: https://dotnet.microsoft.com/download
   - Verify: `dotnet --version`

3. **Python** (for Agent repository)
   - Version: Python 3.12 or later
   - Download: https://www.python.org/downloads/
   - Verify: `python --version` or `python3 --version`

4. **Node.js** (for Frontend repository)
   - Version: Node LTS (v20+ recommended)
   - Download: https://nodejs.org/
   - Verify: `node --version` and `npm --version`

5. **Git**
   - For cloning repositories
   - Verify: `git --version`

### Azure Resources

6. **Azure OpenAI Service**
   - An active Azure subscription
   - Azure OpenAI resource with a deployed model (e.g., `gpt-4o-mini`, `gpt-4o`, or `gpt-35-turbo`)
   - API key and endpoint URL

## Repository Setup

### Step 1: Clone All Repositories

The five repositories should be cloned side by side in the same parent directory:

```bash
# Create a parent directory
mkdir AI-Support-Desk
cd AI-Support-Desk

# Clone all five repositories
git clone <infrastructure-repo-url> ai-support-desk-infrastructure
git clone <api-repo-url> ai-support-desk-api
git clone <mcp-repo-url> ai-support-desk-mcp
git clone <agent-repo-url> ai-support-desk-agent
git clone <frontend-repo-url> ai-support-desk-frontend
```

Your directory structure should look like this:

```
AI-Support-Desk/
├── ai-support-desk-infrastructure/
├── ai-support-desk-api/
├── ai-support-desk-mcp/
├── ai-support-desk-agent/
└── ai-support-desk-frontend/
```

### Step 2: Configure Environment Variables

Navigate to the infrastructure repository and create your local environment configuration:

```bash
cd ai-support-desk-infrastructure
cp .env.example .env
```

Edit the `.env` file and configure the following **required** variables:

```bash
# Azure OpenAI Configuration (REQUIRED)
AZURE_OPENAI_ENDPOINT=https://YOUR_RESOURCE_NAME.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o-mini  # or your deployed model name
AZURE_OPENAI_API_KEY=your_actual_azure_openai_api_key

# PostgreSQL Password (Recommended to change)
POSTGRES_PASSWORD=your_secure_password_here

# API Key (Recommended to change)
DEV_API_KEY=your_local_dev_api_key
```

**Security Notes:**
- ⚠️ Never commit the `.env` file to version control
- ⚠️ The `.env.example` file should contain only placeholders, never real secrets
- 🔒 Change default passwords and API keys for security

### Step 3: Verify Docker Compose Configuration

Ensure the `docker-compose.yml` file references the correct repository paths. The default configuration assumes all five repositories are in the same parent directory:

```yaml
# Example service build context
api:
  build:
    context: ../ai-support-desk-api
```

If your directory structure is different, adjust the `context` paths accordingly.

## Running the Application

### Option A: Using Docker Compose (Recommended)

This is the simplest way to run the entire stack:

```bash
# From the ai-support-desk-infrastructure directory
docker-compose up --build
```

**What happens:**
1. Docker Compose builds images for all five services
2. PostgreSQL starts and initializes the `supportdesk` database
3. API waits for PostgreSQL to be healthy, then runs migrations and seeds demo users
4. MCP Server waits for API to be healthy
5. Agent waits for MCP Server to be healthy
6. Frontend builds and starts

**Expected output:**
- All services should report healthy status
- You'll see logs from all five containers
- Initial startup may take 2-5 minutes

**Stopping the services:**
```bash
# Graceful shutdown
docker-compose down

# Remove volumes (resets database)
docker-compose down -v
```

### Option B: Running Services Individually (Development)

For active development on a specific service, you can run services individually:

#### 1. Start PostgreSQL

```bash
cd ai-support-desk-infrastructure
docker-compose up postgres -d
```

#### 2. Run the API

```bash
cd ../ai-support-desk-api

# Restore dependencies
dotnet restore

# Apply migrations
dotnet ef database update

# Run the API
dotnet run --project src/Api
```

API will be available at: `http://localhost:8080`

#### 3. Run the MCP Server

```bash
cd ../ai-support-desk-mcp

# Restore dependencies
dotnet restore

# Run the MCP Server
dotnet run --project src/Mcp
```

MCP Server will be available at: `http://localhost:32000`

#### 4. Run the Agent

```bash
cd ../ai-support-desk-agent

# Create virtual environment (first time only)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -e .

# Run the Agent
python -m agent.main
```

Agent will be available at: `http://localhost:8000`

#### 5. Run the Frontend

```bash
cd ../ai-support-desk-frontend

# Install dependencies (first time only)
npm install

# Run the dev server
npm run dev
```

Frontend will be available at: `http://localhost:5173`

## Verifying the Installation

### Step 1: Check Service Health

All services expose a `/health` endpoint:

```bash
# Check API health
curl http://localhost:8080/health
# Expected: {"status":"healthy"}

# Check Agent health
curl http://localhost:8000/health
# Expected: {"status":"healthy"}

# Check MCP Server health
curl http://localhost:32000/health
# Expected: {"status":"healthy"}
```

### Step 2: Check API Documentation

Open Swagger UI in your browser:
```
http://localhost:8080/swagger
```

You should see all API endpoints documented.

### Step 3: Verify Database Seeding

Check that demo users were seeded:

```bash
# Using psql (if installed)
psql -h localhost -U supportdesk_user -d supportdesk -c "SELECT * FROM \"Users\";"

# Or use a PostgreSQL client (DBeaver, pgAdmin, etc.)
# Host: localhost
# Port: 5432
# Database: supportdesk
# User: supportdesk_user
# Password: (from your .env file)
```

You should see at least one seeded user.

### Step 4: Test the Frontend

1. Open browser to: `http://localhost:5173`
2. You should see the ticket dashboard (may be empty initially)
3. Try creating a ticket via the dashboard form
4. Try the AI chat panel with a message like:
   ```
   I cannot connect to the VPN. Please create a high-priority ticket.
   ```
5. Verify the agent creates a ticket and shows tool invocations

## Service URLs and Ports

| Service | Internal URL (Docker) | External URL (Host) |
|---------|----------------------|---------------------|
| **Frontend** | `http://frontend:5173` | `http://localhost:5173` |
| **API** | `http://api:8080` | `http://localhost:8080` |
| **Agent** | `http://agent:8000` | `http://localhost:8000` |
| **MCP** | `http://mcp:32000` | `http://localhost:32000` |
| **PostgreSQL** | `postgres:5432` | `localhost:5432` |

**Internal URLs** are used for service-to-service communication within the Docker network.

**External URLs** are used to access services from your host machine (browser, curl, etc.).

## Common Issues and Troubleshooting

### Issue: Azure OpenAI Authentication Failures

**Symptoms:**
- Agent logs show authentication errors
- Chat messages fail with "AGENT_UNAVAILABLE" error

**Solution:**
1. Verify `AZURE_OPENAI_API_KEY` is correct in `.env`
2. Verify `AZURE_OPENAI_ENDPOINT` matches your Azure resource
3. Verify `AZURE_OPENAI_DEPLOYMENT_NAME` matches your deployed model name
4. Check Azure portal for API key permissions

### Issue: Database Connection Failures

**Symptoms:**
- API fails to start
- API logs show PostgreSQL connection errors

**Solution:**
1. Verify PostgreSQL container is running: `docker ps | grep postgres`
2. Check PostgreSQL logs: `docker logs ai-support-desk-postgres`
3. Verify `POSTGRES_PASSWORD` matches in `.env`
4. Wait for PostgreSQL to be healthy (check with health endpoint)

### Issue: MCP Tools Not Found

**Symptoms:**
- Agent logs show "no tools available"
- Chat messages don't trigger tool execution

**Solution:**
1. Verify MCP Server is running and healthy: `curl http://localhost:32000/health`
2. Check MCP Server logs: `docker logs ai-support-desk-mcp`
3. Verify `MCP_ENDPOINT_URL` is correct in `.env`
4. Restart Agent service after MCP Server is healthy

### Issue: API Key Authentication Failures

**Symptoms:**
- API returns `401 AUTH_ERROR`
- Frontend cannot create tickets

**Solution:**
1. Verify `DEV_API_KEY` matches in `.env`
2. Verify Frontend is sending `X-Api-Key` header
3. Check Frontend environment variables: `VITE_API_KEY` should match `DEV_API_KEY`
4. Restart services after changing environment variables

### Issue: Port Conflicts

**Symptoms:**
- Docker Compose fails with "port already allocated"

**Solution:**
1. Check which process is using the port: `lsof -i :<port>` (macOS/Linux) or `netstat -ano | findstr :<port>` (Windows)
2. Stop the conflicting process, or
3. Change the port in `.env` (e.g., `API_PORT=8081`)

### Issue: Slow First Startup

**Symptoms:**
- Services take several minutes to start

**Solution:**
- This is normal for the first build
- Docker is building images for all services
- Subsequent startups will be faster (use cached images)
- Use `docker-compose up` without `--build` after first time

## Development Workflow

### Making Changes to a Service

1. **Stop the Docker Compose stack** (or just the affected service)
2. **Make code changes** in the repository
3. **Rebuild and restart** the service:
   ```bash
   docker-compose up --build <service-name>
   ```
4. **Test your changes**

### Resetting the Database

To start with a clean database:

```bash
# Stop all services and remove volumes
docker-compose down -v

# Start services again (will recreate database)
docker-compose up
```

### Viewing Logs

```bash
# View all logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f api
docker-compose logs -f agent
docker-compose logs -f mcp

# View last 100 lines
docker-compose logs --tail=100 api
```

### Accessing the Database

Using `psql`:
```bash
docker exec -it ai-support-desk-postgres psql -U supportdesk_user -d supportdesk
```

Using a GUI client:
- Host: `localhost`
- Port: `5432`
- Database: `supportdesk`
- Username: `supportdesk_user`
- Password: (from your `.env` file)

## Testing the Integration

### End-to-End Smoke Test

1. **Create a ticket via REST API:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/tickets \
     -H "Content-Type: application/json" \
     -H "X-Api-Key: local-dev-key" \
     -d '{
       "title": "Cannot access email",
       "description": "Outlook keeps asking for password",
       "priority": "Medium",
       "userId": "<seeded-user-id>"
     }'
   ```

2. **List all tickets:**
   ```bash
   curl http://localhost:8080/api/v1/tickets \
     -H "X-Api-Key: local-dev-key"
   ```

3. **Filter tickets by status:**
   ```bash
   curl "http://localhost:8080/api/v1/tickets?status=Open" \
     -H "X-Api-Key: local-dev-key"
   ```

4. **Create a ticket via AI chat:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/agent/turns \
     -H "Content-Type: application/json" \
     -H "X-Api-Key: local-dev-key" \
     -d '{
       "conversationId": "00000000-0000-0000-0000-000000000001",
       "userId": "<seeded-user-id>",
       "message": "My laptop won'\''t connect to WiFi. Create a high-priority ticket."
     }'
   ```

5. **Verify agent logs:**
   ```bash
   curl http://localhost:8080/api/v1/agent/logs/00000000-0000-0000-0000-000000000001 \
     -H "X-Api-Key: local-dev-key"
   ```

## Next Steps

Now that your local environment is running:

1. **Explore the API** via Swagger UI at `http://localhost:8080/swagger`
2. **Try the Frontend** at `http://localhost:5173`
3. **Read the architecture docs** in `docs/architecture/`
4. **Review individual repository READMEs** for service-specific details
5. **Experiment with agent prompts** to see how tool selection works
6. **Modify a service** and observe the integration

## Getting Help

- **Architecture Questions**: See `docs/architecture/overview.md`
- **Contract Questions**: See `docs/architecture/integration-contracts.md`
- **Responsibility Questions**: See `docs/architecture/component-responsibilities.md`
- **Service-Specific Questions**: See each repository's `README.md`

## Clean Up

To completely remove all containers, networks, and volumes:

```bash
cd ai-support-desk-infrastructure

# Stop and remove everything
docker-compose down -v

# Remove images (optional)
docker-compose down --rmi all -v
```

This will free up disk space and reset the environment to a clean state.
