### Protobuf

在项目目录下新建一个proto目录，并在下面新建client.proto、server.proto两个文件，如下所示：

```
...
proto
   server.proto
config.yaml
main.go
go.mod
go.sum
...
```

### server.proto

```protobuf
syntax = "proto3";

package connector; // server kind

option go_package = "../handlermessage";// 这个可以根据需要自行修改

message handler { // 必须与app.RegisteHandler中注册的名字相同。且app.RegisteHandler的第二个参数并须为这个message对应的实例。系统会通过反射实例化这个参数
    string Name = 1; 
    int32 Age = 2; 
}
// 这边有个约定：xxxHandler函数的response，在这边必须定义为xxxHandlerResp。否则客户端会因为找不到相应的protobuf描述而解析失败
message handlerResp { // rpcCtx.SendMsg(resp) ，其中resp为handlerResp实例
    int32 Code = 1; 
    string Name = 2; 
    string Message = 3; 
}

message onMsg { // 客户端监听的Event
    string Name = 1; 
    string Data = 2; 
}
```
### 服务端
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx, data *handlermessage.Handler) {

        logrus.Info(data)

        channelservice.PushMessageBySession(rpcCtx.Session, "onMsg", &handlermessage.OnMsg{
            Name: "From onMsg",
            Data: "哈哈哈哈哈",
        })

        handlerResp := &handlermessage.HandlerResp{
            Code:    1,
            Name:    "HandlerResp",
            Message: "HandlerResp Message",
        }

        rpcCtx.SendMsg(handlerResp)

    })
```
### 客户端

```ts
import Pine from 'pine-client'

(async () => {

    const pine = Pine.init()
    await pine.connect(`ws://127.0.0.1:3014?id=${Math.random()}&token=ksYNdrAo`)

    pine.on('connector.onMsg', (data) => {
        console.warn('onMsg', data)
    })

    await pine.fetchProto('connector') // 第一次访问connector前先获取protobuf描述文件
    const requestDadtaJSON = { Name: 'JSON request', Age: 18 } //
    pine.request('connector.handler', requestDataJSON, (data) => { // 根据'connector.handler'，使用message handler 对requestDadtaJSON进行编码
        console.warn(data)
    })
})()
```