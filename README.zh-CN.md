# sui-xui-coexist-skill

一个用于固化 **s-ui 与 x-ui/3x-ui 在同一台 Linux 服务器上共存运行**、**使用域名申请 Let's Encrypt 证书**、以及**为面板挂载 TLS/HTTPS** 的 AgentSkill。

## 这个仓库解决什么问题

很多人在同一台 VPS 上同时装了 s-ui 和 x-ui，但经常会遇到这些问题：

- 两个面板抢同样的端口，导致其中一个起不来
- s-ui 证书申请成功了，但面板实际上还是 HTTP
- x-ui 不知道怎么复用现成证书
- 最终登录地址不清楚，尤其是带随机路径时
- 排障时只能一点点手试，没有标准流程

这个 skill 就是把这些实战经验固化下来，方便以后重复使用。

## Skill 能做什么

- 检查 s-ui / x-ui 是否都已安装并运行
- 识别 panel / subscription 端口冲突
- 指导如何修改 s-ui 端口避让 x-ui
- 检查域名解析是否正确指向当前服务器
- 通过 s-ui 菜单申请 Let's Encrypt 证书
- 找到实际生成的证书和私钥文件路径
- 把证书写入 s-ui 配置并启用 HTTPS
- 让 x-ui 直接复用同一套证书
- 重启并验证两个面板最终访问地址
- 提供常见故障排查命令和经验

## 适用场景

适合这些情况：

- 你在同一台 Linux 主机上同时运行 s-ui 和 x-ui/3x-ui
- 你需要让两个面板都稳定运行
- 你已经有域名，想为面板启用 HTTPS
- 你想把这套操作流程沉淀成可复用的 skill

## 仓库结构

```text
skills/
  sui-xui-coexist-skill/
    SKILL.md
    references/
      coexist-workflow-zh.md
      troubleshooting-zh.md
      commands-cheatsheet.md
```

## 使用方法

把 `skills/sui-xui-coexist-skill/` 导入你的技能目录后使用。

核心入口文件是：

- `skills/sui-xui-coexist-skill/SKILL.md`

参考资料在：

- `references/coexist-workflow-zh.md`
- `references/troubleshooting-zh.md`
- `references/commands-cheatsheet.md`

## 经验摘要

这份 skill 固化了几个关键经验：

1. **先解决端口冲突，再谈证书**
2. **证书签发成功，不等于面板已经启用 HTTPS**
3. **x-ui 优先复用已有证书，不重复申请**
4. **最终交付应该是“登录地址”，不只是证书路径**
5. **验证要看三件事：监听端口、服务日志、实际 HTTPS 页面**

## 注意事项

- HTTP-01 签发通常要求 80 端口可达
- 如果系统有防火墙，需要确认 80/443 没被拦截
- s-ui 可能需要直接写数据库 settings 才能真正启用 TLS
- x-ui 某些路径用 `HEAD` 验证可能看起来像 404，必要时要用普通 `GET`

## License

MIT
