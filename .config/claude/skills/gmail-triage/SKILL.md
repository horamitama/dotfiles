---
name: gmail-triage
description: "Sorts the user's Gmail inbox automatically — archives promotional/marketing mail and labels work, financial, and engineering-related mail into 仕事/金融/開発. Use when the user asks to sort, triage, clean up, or organize their Gmail inbox, or when running the scheduled Gmail triage task. Never deletes anything, only archives (removes INBOX label) or adds labels."
---

# Gmail 自動仕分け

受信箱に溜まる営業・広告メールを自動でアーカイブし、仕事・金融・開発関連のメールにラベルを付けて見つけやすくする。**削除は一切行わない**（アーカイブのみ、検索すれば常に見つかる）。

## 必要なツール

`mcp__claude_ai_Gmail__*` ツール群。デフォルトで deferred の場合は先にロードする:
`ToolSearch("select:mcp__claude_ai_Gmail__search_threads,mcp__claude_ai_Gmail__label_thread,mcp__claude_ai_Gmail__unlabel_thread,mcp__claude_ai_Gmail__list_labels")`

ラベルIDは事前に作成済み（`list_labels` で確認できる）:
- 仕事
- 金融
- 開発

もし存在しなければ `create_label` で同名・同色見当で作成してから進める（色は仕事=青, 金融=緑, 開発=紫が初期設定）。

## 手順

### 1. 広告・営業メールをアーカイブ

```
search_threads(query: "category:promotions in:inbox", pageSize: 50)
```

ヒットしたスレッド全部に対して `unlabel_thread(threadId, labelIds: ["INBOX"])` でアーカイブする（削除ではない。既読/未読状態はいじらない）。`nextPageToken` がある限り繰り返す。1回の実行で数百件に達することがあるので、淡々と繰り返す。

スター付き(`is:starred`)や重要マーク付き(`is:important`)のメールは誤ってアーカイブしないよう、クエリに `-is:starred` を付けて除外する:
```
category:promotions in:inbox -is:starred
```

### 2. 送信者ベースでラベル付け

以下の各カテゴリについて、「該当する送信者 AND まだそのラベルが付いていない」メールを検索してラベルを付ける。付けるだけで、受信箱からは外さない(INBOXラベルはそのまま)。

**金融** (`label:"金融"` が無いものに付与):
```
(from:sbisec.co.jp OR from:"エポスカード" OR from:"三井住友カード" OR from:"楽天カード" OR from:moneyforward.com OR from:"りそな銀行") -label:金融
```

**仕事** (`label:"仕事"` が無いものに付与):
```
(from:anpikakunin.com OR from:"転職サイトGreen" OR from:"Findy Freelance" OR from:"Workship" OR from:chatwork.com OR from:paiza.jp) -label:仕事
```

**開発** (`label:"開発"` が無いものに付与):
```
(from:github.com OR from:zenn.dev OR from:connpass.com OR from:atcoder.jp OR from:"TECH PLAY" OR from:qiita.com) -label:開発
```

それぞれヒットしたスレッドに `label_thread(threadId, labelIds: ["<該当ラベルID>"])` を実行する。`list_labels` で得た `labelId`（例: `Label_1` = 仕事）を使う。

このリストは暫定版。処理のたびに「どのカテゴリにも入らなかったが明らかに仕事/金融/開発っぽい送信者」が見つかったら、このSKILL.mdの該当クエリに追記してよい(例: 新しいクレジットカード会社、新しい取引先など)。判断に迷うものは何もせず残す。

### 3. それ以外

Primary/Personal/Social カテゴリで上記ルールに当てはまらないメールには一切手を出さない。人が見て判断する。

## 完了報告

実行結果を短く:
- アーカイブした件数
- 仕事/金融/開発に付けたラベル件数

ユーザーに通知を送る必要はない(通知なしの合意済み)。スケジュール実行時は特に何も報告せず静かに終わってよい。
