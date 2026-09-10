### コントローラー作成
`rails g controller コントローラー名(小文字)` 

### モデル作成
`rails g model モデル名(小文字)`

### DB作成
`rails db:create`

### DB削除
`rails db:drop`

### マイグレーション実行
`rails db:migrate`

### シーダー実行
`rails db:seed`

### モデル関係のテーブル定義がファイルに記載される
`bundle exec annotate --models`

### コーディング規定に違反している件数・箇所を教えてくれる
`rubocop`

### 自動で治せるところを修正してくれる
`rubocop -A`

## Q&A

### Q. `docker compose up` で rails コンテナが `Could not find <gem名>-<バージョン> in locally installed gems` というエラーで起動しない
A. Gemfile.lock に追加された gem が、rails コンテナのイメージ（vendor/bundle）にまだインストールされていないことが原因です。以下のコマンドでコンテナ内に bundle install してから起動し直してください。

```
docker compose run --rm rails bundle install
docker compose up -d rails sidekiq
```