### Route

```go
app.RegisteRouter("chat", func(rpcMsg *message.RPCMsg,clients []*client.RPCClient) *client.RPCClient {
    var luckClient *client.RPCClient

    for _, clientInfo := range clients {
        if chatServerID, ok := rpcMsg.Session.Get("chatServerID").(string); ok && clientInfo.ServerConfig.ID == chatServerID {
            luckClient = clientInfo
            break
        }
    }

    // if luckClient==nil pine will get one rpc client by random 
    return luckClient
})
```