## Log
#### 日志输出类型
```json
// 1、File # 输入到日志文件，格式是json，如下
{
    "file": "D:/Projects/pine/rpc/server/server.go:37",
    "func": "github.com/YAOHAO9/pine/rpc/server.Start",
    "level": "info",
    "msg": "Rpc server started ws://127.0.0.1:3114",
    "time": "2021-01-31T19:53:06+08:00"
}
// 2、Console # 控制台日志 // 2021-01-31T20:20:06+08:00 [INFO] [connector-0: 连接到connector-0成功！！！] D:/Projects/pine/rpc/client/client.go:129
```

### 日志输出等级
```go
// Debug # Debug Info Warn Error Panic 的日志都输出
// Info  # Info Warn Error Panic 的日志都输出，以此类推
// Warn  # Warn Error Panic
// Error # Error Panic
```

### 日志分割
```go
// 现在默认是一天一个日志文件、超过30天自动清除
```

#### 日志输出接口
```go
// logrus.Warn(args ...interface{})
// logrus.Debug(args ...interface{})
// logrus.Info(args ...interface{})
// logrus.Error(args ...interface{})
// logrus.Panic(args ...interface{})
```