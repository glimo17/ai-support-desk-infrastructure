# Quick Start with Ollama (Fully Local)

This guide will get you running the complete AI Support Desk PoC locally in under 10 minutes using Ollama.

## Step 1: Install Ollama

### Windows
```powershell
winget install Ollama.Ollama
```

Or download from [ollama.com](https://ollama.com)

### Verify Installation
```bash
ollama --version
```

## Step 2: Pull a Model

```bash
# Pull Llama 3.2 (recommended for this project - fast and good quality)
ollama pull llama3.2
```

This downloads ~2GB. Wait for it to complete.

### Verify the Model
```bash
ollama list
```

You should see `llama3.2` in the list.

## Step 3: Start All Services

From the `ai-support-desk-infrastructure` directory:

```bash
docker-compose up --build
```

**First time**: This will take 5-10 minutes to build all Docker images.

**What's happening:**
- PostgreSQL database starting
- API building and running migrations
- MCP Server building
- Agent building (with Ollama support)
- Frontend building

## Step 4: Wait for Services to Be Ready

Watch the logs until you see:

```
ai-support-desk-postgres  | ... database system is ready
ai-support-desk-api       | ... Application started
ai-support-desk-mcp       | ... Application started
ai-support-desk-agent     | ... Initializing with Ollama
ai-support-desk-agent     | ... Agent startup complete
ai-support-desk-frontend  | ... nginx started
```

## Step 5: Open the Frontend

Open your browser to:
```
http://localhost:5173
```

You should see the AI Support Desk interface.

## Step 6: Create a Ticket via Dashboard

1. Click on **"Tickets Dashboard"** tab (should be active by default)
2. Fill in the **Create New Ticket** form:
   - **Title**: "Cannot access email"
   - **Description**: "I cannot log into my email account since this morning"
   - **Priority**: High
3. Click **"Create Ticket"**
4. The ticket should appear in the list below

## Step 7: Chat with AI Assistant (Ollama)

1. Click on **"AI Assistant"** tab
2. Type in the chat:
   ```
   Create a critical priority ticket: The main server is down
   ```
3. Press **Send**
4. Watch the agent:
   - Process your request using Ollama (locally on your machine)
   - Call the `create_ticket` tool via MCP
   - Respond with confirmation

You should see:
- Agent's reply confirming ticket creation
- **Tool Executions** section showing:
  - Tool: `create_ticket`
  - Arguments: JSON with title, description, priority
  - Result: Success message

## Step 8: Verify the Ticket

1. Switch back to **"Tickets Dashboard"** tab
2. You should see the new "main server is down" ticket
3. Note it has Critical priority
4. Click on it to see full details

## Verification Checklist

✅ PostgreSQL started successfully
✅ API health check returns 200
✅ MCP Server health check returns 200
✅ Agent health check returns 200 (using Ollama)
✅ Frontend loads in browser
✅ Can create ticket via dashboard form
✅ Can send message to AI assistant
✅ Agent uses Ollama to understand intent
✅ Agent calls MCP tools successfully
✅ Agent-created ticket appears in dashboard

## Quick Tests

### Test 1: Filter Tickets

1. In dashboard, use the **Status** dropdown
2. Select "Open"
3. Only open tickets should show

### Test 2: Update Ticket Status

1. Click on any ticket card
2. Modal opens with full details
3. Change **Status** dropdown from "Open" to "InProgress"
4. Click **"Update Status"**
5. Modal closes, ticket updates in list

### Test 3: Chat Commands

Try these messages in the AI Assistant:

```
List all open tickets
```

```
Show me all critical priority tickets
```

```
What's the status of my email ticket?
```

## Stopping the Services

Press `Ctrl+C` in the terminal where docker-compose is running.

Or in another terminal:
```bash
docker-compose down
```

## Resetting Everything

To completely reset (deletes all tickets):
```bash
docker-compose down -v
docker-compose up --build
```

## Troubleshooting

### Ollama Connection Error

**Symptom**: Agent logs show "Failed to initialize MCP client" or connection errors

**Solution**: Make sure Ollama is running:
```bash
# Check Ollama status
curl http://localhost:11434/api/tags

# If nothing returns, start Ollama
ollama serve
```

### Model Not Found

**Symptom**: Agent logs show "model 'llama3.2' not found"

**Solution**:
```bash
ollama pull llama3.2
```

### Agent Takes Too Long

**Symptom**: Chat responses take 30+ seconds

**Solutions**:
1. First response is always slower (model loading)
2. Subsequent responses should be faster
3. Use a smaller model: Change `.env` to `OLLAMA_MODEL=llama3.2:1b`
4. Ensure you have enough RAM (4GB+ recommended)

### Port Already in Use

**Symptom**: Docker fails to start, says port is in use

**Solution**: Change ports in `.env`:
```bash
API_PORT=5001
AGENT_PORT=8001
MCP_PORT=32001
FRONTEND_PORT=5174
```

Then restart:
```bash
docker-compose down
docker-compose up
```

## What's Next?

Now that everything works:

1. **Explore the API**: Open http://localhost:5000/swagger
2. **Try different chat prompts**: Ask the agent to list, filter, update tickets
3. **Check the logs**: `docker-compose logs -f agent` to see Ollama in action
4. **Experiment with models**: Try `ollama pull mistral` and update `.env`

## Architecture You Just Ran

```
Your Browser
    ↓
React Frontend (port 5173)
    ↓
C# API (port 5000)
    ↓
PostgreSQL Database
    ↓ (when you chat)
Python Agent (port 8000)
    ↓
Ollama (localhost:11434) - Running on your machine
    ↓
Llama 3.2 Model (local, no internet)
    ↓
MCP Server (port 32000)
    ↓
C# API → Database
```

**Everything runs locally. No cloud. No API costs. Complete privacy.** 🎉

## Performance Notes

- **First agent response**: 5-10 seconds (model loading)
- **Subsequent responses**: 2-5 seconds (with GPU) or 5-15 seconds (CPU)
- **Memory usage**: ~4GB for Ollama + ~2GB for all services
- **Disk space**: ~10GB total (Docker images + Ollama model)

---

**Enjoy your fully local AI Support Desk!** 🚀
