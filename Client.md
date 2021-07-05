# Client

## ZMQ REP/REQ

Prepare a request Api key.

```csharp
string clientRequestKey = "8TAoVPkmYaphto4LFTCtKw==";

object requestParams = new ServerInfoRequest
{
    APIKey = clientRequestKey,
    APIName = "",
    Async = false
};
```

Request a server information from client.

```csharp
object requestParams = new ServerInfoRequest();
string requestMessage = JsonConvert.SerializeObject(requestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(requestMessage);
    string message = client.ReceiveFrameString();

    Console.WriteLine("requestSocket : Received '{0}'", message);
}
```

Request a server processes information from client.

```csharp
object requestParams = new ProcessInfoRequest();
string requestMessage = JsonConvert.SerializeObject(requestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(requestMessage);
    string message = client.ReceiveFrameString();

    Console.WriteLine("requestSocket : Received '{0}'", message);
}
```

Request a server to install a Git from client. This method can install Git between multiple computers.

```csharp
object installGitRequestParams = new InstallGitRequest
{
    APIKey = clientRequestKey
};

string installGitRequestMessage = JsonConvert.SerializeObject(installGitRequestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(installGitRequestMessage);

    string message = client.ReceiveFrameString();

    Console.WriteLine();
    Console.WriteLine("InstallGitRequest : Received '{0}'", message);
}
```

Request a server to install a K-Lite from client. This method can install K-Lite between multiple computers.

```csharp
object installKLiteRequestParams = new InstallKLiteRequest
{
    APIKey = clientRequestKey
};

string installKLiteRequestMessage = JsonConvert.SerializeObject(installKLiteRequestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(installKLiteRequestMessage);

    string message = client.ReceiveFrameString();

    Console.WriteLine();
    Console.WriteLine("InstallKLiteRequest : Received '{0}'", message);
}
```

Request a server to install a CCleaner from client. This method can install CCleaner between multiple computers.

```csharp
object installCCleanerRequestParams = new InstallCCleanerRequest
{
    APIKey = clientRequestKey
};

string installCCleanerRequestMessage = JsonConvert.SerializeObject(installCCleanerRequestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(installCCleanerRequestMessage);

    string message = client.ReceiveFrameString();

    Console.WriteLine();
    Console.WriteLine("InstallCCleanerRequest : Received '{0}'", message);
}
```
