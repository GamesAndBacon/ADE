<p align="center"><img src="images/hero.png" alt="ADE: a shared mind map for you and your AI"></p>

<p align="center"><b>Lay your project out like a mind map. Your AI reads it, answers on it and builds it with you.</b></p>

<p align="center"><a href="https://github.com/GamesAndBacon/ADE/releases"><b>Download for Windows</b></a> (first version coming soon)</p>

## How it works

![Lay it out, ask for something, watch it get built](images/steps.png)

AI can write a lot of code, but it's hard to see what it's doing, and it can misread what you mean. ADE (Agentic Development Environment) gives you both the same picture.

## What it's useful for

- **Planning.** Start with an empty map and put your idea on it.
- **Building.** Ask for something on any part. The AI works on the real files behind it.
- **Staying in control.** See what it's doing and what it only guessed. Lock what it mustn't touch.
- **Doing several things at once.** Run several chats, also in different projects.
- **Working together.** Invite someone to your map, with their own AI, and choose what they can change.

It's for any project you can lay out: an app, a website, a game, a shop.

![Several chats at work in one project](images/chats.png)

## Reading the map

| You see | It means |
|---|---|
| 🔴 Red note | Something is wrong here |
| 🟠 Orange note | An idea or a recommendation |
| ⚪ Grey note | Good to know |
| Dashed outline | The AI's guess, until you keep it |
| Arrow | Data goes this way |
| Green bar | The AI is working on it |
| Lock | It can't be changed from here |

## Get started

You need **Windows 10 or 11** and [**Claude Code**](https://claude.com/claude-code) with your own Claude plan.

1. Download `ADE_Installer.exe` from [Releases](https://github.com/GamesAndBacon/ADE/releases) and run it.
2. Open a folder, or start with an empty map.
3. Add a container, give it a name, and tell the AI what you want.

ADE isn't signed yet, so Windows may show a warning when you open the installer.

**Updating:** download the newer installer and run it. Your chats, settings and projects stay.

## What it's made from

| Part | Made with |
|---|---|
| Window | [Tauri](https://tauri.app) and Microsoft WebView2 |
| Engine | [Rust](https://www.rust-lang.org) |
| Interface | [React](https://react.dev), TypeScript and [React Flow](https://reactflow.dev) |
| AI | [Claude Code](https://claude.com/claude-code), on your own PC with your own account |
| Connecting PCs | [iroh](https://www.iroh.computer) |
| Speech to text | [whisper.cpp](https://github.com/ggml-org/whisper.cpp), on your own PC |

The core is small. The extras are modules that you can switch on, switch off or write yourself.

---

*ADE is an early alpha, so keep a copy of anything important. The projects in the pictures are made up.*
