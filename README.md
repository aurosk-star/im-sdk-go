# im-sdk-go

[aurosk-IM](https://github.com/aurosk-star/aurosk-im) 服务端 API（`/api/im/v1`）与集群节点目录的 Go SDK，仅依赖标准库，要求 Go 1.21+。

## 安装

```bash
go get github.com/aurosk-star/im-sdk-go
```

## 使用

```go
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	imclient "github.com/aurosk-star/im-sdk-go"
)

func main() {
	im := imclient.NewClient(
		"http://127.0.0.1:8081",
		"heart",   // app_id
		"app-key", // app_key
		imclient.WithTimeout(5*time.Second),
	)
	ctx := context.Background()

	// 同步用户资料
	if err := im.UpsertUser(ctx, "1001", imclient.UserProfile{
		Nickname: "张三",
		Avatar:   "https://cdn.example.com/a.png",
		Status:   "active",
	}); err != nil {
		log.Fatal(err)
	}

	// 签发客户端连接 token
	tok, err := im.IssueToken(ctx, "1001")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(tok.Token, tok.ExpiresAt)

	// 发送系统消息（可带幂等键）
	if _, err := im.SendSystemMessage(ctx, imclient.SystemMessageRequest{
		FromUID: "system",
		ToUID:   "1001",
		Type:    imclient.MessageTypeSystem,
		Content: "欢迎使用 IM",
	}, "welcome-1001"); err != nil {
		log.Fatal(err)
	}

	// 向在线用户推送实时通知
	delivered, err := im.Push(ctx, "1001", map[string]any{"kind": "notice"})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("delivered:", delivered)

	// 强制登出 / 吊销 token
	if err := im.RevokeToken(ctx, "1001"); err != nil {
		log.Fatal(err)
	}
}
```

## 覆盖的接口

| 方法 | 说明 |
|---|---|
| `UpsertUser` | 同步用户资料 |
| `IssueToken` / `RevokeToken` | 签发客户端 token / 强制登出 |
| `SendSystemMessage` | 发送系统消息（支持 `Idempotency-Key`） |
| `Push` | 向在线用户推送实时通知 |
| `SetBlock` / `DeleteBlock` | 设置 / 取消拉黑关系 |
| `SetMute` / `DeleteMute` | 设置 / 取消禁言 |
| `GetRateLimitConfig` / `UpdateRateLimitConfig` | 读取 / 更新发送限流配置 |
| `PullEvents` | 游标拉取事件流 |
| `Health` | 健康检查 |

请求头自动携带 `X-App-Id` / `X-App-Key`，响应按 `{code,msg,data}` 统一包解析，非 2xx 或业务码非 0 返回错误（错误体截断到 512 字节）。

## 集群节点目录

`ClusterDirectory` 通过任意 IM 节点的 `GET /internal/v1/cluster/nodes`（`X-Internal-Token` 鉴权）获取完整存活节点列表，带 5 秒缓存与 seed 故障转移：

```go
dir := imclient.NewClusterDirectory(
	[]string{"http://10.0.0.11:8081", "http://10.0.0.12:8081"},
	"internal-token-0123456789",
)
nodes, err := dir.Nodes(ctx)
```

`ClusterNode` 包含 `node_id`、`grpc_addr`、`internal_url`、`public_base_url`、`public_ws_url`、`version`、`status`、`local`。

## 测试

```bash
go test ./...
```
