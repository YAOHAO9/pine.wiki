
### 路由压缩（可略过）

目前这个系统都是统一的二级路由。如：connector.handler 意味着，这个消息将被路由到connector服中，一个名为handler的Handler函数来处理这个请求

所以Pine采用的是两个映射表来做路由压缩：
第一个：ServerKind与ServerCode之间的映射,数据结构如下：

```go
type serverCompress struct {
    kindToCode map[string]byte
    codeToKind map[byte]string
}
```

第二个：Handler与HandlerCode之间的映射，数据结构如下
```go
type handlerCompress struct {
    handlerToCode map[string]byte
    codeToHandler map[byte]string
    //handlers      []string
}
```

假设有如下映射规则：则connector.handler可以被压缩成[]byte{1,1}两个字节的路由
```json
// ServerKindToCode
{
    "connector": 1,
    "robot": 2
}
// ServerCodeToKind
{
    "1": "connector",
    "2": "robot"
}

// HandlerToCode
{
    "handler": 1,
    "handler2": 2
}
// CodeToHandler
{
    "1": "handler",
    "2": "handler2"
}
```

以上内容只需要知道原理即可，这些功能是系统默认提供的不需要配置或者在进行二次编码

### Event压缩

因为无法事先知道，当前服务会给客户端推送消息的Event有哪些，所以这边增加一个接口来设置需要压缩的event。压缩原理同上
```go


compressservice.Event.AddEventCompressRecords("onMsg", "onMsgJSON") // 需要压缩的Event,加入到下面的数据结构中，

// AddEventCompressRecords会将数据存入到此结构中，供压缩和解压缩Event时使用
type eventCompress struct {
    eventToCode map[string]byte
    codeToEvent map[byte]string
    // events      []string
}
```

客户端监听接口
```ts
pine.on('connector.onMsg', (data) => {
    console.warn('onMsg', data)
})
```