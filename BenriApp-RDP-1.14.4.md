# BenriApp RDP Extension 1.14.4

2026年12月29日　BenriApp 公開版の機能記録  
Feature record for the public release, 29 December 2026

[Chrome ウェブストア / Chrome Web Store](https://chromewebstore.google.com/detail/benriapp-rdp-extension/jmogbgcjdblmogmaffdkknjfdiokekfg)　[使い方](https://benriapp.com/rdp/)　[Setup guide](https://benriapp.com/rdp/en/)

## 保存した接続先から、ChromeでRDPとSSHを開く

WindowsのデスクトップやSSHターミナルをChromeのタブで操作できます。接続先はグループとタグで整理し、名前で検索できます。

- **RDP接続中の画面変更**　対応する接続先では、接続を切らずに解像度や仮想画面の数を変更できます。最大3画面を別々のタブで開けます。接続先が変更を受け付けない場合は、希望の構成を指定してから接続してください。
- **SSHとファイル転送**　ターミナルは最大4分割。接続先でSFTPが利用できれば、ファイルも送受信できます。
- **接続方法**　Tailscale（β）に参加済みの接続先へは、手元のChromeと拡張機能から接続できます。LAN内での直接接続には手元のWindows用補助アプリを使います。管理者が用意した中継にも対応します。

## Open saved RDP and SSH connections in Chrome

Open a Windows desktop or an SSH terminal in a Chrome tab. Organize saved connections with groups and tags, then search by name.

- **Adjust a live RDP session.** On supported hosts, you can change resolution or the number of virtual displays without reconnecting. Open up to three displays in separate tabs. If the host does not accept live changes, choose the layout before connecting.
- **Work in SSH and transfer files.** Split the terminal into up to four panes and transfer files over SFTP when the server supports it.
- **Choose a connection method.** For authorized hosts already on your Tailscale network, you can connect from Chrome using the extension's Tailscale integration (beta). A direct LAN connection uses a local Windows helper. An administrator-provided relay is also supported.

## 配布記録 / Package record

- Chrome extension ID — `jmogbgcjdblmogmaffdkknjfdiokekfg`
- Version — 1.14.4
- SHA-256 of the ZIP submitted to the Chrome Web Store — `cd455f20bd4204487789275726d8aa087b24312708ea4cfebdfbd35fa3fbbc2b`

このハッシュはBenriAppがストア審査に提出したZIPに対応します。Chromeが配信する署名済みパッケージのハッシュとは異なります。

This checksum identifies the ZIP submitted by BenriApp. Chrome distributes a separately signed package.
