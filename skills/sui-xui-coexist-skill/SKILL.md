---
name: sui-xui-coexist-skill
description: Configure s-ui and x-ui to coexist on the same Linux host, avoid panel/subscription port conflicts, issue a domain certificate with the s-ui menu, reuse the generated certificate for one or both panels, enable HTTPS/TLS, restart services, and verify final login URLs. Use when installing or repairing a host that runs both s-ui and x-ui/3x-ui together, especially when domains, Let's Encrypt certificates, HTTPS panel access, or port collisions are involved.
---

# s-ui / x-ui 共存与 TLS 配置

按下面流程做，目标是：

1. 确认两套面板都已安装
2. 解决端口冲突，让 s-ui 与 x-ui 能同时运行
3. 用域名签发证书
4. 给一个或两个面板挂上 TLS
5. 重启并验证最终登录地址

## 快速原则

- 先查服务、端口、当前配置，再改
- 避免让 s-ui 与 x-ui 共享同一组 panel/subscription 端口
- 申请域名证书前，先确认域名 A 记录已解析到当前服务器公网 IP
- HTTP-01 签证书默认用 80 端口；如果面板菜单要求“默认端口”，优先填 80
- 若已有一套证书，优先复用，不重复签发
- 重启后要同时验证：监听端口、HTTPS 页面、最终登录路径

## 步骤 1：确认安装与运行状态

优先检查：

```bash
systemctl list-units --type=service --all | grep -E '(s-ui|x-ui)'
command -v s-ui
command -v x-ui
```

常见安装位置：

- s-ui: `/usr/local/s-ui`
- x-ui: `/usr/local/x-ui`
- x-ui 数据库: `/etc/x-ui/x-ui.db`
- s-ui 数据库: `/usr/local/s-ui/db/s-ui.db`

查看端口监听：

```bash
ss -ltnp | grep -E ':(22|80|443|2053|2054|2096|2097)\b'
```

## 步骤 2：检查当前面板配置

### s-ui

```bash
/usr/local/s-ui/sui setting -show
/usr/local/s-ui/sui uri
```

`s-ui` CLI 只能直接设置：

- `webPort`
- `webPath`
- `subPort`
- `subPath`

如果需要 TLS 相关项，通常要通过数据库里的 `settings` 表写入：

- `webCertFile`
- `webKeyFile`
- `webDomain`

### x-ui

```bash
/usr/local/x-ui/x-ui setting -show true
/usr/local/x-ui/x-ui setting -getCert true
```

x-ui 支持直接用命令设置证书：

```bash
/usr/local/x-ui/x-ui cert -webCert /path/to/fullchain.pem -webCertKey /path/to/privkey.pem
```

## 步骤 3：解决 s-ui / x-ui 端口冲突

典型冲突是：

- x-ui 默认 web/sub 端口占用了 s-ui 也想用的端口
- s-ui 启动日志里出现 `bind: address already in use`

先看日志：

```bash
journalctl -u s-ui -n 100 --no-pager
journalctl -u x-ui -n 100 --no-pager
```

推荐把两套面板固定成不同端口，例如：

- x-ui: `2053` / `2096`
- s-ui: `2054` / `2097`

设置 s-ui：

```bash
/usr/local/s-ui/sui setting -port 2054 -path /appsui54/ -subPort 2097 -subPath /subsui97/
systemctl restart s-ui
```

设置后再次确认：

```bash
/usr/local/s-ui/sui setting -show
ss -ltnp | grep -E ':(2053|2054|2096|2097)\b'
```

## 步骤 4：确认域名解析正确

先确认域名确实解析到当前服务器公网 IP：

```bash
getent ahosts example.com
curl -4 https://icanhazip.com
```

两边 IP 一致再继续。

## 步骤 5：用 s-ui 菜单签发域名证书

`s-ui` 菜单路径：

- `s-ui`
- 选择 `19` → `SSL Certificate Management`
- 选择 `1` → `Get SSL`

输入：

- 域名：例如 `sea.071202.xyz`
- 端口：默认 `80`

脚本本质会用 `acme.sh` 申请证书，并安装到：

- `/root/cert/<domain>/fullchain.pem`
- `/root/cert/<domain>/privkey.pem`

申请完成后，先验证文件是否存在：

```bash
ls -l /root/cert/<domain>/
openssl x509 -in /root/cert/<domain>/fullchain.pem -noout -subject -issuer -dates
```

## 步骤 6：把证书挂到 s-ui

`s-ui` 常见情况：证书已经签发成功，但面板仍未实际启用 HTTPS。

此时直接写 s-ui 数据库：

```python
import sqlite3
conn = sqlite3.connect('/usr/local/s-ui/db/s-ui.db')
cur = conn.cursor()
updates = {
    'webCertFile': '/root/cert/<domain>/fullchain.pem',
    'webKeyFile': '/root/cert/<domain>/privkey.pem',
    'webDomain': '<domain>',
}
for k, v in updates.items():
    cur.execute('UPDATE settings SET value=? WHERE key=?', (v, k))
conn.commit()
conn.close()
```

然后重启：

```bash
systemctl restart s-ui
journalctl -u s-ui -n 50 --no-pager
```

正确日志通常会出现：

- `web server run https on ...`

再取登录地址：

```bash
/usr/local/s-ui/sui uri
```

## 步骤 7：把同一套证书挂到 x-ui

x-ui 直接复用已有证书：

```bash
/usr/local/x-ui/x-ui cert -webCert /root/cert/<domain>/fullchain.pem -webCertKey /root/cert/<domain>/privkey.pem
systemctl restart x-ui
```

验证：

```bash
/usr/local/x-ui/x-ui setting -show true
/usr/local/x-ui/x-ui setting -getCert true
journalctl -u x-ui -n 50 --no-pager
```

正确日志通常会出现：

- `Web server running HTTPS on ...`

## 步骤 8：验证最终地址

### s-ui

`s-ui` 登录地址通常是：

```text
https://<domain>:<webPort><webPath>login
```

示例：

```text
https://sea.071202.xyz:2054/appsui54/login
```

可以用：

```bash
curl -fsSI https://<domain>:<webPort><webPath>login
```

预期状态：`200` 或重定向到登录页。

### x-ui

x-ui 最稳妥的做法是读取 `webBasePath`，然后访问该路径根：

```text
https://<domain>:<port><webBasePath>
```

示例：

```text
https://sea.071202.xyz:2053/gmOdlpwg40iALLyNh8/
```

验证：

```bash
python3 - <<'PY'
import requests, urllib3
urllib3.disable_warnings()
url='https://<domain>:<port><webBasePath>'
r=requests.get(url, verify=True, allow_redirects=True, timeout=10)
print(r.url, r.status_code)
PY
```

注意：有些情况下用 `curl -I` 访问 x-ui 会因为路径/HEAD 行为看起来像 404，必要时改用普通 GET 验证。

## 常见坑与经验

### 1. s-ui 启动失败，多半是端口冲突

日志关键字：

```text
bind: address already in use
```

优先检查 web/sub 端口是否与 x-ui 重叠。

### 2. 证书签发成功，但面板没启 HTTPS

这是 s-ui 常见坑。

- 证书文件已存在，不代表面板已经引用
- 要检查 `webCertFile` / `webKeyFile` 是否真的写进了 s-ui settings
- 重启后看日志是否从 `http` 变成了 `https`

### 3. HTTP-01 需要 80 端口可达

签证书前至少确认：

- 域名解析对
- 80 没被别的进程占用
- 防火墙没挡住

检查：

```bash
ss -ltnp | grep ':80\b' || true
```

如果系统启用了 UFW/firewalld/nftables，必要时放行 80/443。

### 4. x-ui 最适合直接复用已有证书

如果 s-ui 已经成功签发了证书，优先让 x-ui 直接引用：

- 少一次签发
- 少一次失败点
- 证书统一管理更方便

### 5. 最终要返回给用户的是“登录地址”，不是证书路径

应明确给出：

- s-ui 登录地址
- x-ui 登录地址
- 如有需要，再补证书路径

## 排障命令清单

```bash
systemctl status s-ui x-ui --no-pager
journalctl -u s-ui -n 100 --no-pager
journalctl -u x-ui -n 100 --no-pager
ss -ltnp | grep -E ':(80|443|2053|2054|2096|2097)\b'
/usr/local/s-ui/sui setting -show
/usr/local/s-ui/sui uri
/usr/local/x-ui/x-ui setting -show true
/usr/local/x-ui/x-ui setting -getCert true
```

## 参考资料

需要更详细的实战说明时，读取：

- `references/coexist-workflow-zh.md`
- `references/troubleshooting-zh.md`
- `references/commands-cheatsheet.md`
