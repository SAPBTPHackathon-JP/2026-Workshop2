# Book Order Capability

SAP Joule 上で動作する書籍注文情報照会 Capability のサンプルプロジェクトです。  
自然言語で条件を指定すると OData v4 クエリーに変換し、書籍注文サービス (BookOrderService) から情報を取得して返答します。

## 概要

| 項目 | 内容 |
|------|------|
| Capability 名 | `bookorder_capability` |
| Namespace | `joule.ext` |
| バージョン | 1.0.0 |
| 対象サービス | BookOrderService (`bookorder_destination`) |

### 主な機能

1. **注文一覧照会** — 自然言語の条件 (顧客名、金額、日付など) を OData v4 の `$filter` に変換して注文一覧を取得します。
2. **書籍詳細照会** — 注文一覧から Book ID を選択すると書籍タイトル・ジャンルを表示します。
3. **著者詳細照会** — 書籍カードから Author ID を選択すると著者情報を表示します。

## プロジェクト構成

```
bookorder_capability/
├── agents/
│   ├── bookorder_querycreation_agent.yaml   # OData クエリー生成エージェント (GPT-4o)
│   └── bookorder_querycreation.schema.json  # エージェント出力スキーマ
├── functions/
│   └── answer_bookorder.yaml               # 注文・書籍・著者情報を返すファンクション
├── scenarios/
│   └── bookorder.yaml                      # シナリオ定義 (スロット: bookid, authorid)
├── i18n/
│   ├── messages.properties
│   └── messages_ja.properties
└── capability.sapdas.yaml                  # Capability メタデータ・システムエイリアス定義
bookorder.da.sapdas.yaml                    # デプロイ設定ファイル
```

## セットアップ

### 前提条件

- Node.js 18 以上
- SAP Joule インスタンスへのアクセス権
- `bookorder_destination` の設定済み SAP BTP Destination

### Joule CLI のインストール

```bash
npm install @sap/joule-cli -g
```

### ログイン

```bash
joule login
```

## デプロイ

```bash
joule deploy ./bookorder.da.sapdas.yaml
```

## テスト

```bash
joule test bookorder_info
```

## 使用例

Joule チャット上で以下のような自然言語で問い合わせができます。

| 入力例 | 動作 |
|--------|------|
| `顧客が田中のOrderを見せて` | `$filter=contains(customer,'田中')` で注文を検索 |
| `合計金額が2000円以上の注文を表示して` | `$filter=totalPrice ge 2000` で注文を検索 |
| `2026/3/14以降に登録された注文を表示して` | `$filter=createdAt gt 2026-03-14T00:00:00Z` で注文を検索 |
| `本の注文一覧を表示して` | 全注文を取得 |
