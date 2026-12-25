<div align="center">

# comigo-omarchy

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JP.md)

</div>

![Comigo Omarchy plugin preview](https://www.yumenaka.net/wp-content/uploads/2026/09/screenshot-comigo-omarchy-plugin.png)

An Omarchy status bar plugin for the [Comigo](https://github.com/yumenaka/comigo) comic and image reader, with English, Chinese, and Japanese support.

## Install and connect

Plugin **1.4.1** was tested with Omarchy 4.6.2’s built-in bar, Qt 6.12.1 and curl 8.23.0. It requires curl 8.4 or later and a running Comigo v1.3.10 or later with `/api/info`. The server can run on another device. You do not need `comi` on the machine running the plugin. Third-party bars may lack the required service API.

```bash
omarchy plugin add https://github.com/yumenaka/comigo-omarchy --enable
```

1. Start Comigo separately. Download it from [GitHub](https://github.com/yumenaka/comigo) or [comigo.xyz](https://comigo.xyz/) (recommended for mainland China).
2. Click the Comigo icon in the bar. When disconnected, the panel opens Settings. Enter the final server URL, such as `http://127.0.0.1:1234/` or `https://reader.example/books/`, and click Connect. Include the full base path. The plugin does not follow redirects.
3. Sign in if prompted. If you cancel, reopen the panel or select Connect to try again. Submitting or closing the dialog clears the password. Tokens stay in memory per server URL. Sign out in Settings.

## Use the panel

| Page | What you can do |
| --- | --- |
| 1 Overview | Open or copy the reading link, or scan the QR code. With LAN sharing on, use the arrows to cycle between the original address and the server’s IPs, even with a single IP. The QR code follows the link and keeps the port and path. |
| 2 Status | Check the version, book count, online users, connections, transfer rates and totals. |
| 3 Service | Check the listen address and download links. LAN sharing appears only for `127.0.0.1` or `localhost` and is disabled in read-only mode. |
| 4 Settings | Edit the URL, connect or disconnect, inspect the configuration file details and open the web settings. |

- Use `1`–`4` or the left and right arrows to switch pages, `r` to refresh and `Tab` then Enter or Space to open a link. `Esc` leaves the editor or closes the dialog or panel. The sidebar offers English, Chinese and Japanese. The default follows the system language. Omarchy saves the URL and language.
- A dimmed icon is still clickable. If the connection fails, check the server, path and credentials. A dropped connection keeps your current page open. Connect cancels the previous request and retries. Disconnect pauses polling until you reconnect.
- Status refreshes every 30 seconds. Traffic refreshes every 2 seconds while the panel is open. REST and QR requests use curl with a 15-second timeout and a 1 MiB response limit. URLs and credentials go through standard input.

## Update and remove

Update an existing installation

```bash
omarchy plugin update yumenaka.comigo
```

Remove the plugin

```bash
omarchy plugin remove yumenaka.comigo
```

Disconnecting, closing or removing the plugin leaves Comigo and your libraries intact. The plugin does not install or manage server processes, systemd or firewall rules. Linux startup at login is off by default. Manage it under Server control in the web settings or via the CLI.

See the [Comigo manual](https://comigo.xyz/manual/comigo-omarchy). Licensed under [MIT](LICENSE). The interface draws on [omarchy-mihomo-plugin](https://github.com/lijiawei0305-pixel/omarchy-mihomo-plugin). See [third-party notices](THIRD_PARTY_NOTICES.md).
