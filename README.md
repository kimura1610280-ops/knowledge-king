# KNOWLEDGE KING TRAINING v0.1
2026-12-11 / 非公式・個人学習用のiPhone向けPWA

## Macで確認
1. ZIPを解凍する。
2. ターミナルで `cd ` と入力し、解凍した knowledge-king フォルダをドラッグしてEnter。
3. `python3 -m http.server 8000` を実行する（Python 3が必要）。
4. Macのブラウザで http://localhost:8000/ を開く。

## GitHub Pagesで公開（無料の公開リポジトリを使う場合）
1. GitHubにログインし、Publicの新規リポジトリ `knowledge-king` を作成。
2. Add file → Upload files で、このフォルダ内のファイルをすべてアップロード（index.htmlがリポジトリ直下になるようにする）。Commit changesを押す。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch、Branch: main、Folder: /(root) → Save。
4. 公開URLが表示されたらiPhoneのSafariで開く。共有メニューから「ホーム画面に追加」を選択（Webアプリとして開く選択肢が表示される場合はオン）。
5. ホーム画面のアイコンからアプリを開き、最初はオンラインで読み込みを済ませる。

GitHubにアップロードするのはアプリのファイルのみ。問題データ、個人情報、バックアップはアップロードしないこと。MacとiPhoneの問題・進捗は同期しないため、実際の学習はiPhone側で始める。

## 問題の取り込み
「取込・設定」→生成プロンプトをコピー→ChatGPTで巻数・問題数を指定→JSONをコピー→アプリに貼り付け→内容を確認→登録。JSON/CSVファイルも選択可。CSVの複数値は | 区切り。必須項目は question,answer。難易度1〜5。問題文が同一（空白などを正規化）の問題は重複としてスキップ。AIによる原作情報は正誤を確認し、問題管理から原作確認済みに変更する。

原作問題は未同梱。sample.jsonは機能確認用の架空の問題のみ。取り込んだら削除してよい。

## データ・仕様
- IndexedDBに問題・履歴を保存。ログイン・外部DB・APIキー不要。
- 一問一答（自己採点）、記述・選択式、制限時間付き演習、復習、編集、バックアップ・復元。
- 正解10 XP、不正解2 XP、100 XPごとにレベルアップ。3連続正解で習得済み。復習間隔は1/3/7/14/30日。不正解は翌日。
- 巻別習熟度は登録済み問題に対する割合で、全原作知識の網羅率ではない。
- iPhoneのストレージは消える場合がある。定期的にバックアップをiCloud Driveなどへ保存。
- オフラインは初回の正常なキャッシュ完了後に利用可能な設計。
- 初版。JS構文、JSON/CSV解析、入力検証、重複キーをテスト済み。実機Safari、GitHub公開、オフライン、保存と画面操作の統合テストは未確認（開発環境のブラウザがローカルHTTPへのアクセスを拒否）。
