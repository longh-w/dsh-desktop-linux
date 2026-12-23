# extra/systemd

这里只保留 LAN 反向代理的 systemd 用户单元模板：

- `dsh-lan-proxy.service`
- `dsh-lan-proxy-env.service`

安装与配置方式见仓库根目录 `README.md` 的「局域网访问」章节。

## dsh-web 服务

桌面端和本仓库的安装脚本**不再安装、启用、启动或重启 dsh-web 服务**。
请自行管理你的 dsh 服务（例如系统级 systemd unit），并在桌面端的启动页里
填写它的访问地址。

如果通过 LAN 反向代理访问，需要让你自己的 dsh-web 服务信任 LAN authority，
例如在服务单元里加上 `--trusted-host <LAN_IP>:5080`（具体路径取决于你
使用系统级还是用户级单元）。
