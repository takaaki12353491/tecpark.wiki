# DBマイグレーションについて
[Atlas](https://github.com/ariga/atlas)を使う

## 前提
* 個人プロジェクトである
* 0から開発を行う

## Atlasの選定理由
* 宣言的とバージョン管理型の両方に対応。両者を組み合わせてVersioned Migration Authoringを実現できる。
  * 宣言的モードを使用して、現在のデータベーススキーマとターゲットスキーマを比較し、安全にマイグレーションを自動生成する。
  * 宣言的は移行が簡単だが安全性に難がある
  * バージョン管理型は安全だが煩わしい
　　
* 多くのデータベースに対応
  * PostgreSQL、MySQL、MariaDB、SQLite等に対応

* 直感的なコマンドラインインターフェース

* オープンソースと活発なコミュニティサポート

## Atlasの使い方
### cloudにプロジェクトを作る  
Atlasの設定ファイルがあるディレクトリで実行

`atlas migrate push <project> --dev-url "docker://mysql/8/dev"`
  

## 参考
[Go製モダンマイグレーションツールのAtlasを使用してみた](https://zenn.dev/jy8752/articles/f9fda2379b57f5)
