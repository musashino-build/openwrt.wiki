# Devices (Router)
このリポジトリ内で弄ってるルータなど。

## Buffalo WHR-G300N (master)

- 仕様
  - SoC: Ralink RT3052F
  - RAM: 4MB
  - Flash: 32MB
  - WAN/LAN: WAN (100 Mbps) x1 / LAN (100 Mbps) x4

- 変更点
  - ~~dtsでmtdパーティションが定義されておらず、起動中にKernelPanicを起こす問題を修正。~~
    - 2017/08 末辺りにLEDE公式で修正された
  - OpenWrt/LEDE-Project公式で、コードは存在するのにビルドされなくなっていたTFTPファームをビルドするよう修正
    - PRを投げてマージ済み

- 備考等
  - SoCのスペック的にパワーは無し
  - Flashが4MBポッキリなので、USB関連無いとはいえぶっちゃけキツイ
  - シリアル立ててコンソール読んで、U-Bootのコマンドラインから`$run ut_fw`を実行。そうすると192.168.1.2にfirmware.binをTFTPで取りに行くので、sysupgradeファームを取らせればOK
  - TFTPファームでの投入は、G301Nと同様デフォルトで起動時に4秒間のみTFTPのPUTを受け付けるため、そこに投げつければOK
      - G301Nのようなブートローダの設定は不要

## Buffalo WZR-900DHP (master)

- 仕様
  - SoC: Broadcom BCM47081A0
  - RAM: 256MB
  - Flash: 128MB
  - WAN/LAN: WAN (1000 Mbps) x1 / LAN (1000 Mbps) x4
  - USB: USB 3.0 Type-A x1

- 変更点
  - torvalds/linux のdtsにて、LEDが定義されておらずLuCIから設定できない問題を修正。  
    - openwrt/openwrtへPRを出したうえで、そこでの指示に基づきmainlineへのパッチを提出。そのパッチが bcm53xx の patches-4.9 及び patches-4.14 へ取り込み済み。

- 備考等
  - SoCが1C1Tながら、全体的にパワーがある
  - WZR-900DHP2とハード的には同一の模様
  - 中古価格が安価

## Nexx WT1520 (musashino)

- 仕様
  - SoC: Ralink RT5350
  - RAM: 32MB
  - Flash: 4MB
  - WAN/LAN: WAN (100 Mbps) x1 / LAN (100 Mbps) x1
  - USB: USB 2.0 Type-A x1

- 変更点
  - dtsにreset buttonが定義されておらず、ネットワークの設定を誤るとシリアル無しでは復旧できない問題を修正。
    - LEDE-ProjectにPRを投げてマージ済み
  - LuCIのSwitch設定に表示されていた、実際には存在しないポートを削除。

- 備考等
  - リセットボタン関連の情報は [もくのすけのスペース](https://mokunosuke.wordpress.com/2014/10/20/windows%e4%bd%bf%e3%81%84%e3%81%aeopenwrt%ef%bc%88%e3%83%93%e3%83%ab%e3%83%89%e7%b7%a8%ef%bc%89/) より（多謝）
  - Flashが4MBなうえ、USB周りのパッケージも必要なのでWHR-G300N以上につらい
  - メーカーファームのWebUIからfactoryイメージを投入、もしくはシリアルを読んでU-Bootからsysupgradeファームを投げつけるか、オリジナルファームで立ち上がっているtelnetを利用する（[参考](http://nullpoarchives.orz.hm/dn-84749_openwrt.html)）

## Nexx WT3020 (musashino)

- 仕様
  - SoC: MediaTek MT7620N
  - RAM: 64MB
  - Flash: 8MB
  - WAN/LAN: WAN (100 Mbps) x1 / LAN (100 Mbps) x1
  - USB: USB 2.0 Type-A x1

- 変更点
  - LuCIのSwitch設定で表示されていた、実際には存在しないポートを削除。

- 備考等
  - Flashが8MBのため、WT1520よりも一気に楽になる
  - WT1520と同様に投入

## Planex VR500 (musashino)

- 仕様
  - SoC: MediaTek MT7621A
  - RAM: 256MB
  - Flash: 64MB
  - WAN/LAN: WAN (1000 Mbps) x1 / LAN (1000 Mbps) x4
  - USB: USB 2.0 Type-A x1, USB 3.0 Type-A x1

- 変更点
  - 搭載するFlashの扱いに関する、srchack氏のパッチを導入。無しでは再起動に失敗する。

- 備考等
  - srchack氏のブログに紹介されている通り、純正ファームのWebUIからinitramfsファーム投入後、そこからsysupgradeファームで上書き
  - ハード的にはVR500-A1が同一っぽい？

## IO-DATA WN-G300DGR (musashino)

- 仕様
  - SoC: Ralink RT3052F
  - RAM: 32MB
  - Flash: 4MB
  - Switch: Realtek RTL8366RB
  - WAN/LAN: WAN (1000 Mbps) x1 / LAN (1000 Mbps) x3
  - USB: USB 2.0 Type-A x1

- 変更点
  - 2chのOpenWrtスレで話題が出ており、気になったため試しに機種サポートを追加

- 備考等
  - SoC は RT3052 だがスイッチチップ (RTL8366RB) を別途搭載し、全ポート 1Gbps 対応を実現
  - 実機で動作確認済み
  - 大半のコードは構成が似通っている Sitecom WL-351 からの流用
  - WN-G300DGRのパーティション構成がどうしても把握することができなかったため、実機で挙動を確認した結果から推測
    - 現状のコードでは（判明している中で）メーカーファームでのパーティションを1つ潰してしまっているが、このパーティションを切り分けるとOpenWrt用の領域が不足する（妥協）
  - USBポート使用可（taiha.net/jenkins でのビルドは最低限のパッケージのみ）
  - 実機へのファーム投入については [ここ](http://royalwin.blog.so-net.ne.jp/2013-02-20) を参考
  - openwrt/openwrt へPRを出す予定は無し

## BUFFALO WXR-2533DHP (devadd/wxr-2533dhp)

- 仕様
  - SoC: Qualcomm IPQ8064
  - RAM: 512MB
  - Flash:
    - SPI Flash: 4MB
    - NAND Flash: 256MB
  - WAN/LAN: WAN (1000 Mbps) x1 / LAN (1000 Mbps) x4
  - USB: USB 3.0 Type-A x2

- 変更点
  - サポート追加

- 備考等
  - 縁あって某氏から頂くことができ、少しずつコミットを重ねて現在おおよそ動作する状態
  - U-Bootがチェックを行うrootfsのボリューム名が ```ubi_rootfs``` で固定されているが、OpenWrtではUBIのRootfsボリューム名として ```rootfs``` しか使用できない
    - U-Boot通過用に ```ubi_rootfs``` ボリュームを追加して強引に解決
  - 2018/03/10現在、コードレビュー募集中
    - musashino - devadd/wxr-2533dhp のcompareで変更範囲が確認可
  - おおよそまとめることができれば、openwrt/openwrtへのPRも予定
