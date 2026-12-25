<div align="center">

# comigo-omarchy

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JP.md)

</div>

![Comigo Omarchy 插件预览](https://www.yumenaka.net/wp-content/uploads/2026/09/screenshot-comigo-omarchy-plugin.png)

[Comigo](https://github.com/yumenaka/comigo) 漫画与图片阅读器的 Omarchy 状态栏插件，支持中文、英文和日文。

## 安装与连接

插件 **1.4.1** 已在 Omarchy 4.6.2 的内置状态栏、Qt 6.12.1 和 curl 8.23.0 上验证。需要 curl 8.4 或更高版本，以及已运行、提供 `/api/info` 的 Comigo v1.3.10 或更新版本。服务可以在另一台设备上，插件所在机器无需安装 `comi`。第三方状态栏可能无法提供插件需要的服务接口。

```bash
omarchy plugin add https://github.com/yumenaka/comigo-omarchy --enable
```

1. 先在插件外启动 Comigo。可从 [GitHub](https://github.com/yumenaka/comigo) 或 [comigo.xyz](https://comigo.xyz/)（中国大陆推荐）下载。
2. 点击状态栏的 Comigo 图标。未连接时会打开“设置”。输入最终服务地址并点“连接”，例如 `http://127.0.0.1:1234/` 或 `https://reader.example/books/`。请保留完整路径，插件不会跟随重定向。
3. 如需认证，在弹窗中登录。取消后可重新打开面板或点“连接”再次登录。密码提交或关闭时清空，令牌仅在内存中按服务地址保存，可在“设置”中退出登录。

## 使用面板

| 页面 | 功能 |
| --- | --- |
| 1 概览 | 打开或复制阅读链接、扫描二维码。开启局域网共享后，箭头可在原地址和服务器 IP 之间切换。即使只有一个 IP，也能切回原地址。二维码同步更新，保留端口和路径。 |
| 2 状态 | 查看版本、书籍数、在线用户、连接数、实时速率和累计流量。 |
| 3 服务 | 查看监听地址和下载链接。仅连接至 `127.0.0.1` 或 `localhost` 时显示局域网共享开关，只读模式下不可修改。 |
| 4 设置 | 更改服务地址、连接或断开，查看配置文件信息，前往网页管理详细设置。 |

- 用 `1`–`4` 或左右键切页，`r` 刷新，`Tab` 聚焦链接后按回车或空格打开。`Esc` 退出编辑、关闭弹窗或面板。语言默认跟随系统，可在侧栏切换中、英、日文。Omarchy 保存地址和语言。
- 图标变暗时仍可点击。连接失败请检查服务、路径及认证信息。面板打开期间断线会保留当前页。点“连接”可取消旧请求并重试。点“断开”会暂停轮询，直至再次连接。
- 完整状态每 30 秒刷新，面板打开时每 2 秒刷新流量。REST 和二维码共用 curl，请求超时 15 秒，响应上限 1 MiB。地址和凭据通过标准输入传递。

## 更新与卸载

更新已安装的插件

```bash
omarchy plugin update yumenaka.comigo
```

卸载插件

```bash
omarchy plugin remove yumenaka.comigo
```

断开、关闭或卸载插件都不会停止 Comigo 或删除书库。插件不安装或管理服务进程，不更改防火墙或 systemd。Linux 登录自启默认关闭，可在网页的“服务控制”或 CLI 中管理。

详见 [Comigo 手册](https://comigo.xyz/manual/comigo-omarchy)。采用 [MIT 许可](LICENSE)，界面参考 [omarchy-mihomo-plugin](https://github.com/lijiawei0305-pixel/omarchy-mihomo-plugin)。参见[第三方许可](THIRD_PARTY_NOTICES.md)。
