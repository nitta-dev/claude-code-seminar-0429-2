# 社内情報の横断検索ガイド

Cowork環境で、接続済みMCPツールを使って社内情報を横断検索する手順。

## 利用可能なソースの確認

実行前に、利用可能なMCPツールを確認する。ツールが見つからないソースはスキップする。

| ソース | 対応MCPツール |
|--------|-------------|
| Slack | `slack_search_public_and_private`, `slack_read_channel`, `slack_read_thread` |
| Gmail | `gmail_search_messages`, `gmail_read_message`, `gmail_read_thread` |
| Googleカレンダー | `gcal_list_events`, `gcal_get_event` |

## 検索の実行ルール

### 並列実行

全ソースへの検索を同時に実行する。1つのソースの完了を待たず、すべて並列で呼び出す。

### 表記揺れ対策

検索キーワードは複数パターンで検索する：
- 正式名称: 「株式会社〇〇」
- 略称: 「〇〇」
- 英語表記: 「xxxx」
- ドメイン名: 「xxxx.co.jp」（Gmail検索時に有効）

### ソース別の検索方法

**Slack:**
- `slack_search_public_and_private` でキーワード検索
- `from:` `in:` `after:` `before:` 等のフィルターを活用
- 専用チャンネルがあればそのチャンネルの直近投稿も確認
- スレッドの詳細は `slack_read_thread` で取得

**Gmail:**
- `gmail_search_messages` でキーワード・送信者・日付範囲で検索
- 会社名だけでなくドメイン名（`from:xxxx.co.jp`）でも検索
- メールの詳細は `gmail_read_message` で取得

**Googleカレンダー:**
- `gcal_list_events` で指定期間のイベントを取得
- 会社名・人名でフィルタリング
- 予定日時・参加者・場所を把握

## 結果の統合

### 重複排除
- 同じ情報がSlackとGmailの両方に出た場合、より詳細・権威のある方を採用
- 関連する結果はグループ化して表示

### 優先順位
- **鮮度**: 最新の情報を優先
- **権威性**: 公式メール > Slack会話（事実の確認時）、Slack議論 > メール（「何を話したか」の確認時）
- **完全性**: 文脈が多い方を優先

### 結果が見つからない場合
- 検索キーワードを広げて再検索を試みる
- 接続されていないソースがあればその旨を報告する
