# Server  

The central server coordinates agents via heartbeat pull and NetMQ push:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/agents/heartbeat` | POST | Agent heartbeat; returns pending tasks |
| `/api/agents` | GET | List registered agents |
| `/api/tasks` | POST/GET | Create and list remote tasks |
| `/api/tasks/results` | POST | Agent task result reporting |
| `/api/events` | POST/GET | Agent event ingestion |

Run the server:

```powershell
dotnet run --project Zeron.Server
```

Default settings (`appsettings.json`):

- HTTP: `http://localhost:5000`
- Command PUB: `tcp://*:6000`
- Database: `Data/zeron-server.db`

Connect an agent by setting in `Zeron.Demand/App.config`:

```xml
<add key="server_enabled" value="true" />
<add key="server_url" value="http://localhost:5000" />
<add key="server_heartbeat_interval_ms" value="30000" />
<add key="zmq_sub_enabled" value="true" />
<add key="zmq_sub_addr" value="tcp://localhost:6000" />
<add key="zmq_sub_api_key" value="zeron.testkey" />
```

The agent `ReporterServer` sends periodic heartbeats, forwards PUB events to the server, executes pending tasks from heartbeat responses, and reports results via HTTP.

## Web

Run the central server:

```powershell
dotnet run --project Zeron.Server
```

Open the dashboard at `http://localhost:5000` and sign in with the default admin account (`admin` / `admin`, configurable in `appsettings.json`).

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/auth/login` | POST | Public | Dashboard/API login (returns JWT) |
| `/api/auth/me` | GET | User | Current user profile |
| `/api/agents/heartbeat` | POST | Agent Key | Agent heartbeat |
| `/api/agents` | GET | Viewer+ | List agents |
| `/api/agents/{agentKey}` | PATCH | Admin | Enable/disable agent |
| `/api/tasks` | POST/GET | Operator+/Viewer+ | Create/list tasks |
| `/api/tasks/{id}/cancel` | POST | Admin | Cancel task |
| `/api/tasks/results` | POST | Agent Key | Agent result reporting |
| `/api/events` | POST/GET | Agent Key / Viewer+ | Event ingest and query |

Dashboard roles:

| Role | Permissions |
|------|-------------|
| Admin | Full access, disable agents, cancel tasks |
| Operator | Create tasks, view agents/events |
| Viewer | Read-only dashboard |

Dashboard: `http://localhost:5000` (default login `admin` / `admin`)

### Offline Alerts (Phase 3c)

When an agent misses heartbeat beyond `HeartbeatTimeoutSeconds` (default 90s), the server:

1. Marks the agent **offline**
2. Creates an **open alert** (`agent.offline`) — deduplicated per agent
3. Optionally sends **email** if `AlertEmailEnabled=true` in `appsettings.json`
4. **Auto-resolves** the alert when the agent heartbeats again

Email settings in `appsettings.json`:

```json
"AlertEmailEnabled": true,
"AlertEmailTo": "admin@example.com",
"SmtpHost": "smtp.example.com",
"SmtpPort": 587,
"SmtpUser": "user",
"SmtpPassword": "password",
"SmtpFrom": "zeron@example.com"
```

Dashboard pages: `/alerts`, Agent detail heartbeat history at `/agents/{agentKey}`

Agent connection (`Zeron.Demand/App.config`):

```xml
<add key="server_enabled" value="true" />
<add key="server_url" value="http://localhost:5000" />
<add key="server_api_key" value="zeron.testkey" />
<add key="zmq_sub_enabled" value="true" />
<add key="zmq_sub_addr" value="tcp://localhost:6000" />
```