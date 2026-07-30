# ZServices API  

| API | Scope | Example Command |
|-----|-------|-----------------|
| `HealthCheck` | read | _(empty)_ |
| `ServerInfo` | read | _(empty)_ |
| `ProcessInfo` | read | _(empty)_ |
| `ManagedPackage` | install | `install ccleaner /s` · `status` |
| `FileSystem` | write | `list C:\Logs` · `read C:\file.txt` |
| `ServiceControl` | write | `list` · `start Spooler` |
| `Registry` | write | `list HKLM\SOFTWARE` |
| `PowerShell` | write | `Get-Process` |
| `TaskPipeline` | admin | `list` · `run daily-serverinfo` |
| `Scheduler` | admin | `list` · `run daily-serverinfo` |

## API Scopes (RBAC)

Configure allowed APIs in `App.config`:

| Scope | APIs |
| --- | --- |
| read | HealthCheck, ServerInfo, ProcessInfo |
| install | ManagedPackage |
| write | FileSystem, ServiceControl, Registry, PowerShell |
| admin | TaskPipeline, Scheduler |

```xml
<!-- Allow all (development) -->
<add key="zmq_rep_api_scopes" value="*" />

<!-- Restricted operator -->
<add key="zmq_rep_api_scopes" value="HealthCheck:read,ServerInfo:read,ProcessInfo:read,ManagedPackage:*" />
```

Scope format: `ApiName:action` where action is `read`, `write`, `install`, `admin`, or `*`.