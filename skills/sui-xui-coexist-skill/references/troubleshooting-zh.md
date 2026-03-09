# 常见问题排障

## s-ui 一直起不来

优先看：

```bash
journalctl -u s-ui -n 100 --no-pager
```

如果看到：

```text
bind: address already in use
```

说明端口冲突。检查 x-ui 是否已经占用了 s-ui 想用的 web/sub 端口。

## 签证书失败

检查：

1. 域名是否解析到当前公网 IP
2. 80 端口是否可达
3. 是否有防火墙拦截
4. 是否已有旧证书状态卡住

常用检查：

```bash
getent ahosts <domain>
curl -4 https://icanhazip.com
ss -ltnp | grep ':80\b' || true
```

## s-ui 已签证书但仍是 HTTP

通常不是签发失败，而是面板没有引用证书。

处理方式：

- 检查 s-ui 数据库 `settings` 表中的 `webCertFile` / `webKeyFile`
- 写入正确路径后重启 s-ui

## x-ui 地址看起来 404

不要只用 `curl -I` 就下结论。

x-ui 某些路径对 HEAD 请求不友好，建议用普通 GET 验证：

```bash
python3 - <<'PY'
import requests, urllib3
urllib3.disable_warnings()
r=requests.get('https://example.com:2053/basepath/', verify=False, allow_redirects=True)
print(r.url, r.status_code)
PY
```

## 证书已经有了，要不要再签一次？

一般不要。

优先复用已有：

- 减少签发次数
- 减少失败点
- 便于统一续期和统一排障
