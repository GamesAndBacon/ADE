<p align="center"><img src="images/hero.png" alt="ADE: a shared mind map for you and your AI"></p>

<p align="center"><b>Lay your project out like a mind map. Your AI reads it, answers on it and builds it with you.</b></p>

<p align="center"><a href="https://github.com/GamesAndBacon/ADE/releases/latest/download/ADE_Installer.exe"><b>Download for Windows</b></a> · <a href="https://github.com/GamesAndBacon/ADE/releases/latest/download/ADE_Android.apk"><b>Android app</b></a> · <a href="https://github.com/GamesAndBacon/ADE/releases/latest">What's new</a></p>

## How it works

![Lay it out, ask for something, watch it get built](images/steps.png)

AI can write a lot of code, but it's hard to see what it's doing, and it can misread what you mean. ADE (Agentic Development Environment) gives you both the same picture.

## What it's useful for

- **Planning.** Start with an empty map and put your idea on it.
- **Building.** Ask for something on any part. The AI works on the real files behind it.
- **Staying in control.** See what it's doing and what it only guessed. Pick how much it may do by itself, and mark what it should leave alone.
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
| Lock | It stays in this place on the map |
| Hand | The AI leaves this as it is |

## Pick your AI

ADE works with several AIs, and each chat can use a different one. You bring your own account or key.

| AI | What you need |
|---|---|
| [Claude Code](https://claude.com/claude-code) | A Claude plan |
| [Codex](https://github.com/openai/codex) | A ChatGPT plan or an OpenAI API key |
| [GitHub Copilot](https://github.com/github/copilot-cli) | A Copilot plan |
| [Gemini](https://github.com/google-gemini/gemini-cli) | A Gemini API key |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | An API key |
| [OpenCode](https://github.com/anomalyco/opencode) | Models from many makers, with your own key. Some are free. |
| Models on your own PC | [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai), and a PC that can run them |

Claude Code is installed separately. ADE downloads what the others need when you pick them. They're new in ADE and less tried than Claude.

## Get started

You need **Windows 10 or 11** and an AI (see [Pick your AI](#pick-your-ai)).

1. Download `ADE_Installer.exe` from the [latest release](https://github.com/GamesAndBacon/ADE/releases/latest) and run it.
2. Open a folder, or start with an empty map.
3. Pick your AI in Settings, under AI.
4. Add a container, give it a name, and tell the AI what you want.

ADE isn't signed yet, so Windows may show a warning when you open the installer.

**Updating:** download the newer installer and run it. Your chats, settings and projects stay.

## On your phone

![The map in the Android app](images/phone.png)

The Android app connects to ADE on your PC. Follow your chats, answer ADE, change the map and add pictures, links and notes.

1. Open [ADE_Android.apk](https://github.com/GamesAndBacon/ADE/releases/latest/download/ADE_Android.apk) on your phone and allow the installation. You need Android 8 or newer.
2. On your PC, open Settings, Phones, and choose "Connect a phone".
3. Scan the code with the app, then say yes on your PC.

ADE on your PC has to be open. The phone can't open files on your PC.

## What it's made from

| Part | Made with |
|---|---|
| Window | [Tauri](https://tauri.app) and Microsoft WebView2 |
| Android app | [Tauri](https://tauri.app) |
| Engine | [Rust](https://www.rust-lang.org) |
| Interface | [React](https://react.dev), TypeScript and [React Flow](https://reactflow.dev) |
| AI | Your choice: Claude, Codex, Copilot, Gemini, Qwen, OpenCode or a model on your PC |
| Connecting PCs and phones | [iroh](https://www.iroh.computer) |
| Speech to text | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA, on your own PC |

The core is small. The extras are add-ons that you can switch on, switch off or write yourself.

---

*ADE is an early alpha, so keep a copy of anything important. The projects in the pictures are made up.*
