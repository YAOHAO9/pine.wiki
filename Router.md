### Route

```go

// 注册路由，所有到达ddz服的请求，都会经过此路由
app.RegisteRouter("ddz", func(rpcMsg *message.RPCMsg, clients []*client.RPCClient) *client.RPCClient {
    for _, clientInfo := range clients {
        if chatServerID, ok := rpcMsg.Session.Get("chatServerID").(string); ok && clientInfo.ServerConfig.ID== chatServerID {
            return clientInfo
        }
    }
    return nil //if return nil, pine will get one rpc client by random
})
``` 