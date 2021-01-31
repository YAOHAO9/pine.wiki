### Channel

#### Js监听服务端推送事件
```typescript
const Pine = require("pine-client").default

pine.on('connector.onMsg', (data) => { // 监听connector服务的onMsg事件
    console.warn('onMsg', data)
})

await pine.connect(`ws://127.0.0.1:3014?id=hao&token=ksYNdrAo`) // 连接到服务端
```

#### 服务端直接推送或广播
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx, data *handlermessage.Handler) {

    // 直接通过session推送消息
    channelservice.PushMessageBySession(rpcCtx.Session, "onMsg", "hahahah")
   
     // 广播给所有人
    channelservice.BroadCast("onMsg", "==========广播广播广播广播广播==========")
})
```

### 通过channel推送
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx) *handler.Resp {

    // 创建channel。通过channel推送消息
    channel := channelservice.CreateChannel("101")
    channel.Add(rpcCtx.Session.UID, rpcCtx.Session)
    // 推送给所有在当前channel中的玩家
    channel.PushMessage("onMsg1", map[string]string{
        "Name": "onMsg",
        "Data": "啊哈哈傻法师打上发发",
    })
    // 推送给除了切片内的channel中的玩家
    channel.PushMessageToOthers([]string{rpcCtx.Session.UID}, "onMsg2", map[string]string{
        "Name": "onMsg",
        "Data": "啊哈哈傻法师打上发发",
    })
    // 只推送给当前玩家
    channel.PushMessageToUser(rpcCtx.Session.UID, "onMsg3", map[string]string{
        "Name": "onMsg",
        "Data": "啊哈哈傻法师打上发发",
    })
    // 只推送给切片的指定的玩家
    channel.PushMessageToUsers([]string{rpcCtx.Session.UID}, "onMsg4", map[string]string{
        "Name": "onMsg",
        "Data": "啊哈哈傻法师打上发发",
    })

    return nil
})

```
