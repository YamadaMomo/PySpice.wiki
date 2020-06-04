pythonモジュールの実行の際は-mオプションを使う。以下、例。
-m pip freeze

pipのアクセス拒否には--userをつけると解決する。
エラー内容↓
pip install pyswams

Could not install packages due to an EnvironmentError: [WinError 5] アクセスが拒否されました。: 'C:\\Users\\XXX\\AppData\\Local\\Temp\\pip-uninstall-ywopbx45\\users\\XXX\\appdata\\local\\conda\\conda\\envs\\chemsyo\\lib\\site-packages\\scipy\\integrate\\lsoda.cp36-win_amd64.pyd'
Consider using the `--user` option or check the permissions.

pip install pyswarms **--user**
これでいける。

**pipインストールで詰まるときは--ignore-installed**をつければよい。


***

**Pythonでのクラスの呼び出し**
class オブジェクト名(使いたいクラスの名前):
    呼び出したい関数名(引数1,引数2,...)
    リポジトリの名前.リポジトリの名前....ファイル名.他のクラスで定義された関数名など

    