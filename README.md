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
- 組織図・ER図・スキル一覧に切り替えて確認できる。組織図では「人事移動」でBotが揺れて、ドラッグで階層を移動できる
- チーム一覧・ボット一覧から複数チームを切り替え、未配属Botを配属できる
- 1週間のトークン総量に対する、各Botの1日あたり使用量目安をバーで表示
- 「設計図を出力する」で、チーム名＋バージョンの設計ファイルを出力できる
- 「確認」「説明書」「分析」の子が図の中を動き回る
  - 確認：バージョンとチームの要約を表示し、ツールの更新も確認する
  - 説明書：使い方を開く
  - 分析：指示書ファイルを出力してGrok Botへ渡し、返事ファイルを入れると今のチームの姿が図に反映される。2回目からは変わった分だけ送るので、トークンの負担が小さくなる
- デモチームが3つ入っている（マーケティング／コーディング／営業）
- スマホ向けレイアウト：下部のスクロールできるタスクバー、押した場所から飛び出る詳細パネル、図の中のチーム一覧・ボット一覧ボタン
- 日本語 / English 切り替え、色テーマ（デフォルト / ダーク / 青みのあるグレー / アイボリー）

- Place bots and local LLMs on a relationship diagram and draw interaction lines for instructions, reports, and handovers
- Write each bot's role, rules, prohibitions, routines, tasks, access scope, scripts, and skills
- Switch between relationship, organization, ER, and skill views. In the org chart, "Personnel Move" makes bots wiggle so you can drag them between tiers
- Manage multiple teams; assign unassigned bots from the bot list
- See each bot's estimated daily token usage against the weekly total
- Export a design file named with the team name and version
- Three characters wander the diagram: Check (version and team summary, plus update check), Manual (how to use), and Analysis (hand the instruction file to a Grok Bot and load its reply file to reflect the current team; later rounds send only the diff)
- Three demo teams are included (marketing / coding / sales)
- Smartphone layout: a scrollable bottom taskbar, a detail panel that pops out from where you tapped, and team/bot list buttons inside the diagram
- Japanese / English UI and color themes

## 使い方 / How to use

1. `index.html` をブラウザで開く（サーバー不要）。最初は相関図で開く
2. 「BOTを追加」でBotを作り、ボット一覧からチームへ配属する
3. Botを選んで「やり取りの線」を設定する。線をクリックすると編集できる
4. Botをクリックすると詳細が出る。プロフィールから役割・ルール・スキルなどを編集する
5. 右下の「設計図を出力する」で設計ファイルを出力し、Botに渡す。渡されたBotが内容を確認して、設計図通りのチームを組み立てる
6. 今のチームを図に反映したい時は、「分析」の子をクリックして指示書ファイルを出力し、Grok Botへ渡す。返事ファイルを分析のポップアップに入れると、差分を確認して反映できる
7. 使い方が分からない時は、図の中の「説明書」の子をクリックする

1. Open `index.html` in a browser (no server needed). It starts on the relationship diagram
2. Add bots and assign them to a team from the bot list
3. Select a bot and set interaction lines; click a line to edit it
4. Click a bot to see details; edit role, rules, and skills from its profile
5. Export the design file from the bottom-right and hand it to a bot; the bot checks it and builds the team as designed
6. To reflect your current team, click the Analysis character, export the instruction file, and hand it to a Grok Bot. Load its reply file in the Analysis popup to preview and apply the diff
7. Click the "Manual" character in the diagram if you get stuck

## 注意 / Notes

- **データは基本このブラウザに保存されます。** 別の端末やブラウザへ渡す時は、設定の中の保存で本ツールの設定データをファイルに出力し、移し先で設定の読み込みから読み戻してください。
- **機密情報（パスワード・APIキー等）はこのツールに載せないでください。**
- **「確認」はツール内に入っているチーム状態の確認用です。** 実働Grok Botへ自動で問い合わせるものではありません。実際のチームの取り込みは「分析」のファイル受け渡しで行います。このツールからGrok Botを直接操作することもできません。
- **トークン量はあくまで目安です。** 実際の使用量とは違います。
- **外部から追加するスキルは注意してください。** スキルは他人の指示とプログラムです。追加前に警告を確認し、内容を点検してください。
- **サポートや要望対応は約束しません。** 質問・要望への返信や修正対応は保証されません。自己責任でご利用ください。

- **Data is stored in this browser by default.** To move it, export this tool's settings data from Settings and load it on the other device/browser.
- **Never put secrets (passwords, API keys, etc.) into this tool.**
- **"Check" only shows the team state entered in this tool.** It does not query a running Grok Bot. Importing the real team is done through the Analysis file exchange, and this tool cannot directly control Grok Bot.
- **Token amounts are estimates only.**
- **Be careful with externally added skills.** A skill is someone else's instructions and code; check the warning and review the contents first.
- **No support or feature-request handling is promised.** Use at your own risk.

## ライセンス / License

MIT License. See [LICENSE](LICENSE).
