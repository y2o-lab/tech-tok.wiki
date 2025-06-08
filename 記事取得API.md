# API一覧
## Qiita
- 公式ドキュメント: https://qiita.com/api/v2/docs
- 最新記事フェッチ: https://qiita.com/api/v2/items

- APIレスポンスの構造
```jsonc
[
  {
    "rendered_body": "string",
    "body": "string",
    "coediting": "boolean",
    "comments_count": "integer",
    "created_at": "string (ISO 8601)",
    "group": "object | null",
    "id": "string",
    "likes_count": "integer",
    "private": "boolean",
    "reactions_count": "integer",
    "stocks_count": "integer",
    "tags": [
      {
        "name": "string",
        "versions": "array"
      }
    ],
    "title": "string",
    "updated_at": "string (ISO 8601)",
    "url": "string",
    "user": {
      "description": "string | null",
      "facebook_id": "string | null",
      "followees_count": "integer",
      "followers_count": "integer",
      "github_login_name": "string | null",
      "id": "string",
      "items_count": "integer",
      "linkedin_id": "string | null",
      "location": "string | null",
      "name": "string | null",
      "organization": "string | null",
      "permanent_id": "integer",
      "profile_image_url": "string",
      "team_only": "boolean",
      "twitter_screen_name": "string | null",
      "website_url": "string | null"
    },
    "page_views_count": "integer | null",
    "team_membership": "object | null",
    "organization_url_name": "string | null",
    "slide": "boolean"
  }
]
```



## zenn
- 公式ドキュメント: おそらくない？
- 最新記事フェッチ: https://zenn.dev/api/articles?order=latest

【記事取得のメモ】
バッチ処理により、記事の**ID**をDBへサーチをかけ、なければ、**path**から記事をフェッチして、AIに要約させ、それをDBに保存する。
is_suspending_private = falseのやつのみとる

```
https://zenn.dev[path]
```

- 保存したい項目
  - id
  - title
  - https://zenn.dev[path]
  - published_at
  - user: zenn+id, name, avatar_small_url

- APIレスポンスの構造
```jsonc
{
  "articles": [  // 🔹記事一覧（配列）
    {
      "id": ...,                 // 数値ID（ユニーク）
      "post_type": "Article",   // 記事種別（通常は "Article"）
      "title": "...",           // 記事タイトル
      "slug": "...",            // スラッグ（URL末尾識別子）
      "comments_count": ...,    // コメント数
      "liked_count": ...,       // いいね数
      "bookmarked_count": ...,  // ブックマーク数
      "body_letters_count": ...,// 本文の文字数
      "article_type": "tech" | "idea", // 技術記事か雑記か
      "emoji": "...",           // 絵文字（記事のアイコン的役割）
      "is_suspending_private": false, // 非公開かどうか
      "published_at": "...",    // 公開日時（ISO 8601）
      "body_updated_at": "...", // 本文最終更新日時
      "source_repo_updated_at": "...", // GitHub連携がある場合
      "pinned": false,          // ピン留めされた記事かどうか
      "path": "/username/articles/slug", // サイト内パス
      "user": {                 // 👤 投稿者情報
        "id": ...,              // ユーザーID
        "username": "...",      // ログインID
        "name": "...",          // 表示名
        "avatar_small_url": "..." // プロフィール画像
      },
      "publication": null | {   // 🏢 チーム/企業アカウント（ある場合）
        "id": ...,
        "name": "...",
        "display_name": "...",
        "avatar_small_url": "...",
        "avatar_url": "...",
        "pro": boolean,
        "avatar_registered": boolean
      }
    },
    ...
  ]
}
```


# 参考文献
- https://qiita.com/7mpy/items/4f037e22385635a5c8ce
- 