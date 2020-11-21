### Filter

#### 注册 BeforeFilter
```go
app.RegisteHandlerBeforeFilter(func(rpcCtx *context.RPCCtx) (next bool) {

    lastEnterRoomTimeInterface := rpcCtx.Session.Data["lastEnterRoomTime"]
    if lastEnterRoomTimeInterface != nil {
        if lastEnterRoomTime, ok := lastEnterRoomTimeInterface.(time.Time); ok && lastEnterRoomTime.Sub(timeNow()) > time.Second {
            rpcCtx.SendMsg("操作太频繁", message.StatusCode.Fail) // 返回结果
            return false                                     // 停止执行下个before filter以及hanler
        }
    }

    rpcCtx.Session.Set("lastEnterRoomTime", time.Now())
    application.UpdateSession(rpcCtx.Session, "lastEnterRoomTime")
    return true // 继续执行下个before filter直到执行handler
})
```

#### 注册 AfterFilter
```go
app.RegisteHandlerAfterFilter(func(rpcResp *message.RPCResp) (next bool) {

    // 修改pine定义的错误码
    if rpcResp.Code == message.StatusCode.Fail {
        rpcResp.Code = 400 // 自定义错误码
    } else if rpcResp.Code == message.StatusCode.Successful {
        rpcResp.Code = 200 // 自定义成功码
    }

    return true // return true继续执行下个after filter, return false停止执行下个after filter
})
```