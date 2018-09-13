# OpenWrt sourcecode for #musashino-build
英語力なんてものはなかった

## Summery
独自ビルド用Jenkinsサーバで使用する、OpenWrtのカスタマイズ済みソースコードです。

- 非公式（unofficial）
- ほぼ openwrt/openwrt で最新のコード
  - たまにマージ遅れて多少古くなる
- 各種パッケージは feeds.conf.default でOK（特定リポジトリに依存する変更は無し）
- 基本的に、持ってる機種しか弄ってません
- ビルド鯖で使用しているコンフィグ（diffconfig）はこれ -> musashino-build/openwrt_build-profiles

## Update
更新履歴をOpenWrtのLuCIなどから出す方法はありません。リポジトリ内でgit logを見るか、私による変更は [Commits](https://github.com/musashino-build/openwrt/commits/master?author=musashino205)を参照

- 通常、更新はLuCIからsysupgradeファームを投げつければでOK
- 時々OpenWrt側でルータのデバイス名が変更されて "違う機種のファーム" とか言われることがあるので、その時はSSHのコンソールからsysupgrade -Fで強制更新しましょう

## Downloads
[武蔵野Jenkins](https://taiha.net/jenkins/) から、気が向いたときにビルドしているファームがダウンロードできます。

- 作業やトラブルでサイトが落ちていることもあります
- 手放した、あるいは処分した機種のビルドは、適当なところで止めていきます
- 持ってる機種のファームしかビルドしてません。@musashino205 宛にルータを投げつけたら、追加でやるかもしれません

## Support
元々、ルータのファームをサードパーティ製のモノに入れ替えること自体サポートも何も無い行為です。もしルータ等に導入したことによりネットワークにトラブルが生じたり、ルータ自体が故障（いわゆる文鎮化）してしまっても、私（@musashino205）やLEDE-Project、OpenWrtなど各関係者・組織は一切の責任を持ちません。

- サポート作業中の機種は対応が不完全である可能性が非常に高いものです。場合によってはFlash内のデータが消失し、復旧不能に陥る場合もあります。
- OpenWrt自体の不具合報告については、私よりOpenWrt (openwrt/openwrt)のForum、またはBug Tracker (bugs.openwrt.org) に投げたほうが確実です
- dtsからLEDが抜け落ちてるとか軽微な問題であれば、時たま対処できることもあるといえばあります
- LuCIの日本語訳に問題がある場合は、openwrt/luciに自身で修正PRを投げるか、もしくはmusashino205/luciのissueかTwitter ([@musashino_205](https://twitter.com/musashino_205))、またはMastodon ([musashino205@mstdn.maud.io](https://mstdn.maud.io/@musashino205)) に投げてもらえれば、修正してopenwrt/luciにPR投げます。

## Thanks
- OpenWrt / LEDE-Projectの開発者, 参加者各位
- ネット上でOpenWrt関連の様々な情報を公開されている方々

## Auther
**musashino205/武蔵野**

Blog: [鉄PCブログ](https://tetsupc.wordpress.com/)

Web: [大破.net](https://xn--psso63e.net/)

Twitter: [武蔵野](https://twitter.com/musashino_205)