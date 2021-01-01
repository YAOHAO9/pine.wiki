### Filter

#### 注册 BeforeFilter
```go
app.RegisteHandlerBeforeFilter(func(rpcCtx *context.RPCCtx) (next bool) {
    if rpcCtx.GetHandler() == "enterRoom" {
        lastEnterRoomTimeInterface := rpcCtx.Session.Data["lastEnterRoomTime"]
        if lastEnterRoomTimeInterface != "" {
            timestamp, e := strconv.ParseInt(lastEnterRoomTimeInterface, 10, 64)
            if e != nil {
                logrus.Error("不能将", lastEnterRoomTimeInterface, "转换成时间戳")
            } else if time.Now().Sub(time.Unix(timestamp, 0)) < time.Second {
                logrus.Error([]byte("操作太频繁")) // 返回结果
                return false                  // 停止执行下个before filter以及hanler
            }
        }
        rpcCtx.Session.Set("lastEnterRoomTime", fmt.Sprint(time.Now().Unix()))
        sessionservice.UpdateSession(rpcCtx.Session, "lastEnterRoomTime")
    }
    return true // 继续执行下个before filter直到执行handler
})
```

#### 注册 AfterFilter
```go
    app.RegisteHandlerAfterFilter(func(rpcResp *message.PineMsg) (next bool) {
        return true // return true继续执行下个after filter, return false停止执行下个after filter
    })
```