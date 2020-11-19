### Channel

#### 监听
```typescript
pine.on('onMsg', (data) => {
    console.warn('onMsg', data)
})
```

#### 直接推送
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx) *handler.Resp {

    // 不加入channel直接推送给个人
    channel.PushMessageBySession(rpcCtx.Session, "onMsg", rpcCtx.GetRequestID())

    return nil
})
```

### 通过channel推送
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx) *handler.Resp {

    channelInstance := channelfactory.CreateChannel("101")
    channelInstance.Add(rpcCtx.Session.UID, rpcCtx.Session)
    
    channelInstance.PushMessage("onMsg", "PushMessage")                                               // 推所有在当前channel中的玩家
    channelInstance.PushMessageToOthers([]string{rpcCtx.Session.UID}, "onMsg", "PushMessageToOthers") // 推除了切片内的channel中的玩家
    channelInstance.PushMessageToUser(rpcCtx.Session.UID, "onMsg", "PushMessageToUser")               // 只给当前玩家
    channelInstance.PushMessageToUsers([]string{rpcCtx.Session.UID}, "onMsg", "PushMessageToUsers")   // 只给切片的指定的玩家

    return nil
})

```
