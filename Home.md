
### Getting started

####　初始化项目
```bash
go mod init example
go get github.com/YAOHAO9/pine@0.8
```

#### config.yaml
```yaml
Server:
  SystemName: "awesome_pine"
  ID: connector-0 # 唯一ID
  Kind: connector # 服务器类型
  Host: 127.0.0.1 
  Port: 3014 
  Token: ksYNdrAo # 集群认证Token
  LogType: "Console" # Console File 
  LogLevel: "Error" # Debug Info Warn Error

Zookeeper:
  Host: 127.0.0.1
  Port: 2182
```

#### main.go
```
mkdir connector
cd connector
vi main.go
```
```go
package main

import (
    "github.com/YAOHAO9/pine/application"
    "github.com/YAOHAO9/pine/application/config"
    "github.com/YAOHAO9/pine/rpc/context"
    "github.com/YAOHAO9/pine/rpc/handler"
)

func main() {
    app := application.CreateApp()

    // 作为Connector启动
    app.AsConnector(func(uid string, token string, sessionData map[string]string) error {

        if uid == "" || token == "" {
            return errors.New("Invalid token")
        }
        sessionData[token] = token

        return nil
    })

    // 注册处理客户端请求的Handler
    app.RegisteHandler("handler", func(rpcCtx *context.RPCCtx, data map[string]interface{}) {

        rpcCtx.SendMsg(map[string]interface{}{
            "Route":     "onMsgJSON",
            "heiheihie": "heiheihei",
        })
    })
    
    app.Start()
}
```

#### 启动一个connector服务
```bash
go run connector/main.go #一个最简单的connector已经启动好了
```

#### 连接测试
```bash
npm install pine-client
node index.js
```

#### 客户端代码
```typescript
import Pine from "pine-client"

(async () => {

    const pine = Pine.init()
    await pine.connect(`ws://127.0.0.1:3014?id=${Math.random()}&token=ksYNdrAo`)

    let requestData = { a: 1 }
    let response = await pine.request('connector.handler', requestData)
    console.warn('Response:', response)

})() 
```

### 更多 
+ [Docker-compose 部署zookeeper](./Zookeeper)
+ [Client 客户端](./Client)
+ [Rpc RPC](./Rpc)
+ [Router 路由](./Router)
+ [Protobuf 数据压缩](./Protobuf)
+ [Filter 过滤器](./Filter)
+ [Channel 推送消息](./Channel)
+ [CompressRouter 路由压缩](./CompressRouter)
+ [Log 日志](./Log)
+ [K8s 部署](./K8s)
