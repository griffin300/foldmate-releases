# Foldmate

**Your AI, on your PC, with your phone as the remote.**

Foldmate is a private AI assistant. The Windows app runs AI models on your own computer and teams them up with the cloud models you choose. The iPhone and iPad app runs models on the phone and pairs with the Windows app so you can chat with, watch, and approve work on your computer from anywhere.

- Website: https://foldmate.app
- iPhone/iPad app: https://apps.apple.com/us/app/foldmate/id6829713143
- Windows releases and notes: https://github.com/griffin300/foldmate-releases

> Foldmate is free to use but not open source. This repo page describes the product. The source code is not published.

## Screenshots

Official App Store screenshots of the iPhone app (taken from the live listing):

| Agent at work | Remote home | Phone actions | On-device model download |
|---|---|---|---|
| ![](screenshots/foldmate-appstore-iphone-01-agent-at-work.png) | ![](screenshots/foldmate-appstore-iphone-02-remote-home.png) | ![](screenshots/foldmate-appstore-iphone-03-phone-action-demo.png) | ![](screenshots/foldmate-appstore-iphone-04-download-demo.png) |

(The first shot shows the phone watching the Windows PC while Foldmate moves installers into a folder. The last shows a model downloading to the phone.)

## What it does

**Windows app** (from foldmate.app):
- Runs AI models on your own PC, with no account. Cloud models are used only if you add them with your own key, and a "Fusion" mode lets a cloud model plan while the PC's model does the work.
- Press Alt+` in any app to ask about what you're looking at.
- Imagine: pictures, video, music, sound effects and speech on your own graphics card, plus a layered image editor, audio studio and video editor.
- Code tab: OpenCode works on your projects with the PC's model, shows every change first, and has Undo.
- Is an MCP server, so Claude Code, Codex, Cursor and other MCP apps can use its local media models.
- Approval modes for what it may do on your PC; chats encrypted on disk; one-switch lockdown; optional Tor for web research.
- Phone remote (beta): pair once with a code, then watch or control the PC's screen over Wi-Fi or a private Tor link.

**iPhone and iPad app** (from the App Store listing, version 0.36, released Dec 8, 2026, free, iOS 18+):
- Download open models and chat with them on the device; it shows whether each model fits the phone's memory first.
- Thinking levels, regenerate/edit/branch, attachments (PDF, Word, Excel, PowerPoint, EPUB, text, photos with text), dictation and voice mode, optional web search per chat.
- Phone actions (reminders, calendar events, Maps, messages, emails, allowed Shortcuts) that each show a card and run only when you tap Allow.
- Pairs with the Windows app to chat with its models, approve or deny its actions with Face ID or passcode, and see and optionally control its screen. No server of ours is involved.
- No account, analytics, ads or tracking.

## Why I built it

Most AI apps send everything to someone else's servers. I wanted one app that keeps your work on your own hardware, still reaches for the cloud when you ask it to, and that you can drive from your phone.

## Stack

Windows desktop app and a native iPhone/iPad app (Swift, per the app's bundle id `app.foldmate.companion`). Local inference via GGUF-style models, OpenCode for code tasks, MCP for tool use, Tor for private routes. Built and shipped with AI coding agents.

## Try it

- iPhone/iPad: install from the App Store link above. Without a computer, open Models, download a small model and chat on the device.
- Windows 11 (64-bit): download from https://foldmate.app/download.html (about 20 GB free disk, 16 GB RAM recommended).

## Status

Windows app is at 1.1.76 (Dec 9, 2026) with dozens of published releases. The iOS app is brand new (0.36), with no ratings yet.

