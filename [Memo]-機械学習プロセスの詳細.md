# Machine Learning Lifecycle
## Prototyping Loop
- クライアント端末の準備、IDE/Editor のインストール
- (Optional) cuda のインストール <-- OS レベルで必要なもの
- Python ライブラリのインストール
- pre-commit のインストール
- 実験用 Notebook でのモデル探索

## Training Loop
- 新しいブランチの作成
- コードのプッシュ
- ビルドとテストの自動実行
   - コード品質の確認
      - Linter, Formatter (pre-commit) 
   - Smoke Test
      - PyTest
   - コンテナーのスキャン
   - 依存関係のスキャン
- (必要に応じて) コードを修正する
- レビューと承認
- マージ

## Operationalizing Loop
- モデルのパッケージ化
- テスト
   - コンテナーのスキャン
   - 依存関係のスキャン
　　- パフォーマンステスト
- デプロイ
   - Blue-Green Deployment
- 監視
- 再学習・再実験