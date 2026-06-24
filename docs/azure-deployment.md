# Azure デプロイ設計メモ(社内向け・マルチユーザー)

> このドキュメントは、本フォークを **Azure App Service** で社内向けに自前デプロイするための
> 設計判断・構成・手順をまとめたものです。作業環境(会社環境)で clone した際にそのまま
> 参照できるよう、リポジトリ内に保持しています。
>
> 最終更新: 2026-06-24

---

## 1. 目的・狙い

- **Google Workspace アカウントを持たない大多数の社員**が、気軽に NotebookLM 相当の環境を手に入れる。
- 重視する機能:
  - 複数ソースの取り込み(PDF / URL / 音声 / 動画 等)
  - **横断検索**(`ask` = 複数ソース検索 → 統合回答、ベクトル/全文検索)
  - 検索・回答結果の**外部出力**
- **ノートブックの完全な永続性は要求しない**。気軽さ・低運用負荷を優先する。
- アクセスは**社内メンバー限定**、かつ**ユーザーごとに分離された個人ノートブック**が必須。

---

## 2. 確定アーキテクチャ(案A:単一イメージ + App Service + Azure Files)

VM 運用は不採用(重すぎるため)。永続性を完全保証しない方針なので、最小構成を採用する。

```
   社員ブラウザ
     │ HTTPS(Entra 認証 / App Service Easy Auth)
     ▼
┌─────────────────────────────────────┐
│ App Service (Web App for Containers)  │
│  単一イメージ(Dockerfile.single)     │
│   - SurrealDB(組込, rocksdb)         │
│   - FastAPI(API, :5055)              │
│   - surreal-commands worker           │
│   - Next.js frontend(:8502, 公開)    │
│  ※ supervisord が全プロセスを起動     │
└─────────────────────────────────────┘
     │ マウント
     ▼
  Azure Files
   - /app/data  … アップロード・生成音声・SQLite チェックポイント
   - /mydata    … SurrealDB データ(rocksdb)
     ▲
  ACR(自前フォークイメージ) / Entra ID
```

- 公開ポートは **8502(Next.js)** の 1 つだけ。
- ブラウザの API 呼び出しは Next.js の rewrite で `/api/*` → 内部 `localhost:5055` にプロキシされる
  (`frontend/next.config.ts`)。よって API ポート 5055 は外部公開不要。
- DB を分離しないため **VNet / Private Endpoint は必須ではない**(後から ACR / Files / 受信の
  閉域化に追加可能)。

---

## 3. リソース一覧

| # | リソース | 役割 | 設定の要点 |
|---|---|---|---|
| 1 | リソースグループ | 全リソースの入れ物 | — |
| 2 | **Azure Container Registry (ACR)** | 自前フォークイメージの置き場 | Basic。学習段階は公開イメージで代替可 |
| 3 | **App Service プラン (Linux)** | コンピュート | 目安 **P1v3 (8GB)**。Always On 有効・**1 インスタンス固定** |
| 4 | **App Service (Web App for Containers)** | 単一イメージを起動 | `WEBSITES_PORT=8502` |
| 5 | **ストレージアカウント + Azure Files** | 永続化 | Standard。共有 2 つ(app-data / surreal-data) |
| 6 | **Entra ID アプリ登録 + Easy Auth** | 社内限定・ユーザー識別 | 既存テナント利用(追加課金なし) |
| 7 | Key Vault | シークレット保管 | 任意(最初は App Service 設定で可) |
| 8 | Application Insights / Log Analytics | ログ・監視 | 任意 |

### スケール / ティアの注意
- 単一イメージは内部に SurrealDB + API + worker + Next.js + ffmpeg を同居させるためメモリを要する。
  B1(1.75GB)は不足見込み。**P1v3 以上**を推奨。
- 埋め込み DB のため**横スケール不可**(複数インスタンスが同じ rocksdb を掴むと破損)。
  必ず**1 インスタンス固定**。負荷増は縦(P2v3 等)で対応。

---

## 4. 受け入れるトレードオフ(明示的に許容)

- **単一インスタンス**:同時利用者が非常に多いと頭打ち。
- **DB が Azure Files(SMB)上**:完全な耐久性は保証されない。
  → 念のため**軽い定期エクスポート(バックアップ)**を推奨(安価な保険)。
- これらは「気軽さ・低運用負荷を優先する」という方針に基づく意図的な選択。

---

## 5. App Service の主要な環境変数(アプリ設定)

| 変数 | 値(例) | 説明 |
|---|---|---|
| `WEBSITES_PORT` | `8502` | App Service が公開するコンテナポート(Next.js) |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | (秘密文字列) | **必須**。DB に保存する API キーの暗号化キー |
| `SURREAL_URL` | `ws://localhost:8000/rpc` | 単一コンテナでは localhost の組込み SurrealDB |
| `SURREAL_USER` / `SURREAL_PASSWORD` | `root` / `root` | コンテナ内部限定のため許容(外部公開なし) |
| `SURREAL_NAMESPACE` / `SURREAL_DATABASE` | `open_notebook` / `open_notebook` | 名前空間・DB 名 |
| `API_URL` | `https://<app>.azurewebsites.net` | **重要**。ブラウザが同一オリジンの `/api` を叩くよう明示(未設定だと自動検出で `:5055` 直叩きになり App Service では到達不可) |
| `INTERNAL_API_URL` | `http://localhost:5055` | Next.js → API の内部プロキシ先(既定値のままで可) |
| `OPEN_NOTEBOOK_PASSWORD` | (秘密文字列) | API の共有パスワード。Easy Auth 併用時は内部配線/多層防御として残す |
| `CORS_ORIGINS` | `https://<app>.azurewebsites.net` | 本番は自オリジンに限定(未設定は全許可) |

---

## 6. Azure Files マウント

App Service の「パスマッピング(Path mappings)」で 2 つの共有をマウントする。

| マウント先(コンテナ内) | 内容 |
|---|---|
| `/app/data` | アップロード・生成音声・SQLite チェックポイント・tiktoken キャッシュ(フォールバック) |
| `/mydata` | SurrealDB データ(rocksdb) |

参考(ローカル docker-compose での対応): `examples/docker-compose-single.yml`
（`./notebook_data:/app/data`、`./surreal_single_data:/mydata`、`SURREAL_URL=ws://localhost:8000/rpc`）。

---

## 7. 認証(Entra ID + Easy Auth)

- App Service 組込みの **Authentication(Easy Auth)** + **Microsoft Entra ID** でアクセスを
  社内テナント(または特定グループ)に限定する。**ログイン UI の自作は不要**。
- アプリはユーザー識別子を Easy Auth が注入する **`X-MS-CLIENT-PRINCIPAL-ID`**(Entra の
  オブジェクト ID)から取得し、これを「所有者キー」に使う(→ §9 のマルチユーザー改修)。
- 経路: `ブラウザ → App Service 受信(Easy Auth がヘッダ注入)→ Next.js プロキシ → FastAPI`。
  - **注意**: Next.js の rewrite で `X-MS-CLIENT-PRINCIPAL-*` ヘッダを FastAPI へ確実に転送する
    必要がある(`frontend/next.config.ts`)。
- 既存テナントを使うため追加課金は基本なし。

---

## 8. 導入の進め方(crawl → walk → run)

コンテナ未経験でも段階的に進められるよう、3 ステップで構築する。

### ① Crawl — 公開イメージで「動く」を体験(Docker 知識ゼロ)
- `lfnovo/open_notebook:v1-latest-single` を App Service for Containers に指定して起動。
- `WEBSITES_PORT=8502`、最低限の環境変数(§5)を設定。
- 目的: 自前ビルドなしで「コンテナが App Service で動く」感覚を掴む。

### ② Walk — 永続化 + 社内限定
- Azure Files を `/app/data` と `/mydata` にマウント(§6)。
- Easy Auth + Entra でアクセスを社内限定に(§7)。
- この段階は**共有ワークスペースのまま**で運用イメージを固める。

### ③ Run — 自前フォークに差し替え(本番化)
- 本フォーク(マルチユーザー改修済み, §9)を **ACR にビルド & push**。
- App Service のイメージ参照を ACR の自前イメージへ変更。
- DB 分離が必要になった場合のみ、将来 SurrealDB を別ホストへ移行(エクスポート/インポート)。

---

## 9. マルチユーザー改修(アプリ側・別作業)

> インフラ(§2〜§8)とは独立した**コード改修**。本アプリには現状 user / owner の概念が一切なく、
> 全データがグローバル共有のため、個人ノートブック分離はゼロから実装する必要がある。

### 確定スコープ(リーン MVP)
- **個人所有(`owner` 付与)**: `notebook` / `source` / `note` / `chat_session` /
  `podcast_episode` / `source_embedding` / `source_insight`。
- **管理者が全社共有(個人化しない)**: AI クレデンシャル・モデル設定・既定モデル割当、
  `transformation` / `episode_profile` / `speaker_profile` / `content_settings`。
- **既存データ**: 本番データなし。初期化前提でバックフィル不要。
- **所有者キー**: Entra オブジェクト ID(`X-MS-CLIENT-PRINCIPAL-ID`)。

### 改修対象(レイヤー別)
1. **認証基盤**: `X-MS-CLIENT-PRINCIPAL-ID` を読む FastAPI ミドルウェア新設。`get_current_user`
   依存。dev 用にパスワード方式も `AUTH_MODE` で残す。
   (`api/auth.py` / `api/main.py`)
2. **スキーマ**: 新マイグレーションで対象テーブルに `owner` 追加(初期化前提)。
   (`open_notebook/database/migrations/`)
3. **検索 DB 関数**: `fn::text_search` / `fn::vector_search` に `$owner` 引数を追加し、全サブクエリを
   所有者で絞る。(`open_notebook/database/migrations/1.surrealql` を改訂する新マイグレーション)
4. **ドメイン基底(最重要)**: `ObjectModel.get()` / `get_all()` を所有者対応に。`save()` で `owner`
   自動設定。検索ラッパーへ `owner` 伝播。**認可はここで強制し、各ルーターの実装漏れを構造的に防ぐ**。
   (`open_notebook/domain/base.py` / `open_notebook/domain/notebook.py`)
5. **API 認可**: コンテンツ系の約 58 エンドポイントに所有者検証・一覧の所有者絞り込み・作成時の
   `owner` 付与。(`api/routers/` のうち notebooks / sources / notes / chat / source_chat /
   podcasts / search / insights / context / commands ほか)
6. **グラフ / ワーカー**: `ask` グラフの検索を所有者スコープ化。派生レコード(embedding / insight)へ
   `owner` を継承。(`open_notebook/graphs/ask.py` / `commands/`)
7. **フロント認証**: パスワードログイン撤去 → Easy Auth 連携。現在ユーザー表示・ログアウト
   (`/.auth/logout`)。`next.config.ts` で識別ヘッダを転送。
8. **管理者ロール**: Entra のグループクレームで admin 判定 → 共有設定(キー / モデル / テンプレート)の
   編集を admin 限定に。
9. **分離テスト**: 「ユーザー A がユーザー B のノートブックにアクセスできない」検証一式。
   (`tests/`)

### 工数感(粗い目安)
- 上記リーン MVP で概ね **3〜5 週間**(中堅 1 名・コードベース習熟込み)。
- 最重量は **④ ドメイン基底** と **⑤ API 認可の横断適用**。認可漏れ = 越境アクセス = 情報漏洩に
  直結するため、④ で関所を作り構造的に守る設計を厳守する。

---

## 10. 未決 / 確認事項

- **「外部出力」の現状確認**: 横断検索(`ask`)の結果をファイル / クリップボード / 外部連携で
  出す導線が十分かを設計時に検証。不足なら小機能追加の候補。
- **コスト**: 目安 月 $80〜130 程度(App Service P1v3 + ACR Basic + Files + Entra)。
  正確な額は契約・リージョンで要確認。
- **DB 分離への移行**: データ量増・同時実行増が顕在化したら、SurrealDB を別ホストへ移す再評価。

---

## 関連ファイル(リポジトリ内)
- `Dockerfile.single` … 単一イメージ定義(SurrealDB 同梱)
- `supervisord.single.conf` … 単一コンテナのプロセス構成
- `examples/docker-compose-single.yml` … 単一コンテナのローカル実行例(env / volume の参考)
- `frontend/next.config.ts` … `/api/*` プロキシ(単一ポート化の要)
- `api/auth.py` / `api/main.py` … 認証ミドルウェア / 起動・マイグレーション
- `open_notebook/database/migrations/` … スキーマ(所有者追加の対象)
- `CONFIGURATION.md` … 環境変数の詳細
