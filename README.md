# BenriApp

[日本語](https://benriapp.com/) · [English](https://benriapp.com/en/) · [ChromeでRDPとSSH](https://benriapp.com/rdp/) · [RDP and SSH in Chrome](https://benriapp.com/rdp/en/)

## Windows utilities · Windows 用ツール · Windows 实用工具

| Download / 配布 | What it does | 用途 |
| --- | --- | --- |
| [File Search 0.13.3](https://github.com/benriappcom-spec/file-search) | Find a document by a spreadsheet cell or a phrase, even if you forgot the filename. | Excel のセルや Word の本文で検索 / 按单元格或文档内容查找文件 |
| [Network Tools 2.1.3](https://github.com/benriappcom-spec/network-tools) | Inventory devices on a network you manage and export the results as CSV. | 管理下の機器を一覧化 / 导出获授权局域网内的设备清单 |
| [Network Watch 1.1.3](https://github.com/benriappcom-spec/network-watch) | See which Windows app is connecting to a destination and check public threat lists. | アプリ別に通信先を確認 / 查看各应用连接的目标地址 |

Network Tools and Network Watch are open source under the MIT license. File Search is free to use and distributed as a binary. The Windows executables are unsigned.

## 仕事に使えるアプリ · Workflow tools · 工作工具

| アプリ | 最初に試せること | Try it |
| --- | --- | --- |
| [Shift Studio 0.11.2](https://benriapp.com/shift/) | [見本の職場](https://benriapp.com/shift/demo/)で希望休を変え、人数が足りない時間帯を確認。1社10名まで無料。 | Plan shifts and export to Excel. Free for one company with up to ten people. |
| [Super Nesting Free 0.9.2](https://benriapp.com/nesting/) | L字形の見本を回転させて板取りを比較。無料版は合計100個まで。 | Compare DXF sheet layouts with different rotation and clearance settings. |
| [Runbook 0.6.2](https://benriapp.com/runbook/) | 点検の見本を複製して作業記録を残す。コマンドの自動実行はありません。 | Try a maintenance checklist using the local HTML file. |
| [Forecast Studio 0.1.3](https://benriapp.com/forecast/) | 架空のお弁当販売データで需要予測の方式を比較。 | Compare forecasting methods with example sales data. |
| [Forecast Player 0.1.3](https://benriapp.com/forecast/) | Studioで作成した設定を使い、実績を追加して見通しを更新。 | Update a forecast with a file prepared in Studio. |

The workflow tools above have Japanese interfaces. Runbook, Forecast Studio and Forecast Player are trial builds.

## BenriApp RDP Extension

**Use RDP and SSH in a Chrome tab. With Tailscale (beta), all you need on your end is Chrome and this extension.**

Open a Windows desktop over RDP or a terminal over SSH. The extension handles the Tailscale connection inside Chrome, so you don't need a local helper app or a dedicated gateway server of your own.

- **Tailscale (beta)** — The remote computer must already be on your Tailscale network. You'll need permission to access it and RDP or SSH enabled on that computer.
- **Direct LAN connection** — Install the [Windows helper 1.9.3](https://benriapp.com/rdp/en/) on the computer running Chrome.

Set up RDP as usual with your Windows username and the remote PC’s address (its Tailscale IPv4 address for Tailscale connections). Even if you only connect over a LAN, you can save multiple RDP and SSH profiles, organize them with groups and tags, and search for the one you need.

The free plan covers one RDP destination, regardless of how many profiles you save. Additional RDP destinations require a subscription. SSH connections don't count toward the RDP limit.

[Chrome Web Store 1.14.4](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg) · [Setup guide and pricing](https://benriapp.com/rdp/en/) · [How to use RDP and SSH in Chrome with Tailscale](https://benriapp-guides.blogspot.com/2026/12/one-laptop-two-remote-screens-how-to.html)

**在 Chrome 标签页里用 RDP 远程操作 Windows，或通过 SSH 打开终端。** 通过 Tailscale（测试版）连接时，本地只需 Chrome 和这个扩展，无需安装辅助程序，也不用自己搭建专用中转服务器。远程设备须加入同一 Tailscale 网络，启用 RDP 或 SSH，并允许你访问。通过局域网直连时，本地 Windows 电脑需要安装辅助程序。

设置 RDP 时，像平常一样填写 Windows 用户名和远程电脑的地址（使用 Tailscale 时填对方的 Tailscale IPv4 地址）。即使只在局域网内使用，也可以保存多个 RDP 和 SSH 连接配置，按组和标签整理，搜索后直接选择。

无论保存多少个配置，首个 RDP 连接目标免费，增加目标需要订阅，SSH 不占用 RDP 名额。

---

## ChromeのタブでRDPとSSHを使う

**Tailscale（β）経由なら、手元で必要なのはChromeとこの拡張機能だけです。**

Chromeのタブに、RDPなら接続先のWindowsデスクトップ、SSHならターミナルが開きます。拡張機能からTailscaleにサインインできるので、手元に補助アプリを入れたり、自分で専用の中継サーバーを立てたりする必要はありません。

- **Tailscale（β）経由**　接続先のPCをあらかじめ同じTailscaleネットワークに参加させ、RDPまたはSSHを有効にします。自分に接続が許可されているPCで使ってください。
- **LANで直接接続**　手元のWindows PCに[補助アプリ 1.9.3](https://benriapp.com/rdp/)を入れて使います。

RDPの設定では、普段と同じように接続先のアドレス（Tailscale経由ならそのPCのTailscale IPv4アドレス）とWindowsのユーザー名を指定します。LAN内だけで使う場合も、複数のRDP・SSHの接続先を保存してグループやタグで整理できるので、使いたいPCやサーバーを検索してすぐに選べます。

保存件数にかかわらず、無料で使えるRDPの接続先は1台です。追加にはサブスクリプションが必要です。SSHはRDPの利用枠を消費しません。

[Chrome ウェブストアから追加](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg) · [接続手順と料金](https://benriapp.com/rdp/) · [noteで読む｜ChromeでRDPとSSHを使う](https://note.com/benriapp_com/n/n5666f229a78b)
