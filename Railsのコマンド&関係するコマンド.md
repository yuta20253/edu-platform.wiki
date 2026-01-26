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