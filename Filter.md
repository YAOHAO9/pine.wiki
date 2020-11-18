### Filter
#### BeforeFilter
```go
app.RegisteHandlerBeforeFilter(func(rpcCtx *context.RPCCtx) (next bool) {
        // logrus.Info("BeforeFilter => requestId: ", rpcCtx.GetRequestID())
        return true
    })
```
#### AfterFilter
```
app.RegisteHandlerAfterFilter(func(rpcResp *message.RPCResp) (next bool) {
        // logrus.Info("AfterFilter hangler:", rpcResp.Handler, " RequestId: ", rpcResp.RequestID)
        return true
    })
```