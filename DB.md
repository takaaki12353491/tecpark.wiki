# RDB

## MySQL
* [MYSQLのパーティショニングについて](https://zenn.dev/southan/articles/abeefbc78f6f61)
* [B-treeインデックス入門](https://qiita.com/kiyodori/items/f66a545a47dc59dd8839)
* [なぜBTreeがIndexに使われているのか](https://blog.h13i32maru.jp/entry/2012/07/01/000000)

## PostgreSQL
* RLSがある

## 参考
* [MySQLでプライマリキーをUUIDにする前に知っておいて欲しいこと](https://techblog.raccoon.ne.jp/archives/1627262796.html)
* [Postgres と MySQL における id, created_at, updated_at に関するベストプラクティス](https://zenn.dev/mpyw/articles/rdb-ids-and-timestamps-best-practices)
* [PostgreSQL と MySQL の決定的な違い](https://www.integrate.io/jp/blog/postgresql-vs-mysql-which-one-is-better-for-your-use-case-ja/)

# マイグレーション
## 選定
* Atlasを使う
* 宣言的とバージョン管理型の両方に対応。両者を組み合わせてVersioned Migration Authoringを実現できる。
  * 宣言的モードを使用して、現在のデータベーススキーマとターゲットスキーマを比較し、安全にマイグレーションを自動生成する。
* Gormと連携できる。
* [Atlas Cloud](https://atlasgo.io/cloud/getting-started)が便利
  * ER図やスキーマを確認できる
* 他サービスや統合しやすい。
  * [Gorm](https://atlasgo.io/guides/orms/gorm)
  * [GitHub Actions](https://atlasgo.io/integrations/github-actions)

## Tips
### Atlas Cloudにプロジェクトを作る  
Atlasの設定ファイルがあるディレクトリで実行  
`atlas migrate push <project> --dev-url "docker://mysql/8/dev"`

### GitHub Actionsとの連携
[bot](https://tecpark.atlasgo.cloud/settings/bots)を作成してtokenを発行し、GitHubのsecretsに登録する

## 参考
[Go製モダンマイグレーションツールのAtlasを使用してみた](https://zenn.dev/jy8752/articles/f9fda2379b57f5)