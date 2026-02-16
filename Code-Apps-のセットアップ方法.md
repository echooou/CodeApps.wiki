# 準備
### Code Apps を環境で有効化する
1. Power Platform Admin Center で、環境を選択し、設定 > 製品 > 機能 から、"Power Apps コード アプリ" の "コード アプリを有効にする" をオンにする
<img width="857" height="263" alt="image" src="https://github.com/user-attachments/assets/3c91bbac-418a-498d-be32-3e3ce7e49b59" />

2.  "保存" をクリックする

### Visual Studio Code での設定
1. Visual Studio Code を開き、表示 > 拡張機能 で拡張機能の検索バーを開く
<img width="640" height="335" alt="image" src="https://github.com/user-attachments/assets/6ca0ccfc-eb5e-4e93-a872-3dcd8f13dd07" />

2. Power Platform Tools を探し、インストールする
<img width="1178" height="390" alt="image" src="https://github.com/user-attachments/assets/b296616d-96e6-4e23-851c-78ed465a84ed" />

### Code App のサンプルを使用する
Microsoft が提供している、[FluentSample](https://github.com/microsoft/PowerAppsCodeApps/tree/main/samples/FluentSample) を使用してテストする
1. 空のフォルダを作成する (PowerAppsCodeApps など)

2. Visual Studio Code で、ターミナル > 新しいターミナル からターミナルを開く

3. 作成したフォルダのディレクトリに移動する

4. GitHub の [PowerAppsCodeApps](https://github.com/microsoft/PowerAppsCodeApps/tree/main) リポジトリをクローンする
> git clone https://github.com/microsoft/PowerAppsCodeApps.git

5. .\PowerAppsCodeApps\samples\FluentSample ディレクトリに移動する
> cd .\PowerAppsCodeApps\samples\FluentSample

6. 以下のコマンドを入力する。node js がインストールされていない旨のエラーが出た場合は、公式サイトからダウンロード、インストールを行う
> npm install

7. 以下のコマンドを走らせ、プロジェクトをビルドする
> npm run build

# ローカルでのデプロイ
1. 以下のコマンドを走らせ、認証プロファイルを作成する
> pac auth create
* 左のアイコンで Power Platform を選択し、"認証プロファイル" の + ボタンをクリックしてログインし、追加することも可能。
<img width="425" height="297" alt="image" src="https://github.com/user-attachments/assets/1f050510-bebc-4928-b512-a3654f921e9c" />

2. "環境及びソリューション" に、環境一覧が出ていることを確認する

3. 以下のコマンドを走らせ、どの環境にデプロイしたいのか選択する
> pac env select -env [環境URL]

4. 以下のコマンドを走らせる
> pac code init --displayname [アプリ名]

5. ローカルでアプリを開くため、以下のコマンドを走らせる
> npm run dev

6. LocalHost のリンクが表示されるため、ctrl + クリックしてアクセスする
<img width="432" height="183" alt="image" src="https://github.com/user-attachments/assets/e6985d5b-438d-4b31-8b23-bd0c7b841a2d" />

7. ctrl + c でコマンド実行を中断する

# Power Apps へのデプロイ
1. 以下のコマンドを走らせ、設定した環境にアプリが追加されることを確認する
> pac code push

# メモ
カスタムアプリ例
https://github.com/[echooou/taskmgmtapp_vol2](https://github.com/echooou/taskmgmtapp_vol2)
以下開発標準を用いて GitHub copilot を使用するとより簡単
https://github.com/geekfujiwara/CodeAppsDevelopmentStandard