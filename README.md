# BenriApp

[日本語](https://benriapp.com/) · [English](https://benriapp.com/en/) · [Remote Desktop](https://benriapp.com/rdp/en/)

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

[Windows helper 1.9.3 · LAN接続用の補助アプリ](https://benriapp.com/rdp/) · [Chrome Web Store 1.14.4](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg)

在 Chrome 的不同标签页中查看同一台远程 Windows 电脑的最多三个屏幕。一个 RDP 目标免费，添加更多目标需要订阅。

**One remote Windows desktop, up to three Chrome tabs.**

I built this because I wanted to use RDP in a browser without running my own gateway server. I can keep an editor on one remote display and documentation on another, then switch between them with Chrome’s tabs.

- Open up to three remote displays in separate tabs, even on a single screen.
- Manage RDP and SSH connections in one place.
- Use Tailscale (beta) without the Windows helper. For local network connections, use the Windows helper from the setup guide.

One RDP destination is free. Additional destinations require a subscription.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg) · [Setup guide](https://benriapp.com/rdp/en/) · [Use two remote screens on one laptop](https://benriapp-guides.blogspot.com/2026/12/one-laptop-two-remote-screens-how-to.html)

---

## 1台のモニターでも、リモートの作業画面を最大3つのタブに

「自分で中継サーバーを立てずに、ブラウザからRDPを使いたい」と思って作りました。接続先のWindowsで、画面1にエディタ、画面2に資料、画面3に動作確認用のブラウザを開き、手元のChromeでタブを切り替えて作業できます。

- RDPとSSHの接続先をまとめて管理できます。
- Tailscale（β）経由ならWindows用の補助アプリは不要です。LAN接続用の補助アプリは公式サイトで配布しています。
- RDPの接続先は1台まで無料です。2台目からはサブスクリプションが必要です。

[Chrome ウェブストアから追加](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg) · [接続手順と料金](https://benriapp.com/rdp/)
