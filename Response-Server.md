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
| `app_api_key`                            | String | API key for clients |
| `deploy_app_title`                       | String | Application Title |
| `deploy_app_debug`                       | Boolean | Application debug mode |
| `deploy_srvice_name`                     | String | Application service name |
| `deploy_service_description`             | String | Application service description |
| `deploy_service_displayname`             | String | Application service display name |
| `deploy_service_instancename`            | String | Application service instance name |
| `install_timer_queue_trigger_interval`   | Integer | Install timer queue trigger interval |
| `zmq_pub_enabled`                        | Boolean | Zmq publisher enabled |
| `zmq_pub_addr`                           | String | Zmq publisher bind address |
| `zmq_pub_api_key`                        | String | Zmq publisher api key |
| `zmq_sub_enabled`                        | Boolean | Zmq subscribe enabled |
| `zmq_sub_addr`                           | String | Zmq subscribe connect to server address |
| `zmq_sub_api_key`                        | String | Zmq subscribe api key |
| `zmq_rep_enabled`                        | Boolean | Zmq response enabled |
| `zmq_rep_addr`                           | String | Zmq response bind address |
| `zmq_rep_api_key`                        | String | Zmq response api key |
| `mp_db_source_file`                      | String | Repo db file path |
| `mp_repo_temp_path`                      | String | Repo downloaded file temp path |
| `mail_host`                              | String | Email provider host |
| `mail_port`                              | Integer | Email provider port |
| `mail_user_login`                        | String | Email provider user login |
| `mail_user_password`                     | String | Email provider user password |
| `mail_sender_name`                       | String | Email provider sender name |
| `mail_sender_address`                    | String | Email provider sender address |
| `mail_recipients_administrator`          | String | Email recipients |

## Managed Services

* Serverinfo
* ProcessInfo
* ManagedPackage

### Managed Package
* install git
* install sevenzip
* install klite
* install ccleaner
* install defraggler
* install firefox
* install foobar2000
* install adobe-reader
* status

### Managed Repo Database

```bash
Resource\appdb-windows.db
```

## API Key

Generate a Api Key for all clients.

```csharp
Core.Utils.Encryption.Encrypt("zeron.testkey");
```

## Remote Push (SUB)

Enable SUB socket and send JSON to the agent subscriber address:

```json
{
  "APIName": "RemoteCommand",
  "APIKey": "<encrypted-key>",
  "TargetApi": "FileSystem",
  "Command": "list C:\\Logs"
}
```