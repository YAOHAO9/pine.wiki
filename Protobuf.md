### Protobuf 数据压缩

在项目目录下新建一个proto目录，并在下面新建server.proto个，如下所示：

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

### 定义proto
server.proto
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

### 转换成go struct
```bash
protoc --go_out=proto --proto_path=proto proto/*.proto  --experimental_allow_proto3_optional
```

### 服务端
```go
app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx, data *handlermessage.Handler/*如果proto有定义该handler的请求参数，则这边必须是上面命令生成的struct的指针*/) {
    channelservice.PushMessageBySession(rpcCtx.Session, "onMsg", &handlermessage.OnMsg{
        Name: "From onMsg",
        Data: "哈哈哈哈哈",
    })
    // logrus.Warn(data)
    
    handlerResp := &handlermessage.HandlerResp{/*如果proto有定义该handler的请求的response，则这边必须是上面命令生成的struct的指针变量*/
        Code:    1,
        Name:    "HandlerResp",
        Message: "HandlerResp Message",
    }
    rpcCtx.SendMsg(handlerResp)
})
```
