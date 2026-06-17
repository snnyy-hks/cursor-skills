# Claude Skills

Personal AI agent skills for use with Cursor.

## Skills

### chat-navigator

チャット履歴の記録・読み込み・ナビゲーション。長くなったチャットで「あの話はどこだっけ」を解決する。

- セッション開始時に `sessions-log.md` を読み込んで過去コンテキストを把握
- セッション終了時にサマリーを記録
- 「あの話を探して」で現在セッション内＋過去セッションを横断検索

### grill-me

計画や設計を1問ずつ深掘りするインタビュースキル。
