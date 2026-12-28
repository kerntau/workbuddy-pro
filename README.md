<div align="center">

# Workbuddy Pro

**腾讯 CodeBuddy 账号池管理控制台与 OpenAI 兼容网关**

**简体中文** &nbsp;·&nbsp; [English](README.en.md) &nbsp;&nbsp;|&nbsp;&nbsp; [下载](https://github.com/kerntau/workbuddy-pro/releases/latest) &nbsp;·&nbsp; [更新日志](CHANGELOG.md) &nbsp;·&nbsp; [反馈](https://github.com/kerntau/workbuddy-pro/issues)

</div>

> **告示**：本项目仅供个人学习与自用，与腾讯、CodeBuddy 等相关方无隶属或官方合作关系。如有侵权、冒犯或其他不妥之处，请通过 [Issues](https://github.com/kerntau/workbuddy-pro/issues) 联系反馈，我会及时核实并处理。

## 功能

- 扫码添加账号，定时签到（国内版 / 国际版）、保活与账号分组；支持批量停用 / 启用 / 删除与一键切换 WorkBuddy 桌面端账号。
- OpenAI 兼容接口（Chat / Responses / Anthropic Messages），支持生图、图生图与视频生成；多密钥、额度、IP 与模型白名单。
- 模型中心、用量统计、调用日志、可视化配置与备份。

## 快速开始

服务器部署需要 Docker（部署 1 核 1G 起；**从源码一键更新建议 2 核 2G + SSD**，低配机优先用镜像模式更新）；Windows 桌面用户可直接用图形安装器。

### Windows

从 [最新 Release](https://github.com/kerntau/workbuddy-pro/releases/latest) 下载 **WorkbuddyProSetup.exe**，双击安装后启动项目。内置运行环境，无需另装 Python 或 Docker。

### Ubuntu / Debian

在服务器终端执行，自动安装 Python 3.11+、Docker、Compose，下载并校验部署包，启动服务并设置开机自启：

```bash
sudo bash -c 'set -e; apt-get update; apt-get install -y curl ca-certificates; f=$(mktemp); trap '\''rm -f -- "$f"'\'' EXIT; curl -fsSL --retry 3 https://raw.githubusercontent.com/kerntau/workbuddy-pro/main/deploy/bootstrap.sh -o "$f"; bash "$f"'
```

脚本会在已启用的 UFW 中自动放行管理端 TCP 端口（默认 **7864**，支持自定义端口）。使用 HTTPS 反向代理、不需要直连管理端时，可设置 `WB_CONFIGURE_FIREWALL=0` 跳过。

云平台安全组仍需放行 TCP **7864**，然后打开 `http://服务器公网IP:7864`。用户名 `admin`，初始密码：

```bash
sudo cat /opt/workbuddy-pro/data/initial-admin-password.txt
```

已有旧目录 `/opt/workbuddy-manager` 时会沿用，实际路径以脚本输出为准。重跑保留配置与账号。手动安装请下载 `workbuddy-pro-vX.Y.Z.tar.gz`（含前端和上游），校验同名 `.sha256` 后解压，运行 `sudo bash deploy/install.sh`。

需要把账号池中的账号一键切换到本机 WorkBuddy 桌面端登录态时，可在原生部署安装脚本后追加 `--enable-desktop-switch`（默认关闭）。Docker 部署请在 `.env` 中设置 `WB_DESKTOP_AUTH_HOST`，并把宿主 auth 目录挂载到容器的 `/host-workbuddy-auth`；完整说明见[部署指南](deploy/README.md)。

## 文档

- [使用指南](docs/usage.md) · [功能说明](docs/features.md) · [界面截图](docs/screenshots.md)
- [部署与 HTTPS](deploy/README.md) · [开发说明](docs/development.md)
- [API 令牌](docs/api-tokens.md) · [账号代理](docs/account-proxy-routes.md) · [调用轨迹](docs/api-traffic-tap.md)
- [Web 搜索透传](docs/web-search-passthrough.md) · [页面监控](docs/watchdog.md) · [图片上下文预算](docs/image-budget.md)
- [安全说明](docs/security-notes.md) · [安全审计](docs/SECURITY-AUDIT.md) · [发布包校验](docs/release-signing.md)

## 许可与致谢

基于 [ithtelab/workbuddy-manager](https://github.com/ithtelab/workbuddy-manager) 定制；底层网关为 workbuddy2api，源码随发布包分发。感谢原项目及所有贡献者，保留原作者版权与第三方许可。

本项目使用 [MIT 许可证](LICENSE)。请勿公开 `.env`、`data/` 或账号授权文件。
