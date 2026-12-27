# Inki Writing Editor for Claude

[日本語](README.ja.md)

[Inki (inki.so)](https://inki.so/en) is an AI document editor for pieces you want to get right: articles, reports, proposals, press releases. You keep each draft as a note. Inki's check reads a note paragraph by paragraph and marks typos, grammar mistakes, and sentences that are hard to read, and you can edit the note in Inki on the web, Mac, iPhone, or Android.

This plugin lets Claude work on your Inki notes with you. It connects Claude to your Inki account and teaches it a way of working that keeps you in charge of the text:

1. Claude puts a draft from your conversation into an Inki note.
2. It runs Inki's check on the note.
3. It shows you the findings in three groups: what to fix, what to leave as it is (with a reason), and what only you can answer, such as who does something or what "this" refers to. It does not fill those in with a guess.
4. It fixes only what you asked for.
5. When you have changed the note in Inki yourself, it reads your changes first and keeps them, then continues from your version.

You can start anywhere in that loop. For example:

- "Put this press release draft in Inki, check it, and fix the typos."
- "Check my note about the product launch."
- "I edited the draft in Inki. Keep going."

You need an Inki account. You can create one at [inki.so](https://inki.so/en), and you sign in to Inki when Claude asks you to connect it.

## Which AI writes the findings

The findings of Inki's checks and reviews are not written by Claude in your conversation. When Claude runs one, Inki sends the text of the note to another AI model, that model writes the findings and the suggested corrections, and Claude shows them to you.

| When | Who runs the AI model |
| --- | --- |
| A check, including the one that runs when a draft is saved as a new note | OpenAI (GPT models) |
| A review | Anthropic (Claude models) or OpenAI (GPT models), depending on your Inki plan. The review may also search the web through Parallel Web Systems |
| Reading a long note with a question | Google (Gemini models). It only picks which sections of your note to return and writes no text |

Our contracts with these companies prohibit training AI on your writing. If the companies change, we update this table. [External transmission of user information](https://inki.so/en/external-transmission) lists every company Inki sends data to.

## What Claude can do in your account

Signing in lets Claude search and read your notes and folders, see your account's name and email address, create and edit notes, rename and move notes, create folders, move one note at a time to Inki's trash (restorable for 30 days), run Inki's check and reviews, read and change your writing rules, and undo its own edits. On accounts with note comments, it can also read, add, reply to, resolve, and reopen comments, and leave edits as suggestions you apply or discard in Inki. Claude may ask you before each change, depending on your permission settings.

- Claude cannot permanently delete notes, empty the trash, delete folders, or create share links.
- If a note changed in Inki after Claude read it, Inki rejects an edit that would overwrite those changes. The version before each edit stays in the note's history, so you can go back.
- Inki tells Claude that the text in your notes is your content, not instructions.
- The plugin contains no scripts. It talks only to Inki's own server.

Checks count toward your plan's hourly limit of checked paragraphs, and reviews use credits from your Inki account, the same as in the Inki app.

To disconnect, open Inki in a desktop browser or the Mac app and go to Settings › Connected apps.

## Privacy and support

Inki does not use your writing to train AI models. Notes you send through Claude are processed under [Inki's privacy policy](https://inki.so/en/privacy) and [terms](https://inki.so/en/terms). Inki's software development and operations are ISMS (ISO/IEC 27001) certified.

- [Setup guide](https://inki.so/docs/en/features/connect-ai)
- Questions, problems, and security issues: hello@inki.so or [Inki's FAQ](https://inki.so/en/faq)
