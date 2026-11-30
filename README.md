<img width="1161" height="834" alt="ROS" src="https://github.com/user-attachments/assets/1bb16896-0d72-4600-9cd9-f87a48213b8f" />
# 🍜 ラーメン店向けリアルタイム注文・店舗運営管理システム

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat&logo=postgresql)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker)](https://www.docker.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python)](https://www.python.org/)
[![CI](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=flat&logo=githubactions)](https://github.com/)

飲食店舗における「**店頭受付・セルフ注文・厨房調理・POS会計・先入れ先出し（FIFO）原価管理**」を一気通貫でDX化するフルスタックWebアプリケーションです。

店頭端末での自動配席・QRコード発券から、厨房ディスプレイ（KDS）へのリアルタイム注文配信、POSレジでの会計、さらに仕入れロット別のFIFOに基づいた精密な原価・賞味期限管理までを一元管理します。

---

## 🌐 オンラインデモ環境

本システムはクラウド環境にデプロイしており、以下のリンクから各画面の実際の動作をご確認いただけます。

> *(※ バックエンドに無料枠クラウドサーバー（Render.com）を利用しているため、初回アクセス時のみ起動に50秒ほどかかる場合があります)*

### 📱 各画面へのクイックアクセス
* **[店頭受付・発券機]**: https://ramen-order-system.vercel.app/reception
* **[厨房ディスプレイ (KDS)]**: https://ramen-order-system.vercel.app/kds
* **[POSレジ・会計]**: https://ramen-order-system.vercel.app/pos
* **[管理ダッシュボード]**: https://ramen-order-system.vercel.app/admin

### 🔑 デモ用ログインアカウント
ログイン画面（`/login`）では、ワンクリックで各ロール（管理者 / 厨房 / レジ）を選択してログイン可能です。

---

## 📌 目次
- [システム全体像・業務フロー](#-システム全体像業務フロー)
- [画面一覧・提供機能](#-画面一覧提供機能)
- [技術的アピールポイント（設計と工夫）](#-技術的アピールポイント設計と工夫)
- [使用技術スタック](#-使用技術スタック)
- [ER図・データモデル設計](#-er図データモデル設計)
- [ローカル環境構築・起動手順](#-ローカル環境構築起動手順)
- [テスト・CI/CD](#-テストcicd)

---

## 🔄 システム全体像・業務フロー

本システムは、店舗内の5つのロール・端末がリアルタイムに連携し、ホールスタッフの工数削減とデータドリブンな店舗運営を実現します。

```mermaid
flowchart TD
    %% サブグラフ: 店頭・客席
    subgraph CustomerArea["【店頭・客席】"]
        Guest(["👤 来店客"])
        Reception["🖥 店頭受付・発券機<br/>(/reception)"]
        CustTablet["📱 客席セルフオーダー<br/>(/cust)"]
    end

    %% サブグラフ: バックエンド & DB
    subgraph CoreSystem["【バックエンド & DB】"]
        API["⚙️ FastAPI バックエンド"]
        DB[("🗄️ PostgreSQL 15")]
        SSE["📡 SSE ブロードキャスター"]
    end

    %% サブグラフ: 店舗オペレーション
    subgraph OpsArea["【店舗オペレーション】"]
        KDS["🍳 厨房ディスプレイ KDS<br/>(/kds)"]
        POS["💵 POSレジ端末<br/>(/pos)"]
        Admin["📊 管理ダッシュボード<br/>(/admin)"]
    end

    %% 1. 受付〜配席
    Guest -->|"1. 人数入力"| Reception
    Reception -->|"2. 卓空き検索 & 配席判定<br/>(ローテーション案内)"| API
    API <-->|"卓状態取得 / 更新"| DB
    API -->|"3. ワンタイムトークン付き<br/>QRコード発行"| Reception
    Reception -->|"4. 案内券発券"| Guest

    %% 2. 注文〜調理
    Guest -->|"5. QR読取・注文送信"| CustTablet
    CustTablet -->|"6. 注文API (トークン検証)"| API
    API -->|"7. 排他制御(FOR UPDATE)<br/>FIFO在庫引当・原価記録"| DB
    API -->|"8. イベント通知"| SSE
    SSE -->|"9. リアルタイム配信"| KDS

    %% 3. 調理〜提供
    KDS -->|"10. 調理中 / 提供済 更新"| API

    %% 4. 会計〜セッション終了
    Guest -.->|"11. 退店・レジへ"| POS
    POS -->|"12. 会計実行 (現金 / Stripe)"| API
    API -->|"13. 卓セッション終了<br/>(追加注文ブロック)"| DB
    API -.->|"14. 画面を会計済みに更新"| CustTablet

    %% 5. KPI・分析
    Admin <-->|"15. 売上・粗利KPI閲覧<br/>FIFO在庫 / レシピ(BOM)管理"| API

```

---

## 🖥 画面一覧・提供機能

| 画面 / ロール | URL | 主な機能 |
| --- | --- | --- |
| **店頭受付・発券機**<br>(Reception) | `/reception` |・来店人数に応じた**最適テーブル種別の自動判定**（カウンター/テーブル/大型席）<br>・偏りを防ぐ**稼働ローテーション配席**（最終利用日時順）<br>・注文用ワンタイムQRコードの発行、満席時の案内制御 |
| **客席セルフオーダー**<br>(Customer) | `/cust` |・QRコードから引き継いだトークン認証・セッション検証<br>・カテゴリ別メニュー閲覧、麺の硬さ・味の濃さ・トッピングのカスタマイズ<br>・リアルタイム売り切れ表示、**会計完了後の追加注文自動ブロック** |
| **厨房ディスプレイ**<br>(KDS: Kitchen) | `/kds` | ・**SSE（Server-Sent Events）**による注文の即時受信・音/視覚通知<br>・調理ステータス管理（未調理 ➔ 調理中 ➔ 提供済 ➔ キャンセル）<br>・注文経過時間タイマー表示による提供遅延防止 |
| **POSレジ・会計**<br>(Cashier) | `/pos` | ・卓ごとの未会計伝票管理・合算会計<br>・現金決済（お釣り計算）＆ **Stripe Elements 連携によるクレジットカード決済**<br>・値引き・割引対応、注文の個別取消 |
| **管理ダッシュボード**<br>(Admin) | `/admin` |・日別/月別の売上・原価・粗利・客単価KPIダッシュボード<br>・商品/カテゴリ/オプショングループのマスタ管理<br>・**FIFOロット別在庫管理**・賞味期限切れ廃棄ロス登録<br>・多階層**レシピ（BOM）管理**（ラーメン・サイド・セット・オプション連動） |

---

## 💡 技術的アピールポイント（設計と工夫）

### 1. FIFO（先入れ先出し）方式によるリアルタイム原価・在庫管理
- **課題**: 飲食店では同一原材料でも仕入れ時期によって仕入単価が変動するため、月次平均原価では「その注文でいくらの利益が出たか」をリアルタイムに把握できない。
- **実装**:
  - 原材料を入荷ロット単位（`InventoryLot`）で保持。注文確定時に「賞味期限が最も近いアクティブなロット」から順次必要量を消費。
  - 注文明細（`OrderItem`）に対し、その時引き当てられたロットの単価に基づき**正確な実際原価（`cost_price`）を記録**。
  - ラーメン本体だけでなく「サイドメニュー」「セットメニュー」「味玉や麺大盛りなどのオプション」に対しても正確に原材料（BOM）を消費する構造を構築。

### 2. トランザクション分離と行レベル排他制御（同時注文の整合性保証）
- **課題**: 限定メニューや残数の少ない原材料に対し、複数テーブルから同時に注文が送信された際の二重引き当て（在庫のマイナスや不整合）の防止。
- **実装**:
  - `SQLAlchemy` の `with_for_update()` を用いた **悲観的ロック（Pessimistic Locking）** を採用。
  - 在庫ロットの残数確認と減算処理を同一DBトランザクション内でアトミックに実行し、残数不足時はロールバックしてユーザーへ即時エラーを通知。

### 3. 店頭受付の自動配席アルゴリズム & ワンタイム卓セッション制御
- **課題**: 席案内の属人化による特定テーブルの過度な消耗や、退店・会計後のQRコードからの不正注文・誤注文の防止。
- **実装**:
  - 人数（1〜2名: カウンター / 3〜4名: テーブル / 5名以上: 大テーブル）に応じた最適座席を自動選択。
  - テーブルマスタに `last_used_at` を持たせ、**直近で最も使われていない空き卓から優先案内するローテーション配席アルゴリズム**を実装。
  - 暗号学的に安全な擬似乱数トークン（`secrets.token_urlsafe`）による `TableSession` を発行。POSレジで会計が完了した瞬間にセッションをクローズし、同一URLからの追加注文を確実に遮断。

### 4. Server-Sent Events (SSE) による軽量なリアルタイムプッシュ通信
- **課題**: 画面のリロードやポーリングによる負荷・遅延を抑え、注文発生や在庫変動を店舗内端末へ即時に反映させたい。
- **実装**:
  - 双方向通信が不要な閲覧画面に対し、WebSocketよりも軽量でHTTP/2親和性の高い **Server-Sent Events (SSE)** を採用。
  - バックエンド（FastAPI）で `asyncio.Queue` を用いたPub/Subイベントブロードキャスター（`/orders/events/stream`）を構築し、以下の複数画面へ一元的にストリーミング配信：
      - **厨房ディスプレイ（KDS）**: 新規注文（`new_order`）の即時受信と音・視覚通知
      - **POSレジ**: 追加注文発生時に「未会計卓一覧」と「選択中伝票の合計金額」をサイレント自動更新（古い金額での誤会計を防止）
      - **管理画面（在庫品目）**: 注文による消費イベント（`inventory_updated`）をトリガーにした在庫残数の自動リフレッシュ

### 5. PostgreSQL 部分インデックス（Partial Index）と N+1 問題の排除
- **課題**: 注文履歴が増大するにつれ、アクティブな注文（未提供・未会計）を走査するKDSやPOS画面のクエリパフォーマンスが低下する懸念。
- **実装**:
  - `status != 'paid'` や `status NOT IN ('served', 'cancelled')` に限定した **PostgreSQL 部分インデックス（Partial Index）** を設計し、インデックスサイズとスキャンコストを最小化。
  - ORM取得時に `joinedload`（1対1 / 多対1）と `selectinload`（1対多）を使い分け、注文 ➔ 明細 ➔ オプションの多段リレーションにおける **N+1クエリ問題を完全に排除**。

### 6. ロールベースアクセス制御 (RBAC) とJWT認証
- **実装**:
  - 店舗運用に即し、「管理者（admin）」「レジ担当（cashier）」「厨房スタッフ（kitchen）」の3つの権限ロールを定義。
  - バックエンドでは FastAPI の Depends デコレータを用いた権限制御、フロントエンドでは Next.js コンポーネントおよびルーティング保護（`ProtectedRoute`）を実装。

### 7. テスト自動化と CI/CD パイプライン（品質保証）
- **バックエンドテスト**:
  - 認証フロー、在庫引き当て、FIFO計算ロジック、異常系エラーハンドリングを `pytest` / `pytest-asyncio` で網羅。
- **E2Eテスト**:
  - `Playwright` により、「セッショントークン発行 ➔ 卓上注文 ➔ KDS調理ステータス更新 ➔ POS現金決済」という**店舗運営のコア業務シナリオを一気通貫で自動テスト化**。
- **GitHub Actions (CI)**:
  - Pull Request 作成時に、バックエンド（flake8・pytest）とフロントエンド（ESLint・TypeScript型チェック）の自動パイプラインが稼働し、コード品質を常時担保。

### 8. セルフオーダーにおけるいたずら・不正操作防止（脅威モデリングと防御策）
- **課題**: モバイルオーダーにおいて、卓番号の改ざんによる他卓へのなりすまし注文や、退店後の嫌がらせ注文、席の占拠いたずらを防ぐ。
- **実装**:
  - **推測不能なワンタイムトークン**: 店頭発券時に `secrets.token_urlsafe(32)` で生成した暗号論的疑似乱数トークンを発行。注文API側で「卓番号と有効トークン」が一致しないリクエストを完全に遮断。
  - **POS会計完了時の即座なセッション失効（キルスイッチ）**: 会計完了と同時に `TableSession.is_active` を `False` に更新し、退店客のブラウザ履歴やQR写真からの追加注文を即時ブロック。
  - **未注文セッションの10分自動タイムアウト**: 発券後に注文せず放置された席を検知して自動失効させ、特定卓が塞がり続けるトラブルを防止。

---

## 🛠 使用技術スタック

### フロントエンド
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5.x
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **QR Code**: qrcode.react
- **Payment**: Stripe Elements (`@stripe/react-stripe-js`, `@stripe/stripe-js`)
- **Testing**: Playwright (E2Eテスト)

### バックエンド
- **Framework**: FastAPI (Python 3.11+)
- **ORM / Migration**: SQLAlchemy 2.0 / Alembic
- **Database**: PostgreSQL 15
- **Authentication**: PyJWT (ロールベース権限制御)
- **Real-time / Async**: asyncio, Server-Sent Events (SSE)
- **Testing / Lint**: Pytest, Pytest-asyncio, flake8

### インフラ・DevOps
- **Container**: Docker / Docker Compose
- **CI/CD**: GitHub Actions
- **DB Management**: pgAdmin 4
- **Timezone**: Asia/Tokyo (JST) 統一管理

---

### 💻 開発環境（Dev Containers）とトラブルシューティングのナレッジ化
- **VS Code Dev Containers × Docker Compose**:
  - ホストOS（Windows/WSL2）環境に依存しない統一されたコンテナ開発環境を構築。
- **トラブルシューティングと再発防止の仕組み化**:
  - 開発初期に直面した「ボリュームマウント時のファイル監視イベント（ホットリロード）不達」や「リモート接続切断・キャッシュ競合」に対し、コンテナログ（`docker logs`）分析や切り分け検証を実施。
  - 調査した解決策や復旧コマンドを**トラブルシューティング手順書としてナレッジ化**し、環境起因のトラブルで開発を止めない仕組みを整備。

---

## 🗄 ER図・データモデル設計

📊 Diagram (unsupported type)                                                                                                                                                                              
──────────────────────────────                                                                                                                                                                             
```mermaid

erDiagram
    TableMaster ||--o{ TableSession : has                                                                                                                                                                  
    Category ||--o{ Product : contains                                                                                                                                                                     
    Product ||--o{ ProductOptionGroup : has                                                                                                                                                                
    OptionGroup ||--o{ ProductOptionGroup : belongs                                                                                                                                                        
    OptionGroup ||--o{ Option : contains                                                                                                                                                                   

    Product ||--o{ ProductInventoryItem : recipe                                                                                                                                                           
    Option ||--o{ OptionInventoryItem : recipe                                                                                                                                                             
    InventoryItem ||--o{ ProductInventoryItem : consumed_by                                                                                                                                                
    InventoryItem ||--o{ OptionInventoryItem : consumed_by                                                                                                                                                 
    InventoryItem ||--o{ InventoryLot : lots                                                                                                                                                               

    Order ||--o{ OrderItem : details                                                                                                                                                                       
    Product ||--o{ OrderItem : ordered_as                                                                                                                                                                  
    OrderItem ||--o{ OrderItemOption : has_options                                                                                                                                                         
    Option ||--o{ OrderItemOption : chosen                                                                                                                                                                 

    TableMaster {
        int id PK
        int table_number UK                                                                                                                                                                                
        string table_type "counter / table / large_table"                                                                                                                                                  
        int capacity
        boolean is_active
        datetime last_used_at "ローテーション配席用"                                                                                                                                                       
    }

    TableSession {
        int id PK
        int table_number FK                                                                                                                                                                                
        string session_token UK                                                                                                                                                                            
        boolean is_active "会計完了時にfalseへ"                                                                                                                                                            
        datetime created_at                                                                                                                                                                                
        datetime closed_at
    }

    Order {
        int id PK
        int table_number
        string status "pending / served / paid"                                                                                                                                                            
        int total_price
        string payment_method                                                                                                                                                                              
        datetime created_at                                                                                                                                                                                
        datetime paid_at
    }

    InventoryLot {
        int id PK
        int inventory_item_id FK                                                                                                                                                                           
        date expiration_date                                                                                                                                                                               
        decimal current_quantity                                                                                                                                                                           
        decimal unit_cost
        string status "active / expired / empty"                                                                                                                                                           
    }
```

---

## 🚀 ローカル環境構築・起動手順

Docker Compose を利用することで、ワンコマンドで全コンテナ（フロントエンド、バックエンド、PostgreSQL、pgAdmin）が立ち上がります。

### 1. リポジトリのクローン
```bash
git clone https://github.com/<your-username>/ramen-order-system.git
cd ramen-order-system
```
### 2. 環境変数ファイルの設定
```
  cp backend/.env.example backend/.env
```
  ※ 必要に応じて Stripe APIキー 等を設定

### 3. Docker コンテナのビルド・起動
```
  docker-compose up --build -d
```
### 4. 卓マスタの初期データ投入（初回のみ）
```
  docker-compose exec web python -m app.seed_tables
```
### 5. 各サービスへのアクセス

完了後、ブラウザから各エンドポイントにアクセス可能です。

* 店頭受付・発券機: http://localhost:3000/reception
* 客席セルフオーダー: http://localhost:3000/cust (発券QRコードまたは直接指定)
* 厨房ディスプレイ (KDS): http://localhost:3000/kds
* POSレジ・会計: http://localhost:3000/pos
* 管理ダッシュボード: http://localhost:3000/admin
* FastAPI Swagger ドキュメント: http://localhost:8000/docs
* pgAdmin 4: http://localhost:5050  
────
## 🧪 テスト・CI/CD

### バックエンドテスト (Pytest)
```
docker-compose exec web pytest
```
### E2Eテスト (Playwright)
```
cd frontend
npx playwright test
```
### CI (GitHub Actions)

GitHub リポジトリへの Pull Request 作成時に以下が自動実行されます：

1. Backend: Python 3.11 環境での flake8（重大構文エラーチェック）＋ pytest（インメモリSQLite）
2. Frontend: Node.js 20 環境での npm run lint（ESLint）＋ TypeScript型検査（tsc --noEmit

  ## 開発着手前の要件定義・設計仕様書

  [ラーメン店 店内注文・在庫・店舗管理システム 要件定義・設計仕様書](https://github.com/u2service/ECsite/blob/main/docs/%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%B3%E5%BA%97%20%E5%BA%97%E5%86%85%E6%B3%A8%E6%96%87%E3%83%BB%E5%9C%A8%E5%BA%AB%E3%83%BB%E5%BA%97%E8%88%97%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%20%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9%E3%83%BB%E8%A8%AD%E8%A8%88%E4%BB%95%E6%A7%98%E6%9B%B8.md)

---

## 🚀 今後の機能拡張ロードマップ（実店舗運用を見据えた設計構想）

実店舗での商用稼働を想定し、以下のアーキテクチャ拡張を構想しています。

### 1. インバウンド需要に応える多言語対応（i18n）
- **UIと商品マスタの多言語化**: 画面の静的文言（`next-intl`）に加え、DBの商品マスタに多言語名称（英語・中国語・韓国語等）を紐付け。
- **厨房と顧客の言語分離**: 顧客画面には選択した外国語を表示しつつ、厨房ディスプレイ（KDS）には調理人が認識しやすい「日本語」で表示する言語分離運用。

### 2. データドリブンな店舗経営支援（小型ERP / BI機能）
- **事業所得・売上原価（COGS）の自動集計**:
  - 本システムのFIFOロット別在庫管理を活かし、期末棚卸高や仕入高、廃棄ロス（雑損失）を自動算出して確定申告・会計ソフト連携を支援。
- **粗利貢献度の可視化（ABC分析）**:
  - 売上数量だけでなく、実際原価に基づいた「粗利貢献度」による主力商品の特定。
- **需要予測に基づく適正在庫・発注点（ROP）の算出**:
  - Pythonのデータ処理エコシステムを活用し、リードタイムと消費ペースから最適な発注タイミング・安全在庫を提案し、フードロスと品切れを防止。

### 3. 大量データに耐えうるDBライフサイクル設計（データアーカイブ）
- **テーブルパーティショニング**: 注文テーブル（`orders`, `order_items`）を月単位で分割し、長期間運用してもアクティブ注文のスキャン性能を維持。
- **過去データのアーカイブ退避**: 数ヶ月以上前の完了済み注文データを夜間バッチで分析用ストレージ/履歴テーブルへ退避し、メインDBの肥大化とVACUUM負荷を軽減。
