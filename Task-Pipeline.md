# Task Pipeline  

```json
{
  "tasks": [
    {
      "name": "weekly-cleanup",
      "cron": "0 3 * * 0",
      "enabled": true,
      "steps": [
        { "type": "powershell", "script": "Remove-Item ..." },
        { "type": "wait", "seconds": 5 },
        { "type": "managedPackage", "command": "install ccleaner /s" },
        { "type": "api", "apiName": "FileSystem", "command": "list C:\\Logs" }
      ]
    }
  ]
}
```