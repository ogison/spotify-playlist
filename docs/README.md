# Spotify Playlist Generator

Spotifyのプレイリストを自動生成するWebアプリケーションです。

## 概要

このツールは、ユーザーの好みや条件に基づいてSpotifyのプレイリストを自動生成します。

### 主な機能

- **プレイリスト自動生成**: ジャンル、ムード、テンポなどの条件を指定してプレイリストを自動生成
- **Spotify連携**: Spotify Web APIを使用したシームレスな連携
- **カスタマイズ**: 曲数、再生時間、アーティストの多様性などを調整可能
- **プレイリスト保存**: 生成したプレイリストを直接Spotifyアカウントに保存

## 技術スタック

| カテゴリ | 技術 |
|---------|------|
| フレームワーク | Next.js 16 (App Router) |
| 言語 | TypeScript |
| UIフレームワーク | React 19 |
| スタイリング | Tailwind CSS v4 |
| UIコンポーネント | shadcn/ui |
| 認証 | Spotify OAuth 2.0 |
| API | Spotify Web API |

## 必要条件

- Node.js 18.x 以上
- pnpm 8.x 以上
- Spotify Developer アカウント

## クイックスタート

### 1. リポジトリのクローン

```bash
git clone <repository-url>
cd spotify-playlist
```

### 2. 依存関係のインストール

```bash
pnpm install
```

### 3. 環境変数の設定

`.env.local`ファイルをプロジェクトルートに作成します。

```env
# Spotify API
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret
SPOTIFY_REDIRECT_URI=http://localhost:3000/api/auth/callback

# Next.js
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret
```

> Spotify APIの認証情報の取得方法は[Spotify APIセットアップガイド](./SPOTIFY_API_SETUP.md)を参照してください。

### 4. 開発サーバーの起動

```bash
pnpm dev
```

ブラウザで http://localhost:3000 を開きます。

## 開発コマンド

```bash
# 開発サーバー起動
pnpm dev

# プロダクションビルド
pnpm build

# プロダクションサーバー起動
pnpm start

# リント実行
pnpm lint

# コードフォーマット
pnpm format

# フォーマットチェック
pnpm format:check
```

## ドキュメント

- [Spotify APIセットアップガイド](./SPOTIFY_API_SETUP.md) - Spotify Developer設定手順
- [アーキテクチャ](./ARCHITECTURE.md) - システム設計とディレクトリ構成

## ライセンス

MIT License
