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