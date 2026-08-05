---
title: "Voice to Text for Claude Code"
date: 2026-06-23
author: Zach Roth
topic: voice-coding
layout: post
excerpt: "Claude Code takes natural-language prompts all day, and typing them is the bottleneck. Here's how I dictate prompts straight into Claude Code with local, GPU-fast voice-to-text."
og_image: og-image.png
---

> **TL;DR:** Claude Code runs on natural-language prompts, and typing them is the slow part. Push-to-talk dictation fixes it: hold a key, describe what you want, release, and a cleaned-up prompt lands at your cursor in the terminal, transcribed locally on your GPU in under a second. Setup takes five minutes, and it pairs with a screenshot hotkey for visual bugs.

## You're already talking to Claude Code in English

Claude Code doesn't want code from you. It wants intent. "Refactor this to use the new auth flow." "Add a test for the empty-cart case." "Why is this query slow?" You spend all day writing English sentences, and the better you get at prompting, the longer and more detailed those sentences become.

Which means the bottleneck stops being thinking. It becomes typing.

## The typing tax

A good Claude Code prompt is two or three sentences of context plus the actual ask. Type that out and you're looking at 15 to 30 seconds of keyboard time per prompt, dozens of times a day. It's not the typing speed that hurts. It's that you've already *said the whole thing in your head* and now you have to transcribe yourself.

Speaking it is roughly 3x faster than typing it, and it matches how the thought arrived.

## Hold a key, speak your prompt

That's the whole interaction. With Invoke running, you hold a hotkey, say your prompt out loud, and release. It transcribes locally on your GPU and pastes the text right into the Claude Code terminal at your cursor. Sub-second. You keep your hands on the keyboard for the hotkey and never touch the mouse.

No window switching, no separate dictation box, no "send to clipboard then paste." It lands where you're already working.

## What a dictated prompt actually looks like

What I say, holding the key (verbatim, filler and all):

> "okay so the webhook handler is swallowing errors, uh, if the signature check throws we just return 200 anyway, can you make it return a 401 on bad signatures and log the payload id, and add a test for the tampered-signature case"

What lands in the Claude Code prompt after the reformatter:

```
Fix error handling in the webhook handler:
1. Return 401 (not 200) when signature verification throws
2. Log the payload ID on rejection
3. Add a test covering the tampered-signature case
```

Eight seconds of talking, and the structured version is better than what I'd have typed, because speaking doesn't tempt you to abbreviate. I went deeper on why spoken prompts beat typed ones in [vibe coding with voice](/learn/vibe-coding-with-voice/).

## Why the reformatter matters here specifically

Raw dictation has filler: "um," "like," restarts, "actually no, do the other thing." For most apps that's fine. For a Claude Code prompt, a cleaner input gets you a cleaner result.

Invoke's reformatter cleans that up *and* uses your project context. It reads your `CLAUDE.md`, `package.json`, and git history, so it understands the codebase you're in. Say "wire the post endpoint to the user off table" and it knows you meant the **auth** table, because it can see your schema. You get a tight, correct prompt instead of a transcript of you thinking out loud.

There's a dedicated **claude-code prompt mode** that formats output for the CLI specifically, alongside modes for Cursor, Windsurf, Copilot, and Codex, plus commit-message and PR-description modes. Hold the key, describe what you changed, and get a conventional commit out the other end.

{% include cta.html %}

## Local means your code context stays yours

This is the part that matters when you're dictating about a private codebase. Invoke transcribes on your machine. Your audio never gets uploaded to a transcription service. The prompts you speak about your proprietary code don't leave your computer. For anyone under an NDA or working on something unreleased, that's not a nice-to-have.

## The other half: screenshots

Half my Claude Code prompts start with an image, because a screenshot of a broken layout beats a paragraph describing it. Terminals make image paste miserable ([here's every method that works](/learn/claude-code-attach-image/)), so Invoke bundles the fix: snip with Win+Shift+S, press the image hotkey, and the saved PNG's path is pasted into the terminal. Then hold the dictation key and *say* the bug report.

Snip, click, speak. A complete bug report with a repro image in under ten seconds. The full workflow is in [pasting screenshots into the Claude Code terminal](/learn/screenshot-paste-claude-code-terminal/), and if you're wondering what Claude Code can even do with images, [quite a lot](/learn/can-claude-code-see-images/).

## Setup

1. [Download Invoke](/download/) and run the installer (Windows).
2. Pick a hotkey in the tray. I use `Ctrl+Shift+D`, mouse-button bindings work too.
3. Optional: connect the reformatter to Claude CLI, OpenRouter, or a local Ollama model.
4. Open Claude Code, hold the key, talk. The prompt appears in the terminal.

It works the same way for Cursor and any other tool. I wrote up the [Cursor voice dictation](/learn/voice-dictation-cursor-ai/) setup separately, and the bigger picture in [how I dictate code all day](/learn/how-i-dictate-code-all-day/).

## What about accuracy on technical vocabulary

Whisper handles "JWT," "PostgreSQL," and "kubectl" better than any general dictation engine, and the reformatter catches what it misses because it can see your codebase: "the user off table" becomes `auth` because your schema says so. For project-specific jargon (internal service names, weird acronyms), custom vocabulary entries pin the spelling. If you've been burned by Windows Voice Typing turning "FastAPI" into "fast a p i," [this comparison](/learn/best-voice-dictation-windows-developers/) covers why Whisper-based tools are in a different league.

## Try it

7-day free trial, no credit card, all features on. [Download here](/download/). If you dictate into Claude Code for a week and it doesn't stick, it cost you nothing.
