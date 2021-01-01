
### RPC

#### 注册RPC处理函数
```go
// robot server
    // 注册系统间调用的RPC
    app.RegisteRemoter("getOneRobot", func(rpcCtx *context.RPCCtx, data interface{}) {

        rpcCtx.SendMsg(map[string]interface{}{
            "name": "盖伦",
            "sex":  1,
            "age":  18,
        })
    })
```

### 发起RPC请求 
```go

rpcMsg := &message.RPCMsg{
    Handler: "getOneRobot",
    RawData: []byte{},
}

rpc.Request.ByKind("robot", rpcMsg, func(data map[string]interface{}) {
    logrus.Info("收到Rpc的回复：", fmt.Sprint(data))
})


type RPCMsg struct {
    From      string           // fix value config.GetServerConfig().ID
    Handler   string           // not null
    Type      int32            // default is message.RemoterTypeEnum.REMOTER
    RawData   []byte           // not null
    RequestID *int32           // auto fill by system
    Session   *session.Session // 
}

/*
 * 以下是四种Rpc的函数申明
 */

// ToServer Rpc到指定的Server
func (n notify) ToServer(serverID string, rpcMsg *message.RPCMsg)

// ByKind Rpc到指定的Server
func (n notify) ByKind(serverKind string, rpcMsg *message.RPCMsg)

// ToServer Rpc到指定的Server
func (req request) ToServer(serverID string, rpcMsg *message.RPCMsg, f interface{})

// ByKind Rpc到指定的Server
func (req request) ByKind(serverKind string, rpcMsg *message.RPCMsg, f interface{}) 
```