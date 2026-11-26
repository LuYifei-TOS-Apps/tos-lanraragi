# LANraragi for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine and open it from the desktop. The local URL is `http://<NAS IP>:19194`. The package generates a first-login password for a new library. In the LANraragi container console, run `cat /home/koyomi/lanraragi/database/.initial-password`. Change the password under Server Configuration and remove the initial password file after verifying the new password.

Upload a comic archive from the web interface and select it in the library to read. The package stores archives, the local Valkey database, thumbnails and side-loaded plugin files in TOS application data. Stop LANraragi before backing up these folders. The long-running web and database processes run as UID/GID 9001 through the upstream image's startup service. Use a trusted HTTPS reverse proxy for remote use.

[Upstream project](https://github.com/Difegue/LANraragi) · [Upstream MIT license](https://github.com/Difegue/LANraragi/blob/v.0.9.82/COPYING) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

选用适合 NAS 架构的 TOS 7 安装包，安装 Docker Engine 后从桌面打开应用，或在可信网络访问 `http://<NAS IP>:19194`。首次安装时，在 LANraragi 容器控制台运行 `cat /home/koyomi/lanraragi/database/.initial-password` 读取密码。更改密码并确认可以登录后，删除初始密码文件。

通过网页上传漫画压缩包，再从书库中打开阅读。应用数据包括漫画、缩略图、Valkey 数据库和自行安装的插件。备份前先停止应用。远程访问时使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
