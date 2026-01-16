# Spotify API セットアップガイド

このガイドでは、Spotify Web APIを使用するために必要な設定手順を説明します。

## 1. Spotify Developer アカウントの作成

1. [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) にアクセス
2. Spotifyアカウントでログイン（アカウントがない場合は作成）
3. Developer規約に同意

## 2. アプリケーションの登録

### 2.1 新規アプリの作成

1. Dashboard で **Create app** をクリック
2. 以下の情報を入力:

| フィールド | 値 |
|-----------|-----|
| App name | Spotify Playlist Generator（任意の名前） |
| App description | アプリの説明 |
| Website | http://localhost:3000（開発時） |
| Redirect URIs | http://localhost:3000/api/auth/callback |

3. **Web API** にチェックを入れる
4. 利用規約に同意して **Save** をクリック

### 2.2 認証情報の取得

1. 作成したアプリの **Settings** をクリック
2. 以下の情報をコピー:
   - **Client ID**: 公開識別子
   - **Client Secret**: **View client secret** をクリックして表示

> **重要**: Client Secretは絶対に公開しないでください。

## 3. Redirect URIの設定

### 開発環境

```
http://localhost:3000/api/auth/callback
```

### 本番環境

```
https://your-domain.com/api/auth/callback
```

複数のURIを登録できます。環境ごとに適切なURIを追加してください。

## 4. 環境変数の設定

プロジェクトルートに `.env.local` ファイルを作成:

```env
# Spotify API認証情報
SPOTIFY_CLIENT_ID=ここにClient IDを貼り付け
SPOTIFY_CLIENT_SECRET=ここにClient Secretを貼り付け
SPOTIFY_REDIRECT_URI=http://localhost:3000/api/auth/callback

# Next.js認証設定
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=ランダムな文字列を生成して設定

# 本番環境の場合
# NEXTAUTH_URL=https://your-domain.com
```

### NEXTAUTH_SECRET の生成

```bash
openssl rand -base64 32
```

## 5. 必要なスコープ

このアプリケーションで使用するSpotify APIのスコープ:

| スコープ | 説明 |
|---------|------|
| `user-read-private` | ユーザーのプロフィール情報を読み取り |
| `user-read-email` | ユーザーのメールアドレスを読み取り |
| `playlist-modify-public` | 公開プレイリストの作成・編集 |
| `playlist-modify-private` | 非公開プレイリストの作成・編集 |
| `user-top-read` | ユーザーのトップアーティスト・曲を読み取り |
| `user-library-read` | ユーザーの保存済み曲を読み取り |

## 6. API レート制限

Spotify Web APIにはレート制限があります:

- リクエスト制限は動的に調整される
- `429 Too Many Requests` レスポンスを受けた場合は `Retry-After` ヘッダーを確認
- 推奨: リクエスト間に適切な間隔を設ける

## 7. トラブルシューティング

### 認証エラー

**症状**: `INVALID_CLIENT` エラー

**解決策**:
- Client IDとClient Secretが正しいか確認
- 環境変数が正しく読み込まれているか確認

### リダイレクトエラー

**症状**: `INVALID_REDIRECT_URI` エラー

**解決策**:
- Spotify Developer DashboardのRedirect URIと完全一致しているか確認
- 末尾のスラッシュの有無に注意

### スコープエラー

**症状**: 特定の機能にアクセスできない

**解決策**:
- 必要なスコープが認証リクエストに含まれているか確認
- ユーザーに再認証を求める

## 8. 参考リンク

- [Spotify Web API Documentation](https://developer.spotify.com/documentation/web-api)
- [Authorization Guide](https://developer.spotify.com/documentation/web-api/concepts/authorization)
- [API Reference](https://developer.spotify.com/documentation/web-api/reference)
- [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
