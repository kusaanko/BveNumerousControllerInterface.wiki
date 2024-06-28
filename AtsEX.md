このページではAtsEXとの連携機能について説明しています。

AtsEXとの連携機能はAtsEXへプラグインをインストールすることで使えるようになります。

> [!WARNING]
> AtsEXとの連携機能はまだまだ不安定であり、手動でのインストールが必要です。手動でのアップデートが必要になることもあります。詳しくは下の項目をご覧ください。

# ダウンロード
[Releases](https://github.com/kusaanko/BveNumerousControllerInterface/releases)からダウンロード

`NumerousControllerInterfaceAtsEXPlugin.zip`がプラグインの本体です。

# インストール
まだこの機能は不安定のためインストーラーから自動でインストールできません。

`NumerousControllerInterfaceAtsEXPlugin.zip`をダウンロードし、中にある`NumerousControllerInterfaceAtsEXPlugin.dll`のプロパティを開き、セキュリティを許可して下さい。

![許可](https://github.com/kusaanko/BveNumerousControllerInterface/blob/main/pic/1.jpg?raw=true)  

そして、このファイルを`C:\User\Public\Documents\AtsEX\1.0\Extensions`もしくは`Input Devices\AtsEX\1.0\Extensions`に入れてください。

NumerousControllerInterfaceの設定画面のタブから`AtsEX`より、正常に読み込めたかどうかが確認できます。また、正常に読み込めていた場合にはコントローラー設定のAtsEXが選択可能になっています。