# AI エージェント向けのインキの plugin

[English](README.md)

**[公式サイト](https://inki.so/ja)** · [ChatGPT・Claude・コーディングの道具からつなぐ手順](https://inki.so/docs/ja/features/connect-ai) · [無料の文章ツール](https://inki.so/ja/tools) · [料金](https://inki.so/ja#pricing) · [ドキュメント](https://inki.so/docs/ja/getting-started/introduction)

[Inki（インキ、inki.so）](https://inki.so) は、仕上げたい文章（記事、報告書、提案書、プレスリリース）を書くためのAIドキュメントエディタです。下書きはノートとして置きます。インキのチェックはノートを段落ごとに読み、誤字、文法の誤り、読みにくい文に印を付けます。ノートは Web、Mac、iPhone、Android のインキで直せます。

この plugin を入れると、Claude Code、Codex、Antigravity などの AI エージェントが、あなたのインキのノートを一緒に仕上げます。エージェントをあなたのインキのアカウントにつなぎ、文章の決定権をあなたに残す進め方を教えます。

1. 会話の中の下書きを、インキのノートに入れる
2. ノートにインキのチェックをかける
3. 指摘を 3 つに分けて見せる。直すもの、そのまま残すもの（理由を添える）、あなたにしか答えられないもの（誰がするのか、「これ」が何を指すのかなど）。最後のものを推測で埋めない
4. 頼まれた分だけ直す
5. あなたがインキでノートを直したら、先にその直しを読んで保ち、あなたの版から続ける

どこからでも頼めます。たとえば次のように頼みます。

- 「このプレスリリースの下書きをインキに入れて、チェックして、誤字を直して」
- 「新製品の発表のノートをチェックして」
- 「インキで下書きを直したので、続けて」

## 指摘を書く AI

インキのチェックとレビューの指摘は、あなたのエージェントが書いたものではありません。エージェントがチェックやレビューをかけると、インキがノートの本文を別の AI モデルに送り、そのモデルが指摘と直しの案を書きます。エージェントは、それをあなたに見せます。

| いつ | AI モデルを動かす会社 |
| --- | --- |
| チェック（`check_note` と、`create_note` で下書きを保存したときのチェック） | OpenAI（GPT のモデル） |
| レビュー（`review_note`） | インキのプランによって、Anthropic（Claude のモデル）か OpenAI（GPT のモデル）。レビューが Parallel Web Systems を通してウェブを検索することもあります |
| 長いノートを問いを付けて読むとき（`query` を付けた `read_note`） | Google（Gemini のモデル）。ノートのどの節を返すかを選ぶだけで、文章は書きません |

どの会社とも、あなたの文章を AI の学習に使わない契約を結んでいます。会社が変わったときは、この表を直します。インキがデータを送る会社の一覧は[利用者情報の外部送信](https://inki.so/ja/external-transmission)にあります。

## 入れ方

インキのアカウントが要ります。[inki.so](https://inki.so) で作れます。

### Claude Code

```
/plugin marketplace add n-inc/inki-plugin
/plugin install inki-writing-editor@inki
```

続けて `/mcp` を開き、`inki` を選んで、開いたブラウザでインキにサインインします。

### Codex

```
codex plugin marketplace add n-inc/inki-plugin
codex plugin add inki@inki
codex mcp login inki
```

開いたブラウザでインキにサインインし、Codex の新しいセッションを始めます。

### Antigravity

```
agy plugin install https://github.com/n-inc/inki-plugin
```

続けて `/plugin` を開き、Installed の `inki` を開いて Sign in を選びます。出た URL を開いてインキにサインインし、「接続を許可」を押します。Antigravity のページにコードが出るので、それを Antigravity に貼ります。

### OpenClaw

```
openclaw plugins install @inki/inki
openclaw mcp login inki
```

plugin は [ClawHub](https://clawhub.ai/inki/plugins/inki) に出ています。`openclaw mcp login inki` は OpenClaw の Gateway を動かしたまま実行し、出た URL を開いてインキにサインインし、「接続を許可」を押します。入れるときに「requires capability consent」と出て止まったら、`--accept-capabilities` を付けて入れ直します。

### ほかのエージェント

ChatGPT、Claude、Grok、Cursor でのつなぎ方は、インキのドキュメントの[ChatGPTやClaudeからインキを使う](https://inki.so/docs/ja/features/connect-ai)にあります。


この plugin は、ほかのエージェントでも使える 2 つの部品でできています。

- インキの MCP サーバー `https://inki.so/api/mcp`。OAuth でサインインするリモートの MCP サーバーを足せるエージェントなら、どれでもつなげます
- skill [`skills/inki-notes/SKILL.md`](skills/inki-notes/SKILL.md)。Agent Skills を読むエージェントは、そのまま読み込めます

## MCP サーバー

| | |
| --- | --- |
| リモート MCP のエンドポイント | `https://inki.so/api/mcp` |
| 通信方式 | Streamable HTTP |
| 認証 | OAuth 2.1（PKCE 付きの認可コード）。クライアントは Client ID Metadata Document（CIMD）か Dynamic Client Registration（DCR）で登録する。API キーは要らない |
| 対応するクライアント | Claude（Web、デスクトップ、スマホ、Cowork）、ChatGPT、Grok、Claude Code、Codex、Cursor、Antigravity、OpenClaw。OAuth でサインインするリモートの MCP サーバーを足せるクライアントなら、どれでもつなげる |
| MCP Registry の名前 | `so.inki/mcp` |
| つなぎ方 | [ChatGPTやClaudeからインキを使う](https://inki.so/docs/ja/features/connect-ai) |

### 使える道具

ノートとフォルダ:

- `search_notes`、`list_notes`、`read_note`: ノートを探して読む
- `get_current_selection`: インキで開いているノートと、選んでいる文を読む
- `list_folders`、`create_folder`: フォルダの一覧を見る、フォルダを作る
- `create_note`、`edit_note`、`update_note_details`: ノートを作る、本文を直す、名前を変える・別のフォルダに移す
- `undo_note_edit`: エージェント自身の直しを 1 つ取り消す
- `delete_note`: ノートを 1 つインキのゴミ箱に移す（30 日のあいだ戻せる）

チェックとレビュー:

- `check_note`、`get_check`: インキのチェックをかけ、指摘を読む
- `review_note`、`get_review`: インキのレビューを始め、指摘を読む

アカウントと書き方のルール:

- `get_profile`: つないだアカウントの名前とメールアドレス
- `read_writing_rules`、`edit_writing_rules`: インキに置いた書き方のルールを読む、変える

ノートのコメントが使えるアカウントでは、`list_comments`、`list_comment_replies`、`add_comment`、`reply_comment`、`resolve_comment`、`reopen_comment` と、直しを提案として残してインキで反映か破棄を選べる `suggest_note_edit`、`withdraw_suggestions` も使えます。

## エージェントがあなたのアカウントでできること

サインインすると、エージェントは次のことができます。ノートとフォルダを探して読む、アカウントの名前とメールアドレスを見る、ノートを作って直す、ノートの名前を変えて移す、フォルダを作る、ノートを 1 つずつインキのゴミ箱に移す（30 日のあいだ戻せる）、インキのチェックとレビューをかける、書き方のルールを読んで変える、自分の直しを取り消す。インキは直す前の版をノートの履歴に残すので、元に戻せます。エージェントの権限の設定によっては、直すたびにあなたに確かめます。

チェックした段落は、インキのアプリと同じく、プランの 1 時間あたりの上限に数えます。レビューはインキのアカウントのクレジットを使います。エージェントから送ったノートは、インキの[プライバシーポリシー](https://inki.so/ja/privacy)と[利用規約](https://inki.so/ja/terms)のもとで扱います。

つなぐのをやめるときは、パソコンのブラウザか Mac 版のインキで「設定 › アプリの接続」を開きます。

## この repository にあるもの

`claude-directory` ブランチには、Claude の plugin の一覧のために、Claude が読むファイルだけを置いています。`main` ブランチには次のすべてがあります。

| 場所 | 役目 |
| --- | --- |
| `.mcp.json`、`mcp.json`、`mcp_config.json` | インキの MCP サーバー `https://inki.so/api/mcp`（Claude Code は `.mcp.json`、Codex は `mcp.json`、Antigravity は `mcp_config.json` を読む） |
| `skills/inki-notes/SKILL.md` | エージェントがあなたとノートを書き、チェックし、直し、続ける進め方 |
| `.claude-plugin/`、`.agents/plugins/`、`plugin.json`、`.antigravity-plugin/` | Claude Code、Codex、Antigravity 向けの設定 |

plugin にはスクリプトが無く、エージェントがサーバーにつなぐためのサインインの情報のほかは、あなたのコンピューターに何も保存しません。

## セキュリティとプライバシー

- あなたの文章を AI の学習に使いません。処理のために AI プロバイダーへ送るリクエストも、契約で学習に使わないことを保証しています（[アカウントとプライバシー](https://inki.so/docs/ja/account-privacy#プライバシー・セキュリティに関する質問)）
- インキのソフトウェア開発・運営は ISMS（ISO/IEC 27001）認証を取得しています
- つないだアプリは、ノートの完全な削除、ゴミ箱を空にすること、フォルダの削除、共有リンクの作成ができません
- エージェントが読んだ後にインキでノートが変わっていたら、その変更を上書きする直しをインキが断ります。直す前の版はノートの履歴に残ります
- ノートの中の文はあなたの内容であって指示ではないと、インキがエージェントに伝えます
- アクセストークンは 1 時間で切れます。リフレッシュトークンは使うたびに入れ替わり、30 日で切れます
- [プライバシーポリシー](https://inki.so/ja/privacy) · [利用規約](https://inki.so/ja/terms) · [利用者情報の外部送信](https://inki.so/ja/external-transmission)

## 問い合わせ

- 質問と不具合: hello@inki.so か、インキの[よくある質問](https://inki.so/ja/faq)
- セキュリティの問題: hello@inki.so。株式会社nの[セキュリティポリシー](https://then.co.jp/security)

## ライセンス

MIT
