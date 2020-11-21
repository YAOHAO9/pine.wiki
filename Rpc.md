
### RPC

#### 注册RPC处理函数
```go
// robot server
app.RegisteRemoter("getOneRobot", func(rpcCtx *context.RPCCtx) *handler.Resp {

    return &handler.Resp{
        Data: map[string]interface{}{
            "name": "盖伦",
            "sex":  1,
            "age":  18,
        },
    }

})
```

### 发起RPC请求 
```go
rpc.Request.ByKind("robot", nil, "getOneRobot", nil, func(rpcResp *message.RPCResp) {
     fmt.Println(rpcResp.Data)
})

// rpc.Request.ToServer(serverID string, session *session.Session, handler string, data interface{}, f func(rpcResp *message.RPCResp))

// rpc.Request.ByKind(serverKind string, session *session.Session, handler string, data interface{}, f func(rpcResp *message.RPCResp))

// rpc.Notify.ToServer(serverID string, session *session.Session, handler string, data interface{})

// rpc.Notify.ByKind(serverKind string, session *session.Session, handler string, data interface{})
```