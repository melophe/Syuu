# Syun-Eng - 瞬間英作文トレーニング

技術英語を「反射で口/指から出せる」ようになるための学習アプリ。

## 機能

- **シチュエーション選択**: 障害対応、デプロイ、設計レビュー、依頼・お願い、進捗報告、雑談など
- **文の長さ選択**: S(~6語) / M(7-12語) / L(13-20語) / XL(21語~)
- **SRS（間隔反復）**: SM-2アルゴリズムによる効率的な復習
- **採点**: 正規化比較 + 許容表現マッチング

## 技術スタック

### Backend
- Go (Gin)
- DynamoDB
- JWT認証

### Frontend
- Next.js (App Router)
- TypeScript
- Tailwind CSS + shadcn/ui

### Infrastructure
- AWS Lambda + API Gateway
- DynamoDB
- Vercel (Frontend)

## 開発環境セットアップ

### 前提条件
- Go 1.21+
- Node.js 20+
- AWS CLI (DynamoDB Localの代替も可)

### Backend

```bash
cd backend

# 依存関係インストール
go mod download

# 環境変数設定
export DYNAMODB_ENDPOINT=http://localhost:8000  # DynamoDB Local
export JWT_SECRET=your-secret

# サーバー起動
go run cmd/api/main.go
```

### Frontend

```bash
cd frontend

# 依存関係インストール
npm install

# 環境変数設定
cp .env.local.example .env.local
# .env.local を編集

# 開発サーバー起動
npm run dev
```

### DynamoDB Local

```bash
# Docker使用
docker run -p 8000:8000 amazon/dynamodb-local
```

### Terraform (DynamoDBテーブル作成)

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

## シード問題

```bash
cd backend

# 環境変数設定
export DYNAMODB_ITEMS_TABLE=syun-eng-dev-items
export AWS_REGION=ap-northeast-1

# シード実行
go run cmd/seed/main.go
```

## API エンドポイント

### 認証
- `POST /auth/google/callback` - Google OAuth
- `POST /auth/refresh` - トークンリフレッシュ

### 学習
- `POST /api/practice/start` - セッション開始
- `GET /api/practice/:session_id/next` - 次の問題取得
- `POST /api/practice/:session_id/answer` - 回答送信

### 統計
- `GET /api/stats/summary` - 統計サマリー
- `GET /api/stats/weakness` - 弱点分析

## プロジェクト構造

```
syun-eng/
├── backend/
│   ├── cmd/
│   │   ├── api/main.go         # APIサーバー
│   │   └── seed/main.go        # シードデータ投入
│   ├── internal/
│   │   ├── config/             # 設定
│   │   ├── handler/            # HTTPハンドラー
│   │   ├── middleware/         # ミドルウェア
│   │   ├── model/              # ドメインモデル
│   │   ├── repository/         # DynamoDBアクセス
│   │   └── service/            # ビジネスロジック
│   └── pkg/
│       ├── scorer/             # 採点ロジック
│       └── srs/                # SRSアルゴリズム
├── frontend/
│   ├── src/
│   │   ├── app/                # Next.js App Router
│   │   ├── components/         # Reactコンポーネント
│   │   ├── lib/                # ユーティリティ
│   │   └── types/              # TypeScript型定義
│   └── ...
└── terraform/
    └── dynamodb.tf             # DynamoDBテーブル定義
```

## ライセンス

MIT
"# Syuu" 
