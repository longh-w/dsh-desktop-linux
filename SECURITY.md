# Security Policy

## Supported versions

| 版本  | 支持情况       |
|-------|--------------|
| 0.2.x | ✅ 活跃支持    |
| 0.1.x | ❌ 不再维护    |

## 报告漏洞

请**不要**通过公开 Issue 报告安全问题。

发邮件到：<terebisama@users.noreply.github.com>（GitHub noreply 邮箱不直接接收邮件，
请改用 GitHub 私信或开启一个 Private Security Advisory：

1. 仓库页 → Security tab → "Report a vulnerability"
2. 按 GitHub 流程走，会私下联系维护者

## 安全模型要点

- 桌面端只加载你在配置中保存的 DSH 服务地址；外部链接转交系统浏览器
- 渲染进程 `contextIsolation + sandbox + no nodeIntegration`
- preload 桥按白名单暴露 IPC；服务地址读写 IPC 仅接受 `file://` 本地页面调用
- 服务地址与启动 token 存放在 `~/.config/dsh-desktop/config.json`（写入权限 0600），
  界面中 token 掩码显示
- 自认证 cookie 基于 `~/.dsh/.credentials.yaml` 里 DSH Web 自己写的密钥；
  远端服务可使用 URL 中的启动 token 兑换会话 Cookie
- 桌面端不会上传任何遥测

## 已知非安全问题

- 自动更新走 HTTPS（GitHub Releases）
- AppImage 暂未签名（请通过校验和验证）；deb/rpm 后续会加 GPG 签名