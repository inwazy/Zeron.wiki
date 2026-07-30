# Request Client

## ZMQ REP/REQ

Prepare a request Api key.

```csharp
string clientRequestKey = "8TAoVPkmYaphto4LFTCtKw==";

object requestParams = new ServerInfoRequest
{
    APIKey = clientRequestKey
};
```

Request a server information from client.

```csharp
object requestParams = new ServerInfoImpl();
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
object requestParams = new ProcessInfoImpl();
string requestMessage = JsonConvert.SerializeObject(requestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(requestMessage);
    string message = client.ReceiveFrameString();

    Console.WriteLine("requestSocket : Received '{0}'", message);
}
```

Request a server managedpackage from client.

```csharp
object requestParams = new ManagedPackageImpl{
    Command = "install git"
};

string requestMessage = JsonConvert.SerializeObject(requestParams);

using (RequestSocket client = new RequestSocket("tcp://localhost:5589"))
{
    client.SendFrame(requestMessage);
    string message = client.ReceiveFrameString();

    Console.WriteLine("requestSocket : Received '{0}'", message);
}
```

## Custom API Key  

```bash
$env:ZERON_API_KEY = "your-secret-key"

dotnet run --project Zeron.Client
```

