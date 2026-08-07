---
title: "Cursor Paste Image Not Working: Every Fix"
date: 2026-07-08
author: Zach Roth
topic: voice-coding
layout: post
excerpt: "You copied a screenshot, hit paste in Cursor, and nothing attached. Here is why it happens and every fix that works, from the chat pane to the integrated terminal."
og_image: og-image.png
faq:
  - q: "Why won't an image paste into the Cursor chat pane?"
    a: "You probably copied a file reference rather than image pixels, or the image is in a clipboard format Cursor can't read. Re-snip with Win+Shift+S on Windows or Cmd+Ctrl+Shift+4 on Mac and paste the fresh pixels."
  - q: "Can I paste a screenshot into Cursor's integrated terminal?"
    a: "No. Terminals handle paste as a text operation, so when the clipboard holds an image there's nothing to hand over. No keybinding fixes it; the image has to reach the CLI as a file path."
  - q: "What's the difference between copying a file and snipping?"
    a: "Right-clicking an image and choosing Copy puts a reference to the file on the clipboard, while snipping a region puts actual pixels there. Cursor's chat pane wants pixels."
  - q: "Does drag and drop work in Cursor?"
    a: "Yes. The chat pane accepts drag and drop, so dragging the image file from your file explorer onto the chat input sidesteps the clipboard entirely."
  - q: "How do I attach an image without pasting?"
    a: "Type `@` in the chat and point it at the image file, or use the attach button. That reads the file off disk, so clipboard format never matters."
  - q: "Why does paste fail on WSL or over SSH?"
    a: "The clipboard doesn't cross those boundaries cleanly. Use a file path on the machine where Cursor is actually reading files."
---

> **TL;DR:** If paste fails in the Cursor chat pane, you probably copied a file reference instead of image pixels, or the image is in a clipboard format Cursor can't read. Snip fresh with Win+Shift+S (or Cmd+Shift+4 on Mac) and paste again. If you're pasting into the integrated terminal, that won't work at all: terminals paste text, not images. The fix that never fails is to save the image and give Cursor the file path. [Invoke](/download/) does that in one hotkey.

## Two different paste problems in Cursor

People say "Cursor paste image not working" for two completely different situations, and they have different fixes. Sort out which one you're in first.

1. **The chat pane** (Cmd+L or Ctrl+L). This is Cursor's AI sidebar. It does accept images. When paste fails here, it's a clipboard format problem.
2. **The integrated terminal.** If you're running an agent CLI inside Cursor's terminal and trying to paste a screenshot into it, that's a terminal limitation, not a Cursor bug, and no keybinding fixes it. (Using Cursor's own terminal agent? [Cursor CLI has its own image guide](/learn/cursor-cli-paste-image/).)

## Fix 1: You copied a file, not pixels

This is the most common one. Right-clicking an image in your file explorer and choosing Copy puts a *reference to the file* on the clipboard. Snipping a region of your screen puts *actual pixels* on the clipboard. Cursor's chat pane wants pixels.

Re-snip the image directly:

- Windows: **Win+Shift+S**, drag a box, then paste into the chat.
- Mac: **Cmd+Ctrl+Shift+4** to snip to clipboard, then paste.

If the copied-file version failed, the freshly-snipped pixel version usually works.

## Fix 2: Drag the file in instead

The Cursor chat pane accepts drag and drop. If paste is being stubborn, skip it: drag the image file straight from your file explorer onto the chat input. This sidesteps the clipboard entirely, which is why it works when paste doesn't.

## Fix 3: You're pasting into the terminal

Here's the one that confuses everyone. If you run Claude Code, Codex, or any agent CLI *inside* Cursor's integrated terminal, pasting a screenshot into that terminal does nothing. Terminals handle paste as a text operation. When the clipboard holds an image, the terminal has nothing to hand over. It's [the same wall you hit running Claude Code in any terminal](/learn/screenshot-paste-claude-code-terminal/).

This isn't fixable with a shortcut. The image has to reach the CLI as a file path. That's fix 5.

{% include cta.html variant="screenshot" %}

## Fix 4: Attach with the file reference

Cursor lets you attach context with `@`. Type `@` in the chat and point it at the image file, or use the attach button. This reads the file off disk, so the clipboard format never matters. Reliable, just slower than a paste.

## Fix 5: The one that always works

Every fix above is a shortcut for one idea: get the image onto disk and hand Cursor the path. That path works in the chat pane, in the terminal, over SSH, inside WSL, everywhere.

```
Look at C:\Users\zach\Pictures\Screenshots\bug.png and fix the layout
```

No clipboard boundary, no format guessing, no drag target to miss. The only downside is speed. Snip, find where it saved, copy the path, paste the path. Do that twenty times a day and it adds up.

That friction is exactly why I added a screenshot hotkey to [Invoke](/download/). Snip with Win+Shift+S, press one key, and Invoke saves the image and drops its file path right where your cursor is, whether that's the Cursor chat, the terminal, or anything else. The paste problem stops existing because you're never pasting an image again.

## Still stuck?

- **Image too large.** Most tools cap image size. Crop to the part that matters, which gets you a sharper answer anyway.
- **On WSL or SSH.** The clipboard doesn't cross those boundaries cleanly. Use a file path on the machine where Cursor is actually reading files.

For the Claude Code version of this same problem, see [no image found in clipboard: every fix](/learn/claude-code-no-image-in-clipboard/).

{% include quick-answers.html %}

## The two-keystroke workflow

[Invoke](/download/) is a dictation app for developers that also kills the screenshot-paste problem. Snip, one hotkey, path in place. Then add voice: hold a key, describe what's wrong with what you snipped, release, and the whole prompt lands in Cursor. Local Whisper on your GPU, Windows and Mac, $49 once. [Free 7-day trial](/download/), no credit card.
