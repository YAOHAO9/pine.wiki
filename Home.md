
### Getting started

####　初始化项目
```bash
go mod init example
go get github.com/YAOHAO9/pine@0.8
```

#### config.yaml
```
Server:
  SystemName: "awesome_pine"
  ID: connector-0 # 唯一ID
  Kind: connector # 服务器类型
  Host: 127.0.0.1 
  Port: 3014 
  Token: ksYNdrAo # 集群认证Token
  LogType: "Console" # Console/File 
  LogLevel: "Debug" # Debug/Info/Warn/Error

Zookeeper:
  Host: 127.0.0.1
  Port: 2181 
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
    app.AsConnector(func(uid string, token string, sessionData map[string]interface{}) error {

        if uid == "" || token == "" {
            return errors.New("Invalid token")
        }
        sessionData[token] = token

        return nil
    })

    // 注册处理客户端请求的Handler
    app.RegisteHandler("handler", func(respCtx *context.RPCCtx) *handler.Resp {
        return &handler.Resp{
            Data: config.GetServerConfig().ID + ": 收到Handler消息",
        }
    })

    // 注册系统间调用的RPC
    app.RegisteRemoter("rpc", func(respCtx *context.RPCCtx) *handler.Resp {
        return &handler.Resp{
            Data: config.GetServerConfig().ID + ": 收到Rpc消息",
        }
    })

    app.Start()
}
```

#### 启动一个connector服务
```
go run connector/main.go #一个最简单的connector已经启动好了
```

#### 连接测试
```bash
npm install pine-client
node index.js
```

#### index.js
```typescript
// js
const Pine = require("pine-client").default

const pine = Pine.init()

pine.connect(`ws://127.0.0.1:3014?id=hao&token=ksYNdrAo`)
    .then(() => {
        let requestData = { a: 1 }
        pine.request('connector.handler', requestData, (response) => {
            console.warn('Response:', response)
        })
    })
/* ts版
import Pine from "pine-client"

(async () => {

    const pine = Pine.init()
    await pine.connect(`ws://127.0.0.1:3014?id=hao&token=ksYNdrAo`)

    let requestData = { a: 1 }
    pine.request('connector.handler', requestData, (response) => {
        console.warn('Response:', response)
    })

})() 
*/
```
### 更多 
+ [docker-compose 部署zookeeper](./Zookeeper)
+ [RPC](./RPC)
+ [router 路由](./Router)
+ [filter 过滤器](./Filter)
+ [channel 推送消息](./K8s)
+ [k8s 部署](./K8s)
