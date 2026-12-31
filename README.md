# mikutter-windows
[mikutter](https://mikutter.hachune.net/)をWindowsで使うためのプラグインです。Windows以外の環境では何もしません。

- ポップアップ通知を、Windowsの通知として表示します。
- 通知音を鳴らします。
- URLを、Windowsのデフォルトブラウザや、指定したプログラムで開きます。
- `V:\foo.png`のような、Windowsのファイルパスで指定された画像を表示します。
- 設定で選んだフォントに含まれない文字を、Windowsに付属する各言語のフォントで表示します。
- 明朝体や等幅などの書体が指定された文字を、日本語のフォントで表示します。

# インストール方法
```shell-session
git clone https://github.com/cobodo/mikutter-windows.git ~/.mikutter/plugin/windows
```

そのあと、mikutterのディレクトリで`bundle install`を実行してください。

# 動作環境
[cobodo/mikutter](https://github.com/cobodo/mikutter)の`playground`ブランチで動作を確認しています。
URLを開く機能とファイルパスの画像は、このブランチにある`url_opener`と`file_uri_to_path`フィルタを、
他のフォントで文字を補う機能は`fallback_font_families`フィルタを、
書体のフォントを選ぶ機能は`font_family_of_generic`フィルタを使います。

# 通知の登録
最初に通知を表示するときに、アプリ名とアイコンをレジストリ（`HKEY_CURRENT_USER`）に登録します。
設定の「Windows」にある「通知の登録を解除」で消せます。

# ライセンス
MITライセンスです。[LICENSE.txt](LICENSE.txt)を参照してください。
