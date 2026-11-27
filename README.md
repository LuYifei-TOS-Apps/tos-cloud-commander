# Cloud Commander for TOS

Cloud Commander manages files through a two-pane web interface. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. In Docker Manager, open a terminal in the Cloud Commander container. The login name is `admin`. The generated password is stored at `/config/.password` and is readable by the service user and NAS administrators with Docker access.
2. From a trusted network, open the app or visit `http://NAS_IP:19177/`. Authenticate, upload a test file, then open it in the editor and save a change. Use a TLS reverse proxy before exposing this HTTP Basic-authenticated service to other networks.
3. TOS stores managed files and configuration in the app data directory. Docker Manager shows the NAS paths mounted at `/files` and `/config`. The app starts with terminal and console disabled. A NAS administrator who deliberately changes a mount should give UID/GID `1000:1000` appropriate access to the specific folder.
4. Back up the app data directory and verify the TOS data removal options before uninstalling or reinstalling. To rotate the basic-auth password, replace the contents of `/config/.password` with a new strong password, keep mode `0600`, and recreate the service.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 安装对应架构的包。NAS 管理员可在 Docker 管理器的容器终端读取 `/config/.password`。用户名为 `admin`。在可信网络内从桌面打开应用，或访问 `http://NAS_IP:19177/`。登录后可以上传、编辑和整理文件。对其他网络开放访问前，请配置 TLS 反向代理。

文件和配置保存在 TOS 应用数据目录。Docker 管理器会显示 `/files` 和 `/config` 对应的 NAS 路径。应用禁用终端和控制台。需要更换挂载目录时，NAS 管理员应给 UID/GID `1000:1000` 所需的最小权限。卸载前请备份应用数据目录并核对 TOS 数据选项。

[Upstream / 上游项目](https://github.com/coderaiser/cloudcmd) · [MIT](https://github.com/coderaiser/cloudcmd#license)

[Privacy policy / 隐私政策](PRIVACY.md)
