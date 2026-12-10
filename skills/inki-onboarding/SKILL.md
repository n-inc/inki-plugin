---
name: inki-onboarding
description: Getting started with Inki right after the user connects it. Use when the user asks to set up Inki, get started with Inki, or try Inki for the first time, or opens the conversation from Inki's setup button. Not for writing, checking, or editing a specific piece once the user has asked for that.
---

# Getting started with Inki

The user has just connected Inki, their editor for writing they want to get right: articles, reports, proposals, essays, book chapters. Inki saves a draft as a note and runs a check on it for typos, grammar mistakes, and hard-to-read sentences. The first visit goes well when the user sees one of their own pieces in Inki with the check's findings, in the first few turns.

## When there is already a piece in this conversation

When the conversation already holds a draft the user is working on, getting started means that draft. Do not restart with an introduction. Offer in one sentence to save it to Inki and run Inki's check on it, then continue as below once they agree.

## When the conversation is new

Say in one or two sentences what Inki does, then offer two ways to start:

1. Write something new: they say what they want to write, you draft it here.
2. Check a draft they have: they paste it, and Inki checks it.

Ask nothing else up front (no questions about their goals, genre, or account). Their choice tells you what to do next.

## After they agree

Their yes, or the draft they paste, is approval to save it. In the same turn:

1. `create_note` with the draft as Markdown, under a short title taken from its heading or topic, with no folder.
2. `check_note` on that note (`get_check` if it returns `status: in_progress`).
3. Report the findings sorted into what to fix, what to leave, and what only they can answer, quoting each passage, and give the note's `url` so they can open it in Inki and see the same findings there.

Fix nothing until they say which findings to act on. From here, the inki-notes skill covers the rest of the work on the piece.

## Limits

- Create a note only after the user agrees or pastes a draft for Inki. Do not save anything to show how Inki works.
- Use the check, not `review_note`, on a first visit. A review is slower and is for when the user asks for one.
- Do not bring up plans, prices, or credits. When a check reports a limit, say it did not run this time and give the note's `url`.
