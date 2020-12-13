##  How to install Wikipedico

1. [Wikipedico](https://github.com/Shima-710/Wikipedico/releases), [Skript](https://github.com/SkriptLang/Skript/releases), [skQuary](https://github.com/SkQuery/SkQuery/releases)を導入
2. コンソール,またはクライアントで `/install` を実行
3. クライアントで `/natto—defineloca` を実行（各種ロケーション変数を設定）
4. .skファイル内の **#TODO** を確認,変更（主にマップ依存座標）
5. `/reload`


### 注意
インストール作業はvariables.csvの変更を伴います。現在のvariables.csvのバックアップを生成後、jarファイル内に格納されたvariables.csvでSkriptディレクトリの同ファイルを上書きします。
また、config.ymlが既に存在する場合、インストール時のみ最新のものへ上書きされます。