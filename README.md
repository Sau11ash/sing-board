# sing-board

An independent HTTPS dashboard for sing-box on Debian.

基于 [SagerNet/sing-box-dashboard](https://github.com/SagerNet/sing-box-dashboard) 的非官方项目。网页、登录和本机管理由独立的 systemd 服务提供。即使 sing-box 停止，仍可在网络可达时登录面板并启动内核。

[下载 Debian 安装包](https://github.com/Sau11ash/sing-board/releases/download/v1.2.0/sing-board-1.2.0-debian.tar.gz) · [完整源码](https://github.com/Sau11ash/sing-board/releases/download/v1.2.0/sing-board-1.2.0-source.zip) · [所有版本](https://github.com/Sau11ash/sing-board/releases)

## 功能

- 保留上游 Dashboard 的概述、组、连接、日志、工具和设置。
- 在连接页直接选择设备 IP，支持 IPv4 和 IPv6。按匹配规则或实际出站节点分组，按时间、时长、速率或流量排序。
- 在「设置 → 核心」校验、上传或下载单个配置文件，也可以启动和重启本机 sing-box。
- 独立 HTTPS 登录。支持从自己信任的发布仓库获取签名更新，默认关闭。

## 安装条件

适用于 Debian + systemd，安装包包含 amd64 和 arm64。建议使用官方 sing-box 1.14.10 和默认的 sing-box.service，服务用户为 sing-box。要求配置为单个普通文件 `/etc/sing-box/config.json`，并启用本机可用的 `services` 中的 `api` 服务。首次安装请保留原有的 Dashboard 设置。

### 在 Debian 上安装 v1.2.0

在可信 SSH 终端中执行。需要 curl、tar、sudo 及 sha256sum。把示例地址替换成 Debian 实际使用的私网 IPv4 地址。仅允许可信设备访问 9091，不要向公网开放。

```sh
(
  set -eu
  cd "$(mktemp -d)"
  pkg=sing-board-1.2.0-debian.tar.gz
  curl -fSL --proto '=https' -o "$pkg" "https://github.com/Sau11ash/sing-board/releases/download/v1.2.0/$pkg"
  echo "2625982bb62f892de0495c6f18bada3c54be73e8cf342ac87cacfedcd382a925  $pkg" | sha256sum -c -
  tar -xzf "$pkg"
  cd sing-board-1.2.0
  sudo sh install.sh 192.168.1.20
)
```

安装器只启动或重启 sing-board。打开安装器打印的 HTTPS 地址，先在浏览器证书详情中核对 SSH 终端显示的 SHA-256 指纹。自签名证书有效期一年，维护说明见安装包内的 README.md。

```sh
sudo /usr/local/bin/sing-board fingerprint
sudo cat /etc/sing-board/admin-key
```

第二条命令显示本机的管理员登录密钥。只在核对证书后输入，不要把密钥、节点信息或完整配置上传到 GitHub。面板初次登录后请先检查连接列表并校验配置。若不再使用内核自带网页，可关闭 api 服务内的 dashboard 选项。保留 api 服务本身。若仅本机访问该 API，建议将其监听地址限制为 127.0.0.1。

### 更换配置与停用

上传文件上限为 8 MiB，确认后会重新校验、替换配置并重启内核，现有代理连接会中断。若原服务和 API 健康，新配置启动失败且磁盘文件未被其他进程更改，面板会尝试恢复本次替换前的内容。服务状态与 API 探测不保证代理、DNS 或路由正常。请自行保留可用配置和 SSH 访问途径。

```sh
sudo systemctl status sing-board --no-pager
sudo journalctl -u sing-board -n 40 --no-pager
```

执行 `sudo systemctl disable --now sing-board` 可停用面板并保留设置。

## 发布与源码

仓库的 [同步工作流](https://github.com/Sau11ash/sing-board/actions/workflows/sync.yml) 以 v1.2.0 源码附件作为固定基线，检查官方 Dashboard 的 main 分支，把定制修改应用到独立的构建目录。版本通过测试和签名后生成草稿，由维护者审核发布。只有配置了对应公钥及发布仓库的机器才能启用签名更新。更新范围仅限面板程序。

完整的开发文件位于每个版本的 `sing-board-版本号-source.zip` 附件。GitHub 页面自带的 Source code 下载项是标签对应的仓库快照。构建命令、修改说明和许可证见源码包内的 README.md、NOTICE.txt、LICENSE 和 COPYING。

本项目在 GPL-3.0-or-later 下分发，感谢 SagerNet 和上游贡献者。
