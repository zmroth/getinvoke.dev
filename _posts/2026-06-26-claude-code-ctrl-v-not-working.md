---
title: "Ctrl+V Not Working in Claude Code: Why Paste Fails"
date: 2026-06-26
author: Zach Roth
topic: voice-coding
layout: post
excerpt: "You press Ctrl+V in Claude Code and nothing happens, or you get plain text instead of your screenshot. Here is what's actually eating the paste and how to get around it."
og_image: og-image.png
faq:
  - q: "Why does Ctrl+V do nothing in Claude Code?"
    a: "Your terminal is most likely grabbing the keystroke first. Windows Terminal and other emulators bind Ctrl+V to their own paste command, so Claude Code never receives the key."
  - q: "How do I tell if my terminal is stealing the keystroke?"
    a: "Paste text instead of an image. If text pastes fine but images are ignored, the terminal is intercepting Ctrl+V and doing a text-only paste."
  - q: "What do I press on WSL?"
    a: "Alt+V. Run `claude update` first, then snip and press Alt+V, which reads the Windows clipboard image directly instead of going through the broken path."
  - q: "Why doesn't Cmd+V work in Claude Code on a Mac?"
    a: "Claude Code binds paste to Ctrl+V on every platform, Mac included. Outside iTerm2, Cmd+V just does a plain text paste and finds nothing to paste."
  - q: "How do I paste a screenshot if Ctrl+V never works?"
    a: "Don't paste it. Give Claude Code a file path, like `Look at /home/zach/screenshots/bug.png and tell me why the button is misaligned`. That works in WSL, [over SSH](/learn/claude-code-paste-image-ssh/), and inside tmux."
  - q: "Ctrl+V won't paste plain text either. What now?"
    a: "Try right-click or Shift+Insert, since some terminals only paste that way. Also check that the pane has focus, and break very large pastes into smaller pieces."
---

> **TL;DR:** Ctrl+V usually fails in Claude Code because your terminal grabs the keystroke before Claude Code sees it, or because your screenshot is on a clipboard Claude Code can't reach. On WSL, update Claude Code and try **Alt+V**. On Mac, it's **Ctrl+V**, never Cmd+V. When nothing works, save the image and give Claude Code the file path. That path always works. [Invoke](/download/) turns it into one hotkey: snip, press the key, the path lands in your terminal. Free for 7 days.

## First, what kind of paste is failing?

"Ctrl+V not working" splits into two cases, and they have different causes:

- **Text won't paste.** You're trying to paste a chunk of text and nothing shows up.
- **An image won't paste.** You snipped a screenshot and Ctrl+V does nothing, or you get an error.

The image case is by far the more common complaint, so most of this is about that. The last section covers text.

## Fix 1: Your terminal is stealing Ctrl+V

This is the big one. Windows Terminal, and plenty of other emulators, bind Ctrl+V to their own paste command. When you press it, the terminal handles the keystroke itself and Claude Code never receives it. The screenshot never gets a chance.

You can confirm this fast: if Ctrl+V pastes *text* fine but ignores *images*, your terminal is intercepting the key and doing a text-only paste.

Two ways out:

1. Rebind the terminal's paste shortcut so the key reaches Claude Code.
2. Skip the keystroke entirely and use a file path (fix 4). Honestly, this is what I do.

## Fix 2: On WSL, update and press Alt+V

If you're in WSL, your screenshot lives on the Windows clipboard, and for a long time the image arrived across the WSL boundary in a format Claude Code couldn't decode. A 2026 release added a dedicated shortcut for exactly this.

```
claude update
```

Then snip and press **Alt+V** instead of Ctrl+V. Alt+V reads the Windows clipboard image directly. If your Claude Code predates that release, this is very likely your whole problem.

## Fix 3: On Mac, use Ctrl+V, not Cmd+V

Claude Code binds paste to Ctrl+V on every platform, Mac included. Muscle memory says Cmd+V on a Mac, but outside iTerm2 that just does a plain text paste and finds nothing to paste. Press Ctrl+V and most Mac cases resolve instantly.

{% include cta.html variant="screenshot" %}

## Fix 4: The paste that never fails

Stop pasting the image. Claude Code reads image files straight off disk, so hand it a path:

```
Look at /home/zach/screenshots/bug.png and tell me why the button is misaligned
```

No terminal keybinding to fight, no clipboard boundary to cross, no format to decode. Works in WSL, [over SSH](/learn/claude-code-paste-image-ssh/), inside tmux, everywhere Ctrl+V lets you down. If you want it fast rather than just reliable, [the one-hotkey screenshot-to-path workflow](/learn/screenshot-paste-claude-code-terminal/) is the version worth setting up.

The catch is the manual work: save the snip, find it, type the path. I got tired of doing that dozens of times a day, so [Invoke](/download/) does it in one hotkey. Snip with Win+Shift+S, press your image key, and the file path lands at your cursor in Claude Code. You never touch Ctrl+V again.

## When it's text that won't paste

If plain text won't paste either, check these:

- **Right-click paste.** Some terminals only paste on right-click or Shift+Insert, not Ctrl+V.
- **A huge paste is being blocked.** Some terminals warn or block very large clipboard contents. Paste in smaller pieces.
- **Focus.** Make sure the terminal pane actually has focus before you paste.

## Related reading

- [No image found in clipboard: every fix that works](/learn/claude-code-no-image-in-clipboard/)
- [How to attach images in Claude Code](/learn/claude-code-attach-image/)

{% include quick-answers.html %}

## The two-keystroke workflow

[Invoke](/download/) solves the paste problem for good. It's a [local Whisper dictation app](/learn/whisper-desktop-app-windows/) that runs on Windows and on M-series Macs. Snip, one hotkey, path in place. Then hold a key and speak your prompt: describe the bug out loud, release, and it lands in Claude Code. Local Whisper on your GPU, Windows and Mac, $49 once. [Free 7-day trial](/download/), no credit card.
