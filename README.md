# NaviQue Score — 公開サイト

伊東ロゲイニング「ナビクエ」得点集計アプリ **NaviQue Score** の配布用サイトです。

| パス | 中身 |
|---|---|
| `/` | ランディングページ（LP） |
| `/entry.html` | 参加者申し込みフォーム（33 チームの氏名を入れて、アプリに読み込める CSV を書き出す） |
| `/app/` | Web 版アプリ（Flutter Web ビルド） |
| `/download/` | Android APK（arm64-v8a / armeabi-v7a） |

- LP のソース: https://github.com/masaharu63-a11y/navique-score の `docs/lp/`
- アプリのソース: 同上（`lib/`）
- Android パッケージ: `com.naviquescore.score`

このリポジトリはビルド済みの静的ファイルだけを置いています（GitHub Pages で配信）。
