# QuickDictate, Complete Guide

The full documentation for QuickDictate. For the short version, see the [README](../README.md). The website lives at <https://quickdictate.github.io/>.

---

**Press a key, talk, and your words land wherever your cursor already is.**

That's the whole idea. QuickDictate is a small Windows app that sits in your tray, listens while you hold (or tap) a global hotkey, and types the transcript straight into whatever window has focus, your editor, a chat box, an email, a terminal, a text field on some website. It uses *your own* speech-to-text API key or an optional local model, so there's no subscription to us and no QuickDictate account to create.

<p align="center">
  <img src="images/settings.png" alt="The QuickDictate settings window" width="470">
  <br>
  <em>The entire app is one Settings window, no dashboard, no login, no cloud account.</em>
</p>

<p align="center">
  <a href="https://github.com/LunarWerxs/QuickDictate/releases/latest"><img src="https://img.shields.io/github/v/release/LunarWerxs/QuickDictate?label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6" alt="Windows 10/11 x64">
  <a href="../LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-3ddc84" alt="Proprietary license"></a>
</p>

## Why it exists

Most dictation tools do one of three annoying things: lock you into a monthly subscription, route your microphone through *their* servers, or bury the settings you actually want three menus deep. QuickDictate does the opposite. Bring a key from a speech provider you already trust, drop it in, and go. Your audio goes to that provider and nowhere else, we (the folks at [LunarWerx Studios](https://lunarwerx.com)) never see your voice or your keys. It's a **beta**, it's **free for personal and qualified non-profit use** ([Proprietary License](../LICENSE)), and it runs on **Windows 10/11 x64**.

See the [changelog](../CHANGELOG.md) for what's changed release to release.

## What you get

- **Eight speech providers, your pick**, seven cloud services (six bring-your-own-key, plus Connections Dictation, which uses your Connections minutes) and a fully offline Local provider with two downloadable model choices. Switch whenever you want.
- **Local models stay manageable**, large downloads use bounded parallel connections when supported, can be cancelled in Settings, and clean up incomplete files automatically. The selected model prewarms in the background and stays resident while Local is active for predictable response time; switch providers to release its RAM/VRAM.
- **Bring your own key**, your keys, your account, your usage. Add more than one key per provider and QuickDictate round-robins between them with per-key health tracking (alive / quota / dead) and cooldown backoff. Hit a dead key mid-sentence? It rotates to the next one automatically, without dropping your press.
- **Keys are checked before you need them**, on startup the active provider's keys get probed in the background, so a dead or rate-limited key is flagged before your first dictation and a good one is already queued. Health lives in memory only, a provider having a bad five minutes never permanently brands a key as dead; every launch re-checks.
- **Hold or toggle, your call**, hold a key while you talk, or tap once to start and once to stop. Both hotkeys are configurable.
- **Text streams in as you speak**, for the streaming providers, words paste back live instead of waiting for you to finish.
- **Fix the words it always mishears**, a small replacement table turns "Chat GPT" into "ChatGPT", "Github" into "GitHub", and whatever else your accent and your provider disagree on.
- **Updates itself, only if you let it**, an optional once-a-day check for a newer release (plus a button in Settings). Downloads are verified by size **and** SHA-256, and nothing installs until you say yes. What may be installed is decided by Connections' signed release manifest (a pinned key, newer than your version, never a replay, never expired); a manifest that fails is refused and your installed copy is kept. For 1.7.0 only, if that service cannot answer, GitHub's latest release is used with every older check.
- **Nothing else leaves your machine**, turn off *Check for updates daily* and even that check stops. Beyond it, nothing leaves your machine except your dictation audio (to the provider you chose), and, only if you opt in, Connections settings sync (preferences only, never keys/audio) or a daily pseudonymous usage rollup (aggregate word/audio/dictation totals tied to a random install id, no dictated text).

That replacement table, since it's the fiddly-but-lovely part:

<p align="center">
  <img src="images/text-replacements.png" alt="The text-replacements editor" width="470">
  <br>
  <em>Teach it the words it keeps getting wrong. Edit inline, or paste a whole list at once.</em>
</p>

## 60-second quickstart

1. Grab the [latest release](https://github.com/LunarWerxs/QuickDictate/releases/latest) (or [build from source](#build-from-source)).
2. Copy `settings.example.json` to `settings.json`, right next to `quickdictate.exe`.
3. Set `"stt_provider"` to the provider you want, say `"deepgram"`.
4. Paste your API key into that provider's array, e.g. `"deepgram_keys": ["YOUR_KEY"]`.
5. Run `quickdictate.exe`.
6. Press the hotkey (**F13** to hold, **F14** to toggle by default) and start talking.

## Providers

| Provider | `stt_provider` value | Mode | Get a key |
|---|---|---|---|
| ElevenLabs (Scribe v2 realtime) | `elevenlabs` | Streaming | [elevenlabs.io/app/settings/api-keys](https://elevenlabs.io/app/settings/api-keys) |
| Deepgram (nova-3) | `deepgram` | Streaming | [console.deepgram.com/signup](https://console.deepgram.com/signup) |
| OpenAI (gpt-live-transcribe, Realtime API) | `openai` | Streaming | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| AssemblyAI (Universal-Streaming v3) | `assemblyai` | Streaming | [assemblyai.com/dashboard/signup](https://www.assemblyai.com/dashboard/signup) |
| DashScope (Alibaba Cloud Qwen-Audio 3.1 realtime) | `dashscope` | Streaming | [dashscope.console.aliyun.com/apiKey](https://dashscope.console.aliyun.com/apiKey) |
| Google Cloud Speech-to-Text (v1 batch) | `google` | Batch (bounded ~55s uploads, results on release, no live word count) | [console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials) |
| Connections Dictation (live stream) | `connections` | Streaming | No key; choose **Use my Connections minutes** in Settings and sign in with your Connections account |
| Local (Cohere Transcribe, Whisper or Parakeet) | `local` | Offline batch (results on release) | No key; install a model in Settings |

A couple of gotchas:
- **Google** is the only non-streaming one: long dictations upload in bounded ~55-second batches, but all results are held until release, so there is no live word count.
- **Local** is also non-streaming, but uploads nothing. It buffers bounded 16 kHz PCM in memory and transcribes when you release the hotkey.
- **DashScope is region-sensitive.** It defaults to the International (Singapore) host; set `"dashscope_intl": false` for the mainland-China host. A key from the wrong region just won't connect.

Full per-provider setup notes live in [docs/providers.md](providers.md).

## Settings reference

Everything lives in `settings.json` (copied from `settings.example.json`). The fields you'll actually touch:

| Field | Purpose |
|---|---|
| `stt_provider` | `"elevenlabs"` \| `"deepgram"` \| `"openai"` \| `"assemblyai"` \| `"dashscope"` \| `"google"` \| `"local"` |
| `elevenlabs_keys`, `deepgram_keys`, `openai_keys`, `assemblyai_keys`, `dashscope_keys`, `google_keys` | Per-provider arrays of API keys; add more than one to enable round-robin + health tracking |
| `stt_model` | Optional model-override string (`null` = provider default) |
| `local_model` | Local model id: `"cohere-q5"` (default), `"whisper-turbo-q5"` or `"parakeet-v3-q5"` |
| `local_idle_unload_minutes` | Minutes of no dictation before the local model is released from memory (default `10`). `0` keeps it loaded for as long as QuickDictate runs, so no dictation ever waits for a reload (Settings › Behavior › Never go to sleep) |
| `dashscope_intl` | `true` = International (Singapore) host (default), `false` = mainland-China host |
| `language` | BCP-47 language tag, e.g. `"en-US"` |
| `mode` | `"toggle"` or `"hold"` |
| `toggle_hotkey` / `hold_hotkey` | Default `"f14"` / `"f13"`. Can be a key (`"f14"`, `"ctrl+shift+d"`) **or a mouse button**, see [Mouse buttons as hotkeys](#mouse-buttons-as-hotkeys) |
| `mouse_hotkey_passthrough` | When a hotkey is bound to a mouse button, whether that button *also* still reaches the app under your cursor (bool, default `false` = the button is claimed) |
| `input_device` | Which microphone to record from. Empty (default) follows the Windows default; any part of a device name pins that one (`"yeti"`). See [Dictating from another machine](#dictating-from-another-machine-remote-desktop-rustdesk-and-friends) |
| `reinsert_hold_ms` | How long to hold the toggle key to paste your last dictation again, in ms (default `1500`). It pastes at that moment, key still down; a hotkey with modifiers pastes when you let go |
| `listen_tail_ms` | Extra trailing listen time after you stop talking, in ms (default `800`). Quiet before you press stop counts toward it, so if you had already stopped talking the text comes 0.25 s after the key |
| `delay_output_till_release` | Hybrid paste policy (bool) |
| `clipboard_restore_delay_ms` | Delay before restoring your previous clipboard contents after a clipboard-paste, in ms (default `300`) |
| `keep_transcript_on_clipboard` | Leave every dictation on the clipboard however it was delivered, so if it lands in the wrong place, or nowhere, Ctrl+V pastes it again (bool, default `false`; your previous clipboard is then not restored). Settings › Behavior › **Save everything to clipboard** |
| `auto_space` / `auto_newline` / `auto_punct` | Output formatting toggles (bool) |
| `enable_sound` | Play a sound on state changes (bool) |
| `duck_other_audio` | Mute or turn down every other app that is playing sound (music, videos, calls) while you dictate, and put each one back the moment QuickDictate stops listening (bool, default `false`). Uses the per-app volume the Windows Volume mixer shows, so the system volume and QuickDictate's own sounds are untouched; an app whose volume you change mid-dictation keeps your change. Settings -> Dictation -> **Other audio** |
| `duck_volume_percent` | How loud other apps stay while `duck_other_audio` is on, as a percentage of their own volume: `0` (default) mutes them, `20` leaves them at a fifth |
| `duck_fade` | Fade other apps down and back up instead of switching them instantly (bool, default `true`): a quarter second down as you start, about half a second back up when QuickDictate stops listening. Settings -> Dictation -> **Fade other audio** |
| `enable_logging` | Write `logs\quickdictate.log` beside the exe (bool) |
| `log_transcripts` | Also log your full dictated text, not just summaries (bool, default `false`; deep debugging only) |
| `max_log_mb` | Log-file rotation cap, in MB, before `quickdictate.log` is rolled over (default `5`) |
| `error_reporting_enabled` | Show "Create an error report..." in Settings (bool, default `false`). Builds a plain-text report from your version, active provider, and recent redacted log lines for you to review and optionally save to `error-reports\` -- never audio or dictated text, and nothing is ever sent anywhere; see SECURITY.md |
| `update_auto_check` | Check for a newer release at startup, at most once/day (bool, default `true`). Finding one **reports** it on the tray tooltip and the About pill; clicking the pill installs it. The About window obeys this switch: with it off, opening About checks nothing, and its pill reads **Check for updates** and checks only when you click it |
| `update_install_by_itself` | Install a newer release with no prompt, once you are not dictating (bool, default `true`). Only a release named by our signed manifest; see SECURITY.md. Off: you are told and click to install. Replaces `update_auto_install`, which is ignored |
| `protect_keys_at_rest` | Encrypt the API keys in `settings.json` with Windows DPAPI (bool, default `false`). **Costs portability:** a sealed file only decrypts for this Windows account on this machine, so copying the folder elsewhere means pasting the keys in again |
| `share_usage_stats` | Send LunarWerx a pseudonymous daily rollup of your word/audio/dictation counts, provider mix, and which settings and buttons were used, tied to a random install id, and an app-opened event at each launch with no id (bool, default `true`). No dictated text, hostname, username, or account info; see SECURITY.md |
| `custom_vocabulary` | Array of words/phrases sent to the provider to bias recognition (names, jargon, product names). Different from `text_replacements`, which repairs text *after* recognition; this tries to get it right the first time. Providers without a biasing parameter ignore it |
| `install_id` | Random id sent with each update check (`X-Install-Id`) and with the opt-in usage report (string, generated on first launch; never derived from your machine or identity, clear it for a fresh one) |
| `run_at_startup` | Start QuickDictate at Windows login via the per-user Run key (bool, default `false`) |
| `prewarm_keys` | Probe the active provider's keys at startup and queue a validated one (bool, default `true`) |
| `text_replacements` | JSON object mapping misheard phrases to corrections. All rules apply in one pass over the original text (longest match wins); one rule's output is never re-processed by another, so write each rule as a direct source-to-final mapping rather than a chain |
| `profiles_enabled` | Master on/off switch for per-app profiles (bool, default `true`), see [Per-App Profiles](#per-app-profiles) below |
| `profiles` | Per-application overrides, see [Per-App Profiles](#per-app-profiles) below |
| `voice_commands` | Enables the "scratch that" voice command (bool, default `false`), see [Voice Commands](#voice-commands) below |

A minimal Deepgram config:

```json
{
  "stt_provider": "deepgram",
  "deepgram_keys": ["YOUR_DEEPGRAM_API_KEY"],
  "language": "en-US",
  "mode": "toggle",
  "toggle_hotkey": "f14"
}
```

Switching providers later is just: change `stt_provider`, make sure that provider's key array is filled in, and restart. For a quick A/B test you don't even have to edit the file, `quickdictate.exe --provider <id>` overrides `stt_provider` for a single run (e.g. `quickdictate.exe --provider elevenlabs`).

## Per-App Profiles

Override punctuation/spacing/replacement behavior per foreground application, resolved from `settings.json`'s `profiles` array. Settings > System (with Advanced on) shows a "Per-app profiles" editor for each profile's language, provider, and vocabulary; you add/edit/remove profiles themselves, and their match lists and text replacements, directly in `settings.json` (same as text replacements' bulk editor is really just a friendlier view onto the same file).

```json
"profiles": [
  {
    "name": "Code editors",
    "match": ["code.exe", "windowsterminal.exe"],
    "auto_newline": true,
    "auto_space": false,
    "replacements_mode": "extend",
    "text_replacements": { "dot py": ".py", "underscore": "_" },
    "language": "en-US",
    "stt_provider": "local",
    "custom_vocabulary": ["Supabase", "Cloudflare", "kubectl"]
  }
]
```

- **`match`** is a list of exe basenames (case-insensitive, e.g. `"code.exe"`) checked against the foreground window at the moment a transcript is about to be pasted, not when you pressed the hotkey. If you dictate, then alt-tab elsewhere, then release, the profile for wherever focus landed is the one that applies.
- **First matching profile in the array wins.** No match → global settings apply, unchanged.
- Every override field is optional: `auto_punct`, `auto_space`, `auto_newline`, `text_replacements`, `language`, `stt_provider`, `custom_vocabulary`. Anything you omit falls back to the corresponding top-level setting.
- **`replacements_mode`**: `"extend"` (default) layers the profile's `text_replacements` on top of the global map (profile wins on a key collision); `"replace"` uses only the profile's map.
- **`language`** and **`custom_vocabulary`** apply to the recognition itself. `custom_vocabulary` *replaces* the global list rather than extending it, so an empty array means "no biasing in this app", which is deliberate.
- **`stt_provider`** is resolved when you press the hotkey, using the window focused at that moment, so switching windows switches backend on the next dictation. A profile naming a provider that has no configured key (or an id that does not exist) logs a warning and falls back to the global provider, so a typo here can never leave you unable to dictate. Handy for dictating into a password manager or a private document through the offline `"local"` provider while everything else stays on a cloud one.
- Note the asymmetry, and it is on purpose: **provider and language** come from the window focused when you *press* the hotkey, because that is when the connection is opened. **Text handling** (punctuation, spacing, replacements) comes from the window focused when the transcript is *pasted*, because that is where the text lands.
- No `profiles` array (or an empty one) is byte-identical to today's behavior.
- **`profiles_enabled`** (bool, default `true`) is the master on/off switch, with a matching "Enable per-app profiles" checkbox on the System page in Settings (with Advanced on) -- flip it off to disable profile matching entirely (falling back to global settings) without deleting your `profiles` array.

## Apps that need a different paste (app-compatibility list)

QuickDictate normally types short text as keystrokes and pastes long text with Ctrl+V. Some windows take only one of the two: a legacy-mode console, mintty (Git Bash) and PuTTY ignore Ctrl+V, a Remote Desktop session sees the remote clipboard unless clipboard redirection is on, and some games drop injected keystrokes altogether. Windows reports every injected key as delivered either way, so without help the text just never appears.

A versioned list, checked against the focused window just before each paste, picks the delivery that works there. It ships inside the app (`assets/app-compat.json` in the source) and you can extend or override it without waiting for a release: put a `quickdictate-app-compat.json` in the data folder (next to the exe unless you moved it under Data & Sync (with Advanced on), alongside `quickdictate-history.json`). It is re-read whenever it changes, its entries are checked before the built-in ones, and a file that does not parse is ignored (logged) in favour of the built-in list.

```json
{
  "version": 1,
  "revision": 1,
  "entries": [
    {
      "name": "My game",
      "exe": "game.exe",
      "window_title": "ranked",
      "delivery": "manual",
      "message": "The anti-cheat driver drops injected input.",
      "url": "https://example.com/why"
    }
  ]
}
```

- **Matching:** `exe` (exe basename), `window_class` (the top-level window's class) and `window_title` (a substring of its title) are all case-insensitive. Every key an entry sets must match, and it must set at least one; an entry with none is ignored. The first matching entry wins.
- **`delivery`:** `"keystrokes"` always types, `"clipboard"` always pastes with Ctrl+V (and, if the clipboard is busy, leaves the text there rather than typing into a window that drops keys), `"manual"` injects nothing and leaves the text on the clipboard for you to paste, and `"auto"` keeps the normal behaviour (useful for an entry that only explains).
- **`message`** and **`url`** are written to the log the first time an entry matches in a run. When the text is left on the clipboard, the status pip shows `app` and the tray tooltip says so.
- **`version`** is the file format (only `1` is read); **`revision`** is the list's own number, logged when a local file is loaded.
- An elevated (administrator) window is handled before the list: Windows blocks all injected input into it, so the text always goes to the clipboard there.

## Voice Commands

A precision, deliberately tiny subset -- currently just **"scratch that"**. Off by default (`"voice_commands": false` in `settings.json`, with a matching checkbox in Settings → Application).

When enabled, if a **final** transcript ends with (or is exactly) the phrase "scratch that" -- case/punctuation-insensitive, so "Scratch that", "scratch that.", etc. all count -- QuickDictate:

1. Strips the command phrase itself out before anything is pasted.
2. Sends enough backspaces to undo the **previous** pasted chunk (keystroke- or clipboard-pasted, it doesn't matter -- both land as ordinary characters in the target app, so a plain backspace count undoes either).
3. If any words came *before* "scratch that" in the same transcript (e.g. "the quick brown fox, scratch that"), that leftover text is processed and pasted normally after the undo.

Only the single most recent paste is ever undone -- there's no multi-level undo stack, and the command only fires when it's the trailing phrase of the transcript ("scratch that" said mid-sentence, e.g. "let's scratch that idea", does not trigger). If there's no previous paste to undo (e.g. it's the very first thing you say), the command is a no-op.

A broader, pause-gated spoken-punctuation command set (saying "period", "comma", etc.) is intentionally **not** built -- naive punctuation-word matching against streamed transcripts is unreliable and is deferred indefinitely.

## Hotkeys & modes

- **Toggle mode** (default **F14**): press once to start listening, press again to stop and paste.
- **Hold mode** (default **F13**): hold the key while you talk, release to stop and paste.

Pick which one is live with `"mode": "toggle"` or `"mode": "hold"`, and change the keys with `"toggle_hotkey"` / `"hold_hotkey"`. While a session is running, a little status pip appears near your cursor: amber = starting, green = listening, red "!" = something went wrong.

The tray menu is deliberately bare, **Settings…**, **Hide tray icon** (asks first, then tucks QuickDictate away with no icon at all; hotkeys keep working, and launching QuickDictate again brings Settings back so you can untick it), a **Recent transcriptions** submenu (click any entry to **copy it to the clipboard**, up to the last 50, newest first, and kept across restarts and updates unless you turn that off on the System page), and **Quit**. Everything else is inside the Settings window, which is organised as a nav rail down the left (**Application**, **Dictation**, **Vocabulary**, **History**, **Data & Sync**, **Licence**, **System**) with a top-right **Advanced** switch for power-user options, showing one page at a time: the provider picker, the key manager (including **Bulk add** for one key per line and a live parallel "Test all" that hits the real APIs), the text-replacement editor, a per-field hotkey recorder, all the toggles, **Stats**, **About**, and **Save / Save & Restart** in the pinned bottom bar, and a **⋯ menu** (next to About) holding **Check for updates**, **Open log folder**, and **Edit settings.json** (for the advanced fields, in Notepad).

One nice touch: the global hotkeys re-register themselves every minute, so dictation keeps working after sleep/resume, a session lock, or an RDP reconnect, the usual moments where global hotkeys quietly die.

Windows can also drop a hotkey press while the hotkey is still registered, so re-registering does not bring it back. QuickDictate watches its own hotkey keys for that. When one goes down and Windows sends nothing, it registers the hotkey again and, once the key is up, clears the key Windows may be holding, so the next press works normally. If Windows still counted the key as down (a stuck key), it also handles that press itself, about a quarter of a second late. If not, it leaves the press alone, because another program, such as a Remote Desktop window, a key remapper or a game, may have taken the key on purpose, and then repairs the hotkey at most once every ten minutes so it never gets in that program's way. The log (`logs/quickdictate.log`) notes each of these, and every half hour says how many hotkey presses it saw. It also notes a hotkey key that went down with an extra modifier held, since a stuck Ctrl, Alt, Shift or Win key turns F14 into a different combo that Windows will not fire (press and release the stuck key once to clear it), and one that went down while another program held the hotkey. If a key does nothing and the log shows neither a `WM_HOTKEY received` line nor one of these lines for it, the key never reached Windows: check the software behind it (for example a Logitech G HUB profile that changed with the app in front).

### Mouse buttons as hotkeys

A hotkey doesn't have to be a key. The middle button and the two thumb buttons most mice carry can each drive dictation, on their own or with modifiers:

| Write this | Button |
|---|---|
| `mouse3` | Middle button (clicking the scroll wheel). Aliases: `middleclick`, `mmb`, `mbutton` |
| `mouse4` | First thumb button, usually labelled **Back**. Aliases: `mouseback`, `xbutton1`, `x1` |
| `mouse5` | Second thumb button, usually labelled **Forward**. Aliases: `mouseforward`, `xbutton2`, `x2` |

Record one the same way you record a key: click the hotkey field in Settings, then press the button. Modifiers work too, so `"hold_hotkey": "ctrl+mouse4"` is valid.

Three things worth knowing:

- **A bound mouse button stops reaching other apps.** Bind `mouse4` and your browser will no longer go Back when you press it, which is almost certainly the point. If you'd rather share the button than claim it, set `"mouse_hotkey_passthrough": true` and the click passes through as well as firing the hotkey.
- **Modifiers must match exactly**, the same rule keyboard hotkeys follow. With plain `mouse3` bound, Ctrl+middle-click still opens links in a new tab, because that isn't your binding.
- **Left and right click can't be bound.** Claiming one would suppress it everywhere, including the clicks you'd need to come back into Settings and undo it. QuickDictate refuses them and says so.

Windows only reports these three buttons to applications. If your mouse has more, its own driver software maps the extras, usually to a keystroke you can then bind here as a normal hotkey.

**On a gaming mouse (G502, Razer, and friends):** only the middle button and the two thumb buttons arrive as *mouse buttons*. Everything else, the sniper button, the DPI buttons, the tilt-wheel, the extra thumb cluster, is handled inside the vendor's software (Logitech G HUB and the like) and Windows never sees it as a button at all. Map one to a keyboard combination there, then bind that combination here as an ordinary hotkey; that route also works everywhere the mouse route doesn't.

**Testing over Remote Desktop won't work properly, test at the physical machine.** Remote Desktop's base protocol only carries left, right, middle and the wheel. The two thumb buttons need an optional extension that most clients, including the Android and iOS apps, simply never send, so a Back/Forward press on your local mouse is *discarded before it reaches Windows*. Nothing on this end can recover it. Recording will appear to work for middle-click and do nothing at all for the thumb buttons, which looks like a QuickDictate bug and isn't one. Mouse hotkeys themselves work fine in an RDP session, it is only the recording and pressing of thumb buttons *through* that session that cannot.

Under the hood these take a different route than keyboard hotkeys: Windows' `RegisterHotKey` is keyboard-only, so mouse bindings run through a low-level mouse hook instead. It self-heals on the same one-minute timer as the keyboard hotkeys.

## Dictating from another machine (Remote Desktop, RustDesk, and friends)

Hotkeys work fine over a remote connection. Audio is the hard part, and the constraint is not QuickDictate's:

**An app can only record a microphone that exists on the machine it is running on.** If you are sitting somewhere else talking into a phone or laptop, your voice reaches the PC only if the remote-desktop tool publishes your local microphone on the PC as a real audio input device. If it doesn't, the audio simply never arrives, and no setting in any app on that PC can conjure it.

Where the common tools stand:

| Tool | Forwards your microphone to the host? |
|---|---|
| Microsoft Remote Desktop / Windows App | **Yes**, if you enable it client-side. Appears on the PC as "Remote Audio" |
| RustDesk | **No.** Audio is host-to-client only; its voice-call feature is a separate channel, not an input device |
| Chrome Remote Desktop | **No** |

So if your tool forwards a microphone, set `input_device` to any part of its name and QuickDictate will use it, switching over on its own within a couple of seconds and falling back to your normal mic when it disappears. For Microsoft's client that means `"input_device": "remote audio"`, after turning the microphone on in the client (long-press the PC, **Edit**, **Device & audio redirection**, **Microphone** on, and grant the OS-level mic permission).

If your tool doesn't forward one, the options are to route audio into a virtual input device yourself (VB-Cable and similar create one that any app, including this one, can then record from), or to dictate on the device you're actually holding.

There is deliberately **no** "detect the remote session" logic here. Whether your voice is reachable is decided entirely by whether an input device exists, which the setting above already expresses, and guessing at session state would add code that cannot make absent audio appear.

## Licence

QuickDictate is free for personal use and for qualified non-profit organizations (registered charities, schools, and non-profit public research). Commercial, business, and government use needs a licence: US$19.99 a year or US$1.99 a month per installation, [yearly](https://licences.lunarwerx.com/quickdictate/buy/e51d0115-9780-4547-9f92-49d462e484a8) or [monthly](https://licences.lunarwerx.com/quickdictate/buy/955db7f6-6561-4a30-85d7-569ea3b3ff20).

- **Personal or business.** The first time you open Settings it asks whether you use QuickDictate for a for-profit business. Closing the question without answering counts as personal. Choosing business first shows what that means (business use needs a licence; the 10-day free trial; what happens when it ends), with **Back** to choose again; nothing is recorded until you start the trial. Answered business by mistake? **Settings › Licence › Switch to free use** changes it back (it does not restart the trial if you switch again later). Personal use never shows a licence notice.
- **The business trial.** A business copy works fully for 10 days, with the days left shown above the Settings pages. In the last 3 of them each dictation start also shows a small notice in the corner of the screen with **Buy a licence** and **Enter key**; it never takes the focus, so your dictation still pastes where you were typing. After the 10th day, the hotkey shows the notice instead of starting a dictation until a licence key is entered.
- **Redeeming a key.** Paste the key from your purchase email (`esk_XXXXX-XXXXX-XXXXX-XXXXX`, any case, dashes optional) into **Settings › Licence** and click **Redeem**. The page shows your plan, and only the key's last four characters. The same page has **Buy a licence** (yearly and monthly) and **Move or refund a licence**.
- **Moves and refunds.** A licence moves to a new PC from **Settings › Licence**: when a key is already active on another PC, the page offers **Move licence to this PC**, which takes it off the old PC. Moves are limited per licence. For a refund, or if a move does not work, email lunawerx@gmail.com (the **Move or refund a licence** link opens one) with the key's last four characters, never the whole key. Ask within 14 days of paying for a full refund.
- **Offline.** A redeemed key comes back with a certificate signed by Connections, which QuickDictate checks on your machine with no network. It renews the certificate quietly about once a day. If the machine is offline when it lapses, nothing stops: a copy that was licensed keeps working and keeps retrying. Only Connections saying the licence has ended ("This licence is no longer active") starts the same 3-day notice.
- **When a licence ends.** If a subscription lapses or is cancelled, or its payment fails and it is suspended, a business copy shows the notice for 3 days and then stops starting dictations; personal use keeps working. QuickDictate asks again about once a day, so paying brings the same key back on its own. A lifetime licence ends only if Connections revokes it, for example after a refund.
- **Storage.** The answer, the evaluation date and the licence sit in your own registry (`HKCU\Software\LunarWerx\QuickDictate\Licence`), never in `settings.json`, so they are not synced and do not travel with a copied folder. The key and certificate are sealed with Windows DPAPI under your account.

## Privacy

QuickDictate streams your microphone audio to the **one third-party STT provider you select**, and only that one. Your API keys and your audio never touch the QuickDictate maintainer. The app itself reports two things, both to LunarWerx and both leaving nothing but numbers: the **optional daily update check**, and, only if you separately opt in, one **pseudonymous daily usage rollup** (aggregate word/audio/dictation totals and provider mix, tied to a random install id, never dictated text); the full disclosure for both is in [SECURITY.md](../.github/SECURITY.md), and each has its own Settings toggle you can turn off independently. Redeeming a licence key, and renewing its certificate about once a day after that, sends the key, a random install id and a one-way hash of this machine's id to Connections' licensing service; personal copies with no key never make that call. Beyond that, nothing leaves your machine except your dictation audio (to the provider you chose) and, only if you opt in, Connections settings sync, which syncs preferences only (mode, language, hotkeys, STT provider/model, etc.) and never your API keys, audio, or transcripts. See [docs/SETTINGS_SYNC.md](SETTINGS_SYNC.md) for details, including how to turn it off. Locally, it only uses the OS clipboard and keystroke APIs to paste text into your focused window.

Local logging (`enable_logging`) writes event summaries, not your recognized text, to `logs\quickdictate.log` beside the exe. A separate `log_transcripts` setting, off by default, opts into logging the full dictated text for deep debugging; nothing written locally is ever sent anywhere. The Stats window uses a separate `quickdictate-stats.json` containing only numeric aggregates-never transcript text or API keys.

More detail in [SECURITY.md](../.github/SECURITY.md).

## Antivirus / SmartScreen

Releases from v1.4.0 on are **code-signed**; earlier ones are not. QuickDictate installs a global hotkey and synthesizes keystrokes to paste text, which, to Windows Defender and SmartScreen, looks a lot like a keylogger, and a new signature takes a while to build SmartScreen reputation. So you may still get a "Windows protected your PC" prompt: click **More info** → **Run anyway**. Some antivirus tools may flag the binary too; it's a known false positive tied to the keystroke-injection technique, not anything malicious.

## Uninstalling

QuickDictate is one portable `.exe` with no installer, so removal is in the app: **Settings > System > Uninstall QuickDictate...**

1. **Why are you leaving?** Pick a reason, add a note and a reply email if you like (we write back if you leave one), or press Skip. If sending fails, the uninstall carries on.
2. **Confirm.** The list shows exactly what will be removed. Three boxes change it:
   - *Keep my licence on this PC* (ticked): leaves the licence record in your user registry, so a reinstall stays licensed. Untick it to delete the licence and trial record.
   - *Also delete my history, settings and stats* (unticked): deletes the files QuickDictate wrote in its data folder. It never deletes the folder itself or other files in it.
   - *Also remove the API keys QuickDictate stored* (unticked): empties the key lists in settings.json and deletes the sealed sign-in file.
3. **Removal.** The Start with Windows entry is always removed. QuickDictate then quits and a small helper deletes only the program file once it has exited.

## Feedback

Bug reports and ideas are welcome: there are issue templates under [.github/ISSUE_TEMPLATE](../.github/ISSUE_TEMPLATE), and the [Discord](https://discord.gg/PsWpeNUzhk) is the place for questions.

## License

[Proprietary License](../LICENSE), starting with v0.9.0: free for personal use, and for qualified non-profit organizations (registered charities, schools, and non-profit public research), and a business may try it free for up to 10 days on each installation (see [LICENSE](../LICENSE)); commercial, business, and government use needs a license from LunarWerx LLC: US$19.99 a year or US$1.99 a month per installation, [yearly](https://licences.lunarwerx.com/quickdictate/buy/e51d0115-9780-4547-9f92-49d462e484a8) or [monthly](https://licences.lunarwerx.com/quickdictate/buy/955db7f6-6561-4a30-85d7-569ea3b3ff20) (cancel any time at [licences.lunarwerx.com/quickdictate/](https://licences.lunarwerx.com/quickdictate/)). A licence moves to a new PC from Settings › Licence. To ask for a refund, or if a move does not work, email [lunawerx@gmail.com](mailto:lunawerx@gmail.com). Releases through v0.8.0 were MIT, and that grant stays in effect for those copies. Made by [LunarWerx Studios](https://lunarwerx.com).
