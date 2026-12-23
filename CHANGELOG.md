# Changelog

所有显著改动记录在这里。格式参考 [Keep a Changelog](https://keepachangelog.com/)。

## [Unreleased]

### Added
- **托盘图标皮肤**：右键菜单 → "图标皮肤" 子菜单，三套配色（蓝/黑/白），
  选择持久化到 `~/.config/dsh-desktop/config.json`。三套都重画了完整的 5 状态帧
  （base / done / ask / ask-faint / fail），每套 22/44 两套尺寸，共 30 张图
- **重画托盘状态光条**：原 asar 里的状态帧全部是同一张图，导致"呼吸灯条"无视觉
  变化；现在不同皮肤+不同状态都有真实可辨的差异（绿/黄/红顶部色条）
- README 双语（中/英）
- 贡献指南与安全策略
- LAN 反向代理的 systemd 用户单元模板（`extra/systemd/`）

### Changed
- 桌面端不再启动、安装或重启 dsh-web 服务；服务完全由用户自行管理
- 启动时按配置进入服务地址：0 个显示启动页，1 个直接进入，多个每次启动由用户选择
- 服务地址支持「备注」字段；dsh 的 `?token=` 启动 token 单独拆分保存（配置权限 0600，界面掩码）
- 认证：支持用启动 token 兑换会话 Cookie；会话轮询优先使用 Electron 会话 Cookie；
  https 地址的 cookie authority 改为 origin
- 托盘「重启 Harness 服务」改为「重新连接当前地址」，新增「服务地址…」入口
- 错误页改为连接失败/认证失败提示，不再执行自动安装/启动
- `install.sh` 移除 `--with-systemd` / `--no-launch`；不再安装/启用/重启 user 级 dsh-web，
  也不再临时启动 dsh web 落 credentials
- `extra/systemd/` 移除 user 级 dsh-web 单元及其 drop-in 示例

## [0.2.1-alpha.1] - 2026-09-17

### Added
- 首次以独立仓库形式发布（`TerebiSAMA/dsh-desktop-linux`）
- 自认证 cookie：免 token 加载 DSH Web GUI
- systemd 用户单元启动 + PATH 兜底

### Changed
- `startService` 不再硬编码 `~/.local/bin/dsh`，先试 systemd、再 PATH

## [0.2.0] - 之前内部分发

### Added
- Electron 桌面端 + 系统托盘 + 开机自启
- 任务状态信号 → 托盘光条动画
- 服务失联兜底页

[Unreleased]: https://github.com/TerebiSAMA/dsh-desktop-linux/compare/v0.2.1-alpha.1...HEAD
[0.2.1-alpha.1]: https://github.com/TerebiSAMA/dsh-desktop-linux/releases/tag/v0.2.1-alpha.1
[0.2.0]: https://github.com/TerebiSAMA/dsh-desktop-linux/releases/tag/v0.2.0