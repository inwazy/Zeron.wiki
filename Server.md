# Server

## Windows Service

Run Zeron.Demand as Windows Service via command line.

`Zeron.Demand install`

Uninstall Zeron.Demand from PC via command line..

`Zeron.Demand uninstall`

## Application Config

| Properties | Description |
| --- | --- |
| `app_api_key`                 | API key for clients |
| `deploy_app_title`            | Application Title |
| `deploy_app_debug`            | Application debug mode |
| `deploy_srvice_name`          | Application service name |
| `deploy_service_description`  | Application service description |
| `deploy_service_displayname`  | Application service display name |
| `deploy_service_instancename` | Application service instance name |
| `zmq_pub_enabled`             | Zmq publisher enabled |
| `zmq_pub_addr`                | Zmq publisher bind address |
| `zmq_pub_api_key`             | Zmq publisher api key |
| `zmq_sub_enabled`             | Zmq subscribe enabled |
| `zmq_sub_addr`                | Zmq subscribe connect to server address |
| `zmq_sub_api_key`             | Zmq subscribe api key |
| `zmq_rep_enabled`             | Zmq response enabled |
| `zmq_rep_addr`                | Zmq response bind address |
| `zmq_rep_api_key`             | Zmq response api key |

## Managed Services

* Serverinfo
* ProcessInfo
* InstallGit
* InstallSevenZip
* InstallKLite
* InstallCCleaner

## API Key

Generate a Api Key for all clients.

```csharp
Core.Utils.Encryption.Encrypt("zeron.testkey");
```