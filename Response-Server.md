# Response Server

## Windows Service

Run Zeron.Demand as Windows Service via command line.

```bash
Zeron.Demand install
```

Uninstall Zeron.Demand from PC via command line..

```bash
Zeron.Demand uninstall
```

## Application Config

| Properties | Type | Description |
| --- | --- | --- |
| `app_api_key`                 | String | API key for clients |
| `deploy_app_title`            | String | Application Title |
| `deploy_app_debug`            | Boolean | Application debug mode |
| `deploy_srvice_name`          | String | Application service name |
| `deploy_service_description`  | String | Application service description |
| `deploy_service_displayname`  | String | Application service display name |
| `deploy_service_instancename` | String | Application service instance name |
| `zmq_pub_enabled`             | Boolean | Zmq publisher enabled |
| `zmq_pub_addr`                | String | Zmq publisher bind address |
| `zmq_pub_api_key`             | String | Zmq publisher api key |
| `zmq_sub_enabled`             | Boolean | Zmq subscribe enabled |
| `zmq_sub_addr`                | String | Zmq subscribe connect to server address |
| `zmq_sub_api_key`             | String | Zmq subscribe api key |
| `zmq_rep_enabled`             | Boolean | Zmq response enabled |
| `zmq_rep_addr`                | String | Zmq response bind address |
| `zmq_rep_api_key`             | String | Zmq response api key |

## Managed Services

* Serverinfo
* ProcessInfo
* InstallGit
* InstallSevenZip
* InstallKLite
* InstallCCleaner
* InstallDefraggler
* InstallFirefox

## API Key

Generate a Api Key for all clients.

```csharp
Core.Utils.Encryption.Encrypt("zeron.testkey");
```