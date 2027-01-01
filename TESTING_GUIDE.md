# Integration Testing Guide

## Overview

This guide walks through end-to-end testing of the AI Support Desk PoC, verifying that all five services work together correctly.

## Prerequisites

### Required Software

- **Docker Desktop** (with Docker Compose)
- **Git** (for cloning repositories)
- **curl** or **Postman** (for API testing)
- **Modern web browser** (Chrome, Firefox, Safari, Edge)

### Required Azure Resources

- **Azure OpenAI** resource with a deployed model (gpt-4o, gpt-4, or gpt-3.5-turbo)
- **API key** and **deployment name** from Azure OpenAI

## Setup Steps

### 1. Clone All Repositories

Clone the six repositories side by side:

```bash
mkdir AI-Support-Desk
cd AI-Support-Desk

git clone https://github.com/glimo17/ai-support-desk-architecture.git
git clone https://github.com/glimo17/ai-support-desk-infrastructure.git
git clone https://github.com/glimo17/ai-support-desk-api.git
git clone https://github.com/glimo17/ai-support-desk-mcp.git
git clone https://github.com/glimo17/ai-support-desk-agent.git
git clone https://github.com/glimo17/ai-support-desk-frontend-.git ai-support-desk-frontend
```

Directory structure should be:
```
AI-Support-Desk/
├── ai-support-desk-architecture/
├── ai-support-desk-infrastructure/
├── ai-support-desk-api/
├── ai-support-desk-mcp/
├── ai-support-desk-agent/
└── ai-support-desk-frontend/
```

### 2. Configure Environment Variables

Navigate to the infrastructure directory:
```bash
cd ai-support-desk-infrastructure
```

Copy the example environment file:
```bash
cp .env.example .env
```

Edit `.env` and configure Azure OpenAI credentials:
```bash
# Azure OpenAI Configuration
AZURE_OPENAI_ENDPOINT=https://YOUR_RESOURCE_NAME.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
AZURE_OPENAI_API_KEY=your_actual_api_key_here
```

The other variables can remain as defaults for local testing.

### 3. Start All Services

From the `ai-support-desk-infrastructure` directory:

```bash
docker-compose up --build
```

This will:
1. Build Docker images for all services
2. Start PostgreSQL database
3. Start API service (runs migrations)
4. Start MCP Server
5. Start Agent service
6. Start Frontend

**First-time build**: Can take 5-10 minutes depending on internet speed and machine resources.

### 4. Wait for Services to Be Healthy

Watch the logs until all services report healthy:

```
ai-support-desk-postgres  | ... database system is ready to accept connections
ai-support-desk-api       | ... Application started
ai-support-desk-mcp       | ... Application started
ai-support-desk-agent     | ... Agent startup complete
ai-support-desk-frontend  | ... nginx started
```

All services should show healthy status in Docker Desktop or via:
```bash
docker-compose ps
```

## Verification Tests

### Test 1: Verify Service Health Checks

Check that all services are responding:

```bash
# PostgreSQL
docker exec ai-support-desk-postgres pg_isready -U supportdesk_user -d supportdesk

# API
curl http://localhost:8080/health

# MCP Server
curl http://localhost:32000/health

# Agent
curl http://localhost:8000/health

# Frontend (opens in browser)
open http://localhost:5173
```

Expected: All return `{"status":"healthy"}` or 200 OK.

### Test 2: API Direct Testing

Create a ticket via API:

```bash
curl -X POST http://localhost:8080/api/v1/tickets \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: local-dev-key" \
  -d '{
    "title": "Test ticket via API",
    "description": "This is a test ticket created directly via the API",
    "priority": "Medium",
    "userId": "550e8400-e29b-41d4-a716-446655440001"
  }'
```

Expected: Returns 201 Created with ticket JSON containing an ID.

List all tickets:

```bash
curl http://localhost:8080/api/v1/tickets \
  -H "X-Api-Key: local-dev-key"
```

Expected: Returns 200 OK with array of tickets including the one just created.

### Test 3: MCP Server Tool Discovery

List available MCP tools:

```bash
curl -X POST http://localhost:32000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```

Expected: Returns JSON with 4 tools: `create_ticket`, `get_ticket`, `list_tickets`, `update_ticket_status`.

### Test 4: Agent Direct Testing

Send a message to the agent:

```bash
curl -X POST http://localhost:8000/api/v1/agent/turns \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "550e8400-e29b-41d4-a716-446655440000",
    "userId": "550e8400-e29b-41d4-a716-446655440001",
    "message": "List all open tickets"
  }'
```

Expected: Returns 200 OK with agent reply and tool invocations showing `list_tickets` was called.

### Test 5: Frontend End-to-End Workflow

1. **Open the Frontend**:
   ```
   http://localhost:5173
   ```

2. **Create a Ticket via Dashboard**:
   - Click on "Tickets Dashboard" tab
   - Fill in the "Create New Ticket" form:
     - Title: "Email not working"
     - Description: "Unable to access corporate email since this morning"
     - Priority: High
   - Click "Create Ticket"
   - Verify the ticket appears in the list

3. **Filter Tickets**:
   - Use status dropdown to filter by "Open"
   - Use priority dropdown to filter by "High"
   - Verify only matching tickets are shown

4. **View Ticket Details**:
   - Click on a ticket card
   - Verify modal shows all ticket details
   - Close modal with X button

5. **Update Ticket Status**:
   - Click on a ticket card
   - Change status from "Open" to "InProgress"
   - Click "Update Status"
   - Verify ticket status updates in the list

6. **Chat with AI Assistant**:
   - Click on "AI Assistant" tab
   - Type: "Create a critical ticket: Server is down in production"
   - Press Send
   - Verify:
     - Agent responds confirming ticket creation
     - Tool invocations section shows `create_ticket` was executed
     - Arguments and result summary are displayed

7. **Verify Agent-Created Ticket**:
   - Switch back to "Tickets Dashboard" tab
   - Verify the new "Server is down" ticket appears in the list
   - Note its Critical priority

8. **Update Ticket via Chat**:
   - Switch back to "AI Assistant" tab
   - Type: "Close the server down ticket"
   - Verify agent responds and shows `update_ticket_status` invocation
   - Switch to dashboard and confirm ticket status changed to "Closed"

## Full Integration Flow Test

This test verifies the complete React → API → Agent → MCP → API → Database flow:

### Scenario: User creates ticket via AI chat and views it in dashboard

1. **Start in AI Assistant tab**
2. Send message:
   ```
   "I can't connect to the VPN. Please create a high-priority ticket for this issue."
   ```

3. **Verify Agent Response**:
   - Agent acknowledges and confirms ticket creation
   - Tool invocations show:
     ```
     Tool: create_ticket
     Args: {"title":"VPN Connection Issue", "description":"...", "priority":"High", ...}
     Result: Success: Tool executed successfully
     ```

4. **Switch to Tickets Dashboard**:
   - Verify new "VPN Connection Issue" ticket appears
   - Verify priority is "High"
   - Verify status is "Open"

5. **Query Ticket via Chat**:
   - Switch back to AI Assistant
   - Send: "What's the status of my VPN ticket?"
   - Agent should use `list_tickets` or `get_ticket` to retrieve and display ticket details

6. **Update Status via Dashboard**:
   - Switch to Tickets Dashboard
   - Click VPN ticket card
   - Change status to "Resolved"
   - Click Update

7. **Verify in Database**:
   ```bash
   docker exec -it ai-support-desk-postgres psql -U supportdesk_user -d supportdesk -c "SELECT id, title, status, priority FROM tickets WHERE title LIKE '%VPN%';"
   ```
   Expected: Shows VPN ticket with Status="Resolved"

## Troubleshooting

### Services Not Starting

**Symptom**: Services fail to start or exit immediately

**Solutions**:
1. Check logs: `docker-compose logs <service-name>`
2. Verify `.env` file exists and is configured
3. Ensure ports 5173, 8080, 8000, 32000, 5432 are not in use
4. Check Azure OpenAI credentials are correct

### API Health Check Fails

**Symptom**: API container restarts repeatedly

**Solutions**:
1. Check database connection: `docker-compose logs postgres`
2. Verify PostgreSQL is healthy before API starts
3. Check API logs: `docker-compose logs api`
4. Ensure migrations ran successfully

### Agent Can't Connect to MCP

**Symptom**: Agent logs show "Failed to initialize MCP client"

**Solutions**:
1. Verify MCP service is healthy: `curl http://localhost:32000/health`
2. Check MCP logs: `docker-compose logs mcp`
3. Verify MCP_ENDPOINT_URL in .env: `http://mcp:32000/mcp`

### Agent OpenAI Errors

**Symptom**: Agent returns "AGENT_INTERNAL_ERROR" when sending messages

**Solutions**:
1. Verify Azure OpenAI credentials in `.env`
2. Check deployment name matches your Azure resource
3. Verify API quota not exceeded
4. Check agent logs: `docker-compose logs agent`

### Frontend Can't Connect to API

**Symptom**: Frontend shows "Failed to load tickets" or network errors

**Solutions**:
1. Open browser developer console (F12) and check Network tab
2. Verify API is accessible: `curl http://localhost:8080/health`
3. Check CORS headers in API logs
4. Verify VITE_API_BASE_URL in .env: `http://localhost:8080`

### Database Connection Issues

**Symptom**: API logs show "Could not connect to PostgreSQL"

**Solutions**:
1. Verify PostgreSQL is running: `docker-compose ps postgres`
2. Check PostgreSQL logs: `docker-compose logs postgres`
3. Verify POSTGRES_HOST in .env: `postgres` (not `localhost`)
4. Ensure API waits for postgres health check

## Stopping and Cleaning Up

### Stop All Services

```bash
docker-compose down
```

### Stop and Remove Volumes (Database Data)

```bash
docker-compose down -v
```

**Warning**: This deletes all tickets and data!

### Rebuild After Code Changes

```bash
docker-compose up --build
```

## Expected Results Summary

After completing all tests, you should have verified:

✅ All 5 services start and report healthy
✅ Database migrations run successfully
✅ API endpoints create, list, and update tickets
✅ MCP Server exposes 4 tools
✅ Agent can discover and call MCP tools
✅ Agent integrates with Azure OpenAI for NLU
✅ Frontend displays tickets in dashboard
✅ Frontend creates tickets via form
✅ Frontend filters tickets by status/priority
✅ Frontend updates ticket status
✅ Frontend sends messages to agent
✅ Frontend displays agent replies with tool invocations
✅ Tickets created by agent appear in dashboard
✅ Complete flow: Browser → API → Agent → MCP → API → Database works end-to-end

## Architecture Verification

This PoC demonstrates:

1. **Microservices Architecture**: 5 independent services with clear boundaries
2. **Polyglot Stack**: C# (.NET 8), Python 3.12, React 19, PostgreSQL 16
3. **MCP Protocol**: Agent-to-API communication via MCP tools
4. **RESTful API**: Versioned HTTP endpoints with OpenAPI documentation
5. **AI Integration**: Azure OpenAI with function calling
6. **Containerization**: Docker Compose orchestration
7. **Health Checks**: All services expose health endpoints
8. **Data Ownership**: Database accessed only by API
9. **Clear Contracts**: TypeScript types, C# DTOs, MCP schemas all aligned
10. **Error Handling**: Consistent error codes across all layers

## Next Steps

After successful integration testing:

1. Review architecture documentation in `ai-support-desk-architecture`
2. Explore API documentation: `http://localhost:8080/swagger`
3. Experiment with different agent prompts
4. Try filtering tickets by different criteria
5. Monitor service logs to understand request flow
6. Consider adding custom MCP tools for your use case

## Cleanup

When done testing:

```bash
cd ai-support-desk-infrastructure
docker-compose down -v
```

This removes all containers, networks, and volumes.

---

**Integration Testing Status**: Ready for execution
**Last Updated**: December 31, 2026
