# s-ui / x-ui 共存实战流程

## 目标

在同一台 Linux VPS 上：

- 同时运行 s-ui 与 x-ui
- 避免 web/sub 端口冲突
- 通过域名签发 Let's Encrypt 证书
- 给一个或两个面板启用 TLS
- 返回最终可访问登录地址

## 推荐流程

1. 确认两个服务都已安装
2. 读取当前端口、路径、证书配置
3. 调整 s-ui 端口，避开 x-ui
4. 确认域名 A 记录已解析到服务器
5. 用 s-ui 菜单签证书
6. 给 s-ui 写入证书路径并重启
7. 给 x-ui 复用同一套证书并重启
8. 用 HTTP 响应、日志、监听端口三种方式交叉验证
9. 输出两个面板的最终登录地址

## 推荐端口分配

如果 x-ui 已用：

- `2053` 面板
- `2096` 订阅

则 s-ui 推荐：

- `2054` 面板
- `2097` 订阅

这样记忆成本低，也容易排障。

## 证书文件位置

`s-ui` 菜单成功签发后，通常在：

- `/root/cert/<domain>/fullchain.pem`
- `/root/cert/<domain>/privkey.pem`

## TLS 成功判定

### s-ui

判定条件：

- settings 中有 `webCertFile` / `webKeyFile`
- `journalctl -u s-ui` 出现 `web server run https`
- `https://<domain>:<port><path>login` 能打开

### x-ui

判定条件：

- `x-ui setting -getCert true` 显示证书路径
- `journalctl -u x-ui` 出现 `Web server running HTTPS`
- `https://<domain>:<port><webBasePath>/` 能打开
