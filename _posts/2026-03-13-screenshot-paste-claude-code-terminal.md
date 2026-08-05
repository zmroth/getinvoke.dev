---
title: "How to Paste Screenshots into Claude Code from Any Terminal"
date: 2026-03-13
author: Zach Roth
topic: voice-coding
layout: post
excerpt: "Terminal emulators like Hyper, Wezterm, and Windows Terminal can't paste images into Claude Code. Invoke's screenshot-to-path feature fixes that with one hotkey."
og_image: og-image.png
faq:
  - q: "Why can't I paste a screenshot into Claude Code with Ctrl+V?"
    a: "Terminals like Hyper, Wezterm, and Windows Terminal treat Ctrl+V as a text paste. When the clipboard holds an image, the terminal either ignores it or passes nothing through, so Claude Code never sees the image data."
  - q: "Is this a Claude Code bug?"
    a: "No, it's a terminal limitation. Claude Code reads images fine once they reach it; the terminal is what drops them on the way in."
  - q: "Why is image paste worse in WSL2?"
    a: "The WSLg Wayland clipboard bridge is unreliable, and tools like `xclip` and `wl-paste` often can't connect to the Wayland socket, so the plumbing between Windows and WSL2 isn't there even if your terminal wanted to forward the image."
  - q: "Does Claude Code accept a file path instead?"
    a: "Yes, and that's the fix. Save the snip as a file and put its path in your prompt, and Claude Code reads the image off disk and renders it inline."
  - q: "Where does Invoke save the screenshots?"
    a: "As timestamped PNGs in `~/.screenshots/`, which auto-clean after 30 days. The default image hotkey is middle click and it's configurable in Settings."
---

> **TL;DR:** Terminals paste text, not images, so Ctrl+V can't get a screenshot into Claude Code. But Claude Code *does* accept file paths. The fix: save the snip as a file and paste its path. [Invoke](/download/) automates that to one hotkey: snip, press one key, the path lands in your terminal. Works in Hyper, Wezterm, Windows Terminal, and WSL2.

## The problem: Ctrl+V doesn't paste images in terminals

If you've tried pasting a screenshot into Claude Code running in a terminal emulator, you know the pain. You hit Win+Shift+S, snip something, switch to your terminal, press Ctrl+V, and... nothing. Or you get ["no image found in clipboard"](/learn/claude-code-no-image-in-clipboard/), which has its own set of fixes.

This isn't a Claude Code bug. It's a terminal limitation.

Terminals like Hyper, Wezterm, and even Windows Terminal handle Ctrl+V as a **text paste** operation. When the clipboard contains an image (not text), the terminal either ignores it or passes nothing through. Claude Code never sees the image data.

On WSL2, it's even worse. The Wayland clipboard bridge (WSLg) is unreliable, and tools like `xclip` and `wl-paste` often can't connect to the Wayland socket. Even if your terminal wanted to forward the image, the plumbing between Windows and WSL2 isn't there.

## Why this matters for developers

Claude Code accepts images as visual input. You can paste screenshots of error messages, UI mockups, terminal output, or architecture diagrams and Claude will analyze them. It's one of the most useful features for debugging and code review.

But if you can't paste images, you're stuck with workarounds:

- Save the screenshot manually to a file
- Find where it saved
- Type or paste the full file path into Claude Code
- Hope you got the path right

That's four steps for something that should be one.

## The fix: screenshot-to-path

Invoke has a dedicated hotkey for this. Here's the workflow:

1. **Win+Shift+S** to snip whatever you want (error message, UI, diagram)
2. **Press your image hotkey** (default: middle click, configurable)
3. **Done**. Invoke saves the image as a PNG and pastes the file path into your terminal

Claude Code receives something like `/home/you/.screenshots/clip_20260313_143022.png` and renders the image inline.

{% include cta.html variant="screenshot" %}

## How it works under the hood

When you press the image hotkey, Invoke:

1. Grabs the image from the Windows clipboard via PowerShell (bypasses the broken WSLg/Wayland path entirely)
2. Saves it as a timestamped PNG to `~/.screenshots/`
3. Puts the file path string on your clipboard
4. Auto-pastes it into your terminal (if auto-paste is enabled)

On Windows, Invoke uses PowerShell to grab the clipboard image directly. That bypasses the broken WSLg/Wayland clipboard path entirely and works every time. The subprocess call adds about 500ms, which is fine for a non-realtime operation.

## It works in every terminal

Since Invoke pastes a **text string** (the file path), it works in any terminal emulator:

- Hyper: works
- Wezterm: works
- Windows Terminal: works
- VS Code integrated terminal: works (though VS Code can also paste images natively)
- Alacritty, Kitty, whatever else: works

No special terminal configuration. No image protocol support. It's just text on a clipboard.

## Setup

[Download Invoke for Windows](/download/) and the image hotkey works out of the box. Default is middle click (scroll wheel button). You can change it in Settings or via the setup wizard.

Images save to `~/.screenshots/` and auto-clean after 30 days.

## Beyond screenshots

This pairs well with Invoke's voice dictation. A typical workflow:

1. See a bug in the UI
2. **Win+Shift+S** to snip it
3. **middle click** to paste the image path into Claude Code
4. **Mouse5** (hold and speak): "This button should be aligned with the header. Fix the CSS in the navbar component."

Voice plus a screenshot in two hotkey presses. I use this workflow constantly now.

{% include quick-answers.html %}

## Not just dictation anymore

Invoke started as a [voice-to-text tool](/learn/whisper-desktop-app-windows/). Screenshot-to-path was the second thing I added because I kept hitting the same wall. I'd snip a bug, then waste 30 seconds saving and typing a file path. Now it's one button.

Local Whisper on your GPU, Windows, $49 once. [Free 7-day trial](/download/), no credit card.
