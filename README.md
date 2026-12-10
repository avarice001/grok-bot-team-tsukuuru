# Grok bot チームツクール / Grok Bot Team Tsukuuru

Grok BotやローカルLLMのチーム構成を、ブラウザ上で設計・可視化するためのツールです。
A browser-based tool for designing and visualizing Grok Bot / local LLM team structures.

> **非公式ツールです。** Grok / xAI の公式製品ではありません。
> **Unofficial tool.** This is not an official Grok / xAI product.
>
> このツールは **Muse**（MetaのパーソナルAIエージェント）に作ってもらいました。
> This tool was built with **Muse**, Meta's personal AI agent.

## 何ができるか / What it does

- BotやローカルLLMを相関図に置き、「やり取りの線」で指示・報告・受け渡しの関係を表す
- Botごとに役割・ルール・禁止事項・ルーチン・担当タスク・アクセス先・スクリプト・スキルを書ける
- 組織図・ER図・スキル一覧に切り替えて確認できる
- チーム一覧・ボット一覧から複数チームを切り替え、未配属Botを配属できる
- 1週間のトークン総量に対する、各Botの1日あたり使用量目安をバーで表示
- 「設計図を出力する」で、チーム名＋バージョンの設計ファイルを出力できる
- 「今の状態を同期」と「説明書」の子が図の中を動き回る
- 日本語 / English 切り替え、色テーマ（デフォルト / ダーク / 青みのあるグレー / アイボリー）

- Place bots and local LLMs on a relationship diagram and draw interaction lines for instructions, reports, and handovers
- Write each bot's role, rules, prohibitions, routines, tasks, access scope, scripts, and skills
- Switch between relationship, organization, ER, and skill views
- Manage multiple teams; assign unassigned bots from the bot list
- See each bot's estimated daily token usage against the weekly total
- Export a design file named with the team name and version
- Japanese / English UI and color themes

## 使い方 / How to use

1. `index.html` をブラウザで開く（サーバー不要）
2. 「BOTを追加」でBotを作り、ボット一覧からチームへ配属する
3. Botをダブルクリック（スマホは長押し）して「やり取りの線」を設定する
4. Botをクリックすると右側に詳細が出る。プロフィールから役割・ルール・スキルなどを編集する
5. 図の中の右下「設計図を出力する」で設計ファイルを出力し、指示役のBotに渡す
6. 使い方が分からない時は、図の中の「説明書」の子をクリックする

1. Open `index.html` in a browser (no server needed)
2. Add bots and assign them to a team from the bot list
3. Double-click a bot (long-press on mobile) to set interaction lines
4. Click a bot to see details; edit role, rules, and skills from its profile
5. Export the design file from the bottom-right of the diagram and hand it to your coordinator bot
6. Click the "Manual" character in the diagram if you get stuck

## 注意 / Notes

- **データは基本このブラウザに保存されます。** 別の端末やブラウザへ渡す時は、設定の中の「データを端末に保存」でファイルに出力し、移し先で設定の「端末から読み込む」から読み戻してください。
- **機密情報（パスワード・APIキー等）はこのツールに載せないでください。**
- **同期は「同期した時点の状態」だけを可視化するものです。** 常時同期はしませんし、このツールからGrok Botを直接操作することもできません。
- **トークン量はあくまで目安です。** 実際の使用量とは違います。
- **外部から追加するスキルは注意してください。** スキルは他人の指示とプログラムです。追加前に警告を確認し、内容を点検してください。
- **サポートや要望対応は約束しません。** 質問・要望への返信や修正対応は保証されません。自己責任でご利用ください。

- **Data is stored in this browser by default.** To move it, export a file from Settings and load it on the other device/browser.
- **Never put secrets (passwords, API keys, etc.) into this tool.**
- **Sync only visualizes the state at the moment of syncing.** It is not live sync, and this tool cannot directly control Grok Bot.
- **Token amounts are estimates only.**
- **Be careful with externally added skills.** A skill is someone else's instructions and code; check the warning and review the contents first.
- **No support or feature-request handling is promised.** Use at your own risk.

## ライセンス / License

MIT License. See [LICENSE](LICENSE).
