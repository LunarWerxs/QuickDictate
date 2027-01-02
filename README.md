<a href="https://quickdictate.lunarwerx.com/"><img src="assets/readme.webp" alt="QuickDictate: talk instead of type, in any app" width="100%"></a>

# QuickDictate

Voice typing for Windows 10 and 11. Press a key, talk, and your words are typed wherever your cursor is.

**[Download for Windows](https://github.com/LunarWerxs/QuickDictate/releases/latest/download/quickdictate.exe)** · [Website](https://quickdictate.lunarwerx.com/) · [Full guide](docs/GUIDE.md) · [What's new](CHANGELOG.md)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/QuickDictate?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/QuickDictate/releases) [![Downloads](https://img.shields.io/github/downloads/LunarWerxs/QuickDictate/total?color=2e7df6)](https://github.com/LunarWerxs/QuickDictate/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/QuickDictate?color=f6b02e)](https://github.com/LunarWerxs/QuickDictate/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lunarwerxs-quickdictate-b0dc05a6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lunarwerxs-quickdictate-b0dc05a6)


## TL;DR

- **Types into any window:** your editor, a chat, an email, a terminal, a web form.
- **Hold a key or tap it.** You pick the key, mouse buttons included.
- **Use your own speech key** from ElevenLabs, Deepgram, OpenAI, AssemblyAI, DashScope or Google.
- **Or go fully offline.** Three speech models run on your PC and nothing leaves it.
- **Learns your words.** Add names and jargon, and fix the ones it keeps mishearing.
- **One small signed file.** No installer and no QuickDictate account.
- **Free for personal use.** Work use is US$19.99 a year or US$1.99 a month per installation.

<img src="docs/images/settings.png" alt="The QuickDictate settings window" width="560">

## 🚀 Quick start

1. **[Download `quickdictate.exe`](https://github.com/LunarWerxs/QuickDictate/releases/latest/download/quickdictate.exe)** from the latest release.
2. Run it. With no provider configured, Settings opens for you.
3. Pick how you want to transcribe:
   - **Cloud:** choose one of the six services and use **Manage keys…** to paste your API key.
   - **Offline:** choose **Local (offline)**, select Cohere, Whisper or Parakeet, and click **Install**.
4. Click **Save**, then press **F13** to hold or **F14** to toggle and start talking.

> [!TIP]
> Prefer files to forms? QuickDictate keeps one readable `settings.json` next to the executable.
> Start from [`settings.example.json`](settings.example.json) or edit the generated file.

> [!TIP]
> **Keeping the exe on your Desktop?** By default QuickDictate writes its `logs\` folder, usage
> stats, and update cache next to itself. **Settings > Data & Sync > Data folder** (toggle **Advanced** in the top right) moves them: click
> **Use AppData** for `%LOCALAPPDATA%\QuickDictate`, or **Browse…** for anywhere you like.

## 🔌 Fully offline dictation

Choose **Local (offline)** in Settings and QuickDictate transcribes without an API key or an internet
connection. Microphone audio stays on your PC.

| Model | Download | Best fit |
| :-- | --: | :-- |
| **Cohere Transcribe 03-2026 Q5_K_M** | 1.65 GiB | Accuracy-first default |
| **Whisper Large v3 Turbo Q5_K_M** | 591 MiB | Broadest language coverage |
| **Parakeet TDT 0.6B v3 Q5_K_M** | 524 MiB | Smallest and fastest, 25 European languages |

- **Manage everything in Settings:** install, select, cancel a download, or delete any model without
  hunting through folders.
- **Small app, on-demand models:** weights are not bundled in the executable. They download to
  `%LOCALAPPDATA%\QuickDictate\local-stt` and are size- and SHA-256-verified before use. The first
  install also adds a shared runtime of roughly 52 MiB.
- **Ready when you are:** the selected local model prewarms in the background and stays ready between
  dictations, and releases its RAM/VRAM when you return to a cloud provider.

## ✨ What you get

<details>
<summary>The full list</summary>

| | |
| :-- | :-- |
| 🔑 **Cloud or fully local** | Six bring-your-own-key services plus three optional offline models. Switch whenever you like. |
| ⌨️ **Types into any window** | Whatever has focus: your editor, a chat box, a terminal, or a web form. |
| ✋ **Hold or tap** | Push-to-talk, or tap to start and stop. Both are configurable, mouse buttons included. |
| 💬 **Clear live feedback** | Five cloud providers stream words as you talk; batch and Local modes show when the final result is processing. |
| 🪄 **Little touches that add up** | A custom vocabulary so your jargon is heard right the first time, a fix-list for words it mishears, per-app profiles, a searchable dictation history that survives restarts and updates, a *"scratch that"* voice command, and your music muted or turned down while you talk. |
| 🤖 **Works with AI tools** | Dictate prompts into Claude, ChatGPT, Cursor or any terminal, or run it as an MCP server so an AI app can transcribe audio files. |
| 🔒 **Your data stays yours** | Cloud audio goes only to the engine you pick; Local audio never leaves the PC. Optional settings sync is opt-in, and updates ask before installing. |

</details>

## Use from AI tools (MCP)

<details>
<summary>Connect it to Claude and others</summary>

QuickDictate can also serve as a transcription tool for AI apps. Run it with `--mcp` and it speaks the
Model Context Protocol over stdio, with no window, tray icon or hotkey:

```
quickdictate.exe --mcp
```

For Claude Code, register it once:

```
claude mcp add --scope user quickdictate -- "C:\path\to\quickdictate.exe" --mcp
```

Other MCP clients take the same command in their JSON config. Settings > System (with Advanced on) has both, ready to
copy, with the exe's real path.

- `list_engines` reports the installed local models and the cloud providers with a key, and which one
  `transcribe_file` uses by default.
- `transcribe_file` takes an absolute path to a wav, mp3, m4a/mp4, aac, flac or ogg file, with
  optional `engine` and `language`. It returns the text, the duration and the engine used.

</details>

## ⚖️ How it compares

<details>
<summary>Beside Wispr Flow, Talon Voice and Windows Voice Access</summary>

QuickDictate isn't the only hotkey dictation tool out there. Here's how it stacks up against a few
real alternatives, based on their own public sites as of 2026-08:

| | QuickDictate | Wispr Flow | Talon Voice | Windows Voice Access |
| :-- | :-- | :-- | :-- | :-- |
| **Speech engine** | Your pick of 6 cloud APIs (bring your own key) or 3 offline local models | Wispr's own cloud service | A scriptable voice-command engine; not general transcription by default | Built-in on-device Windows recognition |
| **Account/cost** | No QuickDictate account, you pay your chosen provider directly, or nothing with Local | Free tier capped at 2,000 words/week on desktop and 1,000 on iPhone, unlimited on Android; Flow Pro or team plans for unlimited use | Free, developer accepts optional Patreon support | Free, built into Windows 11 |
| **Works offline** | Yes, with the optional Local provider (Cohere, Whisper or Parakeet) | No, cloud only | Yes, its bundled Conformer engine runs on-device | Yes, after a one-time language-pack download |
| **Platforms** | Windows 10/11 | Windows, macOS, iPhone, Android | Windows, macOS, Linux | Windows 11 22H2+ |
| **Built for** | Speak, and it types into whatever's focused | Speak, and it types into whatever's focused | Hands-free computer control and voice coding, driven by user-written scripts | Accessibility-focused dictation and PC control |

The short version: QuickDictate's main difference from Wispr Flow is where your audio and money go:
to whichever provider you pick directly, or nowhere at all with Local, instead of through one bundled
cloud subscription. Talon Voice solves a different problem: it's a scriptable, hands-free control
system built around voice commands, not open-ended dictation. Windows Voice Access is free and
on-device, but it only offers Windows' own recognizer, with no choice of engine or provider.

</details>

## ❓ FAQ

<details>
<summary>Questions and answers</summary>

**Is QuickDictate free?**
QuickDictate itself is free for personal and any other noncommercial use, with no subscription or
account. You bring your own API key for one of six cloud speech-to-text providers (ElevenLabs,
Deepgram, OpenAI, AssemblyAI, DashScope, or Google), which bill you directly per their own pricing, or
you skip the cloud entirely and use the free offline Local provider. Business use needs a license
(see below).

**Is there a Wispr Flow or SuperWhisper alternative for Windows?**
That's what QuickDictate is: hold a key, talk, and the text types into the focused app, on Windows
10 and 11, with your own cloud key or a local Whisper, Parakeet or Cohere model. There is no word cap
and no subscription.

**Can I use OpenAI Whisper for dictation on Windows?**
Yes, two ways: pick **OpenAI** as the cloud provider with your own key, or install **Whisper Large v3
Turbo** under Local and dictate offline with no key at all.

**How is it different from Windows voice typing (Win+H)?**
Windows voice typing uses Microsoft's recognizer only. QuickDictate lets you pick the engine
(Deepgram, ElevenLabs Scribe, OpenAI, AssemblyAI, Google, or a local model), adds push-to-talk
hotkeys, a custom vocabulary, per-app profiles and a dictation history.

**Does it work offline?**
Yes. Choose Local in Settings and install the Cohere Transcribe, Whisper Large v3 Turbo or Parakeet TDT
v3 model (1.65 GiB, 591 MiB and 524 MiB respectively); once installed, microphone audio never leaves
your PC and no internet connection or API key is needed.

**What are the system requirements?**
Windows 10/11 x64 only; there's no Mac or Linux build. The app itself is small; the optional offline
models need extra disk space and enough RAM/VRAM to keep the selected model resident while Local is
active.

**Is my data sent anywhere?**
Your microphone audio goes only to the engine you select: a cloud provider with your own
key, Connections Dictation (LunarWerx's own optional engine, only if you choose it and sign
in), or nowhere, with the Local option. If you turn on the optional AI polish pass, the
transcript text goes to the AI service you set for it: with your own API key, or on your own
ChatGPT plan after you sign in. QuickDictate itself reports only two things: the update
check, at most once a day while *Check for updates daily* is on, and, only if you opt in, a
pseudonymous daily usage rollup (numbers only, never your words). An opt-in settings sync can also
sync preferences like hotkeys and language, but never your API keys, audio, or transcripts.

**Do I need an account to use QuickDictate?**
No. There's no QuickDictate account, login, or dashboard; the entire app is one local Settings
window. You'll need an account with whichever cloud provider you choose (to get an API key), unless
you pick the Local offline provider.

**Which speech-to-text providers does QuickDictate support?**
Six bring-your-own-key cloud providers (ElevenLabs, Deepgram, OpenAI, AssemblyAI, DashScope, and
Google Cloud Speech-to-Text), plus Connections Dictation (live, using your Connections minutes, no
key), and an offline Local option with a choice of three models (Cohere Transcribe, Whisper Large v3
Turbo or Parakeet TDT v3). Five of the six cloud providers stream words live as you talk.

**Can I use QuickDictate in any application?**
Yes. It types into whatever window has focus: code editors, browsers, chat apps, terminals, or any
text field. Per-app profiles can change punctuation, spacing, or even which provider is used based on
the focused application.

**Windows SmartScreen or my antivirus warned me. Is it safe?**
Releases from v1.4.0 on are code-signed by LUNARWERX LLC, and every release publishes a
`SHA256SUMS.txt`. QuickDictate uses a global hotkey and types by simulating keystrokes, which some
antivirus tools flag as a false positive. A new signature also takes a while to build SmartScreen
reputation: click **More info** → **Run anyway**.

</details>

## 📚 Learn more

Every setting, per-provider setup, and the privacy details live in the
**[complete guide](docs/GUIDE.md)**, with provider-specific notes in
**[docs/providers.md](docs/providers.md)**, including local model and storage details.

## 🐛 Feedback

Bug reports and ideas are welcome: [open an issue](https://github.com/LunarWerxs/QuickDictate/issues/new/choose)
or ask on [Discord](https://discord.gg/PsWpeNUzhk).

## What QuickDictate is

<details>
<summary>The longer description</summary>

QuickDictate is a Windows tray app for voice dictation and speech to text. It types your speech
directly into whatever window has focus, using your own API key from one of six cloud providers
(ElevenLabs, Deepgram, OpenAI, AssemblyAI, DashScope or Google) or an optional fully offline local
model, with no QuickDictate account, subscription, or dashboard involved. One small signed `.exe`,
no installer. QuickDictate is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

</details>

## 📄 License

Free for personal use, and for qualified non-profit organizations (registered charities, schools, and non-profit public research); a business may try it
free for up to 10 days on each installation (see [LICENSE](LICENSE)).
Commercial, business, and government use needs a license from LunarWerx LLC: US$19.99 a year or US$1.99 a month per
installation, [yearly](https://licences.lunarwerx.com/quickdictate/buy/e51d0115-9780-4547-9f92-49d462e484a8)
or [monthly](https://licences.lunarwerx.com/quickdictate/buy/955db7f6-6561-4a30-85d7-569ea3b3ff20)
(cancel any time at [licences.lunarwerx.com/quickdictate/](https://licences.lunarwerx.com/quickdictate/)). Redeem
the key from your purchase email in **Settings › Licence**. A licence moves to a new PC from **Settings › Licence**
(**Move licence to this PC**; a licence has a limited number of moves). For a refund, or if
the move does not work, email [lunawerx@gmail.com](mailto:lunawerx@gmail.com).

The source code is private, © LunarWerx LLC. Copies of the code published here earlier keep the
license they came with: MIT through v0.8.0; v0.9.0 and later are governed by the [Proprietary License](LICENSE).

Made with care by **[LunarWerx Studios](https://lunarwerx.com)**. Also from LunarWerx Studios:
[RepoYeti](https://repoyeti.com), [SageThumbs](https://sagethumbs.lunarwerx.com), and
[DevWebUI](https://devwebui.lunarwerx.com).
