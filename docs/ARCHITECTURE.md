# アーキテクチャ

このドキュメントでは、Spotify Playlist Generatorのシステム設計とディレクトリ構成について説明します。

## システム概要

```
┌─────────────────────────────────────────────────────────────┐
│                        Client                                │
│                    (Next.js Frontend)                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Next.js Server                          │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │   App Router    │  │   API Routes    │                   │
│  │   (Pages)       │  │   (/api/*)      │                   │
│  └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Spotify Web API                           │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐               │
│  │   Auth    │  │  Search   │  │ Playlist  │               │
│  │   OAuth   │  │   API     │  │   API     │               │
│  └───────────┘  └───────────┘  └───────────┘               │
└─────────────────────────────────────────────────────────────┘
```

## ディレクトリ構成

```
spotify-playlist/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx          # ルートレイアウト
│   │   ├── page.tsx            # ホームページ
│   │   ├── globals.css         # グローバルスタイル
│   │   ├── (auth)/             # 認証関連ページ
│   │   │   ├── login/
│   │   │   └── callback/
│   │   ├── dashboard/          # ダッシュボード
│   │   │   └── page.tsx
│   │   ├── generate/           # プレイリスト生成ページ
│   │   │   └── page.tsx
│   │   └── api/                # APIルート
│   │       ├── auth/
│   │       │   ├── login/
│   │       │   └── callback/
│   │       ├── spotify/
│   │       │   ├── search/
│   │       │   ├── recommendations/
│   │       │   └── playlists/
│   │       └── generate/
│   │
│   ├── components/             # Reactコンポーネント
│   │   ├── ui/                 # shadcn/ui コンポーネント
│   │   ├── layout/             # レイアウトコンポーネント
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Sidebar.tsx
│   │   ├── playlist/           # プレイリスト関連
│   │   │   ├── PlaylistCard.tsx
│   │   │   ├── TrackList.tsx
│   │   │   └── GenerateForm.tsx
│   │   └── auth/               # 認証関連
│   │       └── LoginButton.tsx
│   │
│   ├── lib/                    # ユーティリティ・ライブラリ
│   │   ├── utils.ts            # 汎用ユーティリティ
│   │   ├── spotify/            # Spotify API関連
│   │   │   ├── client.ts       # APIクライアント
│   │   │   ├── auth.ts         # 認証ヘルパー
│   │   │   └── types.ts        # 型定義
│   │   └── playlist/           # プレイリスト生成ロジック
│   │       ├── generator.ts
│   │       └── filters.ts
│   │
│   ├── hooks/                  # カスタムフック
│   │   ├── useSpotify.ts
│   │   ├── usePlaylist.ts
│   │   └── useAuth.ts
│   │
│   └── types/                  # 型定義
│       ├── spotify.ts
│       └── playlist.ts
│
├── docs/                       # ドキュメント
├── public/                     # 静的ファイル
└── tests/                      # テスト
```

## コンポーネント設計

### ページコンポーネント

| ページ | パス | 説明 |
|--------|------|------|
| Home | `/` | ランディングページ |
| Login | `/login` | ログインページ |
| Dashboard | `/dashboard` | ユーザーダッシュボード |
| Generate | `/generate` | プレイリスト生成ページ |
| Playlist | `/playlist/[id]` | プレイリスト詳細 |

### 主要コンポーネント

```
GenerateForm
├── GenreSelector       # ジャンル選択
├── MoodSelector        # ムード選択
├── TempoSlider         # テンポ調整
├── DurationInput       # 再生時間設定
└── SubmitButton        # 生成ボタン

PlaylistView
├── PlaylistHeader      # プレイリスト情報
├── TrackList           # 曲一覧
│   └── TrackItem       # 個別の曲
├── PlaylistActions     # アクション（保存、共有）
└── SpotifyEmbed        # Spotifyプレーヤー埋め込み
```

## データフロー

### 認証フロー

```
1. ユーザーがログインボタンをクリック
           │
           ▼
2. /api/auth/login → Spotify認証ページにリダイレクト
           │
           ▼
3. ユーザーがSpotifyで認可
           │
           ▼
4. Spotifyが /api/auth/callback にリダイレクト
           │
           ▼
5. コールバックでアクセストークンを取得・保存
           │
           ▼
6. ダッシュボードにリダイレクト
```

### プレイリスト生成フロー

```
1. ユーザーが条件を入力（ジャンル、ムード、テンポなど）
           │
           ▼
2. /api/generate にPOSTリクエスト
           │
           ▼
3. Spotify Recommendations API で候補曲を取得
           │
           ▼
4. フィルタリング・並び替え処理
           │
           ▼
5. クライアントにプレイリストを返却
           │
           ▼
6. ユーザーが確認・編集
           │
           ▼
7. /api/spotify/playlists でSpotifyに保存
```

## API設計

### 内部API

| エンドポイント | メソッド | 説明 |
|---------------|----------|------|
| `/api/auth/login` | GET | Spotify認証開始 |
| `/api/auth/callback` | GET | OAuth コールバック |
| `/api/auth/logout` | POST | ログアウト |
| `/api/generate` | POST | プレイリスト生成 |
| `/api/spotify/search` | GET | 曲検索 |
| `/api/spotify/playlists` | POST | プレイリスト保存 |
| `/api/spotify/playlists/[id]` | GET/PUT/DELETE | プレイリスト操作 |

### リクエスト例

**プレイリスト生成**

```json
POST /api/generate
{
  "genres": ["pop", "rock"],
  "mood": "energetic",
  "tempo": {
    "min": 120,
    "max": 150
  },
  "duration": 60,
  "trackCount": 20,
  "diversity": "medium"
}
```

**レスポンス例**

```json
{
  "success": true,
  "playlist": {
    "name": "Energetic Pop & Rock Mix",
    "description": "Auto-generated playlist",
    "tracks": [
      {
        "id": "spotify:track:xxx",
        "name": "Song Name",
        "artist": "Artist Name",
        "album": "Album Name",
        "duration_ms": 210000,
        "preview_url": "https://..."
      }
    ],
    "totalDuration": 3600000
  }
}
```

## 状態管理

### クライアント状態

- **React Context**: 認証状態、ユーザー情報
- **useState/useReducer**: フォーム状態、UI状態
- **Server Components**: データフェッチング

### データ永続化

- **Cookies**: アクセストークン、リフレッシュトークン（HttpOnly）
- **LocalStorage**: ユーザー設定（テーマなど）

## セキュリティ考慮事項

1. **トークン管理**: HttpOnly Cookiesでトークンを保存
2. **CSRF対策**: Next.jsの組み込み保護を使用
3. **環境変数**: シークレットは`.env.local`で管理
4. **入力検証**: Zodなどでリクエストをバリデーション
5. **レート制限**: API呼び出しの制限を実装

## パフォーマンス最適化

- **Server Components**: データフェッチングをサーバーサイドで実行
- **Streaming**: Suspenseを使用したストリーミングレンダリング
- **Caching**: Spotify APIレスポンスのキャッシュ
- **Code Splitting**: 動的インポートでバンドルサイズ最適化
