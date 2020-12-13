Wikipedicoには [General](https://github.com/Shima-710/Wikipedico/wiki/Command#general), [Gamemaster](https://github.com/Shima-710/Wikipedico/wiki/Command#gamemaster), [Development](https://github.com/Shima-710/Wikipedico/wiki/Command#development), [Server](https://github.com/Shima-710/Wikipedico/wiki/Command#server) の4種類のコマンド群が存在します。それぞれは用途・権限で分類されています。

***



## General

全プレイヤーが利用可能です。
```
/ver
 > 現在のバージョンを表示します。

/z <message>
 > 全体に対しチャットを送ります。チーム戦時に使用します。

/rirogu
 > チーム選択チェスト・アスレTPヘッドを再度入手します。ロビー時に有効です。
```

## Gamemaster

OPを所持したユーザーのみ利用可能です。
```
/start
 > ゲームを開始します。

/end
 > ゲームを強制的に終了します。勝者のタイトルは表示されません。

/mode <team/daruma/yuki/ibuibu> [<on/off>]
 > モードを変更します。on,offが入力されていない場合は現在の設定を検知して自動で切り替えます。

/admin [<join/leave>] [<player>]
 > Adminに入ったり出たりします。playerを指定することで任意のプレイヤーを入れたり出したりできます。

/book
 > Admin用の本がもらえます。

/destroyable [<true/false>]
 > 破壊の可否を指定します。デフォルトはfalseで、基本的にtrueにすることはありません。

/join <team> [<player>]
 > チームへ入ります。基本はチェストで選びますが、いつまでたってもチーム入らん人を無理やり入れるのに役立ちます。ex)/join red ShimaShima_710

/spectator <player>
 > 指定のプレイヤーを観戦チームへ入れます。プレイヤー名の入力は必須です。

/anntirange <範囲> <速度>
 > 安地の現在の範囲、収縮速度を変更します。値は両方必須です。

/anntispeed <速度>
 > 安地収縮の速度のみを変更します。現在の範囲は変更されません。

/murabito
 > 村人のスポーンエッグがもらえます。

/emerald <個数>
 > 指定量のエメラルドがもらえます。デバッグ用です。

/lobby
 > ロビーにTPします。デバッグ用です。

/revival
 > 特定プレイヤーを復活させます。チーム戦時のみ使用してください。（復活は既に廃止された機能です。関数は残っていますが動作保証はしません。）

/joincount
 > 同時接続人数・累計接続人数を表示します。累計は正味そんなに正確じゃないです。LackPermsとかで顕現管理しながらの方がやりやすいです。
```

## Development
開発用のコマンドです。多分滅多に使いません。誤用防止に先頭に `/natto---` が付きます。
```
/natto---defloca
 > ロビー座標(locaLobbySpawn)・上空座標(locaSky)・リスポーン位置(locaDeathSpawn)・チェスト座標を定義します。これらは全てvariables.csvに保存され、同ファイルに依存します。

/natto---dev
 > 開発モードに移行します。

/natto---spawnchest
 > チェストをスポーンさせます。

/natto---teamgoodbye
 > データパック上の全てのチームを削除します。

/natto---leaveteam [<player>]
 > 指定プレイヤーをチームから離脱させます。

/natto---asureclear
 > 全員のアスレのクリア回数・履歴を全て削除します。

/natto---rakutinlp-member
 > LPで各権限グループのメンバーを表示します。レガシーです。
```

## Server
サーバーに関するコマンドです。クライアントからも利用可能ですがたぶんコンソール上の方がわかりやすいです。
```
/install
 > Wikipedicoをインストールします。

/update
 > Wikipedicoをアップデートします。

/loadvaris
 > variables.csvをロードします。バックアップを取った上でjar内に格納されたvariables.csvで上書きします。

/backup
 >  variables.csvのバックアップを手動で生成します。基本はインストール時、variables.csvのロード時に自動実行されます。
```