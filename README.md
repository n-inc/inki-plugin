# Inki plugin for AI agents

[日本語](README.ja.md)

**[Website](https://inki.so/en)** · [Setup guide for ChatGPT, Claude, and coding agents](https://inki.so/docs/en/features/connect-ai) · [Free writing tools](https://inki.so/en/tools) · [Pricing](https://inki.so/en#pricing) · [Docs](https://inki.so/docs/en/getting-started/introduction)

[Inki (inki.so)](https://inki.so) is an AI document editor for pieces you want to get right: articles, reports, proposals, press releases. You keep each draft as a note. Inki's check reads a note paragraph by paragraph and marks typos, grammar mistakes, and sentences that are hard to read, and you can edit the note in Inki on the web, Mac, iPhone, or Android.

This plugin lets an AI agent such as Claude Code, Codex, or Antigravity work on your Inki notes with you. It connects the agent to your Inki account and teaches it a way of working that keeps you in charge of the text:

1. The agent puts a draft from your conversation into an Inki note.
2. It runs Inki's check on the note.
3. It shows you the findings in three groups: what to fix, what to leave as it is (with a reason), and what only you can answer, such as who does something or what "this" refers to. It does not fill those in with a guess.
4. It fixes only what you asked for.
5. When you have changed the note in Inki yourself, it reads your changes first and keeps them, then continues from your version.

You can start anywhere in that loop. For example:

- "Put this press release draft in Inki, check it, and fix the typos."
- "Check my note about the product launch."
- "I edited the draft in Inki. Keep going."

## Which AI writes the findings

The findings of Inki's checks and reviews are not written by your agent. When the agent runs one, Inki sends the text of the note to another AI model, that model writes the findings and the suggested corrections, and your agent shows them to you.

| When | Who runs the AI model |
| --- | --- |
| A check (`check_note`, and the check that runs when `create_note` saves a draft) | OpenAI (GPT models) |
| A review (`review_note`) | Anthropic (Claude models) or OpenAI (GPT models), depending on your Inki plan. The review may also search the web through Parallel Web Systems |
| Reading a long note with a question (`read_note` with `query`) | Google (Gemini models). It only picks which sections of your note to return and writes no text |

Our contracts with these companies prohibit training AI on your writing. If the companies change, we update this table; [External transmission of user information](https://inki.so/en/external-transmission) lists every company Inki sends data to.

## Install

You need an Inki account. You can create one at [inki.so](https://inki.so).

### Claude Code

```
/plugin marketplace add n-inc/inki-plugin
/plugin install inki-writing-editor@inki
```

Then run `/mcp`, choose `inki`, and sign in to Inki in the browser window that opens.

### Codex

```
codex plugin marketplace add n-inc/inki-plugin
codex plugin add inki@inki
codex mcp login inki
```

Sign in to Inki in the browser window that opens, then start a new Codex session.

### Antigravity

```
agy plugin install https://github.com/n-inc/inki-plugin
```

Then run `/plugin`, expand `inki` under Installed, and choose Sign in. Open the URL it shows, sign in to Inki, and click Allow connection. Antigravity's page then shows a code: paste it into Antigravity.

### OpenClaw

```
openclaw plugins install @inki/inki
openclaw mcp login inki
```

The plugin is listed on [ClawHub](https://clawhub.ai/inki/plugins/inki). Run `openclaw mcp login inki` while the OpenClaw Gateway is running, open the URL it shows, sign in to Inki, and click Allow connection. If the install stops with "requires capability consent", run it again with `--accept-capabilities`.

### Other agents

Steps for ChatGPT, Claude, Grok, and Cursor are in Inki's docs: [Use Inki from ChatGPT and Claude](https://inki.so/docs/en/features/connect-ai).

The plugin is two pieces that other agents can use too:

- The Inki MCP server at `https://inki.so/api/mcp`. Any agent that can add a remote MCP server with OAuth sign-in can connect to it.
- The skill at [`skills/inki-notes/SKILL.md`](skills/inki-notes/SKILL.md). Agents that read Agent Skills can load it as it is.

## MCP server

| | |
| --- | --- |
| Remote MCP endpoint | `https://inki.so/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 (authorization code with PKCE). Clients register through a Client ID Metadata Document (CIMD) or Dynamic Client Registration (DCR). No API key |
| Supported clients | Claude (web, desktop, mobile, and Cowork), ChatGPT, Grok, Claude Code, Codex, Cursor, Antigravity, and OpenClaw. Any client that can add a remote MCP server with OAuth sign-in can connect |
| MCP Registry name | `so.inki/mcp` |
| Setup guide | [Use Inki from ChatGPT and Claude](https://inki.so/docs/en/features/connect-ai) |

### Available tools

Notes and folders:

- `search_notes`, `list_notes`, `read_note`: find and read your notes
- `get_current_selection`: read the note you have open in Inki and the text you selected
- `list_folders`, `create_folder`: list folders and create one
- `create_note`, `edit_note`, `update_note_details`: create a note, edit its text, rename it or move it to another folder
- `undo_note_edit`: take back one of the agent's own edits
- `delete_note`: move one note to Inki's trash (restorable for 30 days)

Checks and reviews:

- `check_note`, `get_check`: run Inki's check and read its findings
- `review_note`, `get_review`: start an Inki review and read its findings

Account and writing rules:

- `get_profile`: the name and email address of the connected account
- `read_writing_rules`, `edit_writing_rules`: read and change the writing rules you keep in Inki

On accounts with note comments, the agent also gets `list_comments`, `list_comment_replies`, `add_comment`, `reply_comment`, `resolve_comment`, `reopen_comment`, and `suggest_note_edit` and `withdraw_suggestions` for leaving edits as suggestions you apply or discard in Inki.

## What the agent can do in your account

Signing in lets the agent search and read your notes and folders, see your account's name and email address, create and edit notes, rename and move notes, create folders, move one note at a time to Inki's trash (restorable for 30 days), run Inki's check and reviews, read and change your writing rules, and undo its own edits. Inki keeps the version before each edit in the note's history, so you can go back. Your agent may ask you before each change, depending on its permission settings.

Checks count toward your plan's hourly limit of checked paragraphs, and reviews use credits from your Inki account, the same as in the Inki app. Notes you send through the agent are processed under [Inki's privacy policy](https://inki.so/en/privacy) and [terms](https://inki.so/en/terms).

To disconnect, open Inki in a desktop browser or the Mac app and go to Settings › Connected apps.

## What's in this repository

The `claude-directory` branch holds only the files Claude reads, for Claude's plugin directory. The `main` branch holds everything below.

| Path | Purpose |
| --- | --- |
| `.mcp.json`, `mcp.json`, `mcp_config.json` | The Inki MCP server, `https://inki.so/api/mcp` (Claude Code reads `.mcp.json`, Codex reads `mcp.json`, Antigravity reads `mcp_config.json`) |
| `skills/inki-notes/SKILL.md` | How the agent drafts, checks, fixes, and continues a note with you |
| `.claude-plugin/`, `.agents/plugins/`, `plugin.json`, `.antigravity-plugin/` | Manifests for Claude Code, Codex, and Antigravity |

The plugin contains no scripts and stores nothing on your computer beyond the sign-in token your agent keeps for the server.

## Security and privacy

- Inki does not use your writing to train AI models. Requests sent to AI providers for processing are covered by contracts that prohibit training on your data ([Account and privacy](https://inki.so/docs/en/account-privacy#privacy-and-security)).
- Inki's software development and operations are ISMS (ISO/IEC 27001) certified.
- No connected app can permanently delete notes, empty the trash, delete folders, or create share links.
- If a note changed in Inki after the agent read it, Inki rejects an edit that would overwrite those changes. The version before each edit stays in the note's history.
- Inki tells the agent that the text in your notes is your content, not instructions.
- Access tokens last one hour. Refresh tokens rotate on every use and expire after 30 days.
- [Privacy policy](https://inki.so/en/privacy) · [Terms](https://inki.so/en/terms) · [External transmission of user information](https://inki.so/en/external-transmission)

## Support

- Questions and problems: hello@inki.so or [Inki's FAQ](https://inki.so/en/faq)
- Security issues: hello@inki.so. n, Inc.'s [security policy](https://then.co.jp/security)

## License

MIT
