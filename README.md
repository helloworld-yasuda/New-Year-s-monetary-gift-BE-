# お年玉抽選ルーレットアプリ（バックエンド）

金額と確率を自由に設定したルーレットを回して、お年玉の金額を決めるゲームアプリのAPIです。
金額を決めるだけで、実際のお金のやり取り（決済・送金）は行いません。

## 技術構成

| 分類 | 使うもの |
| --- | --- |
| 言語・フレームワーク | Java 17、Spring Boot 3.4 |
| DB | PostgreSQL 17 |
| 開発環境 | Docker Compose |

フロントエンド（React、TypeScript、Vite）は、このリポジトリには含まれません。

## 環境構築

Docker Desktop が必要です。JavaとMavenはコンテナに入っているので、インストールしなくても動きます。

1. リポジトリをクローンする

   ```bash
   git clone https://github.com/helloworld-yasuda/New-Year-s-monetary-gift-BE-.git
   cd New-Year-s-monetary-gift-BE-
   ```

2. 環境変数のファイルを作る（`.env` はGitに入れない）

   ```bash
   cp .env.example .env
   ```

3. コンテナを起動する（初回は時間がかかる）

   ```bash
   docker compose up -d --build
   ```

4. 動作を確認する

   ```bash
   curl http://localhost:8080/actuator/health
   ```

   先頭が `{"status":"UP"` なら、アプリが起動し、DBにも接続できています。

## よく使うコマンド

| やりたいこと | コマンド |
| --- | --- |
| アプリのログを見る | `docker compose logs -f app` |
| アプリを再起動する | `docker compose restart app` |
| `pom.xml` の変更を反映する | `docker compose up -d --build` |
| 停止する | `docker compose down` |
| DBのデータも消して最初からやり直す | `docker compose down -v` |

`src` のJavaファイルを保存すると、自動で再コンパイルされて反映されます。

## DB

### 接続する

```bash
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

`\dt` でテーブル一覧、`\q` で終了です。

DBクライアントから接続する場合は、ホスト `localhost`、ポート `5432` で、DB名・ユーザー名・パスワードは `.env` の値を使います。

### テーブル（予定）

テーブルはまだ作っていません。以下の4つをこれから作ります。

| テーブル | 内容 |
| --- | --- |
| `users` | ユーザー |
| `roulettes` | ルーレット |
| `roulette_items` | ルーレットの項目（金額、確率、当選済みフラグ） |
| `spin_histories` | 抽選履歴 |

### バックアップを取る

```bash
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > dump.sql
```

## API（予定）

以下はこれから実装します。

リクエストやレスポンスの詳細は、アプリを起動して Swagger UI（http://localhost:8080/swagger-ui.html ）で確認できます。
定義は `src/main/resources/static/openapi.yaml` にあるので、APIの仕様を変えるときはこのファイルも直します。

| ID | API | メソッド | エンドポイント |
| --- | --- | --- | --- |
| A001 | 新規登録 | POST | `/api/auth/signup` |
| A002 | ログイン | POST | `/api/auth/login` |
| A003 | ログアウト | POST | `/api/auth/logout` |
| A004 | ログインユーザー取得 | GET | `/api/auth/me` |
| A005 | ルーレット一覧取得 | GET | `/api/roulettes` |
| A006 | ルーレット作成 | POST | `/api/roulettes` |
| A007 | ルーレット詳細取得 | GET | `/api/roulettes/{id}` |
| A008 | ルーレット更新 | PUT | `/api/roulettes/{id}` |
| A009 | ルーレット削除 | DELETE | `/api/roulettes/{id}` |
| A010 | 抽選 | POST | `/api/roulettes/{id}/spins` |
| A011 | リセット | POST | `/api/roulettes/{id}/reset` |
| A012 | 抽選履歴取得 | GET | `/api/roulettes/{id}/histories` |
