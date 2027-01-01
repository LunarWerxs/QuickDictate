# Changelog

All notable changes to QuickDictate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.11.2] - 2027-01-01

### Fixed

- **Updates install by themselves again.** A new version is put in place while you are not dictating, and only when it carries our signature and is newer than yours. Prefer to click yourself? Settings, "Install updates by itself".

## [1.11.1] - 2027-01-01

### Fixed

- **Buying and licence keys work again.** Buy a licence, enter your key or move it to another PC as usual.

## [1.11.0] - 2026-12-30

**TL;DR**

- **Live offline streaming with Telegram's TinyASR**: ~33 MiB pure-Rust model that streams words as you speak on any CPU with no separate DLL and no Visual C++ runtime.
- **Upgraded cloud models**: ElevenLabs `scribe_v3_live` (and `scribe_v3` batch), AssemblyAI `assemblyai-stt-3-7-realtime` (32 languages + code-switching), and OpenAI `gpt-transcribe` batch.
- **Two new cloud providers**: Mistral Voxtral Realtime (streaming, 50+ languages) and Groq Whisper Large v3 Turbo (fast, low-cost batch).
- **Upgraded local engine**: `transcribe.cpp` 0.6.0 with **Cohere Transcribe 2.0** (new default) and **Cohere Transcribe 2.0 Nano**.
- **Automated model-freshness check**: weekly check and CI guard to catch newer upstream models and runtimes automatically.

<details><summary><b>Everything in 1.11.0</b></summary>

### Added

- **TinyASR Live (offline, streaming).** Telegram's Apache-2.0 INT4 Zipformer engine runs directly inside QuickDictate with zero extra DLLs and no Visual C++ runtime needed. Downloads a ~33 MiB pack (`en-es-it-pt`) plus Silero VAD and streams live words as you speak on plain CPU.
- **Mistral Voxtral Realtime provider.** Added `"mistral"` (`voxtral-mini-transcribe-realtime-3`) streaming over WebSocket.
- **Groq provider.** Added `"groq"` (`whisper-large-v3-turbo`) for fast batch dictation and MCP `transcribe_file`.
- **Cohere Transcribe 2.0 & 2.0 Nano.** Added `cohere-2-q5` (new local default) and `cohere-2-nano-q5` via `transcribe.cpp` 0.6.0. Existing `cohere-q5` installs continue to work automatically.
- **Automated model-freshness checker.** Added `scripts/check_models.py`, unit tests, CI doc-sync enforcement, and a weekly `model-watch.yml` workflow.

### Changed

- **ElevenLabs upgraded to Scribe v3.** Realtime streaming now defaults to `scribe_v3_live` (with up to 100 keyterms) and MCP file transcription uses `scribe_v3`.
- **AssemblyAI upgraded to STT-3.7 Realtime.** Now sends `speech_model=assemblyai-stt-3-7-realtime`, unlocking 32 languages with mid-sentence code-switching.
- **OpenAI batch transcription upgraded.** MCP `transcribe_file` now uses `gpt-transcribe`.
- **Local runtime upgraded to `transcribe.cpp` 0.6.0.** Updated `ModelLoadParams` and `RunParams` layouts to match the v0.6.0 C ABI.
- **Hotkey combo map.** Added 12 missing system and media keys to the egui key-name table.

</details>

## [1.10.0] - 2026-12-30

**TL;DR**

- **AI cleanup on your ChatGPT plan**: no API key needed — sign in on OpenAI's page in Settings to clean up dictated text before pasting.
- **New versions install by themselves** after checking our signature, when you are not dictating.
- **Faster, lighter audio pipeline**: AVX2/SSE2 zero-round-trip audio resampling, smoother silence detection, ALAC/ADPCM/SIMD decoding, lighter hotkey polling, and earlier partial streaming.
- **Updated About branding** (*LunarWerx LLC*).

<details><summary><b>Everything in 1.10.0</b></summary>

### Added

- **AI cleanup on your ChatGPT plan.** No API key needed: in Settings › Application, turn on *Clean up with AI before pasting*, choose *ChatGPT plan* and press **Continue with ChatGPT**. You sign in on OpenAI's own page; the sign-in is kept sealed on this PC and is never synced. **Test** shows how fast it answers, and when your plan's limit is reached, text is pasted as it was heard.
- **Broader audio format decoding.** Added ALAC, ADPCM, and SIMD-accelerated decoding via symphonia for audio file transcription.
- **Smoothed silence detection.** Added `SmoothedVad` silence gating to avoid cutting off quiet words or triggering on brief clicks.

### Changed

- **New versions install by themselves.** Once a day QuickDictate looks for one, checks our signature, and restarts into it when you are not dictating. This is now on for everyone; Settings › *Install updates by itself* turns it off.
- **Updated About branding.** Changed the About window wordmark fallback label to *LunarWerx LLC*.
- **Faster, leaner audio and input pipeline.** Zero-round-trip F32 AVX2/SSE2 FIR resampling, AVX2 PCM-to-float conversion, `SetTimer`-based hotkey pollers, stack-allocated process path lookup, RAII clipboard locking, bounded early STT queue, and early partial streaming.
- **Leaner dependency footprint.** Removed duplicate `win32`/`libloading` dependencies and synced `lw-perf`.

</details>

## [1.9.0] - 2026-12-25

**TL;DR**

- **Starts on a clean Windows**: QuickDictate no longer needs Microsoft's Visual C++ runtime. Local speech still does, and tells you where to get it.
- **Pick your microphone and add per-app profiles in Settings**, without editing settings.json.
- **Quiet microphones keep the last word**, and a microphone that disconnects while you speak is reported at once.
- **A typo in settings.json no longer moves your data or overwrites your synced settings.**
- **Screen readers can read Settings.**

<details><summary><b>Everything in 1.9.0</b></summary>

### Added

- **Choose your microphone in Settings.** Until now it could only be set in settings.json.
- **Add a per-app profile from Settings.** Profiles were advertised, but making one meant editing settings.json.
- **Screen readers can read Settings.** Its controls now have names and are visible to Windows accessibility tools.

### Changed

- **QuickDictate no longer stars its GitHub project by itself.** The free version may ask you instead, and it only acts if you click.
- `transcribe_file` sends up to three chunks of a long recording to the cloud provider at once, so an hour of audio comes back in less than half the time on a fast connection.
- The key test says "could not reach" when you are offline, instead of marking a good key as failing.
- The local model starts loading when you press the hotkey, not after you let go.
- A model download survives a dropped connection: it carries on from where it was instead of starting again.
- A single typing key (a letter, Space, Tab, Enter) can no longer be picked as a hotkey, because it would stop working in every other app. One you already use keeps working.
- Dictated file names, paths and links keep their spelling: `package.json` stays `package.json`.

### Fixed

- **Settings that fail to load are never treated as your choice.** A typo in settings.json, or a file held by another program, no longer moves your data folder, turns off Start with Windows, or sends defaults to your synced account. Saving over such a file keeps a copy first.
- **QuickDictate starts on a clean Windows.** It needed Microsoft's Visual C++ runtime, which Windows does not include. Local speech still needs it, and now says so before downloading a model.
- **Quiet microphones keep the last word**, and so does a local dictation on a slow PC.
- **A microphone that disconnects while you speak is reported at once**, not after you let go.
- A press with no API key saved says so, instead of saying the key was not accepted.
- A key you typed but did not add is kept when you click Done.
- Replacement rules that start or end with punctuation, such as `C++`, now work.
- AI cleanup says plainly when dictated text goes to OpenAI, and its setup steps match the app.
- "Check for problems" finds setups it used to pass.
- **Settings sync:** a failed first download can no longer be followed by a save that overwrites your cloud copy; "Stop syncing" says so when the cloud copy could not be deleted; and a refused sign-in for Connections dictation offers the sign-in again.
- A change you make to settings.json by hand is noticed however long ago you made it.
- "Paste again" is gone from the Settings history, because it pasted into Settings itself. **Copy** stays, and so do the hotkey and the tray item.
- An app that opens a second sound while quieted no longer stays quiet afterwards.
- An update that is already downloaded is not downloaded again each day.
- Problem reports remove dictated words from two more kinds of log line, and the whole Windows user folder name.
- Uninstall leaves other programs' files in a shared `logs` folder alone, and removes the set-aside settings copy, which can hold API keys.
- Statistics no longer count a PC twice when it returns after six months, and usage counts continue after a reset.

</details>

## [1.8.4] - 2026-12-23

**TL;DR**

- **Hold to paste again no longer waits for you to let go**: your last dictation is pasted the moment the hold time is up.
- **Settings opens on how to start talking**: your shortcut, whether dictation is ready, and a button to fix it if it is not.
- **Switching Windows between light and dark** no longer leaves Settings unreadable.

<details><summary><b>Everything in 1.8.4</b></summary>

### Changed

- The Application page now opens on how to start talking: the shortcut that is set, whether dictation is ready, and what is in the way if it is not, with the button that fixes it.
- Grey descriptions in the dark theme are a little lighter, so they are easier to read.
- **The card that offers QuickDictate from an AI assistant** can show a button for each assistant, a picture and its own colour, all sent by the Connections server.

### Fixed

- **Holding the toggle key pastes your last dictation again as soon as the hold time is up**, instead of waiting for you to let go. A hotkey with modifiers (Ctrl+Shift+D, say) still waits, so the held letter is not typed into your text.
- Settings no longer shows unreadable controls after the Windows light or dark theme is changed while QuickDictate is running.

</details>

## [1.8.3] - 2026-12-22

**TL;DR**

- **Use your account from ChatGPT**: Settings sync has a **Use in ChatGPT** button while you are signed in.
- **Off means off**: turning usage statistics off now also stops the app-opened event, and the privacy text matches what the app does.
- **Steadier windows**: About can always be reopened, and the recording pip no longer leaks memory when it closes.

<details><summary><b>Everything in 1.8.3</b></summary>

### Added

- **Use your account from ChatGPT.** Settings sync has a **Use in ChatGPT** button while you are signed in, and a small card may offer it after a save. It stops once you have connected.

### Fixed

- **Turning usage statistics off now also stops the app-opened event.** It used to go out at every launch whatever the setting said, and was not written down anywhere.
- **The privacy text now matches the app.** The usage report has been on by default since 1.8.0 and also counts which settings are used; README, SECURITY and the guide still said it was off by default.
- **The About window can always be reopened.** If Windows could not start its thread, QuickDictate kept treating About as open, and every later click did nothing until a restart.
- **The recording pip frees its bitmap when it closes.** It was deleted while still in use by its drawing surface, which Windows refuses, so the memory leaked.

</details>

## [1.8.2] - 2026-12-20

**TL;DR**

- **Instant microphone switching and volume-jump alerts**: QuickDictate now listens to Windows Core Audio push notifications instead of polling every 2 seconds, eliminating idle audio-device wakeups while reacting immediately to mic changes.
- **Instant preferred-microphone updates**: changing your preferred microphone in Settings now takes effect immediately instead of waiting for a poll tick.

<details><summary><b>Everything in 1.8.2</b></summary>

### Improved

- **Event-driven Windows Core Audio notifications.** Replaced the 2-second idle WASAPI/COM polling loop with `IMMNotificationClient` and `IAudioEndpointVolumeCallback` notifications, giving instant USB/RDP microphone switching and instant microphone volume-jump alerts with zero idle polling (keeping the 2-second poll as a fallback if COM notification registration is unavailable).
- **Immediate Settings microphone switching.** Updating your preferred microphone in Settings now wakes the capture thread immediately so the switch happens right away.

</details>

## [1.8.1] - 2026-12-20

**TL;DR**

- **Microphone volume jump alerts with one-click restore**: QuickDictate warns you via Windows notification, tray tooltip, and a Settings banner if another app changes your microphone volume, and lets you restore it in one click.
- **Adaptive silence detection**: dictation now adjusts to elevated background noise or cranked mic gain instead of hanging on the stop-to-paste tail or triggering false reconnects.
- **Cleaner error status**: stale "Last error" lines in Settings clear automatically once a dictation succeeds.

<details><summary><b>Everything in 1.8.1</b></summary>

### Added

- **Microphone volume jump alerts.** QuickDictate watches your default Windows microphone volume while following the system default. If another app (such as a game or voice chat) jumps or drops it by 20% or more, QuickDictate shows a warning balloon, updates the tray tooltip, and displays a banner in Settings with one-click **Restore** and **Keep** buttons. Returning the volume manually or switching microphones clears the alert automatically.

### Fixed

- **Adaptive silence floor for noisy microphones.** QuickDictate now adapts its silence threshold above elevated background noise instead of staying pinned to the fixed floor, preventing the stop-to-paste tail from hanging at its ceiling and stopping false stall reconnects. The threshold drops back to normal as soon as the mic gets quiet again.
- **Stale "Last error" messages.** Settings now clears any leftover "Last error" line automatically after a dictation completes with transcribed text.

</details>

## [1.8.0] - 2026-12-19

**TL;DR**

- **Cleaner Settings with Basic and Advanced modes**: a new Advanced toggle in the top right hides non-essential options until you need them, Settings sync moved into **Data & Sync**, and system options live in a redesigned **System** tab.
- **Faster dictation and lower CPU use**: event-driven audio wakeups replace polling, AVX2 resampling speeds up 48 kHz conversion, instant failover switches away from failed API keys without waiting, and audio and UI hot paths avoid extra allocations.
- **Smoother runtime and cleaner updates**: faster offline model loading, in-place log trimming, updated licence copy, and quieter background helpers.

<details><summary><b>Everything in 1.8.0</b></summary>

### Added

- **Basic and Advanced Settings toggle.** Settings now opens in a clean Basic view with a single **Advanced** switch in the header to reveal power-user controls across Application, Dictation, Data & Sync, and System.

### Changed

- **Redesigned Settings navigation.** Settings sync moved off Application into a dedicated **Data & Sync** tab alongside Data folder controls. System options (diagnostics, logs, tray icon, and uninstall) are organized into clear cards on the **System** tab.
- **Faster audio, lower idle CPU, and quicker failover.** Audio wakeups are now event-driven instead of polling, 48 kHz microphones use an AVX2 polyphase resampler, failed API keys trigger immediate failover without stalling the session, and the status pip and text pipeline avoid redundant allocations.
- **Smoother runtime.** Offline model loading uses sequential I/O, log files trim in place, background helpers run without flashing console windows, and licence text has been refreshed.

</details>

## [1.7.1] - 2026-12-17

### Fixed

- **Clicking a hotkey field in Settings now starts recording immediately.** Previously the field opened a blinking text cursor and only the small record dot on the right edge armed capture. The field now shows `Press a key...` while listening, and clicking elsewhere, pressing Escape, or switching tabs cancels recording. (#12)

## [1.7.0] - 2026-12-16

**TL;DR**

- **Signed updates**: QuickDictate now verifies releases against Connections' pinned signing keys before installing (with a one-release GitHub fallback in 1.7.0).
- **Check for problems, What's new, Send feedback, and built-in Uninstall**: built-in diagnostics, update highlights, a redacted feedback box, and a full in-app uninstaller.
- **Instant hotkey updates**: changing dictation keys, mode, mouse buttons, or re-paste timing re-binds immediately on Save without restarting.
- **Work licences and PC transfers**: work use is now US$19.99/year or US$1.99/month, with self-serve Move licence to this PC in Settings.
- **Faster dictation and lighter idle usage**: Connections Dictation pastes as soon as live words settle, quiet mics stop waiting an extra 0.8 s, and Settings/pip avoid redundant work.
- **Reliability and security fixes**: fixed STT key-pool testing, included all runtime files and local models in relocation/uninstall, and updated dependencies for RustSec advisories.

<details><summary><b>Everything in 1.7.0</b></summary>

### Added

- **Check for problems.** Settings → Advanced → Help and feedback now has a button that runs read-only checks and shows a plain report: the microphone and Windows mic privacy, the dictation key, your provider key and its connection, autostart, the licence and whether this version is the latest. Each problem has a one-line fix. Copy takes the report; Send to LunarWerx opens the Send feedback box with it attached as diagnostics, and nothing is sent until you press Send.
- **What's new after an update.** The first launch of a new version shows a card above the Settings pages with that version's changelog highlights, once per version and never on a fresh install. Dismiss hides it; Full changelog opens this file on GitHub.
- **Uninstall QuickDictate from Settings → Advanced.** QuickDictate has no installer, so this is the uninstaller: an optional leaving survey (reason, note, reply email; Skip is fine and a failed send never blocks it), then a confirm step listing exactly what will go. It removes the Start with Windows entry and, by your choice, the licence record (kept by default so a reinstall stays licensed), your history, settings and stats (kept by default) and the API keys it stored, then closes and deletes the program file.
- **Send feedback.** A new box (Settings → Advanced → Help and feedback, the About box's "Send feedback" link, and the tray menu's "Send feedback...") takes a kind, a message, an optional reply email and an optional "Include diagnostics" tick with the same redacted report the error-report page builds. "See what is sent" shows exactly what goes. Nothing leaves the PC until you press Send; a failed send copies your text to the clipboard and opens the GitHub issue page. The crash banner's "Send report" opens the box with diagnostics ticked.

### Changed

- **Updates are installed from a signed release manifest.** QuickDictate installs only what Connections has signed: the manifest must verify against keys pinned in the app, be for QuickDictate, be newer than your version, not be a replay, and not have expired, and the exe's address, size and SHA-256 come from it. A manifest that fails is refused and your installed copy is kept; a withdrawn release is never installed. The What's new card reads the same signed notes, with this changelog as its fallback. For 1.7.0 only, if the signed service cannot answer, GitHub's own latest release is used with every older check (including the Authenticode signer); that fallback is removed in the release after 1.7.0.
- **New hotkeys work the moment you press Save; no restart.** Changing the dictation keys, the mode, the mouse buttons or the re-paste timing in Settings re-binds them straight away. Save & Restart is still there for the settings that need it.
- **Work use is sold as US$19.99 a year or US$1.99 a month per installation.** The perpetual licence is no longer sold; a perpetual licence already held keeps working, and the Licence page calls it a lifetime licence. Both Buy buttons (Licence page, and the trial notice) open the yearly or monthly checkout.
- **Move a licence to this PC from Settings › Licence.** A key already active on another PC now offers **Move licence to this PC**, which takes the licence off the old PC and licenses this one. Moves are limited per licence; the email link stays as the fallback.
- **A business subscription that has ended now ends in the app.** A lapsed, cancelled or suspended subscription shows the notice for 3 days and then stops dictation; before, it kept working. Personal use is not affected, being offline or a Connections outage never ends a licence, and paying again brings the same key back by itself. A lifetime licence ends only if Connections revokes it.

- **The daily update check now counts active installs.** It sends the app version, your Windows generation and build (e.g. `win11-26200`), CPU type, locale, and the random install id as an `X-Install-Id` header, and `new=1` once on a fresh install's first check. The server keeps only a salted hash of the id. Nothing else is sent; see the README and SECURITY.md.
- **Connections Dictation pastes the moment you stop** once your live words have stopped changing, instead of waiting up to 2 s for the server to repeat them. Stop mid-word and it still waits for the server's last words.
- **A quiet mic no longer adds 0.8 s after you stop.** When none of your audio was loud enough to count as speech, the after-stop listening window used to start at the stop itself; it now starts when the transcriber last sent words.
- **Settings reads as sections and subsections.** Cards sit further apart, and the parts inside a card (AI cleanup, Offline models, Files, Licence key and the rest) are indented behind a thin accent line, so you can see where one section ends and the next begins.
- **Switches that depend on another sit under it.** "Fade other audio" now sits under "Other audio", "Log full dictated text" and "Install updates without asking" are indented under their parent, and the per-app profiles editor greys out while per-app profiles are off.
- **Lighter on the PC.** Requests to Connections reuse one connection instead of opening a new one each time, the cursor pip redraws only when it changes rather than on every mouse move, Settings no longer reads and unseals the sign-in file on every frame, and transcribing a file through Connections builds its upload in one copy instead of several.

### Fixed

- **API key testing and key-manager recovery.** Testing all speech-to-text keys no longer hits the AI cleanup key pool or endpoint after opening the cleanup key manager, and a failed save reopens the pool you were editing.
- **Data-folder relocation and uninstall cleanup.** `remote_config` cache and remaining runtime files now stay with the data folder, and uninstall removes them along with downloaded local speech models.
- **Settings, About, and diagnostics fixes.** Resolved remaining issues from the holistic engineering audit across settings UI, About window, and doctor checks.
- **Security and dependency updates.** Updated `curve25519-dalek` (`5.1.0`), `serde_json` (`1.0.157`), `serde`/`serde_core`/`serde_derive` (`1.0.230`), and `pin-project-lite` (`0.2.19`) to address RustSec advisories (`RUSTSEC-2026-0620`, `0649`, `0650`, `0659`) and yanked crate versions.

</details>

## [1.6.1] - 2026-11-12

**TL;DR**

- **Connections Dictation engine**: pick Connections in the speech-provider list and sign in; no API key needed.
- **One press, one paste**: the provider's last words join the same paste instead of a second one.
- **Start with Windows** now starts QuickDictate right at sign-in, and it starts without a microphone.
- **Clean-up leaves web addresses, abbreviations and file names alone.**
- **Privacy and safety**: copied passwords stay out of Clipboard History, updates are signature-checked, and one bad hotkey no longer disables the rest.
- **You can see why a dictation failed**, and a network filter's error page no longer benches your key.

<details><summary><b>Everything in 1.6.1</b></summary>

- **Clean-up no longer breaks web addresses, abbreviations or file names.** `example.com`, `e.g.` and `notes.txt` stay as you said them, and the English-only rules no longer run on other languages.
- **Picking Connections Dictation or Local now sticks** when you also have API keys saved.
- **A password you copied before dictating stays out of Clipboard History** when QuickDictate puts your clipboard back: the password manager's "do not record" marks are restored with it.
- **One bad hotkey no longer turns off every hotkey.** A key name QuickDictate cannot use falls back to its default, and Settings tells you. Out-of-range numbers in settings.json are repaired the same way.
- **You can see why a dictation failed.** The tray tooltip and Settings show the last error's reason. A crash leaves a short `last-error.txt` in the data folder, even with logging off.
- **A network filter's error page no longer benches your API key for hours.** Only the provider's own answer counts against a key.
- **Updates are checked for LunarWerx's signature before they install**, and the local engine's runtime is re-checked before it loads.
- **QuickDictate starts without a microphone** and picks one up when you plug it in. A restart or update can no longer leave it not running.
- **The status pip scales with your display.** Audio from 48 kHz microphones is filtered before it is converted, so high sounds no longer fold into speech.
- **AI clean-up waits up to 2 seconds** (it was 0.3 s, which skipped the default model almost every time).
- **Per-dictation timings are only written with logging on**, and the file is capped like the main log.
- **Every release now ships its third-party licence notices** (About, Third-party licences).
- **File transcription for AI apps** (`--mcp`) tries each of your keys, follows the same licence as dictation, tells the app it uploads audio, and never creates a settings file.
- **Settings written by a newer QuickDictate keep their new options** when an older copy saves, and a key that cannot be decrypted is kept rather than lost.

- **Start with Windows now starts QuickDictate as soon as you sign in, before other startup apps.**
- **Connections Dictation engine.** Pick **Connections** in the speech-provider list, then **Use my Connections minutes** to sign in with your Connections account. Audio streams live to the Connections Dictation service, so no API key is needed. Signing in for dictation does not turn settings sync on, and signing out removes the engine's access.
- **No Settings window at launch when you dictate without a key.** Starting with Connections Dictation selected, or with a local model installed, no longer shows the "No API keys configured" notice or opens Settings.
- **One press, one paste.** With output held until you release the hotkey, the provider's last words now join the same paste instead of landing a moment later as a second one that could overwrite the first before the app had read it. A press is also one entry in Recent transcriptions, so a long-press replay brings back the whole press.

</details>

## [1.5.0] - 2026-10-09

**TL;DR**

- **AI apps can now transcribe audio files with QuickDictate** (`quickdictate.exe --mcp`).
- **Save everything to clipboard**: every dictation stays one Ctrl+V away.
- **Business licences inside the app**: free for personal, nonprofit, school and government
  use; business use gets a 10-day trial, then US$19.99 once or US$1.99 a month.
- **Update checks send no install id**, and switching off daily checks stops them all.
- **DashScope defaults to its international host** for new setups.
- **A hotkey Windows stops answering now recovers on its own.**
- **Moving the data folder takes every file with it.**
- **Security**: AI cleanup no longer runs ahead for an app where it is off, app clipboard
  writes stay out of Clipboard History, and your OpenAI key is no longer sent to other cleanup
  hosts (the endpoint must be https).

<details><summary><b>Everything in 1.5.0</b></summary>

### Added

- **Use QuickDictate from AI apps (MCP server).** `quickdictate.exe --mcp` runs
  a headless Model Context Protocol server over stdio. It has no window, tray
  icon or hotkey, so it runs beside the app. Two tools: `transcribe_file` takes
  an absolute path to a wav, mp3, m4a/mp4, aac, flac or ogg file (optional
  `engine` and `language`) and returns the transcript with its duration; and
  `list_engines` shows the installed local models and the cloud providers that
  have a key here, and which one is used by default. Local models run offline.
  Cloud use sends the file straight to the provider with your own key. Long
  recordings work: a 90-minute file is decoded in one streaming pass. Settings ›
  Advanced has the `claude mcp add` command and a JSON config, each with a copy
  button.

- **Save everything to clipboard.** Settings › Behavior, or
  `keep_transcript_on_clipboard` in settings.json. When on, every dictation is
  left on the clipboard however it was delivered: typed as keystrokes, pasted
  with Ctrl+V (the restore of your previous clipboard is then skipped), or not
  delivered at all. A dictation that landed in the wrong window, or nowhere, is
  one Ctrl+V away. Off by default, because it replaces whatever you had copied.

- **Business licences, inside the app.** QuickDictate has been free for
  personal use and licensed for business use since v0.9.0, but nothing in the
  app knew the difference. Now the first launch asks once, in Settings, whether
  you use it for a for-profit business. Personal use, and use by charities,
  schools, public research, public safety, health and environmental
  organisations and government, is free and is
  not nagged or locked. Choosing business first opens a short explanation
  (business use needs a licence, the 10-day free trial, and what happens when
  it ends) with a **Back** button, and nothing is recorded until you start the
  trial. Business use gets a 10-day free trial with everything working; in its
  last three days each dictation start also shows a small notice in the corner
  of the screen (it never takes the focus, so the dictation still lands where
  you were typing), and after the 10th day the hotkey shows the notice instead
  of starting. Answered for-profit by mistake? The Licence page has **Switch to
  free use**, with an "are you sure?", and switching back and forth never
  restarts the trial.

  The new **Settings › Licence** page redeems the key from your purchase email,
  has Buy buttons for the perpetual licence (US$19.99 once) and the monthly
  plan (US$1.99 a month), and a link that opens an email to lunawerx@gmail.com
  to move or refund a licence you already hold (full refund within 14 days of
  paying), and shows only the key's last
  four characters. A redeemed key comes back with a certificate signed by
  Connections, which QuickDictate checks offline, so being licensed never
  depends on the network. The certificate is renewed quietly about once a day.
  A copy that was licensed and then went offline keeps working; only
  Connections saying the licence has ended stops it, and then only after the
  same three days of notice.

  There is no Settings switch between personal and business on purpose. The
  key and certificate are sealed with Windows DPAPI under your account.

### Changed

- **Update checks no longer send an install id.** The check now carries only
  the app version and QuickDictate's User-Agent, so it says which version is
  asking and nothing about which copy. The random `install_id` stays in
  settings.json, but only the opt-in usage report sends it.

- **"Check for updates daily" off now means no checks at all.** Opening the
  About window used to check every time, even with the setting off. Now it
  checks on open only while the setting is on; with it off, the pill reads
  **Check for updates** and checks once when you click it. The Settings
  **Check for updates** item still checks straight away, because that click
  is the request.

- **The usage-report setting now says "pseudonymous", not "anonymous".** The
  opt-in report carries your random install id, so it can be told apart from
  other copies even though it never names you. The switch now reads **Share
  pseudonymous usage stats with LunarWerx**, and its tooltip, SECURITY.md and
  the guides say what it sends in those terms. What the report sends and the
  `share_usage_stats` key are unchanged.

- **DashScope now defaults to its international (Singapore) host.** It used to
  default to the mainland-China host, so a new setup sent your voice to
  Alibaba's servers in mainland China unless you ticked **International
  account**. That tick is now on by default. Existing setups keep the host they
  were on: a settings.json with DashScope keys and no `dashscope_intl` stays on
  mainland China, because a mainland key does not work on the international
  host, and the next save writes that choice out. Untick **International
  account** on the DashScope card if your key is a mainland-China one.

- **"Stop syncing" now says what it really does.** It never deleted anything:
  it signs you out, and Connections moves your synced settings and up to 20
  earlier versions to your Connections Trash, where they are deleted for good
  when the Trash period ends. The button's tooltip and SETTINGS_SYNC.md used
  to say it deleted them from the server; they now say this, and that
  lunawerx@gmail.com deletes them at once on request.

- **Free use and the business trial are now in LICENSE.** QuickDictate is free
  for personal use and for nonprofit organisations and government bodies, and
  a business may try it free for up to 10 days on each installation. LICENSE
  now grants both in a paragraph from LUNARWERX LLC above the PolyForm text,
  which it only adds to.

- **Moving or refunding a licence is by email.** To move a licence to another
  PC or ask for a refund, email lunawerx@gmail.com.

- **The install id is called pseudonymous everywhere.** The README, the guide
  and the code comments now say "pseudonymous": the id is random and tied to
  no name, but it links one install's reports together. The README and the
  guide also say the About window obeys **Check for updates daily**.

### Fixed

- **Moving the data folder now takes every file with it.** The sign-in prompt,
  feedback survey and crash banner state, the usage report's last-sent stamp
  and the `error-reports` folder used to stay behind in the old folder, so the
  prompts could ask again and saved reports went missing from **Open folder**.

- **A hotkey Windows stops answering now recovers on its own.** Windows can
  stop answering a registered hotkey without a word: on one PC an F14 sent by
  Logitech G HUB did nothing for an hour, through a re-registration every
  minute, until one key-up for F14 was sent by hand. QuickDictate now watches
  its own hotkey keys. When one goes down and no hotkey message follows within
  about a quarter of a second, it registers the hotkey again and sends that
  same key-up once the key is released, so the next press works normally.
  When Windows still counted the key as down (a stuck key), it also handles
  that press itself; otherwise it leaves the press alone, since a Remote
  Desktop window, a key remapper or a game may have taken the key on purpose,
  and repairs the hotkey at most once every ten minutes.
  The watch never swallows or changes a key, ignores every key that is not a
  hotkey, and logs each such press plus a count of hotkey presses every half
  hour. It also logs a hotkey key that went down with an extra modifier held
  (a stuck Ctrl makes F14 into Ctrl+F14, which Windows will not fire) or while
  another program held the hotkey, so a dead key can now be told apart from
  one that never reached Windows.

### Security

- **The AI cleanup pass no longer works ahead for an app where it is off.**
  While the hotkey is down, QuickDictate starts the cleanup pass early so the
  answer is ready on release. It did that whenever cleanup was on for any app,
  so a dictation into an app whose profile turns cleanup off was still sent to
  the cleanup host. It now works ahead only when cleanup is on for the app
  that was in front when you pressed the hotkey.

- **Dictations the app puts on the clipboard stay out of Clipboard History.**
  A long dictation pasted with Ctrl+V, and every dictation left there by
  **Save everything to clipboard**, now goes on the clipboard marked for
  Windows to leave out of Clipboard History and Cloud Clipboard, so with
  either turned on Windows no longer keeps or syncs those transcripts. The
  restore of your previous clipboard works as before. The **Copy** buttons on
  the History page and the tray's recent transcriptions are you asking for a
  copy, so they still make an ordinary one that history can keep.

- **AI cleanup no longer lends your OpenAI key to other hosts.** With no
  cleanup key of its own set, the cleanup pass used your OpenAI speech key for
  whatever `polish_endpoint` named, so pointing it at Groq, Cerebras or a local
  server sent that host your OpenAI key with every dictation. The OpenAI key is
  now used only when the endpoint is OpenAI's own API; anywhere else needs its
  own key in **Manage keys**. The endpoint must also be `https://`, or plain
  `http://` to this PC only (a local model server), so a transcript and its key
  never cross a network unencrypted. Settings shows why the pass is off when the
  endpoint is refused.

</details>

## [1.4.0] - 2026-10-02

Local dictation that keeps up with you: text appears a quarter second after you stop, dictations
of any length up to four hours, the model kept loaded on request, and the first signed release.

### Added

- **The local model can now be kept loaded.** Settings › Behavior › **Never go
  to sleep**, or for a different window Settings › Speech-to-text provider ›
  **Release model**, or `local_idle_unload_minutes` in settings.json, where `0`
  means never. The default is unchanged at 10 minutes.

  The idle unload exists so a user who stops dictating does not have multiple
  gigabytes of weights pinned for the rest of the tray app's uptime, and that is
  still the right default. But reloading costs several seconds and the cost is
  paid at the worst possible moment: not while you are away, but on the very
  next thing you say when you come back, which reads as "it's slow today"
  rather than "it just reloaded".

  Measured over 1,340 real dictations, transcriptions within 25 seconds of a
  reload had a median of 2.41s against 0.50s warm, and **73% of every
  slower-than-3-second dictation followed a reload**. On a machine with the RAM
  to spare, `0` removes that entire class.

### Fixed

- **Long Parakeet dictations no longer stall.** A long recording now reaches
  Parakeet as clips of at most 35 s cut at quiet moments, as Cohere's already
  did. In one pass, a 178 s dictation took 20 s on an RTX 3090 and a 177 s test
  clip 8.7 s the first time; clipped, the same clip takes 3.0 s, with no words
  lost at the cuts (9.1% vs 10.4% word errors on a 199 s read-aloud test).
- **Local dictations are no longer cut at six minutes, and a long one is
  ready about a second after you let go.** Everything said after minute six
  used to be dropped, because the whole recording was decoded in one pass after
  release. A long dictation is now transcribed while you speak: each finished
  35 s stretch goes to the model in the background, so release only waits for
  the last few seconds. Through the real dictation path with Parakeet, a 199 s
  recording finished 0.34 s after release, word for word the same as decoding
  it whole. A four-hour safety stop remains for a dictation nobody ended.
- **Text arrives up to a second sooner after you stop, on every provider.**
  After the stop key, QuickDictate keeps listening until you have been quiet
  for the "Keep listening after" window (0.8 s by default), in case a last
  word is still coming. That quiet used to be counted only from the key
  press, so someone who had finished talking a second earlier still waited
  the whole 0.8 s; in the owner's logs that wait was 0.82 s on every one of
  40 dictations and caught nothing each time. The quiet before the key press
  now counts, so the wait is 0.25 s when you had already stopped talking.
- **Local dictation: the model is done by the time QuickDictate stops
  listening.** The leftover audio starts decoding the moment you press stop,
  while QuickDictate listens for a last word, instead of after; a word that
  does arrive restarts it. A dictation of 20 s or more also sends each
  finished stretch to the model at your next pause, so only the words since
  your last pause are left at the end. On an RTX 3090 with Parakeet the wait
  after the key press (listening included) went from 1.0-1.6 s to 0.25-0.32 s when
  you had paused, and 0.8 s when you stopped mid-sentence, for 11 s, 30 s and
  199 s recordings alike, with the same words as before.

### Security

- **Release builds are code-signed.** `quickdictate.exe` is signed by
  LUNARWERX LLC through Azure Artifact Signing before it is hashed and
  published, with an RFC 3161 timestamp so the signature stays valid after the
  short-lived signing certificate expires. The release run authenticates to
  Azure with GitHub's OIDC token; no signing secret is stored in the
  repository. The run fails rather than publish an unsigned or untimestamped
  executable.

## [1.3.0] - 2026-10-02

Newer, faster speech engines across the board, from a live test of every model QuickDictate
uses (four 16-20 second recordings, timed from key release to final text).

### Added

- **OpenAI now defaults to `gpt-live-transcribe`.** On four 16-20 second test clips the final
  text arrives about 0.55 s after you let go of the key instead of 1.13 s, words appear while you
  are still talking (the old default showed nothing until release), and it made no word errors
  where `gpt-4o-transcribe` made 0.9%. Custom vocabulary goes in as its keyword list. Set
  `stt_model` to `gpt-4o-transcribe` to keep the old model.
- **DashScope now defaults to Qwen-Audio 3.1 (`qwen-audio-3.1-asr-flash-streaming`).** Alibaba
  calls Paraformer an older generation to migrate off; on the same clips Qwen-Audio 3.1 made
  1.5% word errors against Paraformer's 3.6% for about the same speed, covers 30 languages
  including every one Paraformer did, and still detects the language on its own.
- **A third offline model: NVIDIA Parakeet TDT 0.6B v3.** The smallest (524 MiB) and fastest
  local option: on an RTX 4070 Ti it loads in 1.7 s and turns a short phrase into text in 0.12 s,
  against 5.5 s and 0.31 s for Cohere. It covers 25 European languages; QuickDictate sends it
  the bare language code (`en-US` goes as `en`), which it needs. Pick it under **Local (offline)**
  in Settings and click **Install**; it shares the existing runtime.
- **Custom vocabulary now reaches the offline Whisper model.** Names and jargon on the Vocabulary
  page used to bias only the cloud providers; the local Whisper Large v3 Turbo run now gets them as
  its initial prompt, re-applied to every 30-second window of a long dictation, so a contact's or
  company's exact spelling survives offline too. Cohere Transcribe has no prompt input and is
  unchanged.
- **App-compatibility list for pasting.** Before each paste, the focused window's exe, window class
  and title are checked against a versioned list that picks the delivery that works there: always
  keystrokes (legacy consoles, mintty, PuTTY and Remote Desktop, which ignore Ctrl+V or see another
  clipboard), always the clipboard, or leave the text on the clipboard for a window that drops
  injected input (the pip then shows `app`). The list ships with the app and a
  `quickdictate-app-compat.json` in the data folder extends or overrides it without a new release.
  See "Apps that need a different paste" in docs/GUIDE.md.

### Changed

- **Offline runtime updated to transcribe.cpp 0.2.4** (from 0.1.3, a 17 MB download). It fixes
  Whisper silently dropping the end of a sentence after a pause when a vocabulary prompt is set,
  frees GPU scratch memory after each dictation, trims Parakeet's memory use, and stops long
  outputs being cut short. Cohere also loads a little faster here (4.1 s vs 4.6 s) and decodes
  a short phrase in 0.25 s instead of 0.31 s. **An installed model is kept:** the app fetches
  only the new runtime on its first start (or first dictation) and removes the old runtime unless
  another running copy still has it open.
- **Less CPU between dictations.** The microphone stays open so a press starts instantly, but
  while nobody is dictating its audio is no longer converted sample by sample only to be thrown
  away.

### Fixed

- **The AI cleanup pass works with OpenAI's GPT-5, GPT-6 and o-series models.** It always sent
  `temperature: 0`, which most of them reject, and let them think for seconds first. Those models
  now get no temperature and `reasoning_effort: "none"`, falling back to `"low"` (remembered per
  model) for the ones that refuse it, such as `gpt-6-astra`. The default stays `gpt-4.1-mini`: in
  the same test it was as fast as any newer OpenAI model (0.9 s) and fixed 6 of 7 planted
  mistakes.

## [1.2.2] - 2026-09-24

A maintenance release with no change to how the app behaves.

### Changed

- **Model downloads run on the same code, reorganized.** The parallel and single-stream download
  steps for local models shared one long list of arguments across seven functions; they now share
  one download description instead. Downloads, resume after a failed range, cancellation and the
  SHA-256 check behave exactly as before.
- The last Architect warnings are resolved: four groups of look-alike tests became table-driven
  tests (every case is still checked), and the five remaining look-alike code blocks each carry a
  note saying why they are left as they are.

## [1.2.1] - 2026-09-24

### Fixed

- **An OpenAI key with no credit left is caught before you dictate on it.** OpenAI accepts such a
  key's connection and says nothing until it has transcribed audio, so the startup key check passed
  it and your first dictation failed. The one-time check now sends a second of faint noise and
  commits it, which surfaces "no credit" right away; a key that passes is remembered and never
  checked again.

- **Settings sync no longer lets one PC overwrite another's newer settings.** A Save pushed every
  synced setting, so a PC that had not pulled recently wrote its stale copy over a change made on
  your other PC. Sync is now a three-way merge against the cloud copy this PC last saw (kept in
  `quickdictate-sync-baseline.json`): a Save sends only what changed here, and a pull applies only
  what changed in the cloud, so a change saved here while offline is not reverted either.
- **A text replacement you delete stays deleted.** The cloud merges pushes key by key and only an
  explicit delete removes a key, so a removed replacement used to come back on the next pull.
- **The pip follows a per-app profile's provider.** With a profile that puts one app on Google,
  OpenAI or the local model while your default streams, the pip showed a frozen "0" instead of its
  spinner, and on release skipped the "still working" state the local model needs.

## [1.2.0] - 2026-09-24

A whole-codebase review (eight reviewers, every serious finding put to a skeptic) found 51
problems; this release fixes the ones below, plus the Architect's duplication and complexity
items, and adds the fade.

### Added

- **Other audio fades instead of snapping.** With Settings -> Dictation -> **Other audio** on,
  music now glides down over a quarter second as you start and swells back over about half a
  second when QuickDictate stops listening, instead of cutting out and jumping back. **Fade other
  audio** (on by default) switches it off for an instant change. Either way each app ends exactly
  where it did before, so a fade never changes what gets put back.

### Changed

- **Building from source now needs Rust 1.95** (was 1.93). Two dependencies had moved past the old
  floor and were held back for it; with it raised, the settings window is on eframe 0.36, HTTPS on
  reqwest 0.13 (still the Windows TLS stack, and still honouring the Windows proxy settings), and
  the Start-with-Windows switch on windows-registry 0.100. Nothing changes for anyone running the
  released exe.

### Fixed

- **A short press no longer vanishes when you let go before the provider connects.** Releasing
  during the handshake threw the whole press away, so whether a quick "sounds good" was typed
  depended on network latency. The buffered audio is now sent and transcribed.
- **A failed dictation now says so.** A provider error on a press that produced no words (the
  local model failing, Google rate-limiting its only upload, a server closing the connection
  mid-press) used to end quietly with no pip, and the key was even credited with a success. It now
  raises the error pip, and a key that failed is never marked good.
- **A sentence is no longer typed twice after a stalled connection is replaced**, when the old
  server's late answer lands during the reconnect.
- **Wrong keys are no longer benched.** OpenAI's generic `invalid_request_error`, a DashScope
  parameter or throttling error, a Google 400 about the audio, and a server hiccup on Deepgram,
  AssemblyAI, DashScope or OpenAI all used to mark a good key dead or out of credit; they are now
  treated as the passing faults they are.
- **Local dictation past six minutes keeps its first six minutes** instead of losing everything.
- **The local model remembers a GPU failure**, instead of loading twice (GPU, then CPU) on every
  dictation after the first.
- **Per-app profiles stay put for the whole press.** A key retry used to re-read the profile from
  whichever window was in front by then, and the pip, error kind and usage stats now follow the
  provider the profile actually chose.
- **"Scratch that" is safer**: held Ctrl or Alt no longer turns its backspaces into
  delete-word or undo, it only undoes the most recent paste into the same field, and repeated
  undos walk back one paste at a time.
- **Your clipboard is never lost to a busy clipboard.** If QuickDictate cannot save what was on
  it, it types the text instead of pasting over it.
- **An ellipsis or a trailing hyphen no longer gets a period added** at the end of a paste.
- **A dictation still running when the app quits or updates is now pasted and saved to history**
  instead of dropped, and the clipboard is restored before the process exits.
- **Settings could not load? Your settings file is no longer overwritten with defaults** at
  startup; it is backed up to `settings.json.bad` and reported. A settings file saved with a
  byte-order mark now loads.
- **"Encrypt keys at rest" now covers the AI-cleanup key too**, and **"Default settings" keeps
  that key and the encryption choice** as its dialog promised.
- **Settings sync in the background now pushes only your usage stats**, never this machine's
  possibly stale preferences over newer ones from another PC.
- **The anonymized usage rollup reports only this PC's numbers**, not totals merged in from your
  other synced machines.
- **Settings window**: keys typed into an open key manager are no longer lost when you close the
  window; "Save and restart" no longer stalls if the window is closed while it syncs; the app's
  own saves (including the tray's hide-icon switch) no longer set off the "settings.json was
  edited" prompt; a sync pull no longer writes your unsaved edits or skips the save's side
  effects; a missing Segoe UI Semibold font can no longer crash the window.
- **Updates**: the "update available" notice survives a restart and comes back after an error
  tooltip clears; clicking Update after a staged install relaunches instead of failing with
  "Access is denied"; a hung downloaded exe is killed instead of locking the swap.
- **Hotkeys and mouse buttons**: a mouse-button hotkey whose hook Windows silently removed comes
  back within a minute; a press queued during local processing that ended in an error no longer
  starts a dictation later on its own.
- **History** saves from different threads can no longer overwrite a newer list with an older
  one, and the About box no longer leaks two bitmaps each time it opens.
- **Error reports** mask dictated text that `log_transcripts` wrote to the log tail.
- **Moving the data folder** no longer carries off a `logs` folder that is not QuickDictate's.
- **The list of quieted apps now moves with your data folder**, so moving the folder can no longer
  strand a crash's leftovers where the next launch does not look.
- **An app that a crash left quiet and that only starts playing mid-dictation** is put back before
  it is quieted again, so its quiet volume is never mistaken for its normal one.
- **Every duck is written down before any volume moves**, so even a crash in the middle of a fade
  leaves a list the next launch can repair.
- **A pre-release version no longer breaks the build.** The exe's Windows version resource split
  the version string on dots and handed the resource compiler `0-fade`; it now takes the numeric
  parts Cargo already provides, and the full string still shows in the file's properties.

## [1.1.0] - 2026-09-24

### Added

- **Mute or turn down your music while you dictate.** Settings -> Dictation -> **Other audio**
  offers "Mute" or "Lower to 10/20/30/50%". When a press starts, every other app that is playing
  sound (music, a video, a call) goes quiet, and the moment QuickDictate stops listening each one
  comes back to exactly where it was. It works on each app's own volume, the sliders the Windows
  Volume mixer shows, so the system volume and QuickDictate's start/stop sounds are untouched.
  - An app you adjust mid-dictation keeps your change: only a volume still as QuickDictate left it
    is put back.
  - Something that starts playing mid-dictation is quieted too, within a second.
  - Back-to-back presses share one duck, so the music does not pop up between them.
  - A crash cannot leave your music muted for good. Windows remembers per-app volume across
    launches, so the quieted apps are listed in `quickdictate-ducked-apps.json` while a press is
    live, and the next launch puts back anything a crash or a killed process left down, including
    an app that was closed while it was quiet.

  Off by default. It never waits on the press: the volume changes happen on their own thread.

## [1.0.0] - 2026-09-20

### Fixed

- **Sign-in, settings sync and the update check reached a domain that no longer exists.** The
  `.icu` registry suspended `connections.icu` on 2026-09-18 and the whole zone went NXDOMAIN - no
  DNS record at all - so from that date every one of those calls failed at resolution. Nothing
  reported it, because a name with no record returns no status code and writes no log; it simply
  fails inside the same error path a flaky network uses. Connections' backend has moved to
  `connectionsapi.com` and QuickDictate now names it: `accounts.connectionsapi.com` for sign-in,
  `studio.connectionsapi.com` for settings sync and the update check.

  These hosts are compiled into the binary, so an installed copy could not be repaired from our
  side at any price - this release is the only way a copy already on someone's PC starts working
  again.

### Changed

- **The version line moves to 1.x.** The package now declares 1.0.0 (was 0.10.0), so the next release is 1.0.0 rather than another 0.x (owner directive, 2026-09-18: no public project stays on a zero major).

## [0.10.0] - 2026-09-18

### Added

- **A commercial licence you can simply buy.** QuickDictate is free for personal and other
  noncommercial use. Commercial use is now US$19.99 once (a perpetual licence covering every
  release) or US$1.99 a month, per installation, through Connections' hosted checkout, instead
  of "open an issue to arrange one". Links and terms are in `LICENSE`, the README, the guide and
  the site's pricing page. There is nothing to activate in the app; the emailed key is the proof
  of licence.

- **DashScope recovers a connection that goes quiet mid-recording**, like ElevenLabs, Deepgram
  and AssemblyAI already did. Measured against the live API before switching it on: the first
  words arrive in 0.73 s and an update every half second after that, the fastest of any
  provider here.

- **Google and OpenAI keep the pip up until your words land.** They say nothing until the
  recording is sent, so the pip used to vanish the moment you let go and the text appeared a
  second or two later with nothing on screen in between. The pip now stays, with its spinner,
  until the transcript arrives, and unlike the local model a new press still starts at once
  instead of waiting its turn.

- **Keys are checked for the ElevenLabs "terms not accepted" problem before you ever dictate on
  them.** A key whose account never accepted the Scribe terms connects and works for exactly ten
  seconds of audio, so the usual key probe passes it. Now, at startup and in Test keys, each
  ElevenLabs key that has not been checked before streams twelve seconds of faint noise (sent
  ten times faster than real time, about four seconds in all), and a key the server cuts off is
  benched and logged before any press can land on it. A key that passes is remembered in
  `quickdictate-key-checks.json` (a one-way fingerprint, never the key) and never re-checked, so
  the check costs each key twelve seconds of quota once. A key that fails is checked again at
  the next launch, so accepting the terms brings it back on its own.

### Fixed

- **A tiny microphone glitch no longer punches a two-second hole in a dictation.** cpal 0.18 (the
  audio library, updated 2026-09-17) began reporting Windows' "some samples were dropped" flag as
  a stream error, which 0.15 had ignored. QuickDictate treated every stream error as a dead
  microphone, so it closed the mic and reopened it, losing about two seconds of speech each time,
  several times an hour whenever the machine was busy. Such a glitch is now logged and the
  recording carries on; a microphone that really stops is still reopened.

- **A second copy started with `QUICKDICTATE_DATA_DIR` no longer raids the main install's data
  folder.** The variable is meant for tests and portable installs, but a run under it still
  swept the folder the regular install had recorded and moved its log, stats, update cache and
  history into its own, and re-pointed the marker so the regular install would follow. A copy
  run that way with history turned off then deleted the moved history outright. Such a run now
  leaves the regular install's folder and marker alone.

- **Long dictations no longer stop dead at about ten seconds on a key whose ElevenLabs account
  has not accepted the Scribe terms.** ElevenLabs lets such a session run for about ten seconds
  and then closes it with `unaccepted_terms`. QuickDictate treated that as an ordinary close,
  kept the key at the head of the pool, and every press longer than ten seconds lost everything
  said after that point while the pip still showed Listening. The key is now benched like a
  rejected one, the press moves to the next key with the text it already had, and the log says
  which account needs its terms accepted.

- **A server that closes the connection mid-press is now actually replaced.** 0.9.2 promised
  this, but the first audio send after the close failed and the sender stopped right there,
  before the replacement logic ever looked, so the rest of the press went nowhere. The refused
  audio now opens the replacement itself and is replayed into it with the rest of the segment.

## [0.9.2] - 2026-09-11

### Fixed

- **Dictation no longer "stops listening" partway through a sentence.** ElevenLabs was
  caught, four times in one minute, sending one committed sentence and then nothing at all for
  the rest of the press: no partials, no commit, not even an answer to the final flush, while
  the socket kept accepting audio. The pip's word count froze and only the first sentence was
  pasted. Now, if the provider says nothing for five seconds while speech is going out, the
  session opens a replacement connection on the same key and replays everything since the last
  committed sentence into it, so the words spoken into the dead connection are transcribed
  after all. At most two replacements per press. ElevenLabs, Deepgram and AssemblyAI opt in,
  each measured against its live API to answer speech within about a second. Google, the local
  model and OpenAI answer only once the recording is committed, so the watchdog stays off for
  them; DashScope waits until its keys work again. A server that closes or resets the socket
  mid-press is replaced at once.

- **The tail of a dictation is no longer thrown away when you press again quickly.** When the
  provider had left the last few words uncommitted, releasing and pressing the hotkey again
  within about a second discarded them as "superseded". Those were exactly the words that had
  gone missing above. A finished press now delivers whatever it still holds; only a dictation
  you discarded on purpose (the long-press replay) is withheld.

- **A key dying mid-dictation no longer eats the sentences before it.** When the provider
  rejected the key partway through a press (out of credit, rate-limited), the attempt was
  abandoned and the next key tried, but the sentences already transcribed and waiting to be
  pasted at release went with it. They are now carried into the next attempt (and pasted in
  order at release), or pasted outright if no key is left. ElevenLabs' non-credential errors
  (`transcriber_error`, `input_error`, a bare `error`) also stop being treated as a bad key:
  they no longer bench a working key, and if the server then closes or goes quiet the
  replacement connection above takes over with the text intact.

- **ElevenLabs' advisory messages reach the log.** `warning`, `commit_throttled`,
  `insufficient_audio_activity`, `queue_overflow`, `resource_exhausted` and
  `session_time_limit_exceeded` used to be dropped unread, so a session that went quiet after
  one was undiagnosable. They are logged now, `rate_limited` (the name in ElevenLabs' own
  spec) rotates the key like the other rate-limit shapes, and any other unknown frame is
  logged at debug level.

- **An OpenAI key with no credit left hung the dictation instead of moving to your next
  key.** OpenAI reports an exhausted balance in a message QuickDictate was ignoring, so the
  press waited out its whole timeout in silence: nothing pasted, no error shown, the dead key
  still counted as working, and a second key that would have transcribed the dictation never
  tried. It is now read as "out of credit" and the next key takes over.

- **The pip no longer shows a frozen "0" on Google and OpenAI.** Those providers send no text
  until the recording is committed, so the live word count had nothing to count, but only the
  local model got the rotating ring instead. Whether the pip counts or spins is now the
  provider's own answer rather than a hardcoded name, so any future provider gets it right.

## [0.9.1] - 2026-09-10

### Fixed

- **Updating no longer wipes your dictation history.** The History list (and the tray's
  "Recent transcriptions") is now saved to `quickdictate-history.json` in the Files folder
  after every dictation, so it comes back after a restart and after a self-update. It stays on
  this PC: never synced, never sent anywhere. A new **Keep dictation history between
  restarts** switch on the Advanced page (on by default) turns this off and deletes the file.

- **The update banner's button says "Update" and does it.** It used to say "Review…" and
  only open the About window, leaving you to find and click the pill there. Now it opens
  About and starts the download at once.

- **After an update started from Settings, Settings comes back.** The relaunched app used to
  reopen only the About window, so the Settings window you had been using was simply gone.
  It now reopens whatever was on screen: Settings, with About on top if that was open too.

## [0.9.0] - 2026-09-10

### Changed

- **The Settings window has five pages instead of three.** **Vocabulary** gets a page of
  its own, with an editor that fills it, instead of a four-row box at the bottom of
  Dictation. **Advanced** takes the set-and-forget switches off Application: key prewarm,
  the tray icon, logging, error reports, usage stats, per-app profiles, and the Files
  folder. Application is now just the provider and keys, the everyday behaviour toggles,
  and settings sync. Anything that used to say "Settings ▸ Application ▸ Files" means
  "Settings ▸ Advanced ▸ Files" now.

- **History is taller, and you can copy several dictations at once.** The list takes the
  whole page. Tick any rows (the box, or the text itself), then **Copy selected** puts
  them on the clipboard oldest-first with a blank line between each, the same shape the
  tray's "Copy all" produces. **Select all** ticks what the filter is showing. The per-row
  Copy and Paste again buttons are icons now.

- **Connect timeout is 6 s, down from 10.** A provider that is not answering shows the
  network pip after six seconds instead of ten, the same bound the startup key probe
  already used.

- Dependencies refreshed to their latest compatible versions; the build script moved to
  embed-resource 3.

### Fixed

- **A dead key could lock you out of dictation for half a minute.** One stalled handshake
  on a working key benched it for 30 s; with the other key already out of credit, every
  press for the next half-minute failed with "no API key available", and the log showed
  the dead key being tried again and again. Now a transient failure benches a key for two
  seconds, not thirty; a key that is merely cooling is still offered rather than failing
  the press outright; a handshake that times out is treated as the network's fault (no
  key is benched, and no other key is sent to wait out the same stall); one press never
  tries the same key twice; and the failure is named on the pip (rejected keys, out of
  credit, rate limited, or network) instead of a bare "!".

- **Per-app profiles that pick a different provider forgot every key rejection.** The
  session built a fresh key pool for the overriding provider on every attempt, so a dead
  key there was tried again on every single attempt and every press. Those pools are
  kept per provider now, like the main one.

- **A key rejected while you were letting go of the hotkey was reported as success.** The
  retry shell stopped rotating once the button was up and quietly returned "ok"; it now
  reports the rejection so the pip says what happened.

- **The headless screenshot script stopped every running QuickDictate**, including the
  one you were dictating with. `scripts\ui_shot.ps1` now runs an isolated copy from a
  scratch folder with its own settings and its own single-instance mutex, and kills only
  that.

### Added

- **A crash banner in Settings.** If `quickdictate-panic.log` picked up a fresh entry since your
  last session, the next time Settings opens you'll see a small dismissible strip offering to
  open the same redacted report "Create an error report..." builds. Only appears when **Enable
  local error reports** is already turned on, and only for a crash from here forward, not any
  history from before you turned that setting on. Nothing here is sent anywhere. Turning on
  **Enable local error reports** now also starts the panic log itself recording crashes, so the
  banner and "Create an error report..." both work even if **Write quickdictate.log** is left off.

- **Local, opt-in error reports.** Off by default; turn on **Enable local
  error reports** in Settings and a new **Create an error report...** button
  builds a plain-text report from your version, active provider, and recent
  `quickdictate.log`/`quickdictate-panic.log` lines, redacted of anything
  that looks like a key, token, or `Authorization:` header, never audio or
  dictated text. You review (and can edit) the report before anything
  happens; there is no LunarWerx error-reporting endpoint, so "Save to
  file..." is the only action, and it writes a timestamped file under
  `error-reports\` in your data folder for you to attach to a GitHub issue
  yourself. Nothing here ever makes a network call.

- **An occasional "how's it going?" feedback prompt.** After you've dictated with QuickDictate
  for a couple of weeks and a handful of sessions, the next time you save Settings you may see a
  small strip asking for 30 seconds of feedback, at most once a quarter. Saying yes opens a
  pre-filled GitHub issue in your browser; declining costs nothing and it simply asks again next
  quarter. Reuses the same cadence-gated approach as the sign-in nudge, kept as its own state
  machine so the vendored `nudge_engine.rs` stays untouched (see `src/feedback_survey.rs`).

- **Optional anonymized usage report to LunarWerx.** A new, off-by-default
  Settings toggle ("Share anonymous usage stats with LunarWerx") sends one
  daily rollup of this install's lifetime word/audio/dictation totals and
  provider mix, aggregated numbers the app already tracks locally for its own
  Usage statistics charts (`src/stats/usage.rs`). Nothing new is collected: no
  dictated text, hostname, username, or account identity is ever included, and
  the only identifier sent is the same anonymous, crypto-random `install_id`
  already used for update checks. See `src/stats/report.rs`.

- **Mouse buttons can be hotkeys.** The middle button and the two thumb buttons
  (the ones usually labelled Back and Forward) can now drive dictation, on their
  own or with modifiers: `mouse3`, `mouse4`, `mouse5`, or e.g. `ctrl+mouse4`.
  Record one exactly as you record a key, by clicking the dot in the hotkey field
  and pressing the button.

  Previously this was impossible in three separate ways, all fixed: the recorder
  only listened for key presses and ignored mouse buttons entirely; the combo
  parser had no names for them; and Windows' `RegisterHotKey`, which every
  hotkey rode on, is keyboard-only and cannot bind a mouse button at all. Mouse
  bindings now take a different route, a low-level mouse hook, which re-arms
  itself on the same one-minute timer that keeps the keyboard hotkeys alive
  through sleep, session locks, and RDP reconnects.

  A bound mouse button is **claimed**: it stops reaching whatever is under your
  cursor, so a thumb button bound to dictation no longer also navigates your
  browser back. Set `"mouse_hotkey_passthrough": true` to share the button
  instead of claiming it. Modifiers must match exactly, as they do for keyboard
  hotkeys, so binding plain `mouse3` leaves Ctrl+middle-click alone.

  Left and right click are deliberately not bindable: claiming one would
  suppress it system-wide, including the clicks needed to get back into Settings
  and undo it.

  Mouse hotkeys also answer to *injected* clicks, not just physical ones. That
  sounds like a detail and is the difference between the feature working and
  silently doing nothing in two common setups: a Remote Desktop session, where
  every click is delivered by the RDP stack rather than a local device, and a
  mouse whose vendor driver (G HUB and friends) remaps a button by synthesizing
  it. QuickDictate only ever injects keystrokes, never mouse input, so there is
  no feedback loop to guard against here.

  When a bound button is pressed but the held modifiers don't match, the log now
  says so, with both the expected and the actual modifiers. A stuck Ctrl or
  Shift (which RDP sessions produce routinely) otherwise makes a correctly
  configured hotkey look dead for no visible reason.

  Note that Remote Desktop cannot carry the two thumb buttons at all: its base
  protocol has left/right/middle and the wheel, and the extension that adds the
  others is not sent by most clients, including the mobile apps. Bind and test
  thumb buttons at the physical machine. See docs/GUIDE.md.

- **Pick which microphone to record from**, with the new `input_device` setting.
  Empty (the default) keeps the old behaviour of following the Windows default
  recording device; any part of a device name pins that one (`"yeti"`).
  Matching is case-insensitive, and a named device that isn't present falls
  back to the default rather than failing, because an absent microphone must
  never be the reason dictation stops working.

  Useful for dictating from another machine, with one caveat worth stating
  plainly: an app can only record a microphone that exists on the machine it
  runs on. Your voice reaches the PC only if the remote-desktop tool publishes
  your local mic there as an audio input device. Microsoft's client does when
  you enable it; RustDesk and Chrome Remote Desktop do not forward the client
  microphone at all. When such a device exists, name it here like any other.
  There is deliberately no transport detection or per-product special-casing:
  the substring match already covers every case, and no amount of
  session-sniffing can make absent audio appear.

- **The running capture now follows microphone changes.** Previously the stream
  was rebuilt only after it *failed*, so a device that merely appeared next to a
  perfectly healthy one was never switched to, and a mid-run mic change needed a
  restart. It now re-checks every couple of seconds and switches over on its
  own, logging the change; a swap is not treated as a fault, so the error pip
  stays quiet.

### License

- **License: PolyForm Noncommercial 1.0.0.** Starting with this release QuickDictate is
  source-available and free for personal and any other noncommercial use; commercial use
  needs a separate license from LunarWerx Studios. Releases through v0.8.0 were MIT, and
  that grant stays in effect for those copies. The badge, the About box, and the exe's
  version block all say so now.

## [0.8.0] - 2026-08-15

### Added

- **Choose where QuickDictate keeps its files.** Until now the `logs\` folder,
  the usage stats, the settings-sync credential blob, and the update cache were
  all written next to the executable. That is fine when the exe has its own
  folder and unpleasant when it does not: an exe kept on the Desktop turned the
  Desktop into a scratch directory. **Settings ▸ Application ▸ Files** now
  points them anywhere, with **Use AppData** as a one-click preset
  (`%LOCALAPPDATA%\QuickDictate`) and **Next to the app** to go back. Existing
  files are moved across on the next start, and nothing is ever overwritten.

  Equivalent to the new `data_dir` key in `settings.json` (`%VARIABLES%` are
  expanded; the path must be absolute). The environment variable
  `QUICKDICTATE_DATA_DIR` overrides both, for scripted portable installs.

  Moving the folder a second time works too: the folder in use is recorded in
  `%LOCALAPPDATA%\QuickDictate\active-data-dir.txt`, so going from one custom
  location to another carries the stats and sync credentials along instead of
  stranding them in the folder being abandoned.

  `settings.json` itself stays where it is, since it has to be found before it
  can be read, but it is now also looked for in `%LOCALAPPDATA%\QuickDictate` so
  the executable's own folder can be left completely empty. `data_dir` is a path
  on one PC, so it is never synced.

### Changed

- **`cargo deny` replaced `cargo audit`.** It checks the same advisories plus
  dependency licenses, duplicate and wildcard versions, and crate sources.
  Config moved from `.cargo/audit.toml` to `deny.toml`, and the old ten-entry
  advisory ignore list is gone rather than migrated: every entry was reachable
  only through a non-Windows target, and pinning the Windows triples removes
  those crates from the scanned graph outright.
- **The toolchain is pinned** (`rust-toolchain.toml`,
  `stable-x86_64-pc-windows-msvc`), matching CI and the release build. A
  developer machine defaulting to the GNU host was building a different thing
  from the one that ships. `Cargo.toml` now also declares a tested `rust-version`.
- CI gained `deny`, `msrv`, and `unused-deps` jobs; `scripts\check.ps1` mirrors
  all of them, and `scripts\install-hooks.ps1` wires it in as a pre-push hook.

### Fixed

- **`webbrowser` updated to 1.2.4** (RUSTSEC-2026-0257, browser argument
  injection via the `BROWSER` variable). Not exploitable here (the flaw is in
  the crate's Unix path and QuickDictate is Windows-only), patched anyway.
- **Panics that would have been invisible.** `clippy::unwrap_used` and
  `clippy::expect_used` are now enabled crate-wide and enforced by CI. A release
  build has no console, so a panic on a background thread stops dictation with
  no error and nothing on screen. Every site was either rewritten to return an
  error or annotated with the reason it cannot fire; the ones rewritten include
  the local-STT engine handle, its GPU-to-CPU retry path, the Google provider's
  retry loop, and a mutex in the About window that could carry another thread's
  panic into a dead window.

### Security

- **The parsers that read untrusted network responses are now fuzzed on every
  test run** (`src/fuzz.rs`). Speech-to-text frames, the AI-cleanup endpoint's
  replies, the release-check payload that decides which binary gets downloaded
  and executed, and the settings-sync document each take thousands of
  deterministic mutations plus an exhaustive truncation sweep, inside
  `catch_unwind`. Wired in as ordinary tests so it cannot be skipped.
- **The local-STT archive extractor has a traversal test.** The downloaded
  runtime is a `.tar.gz` unpacked to disk; a crafted entry escaping it would be
  an arbitrary file write. Relative `..` walks, absolute paths, and Windows
  drive-qualified paths are all proven not to escape.

## [0.7.2] - 2026-08-13

Everything below shipped as one release. 0.5.7 through 0.7.1 were version bumps
made while building it and were never published, so they are folded in here
rather than left as five same-day entries for releases nobody could install.

### Fixed

- **Pausing mid-sentence no longer starts a new sentence.** Every streaming
  provider commits a segment whenever you pause, and ElevenLabs Scribe writes
  that pause out as a trailing "...". Two rules then treated it as a full stop:
  the sentence-capitalization regex read the last dot of the ellipsis as a
  sentence end, and the hybrid paste flow processed each post-release commit as
  its own standalone sentence, capitalizing its first word regardless of what
  came before. So one spoken thought with two breaths in it came back as "so I
  don't want to... Significantly slow down the process." An ellipsis is now read
  as a pause, and a chunk following an unfinished one keeps its lower-case
  opening. Continuation is scoped to a single hotkey press, so the next
  dictation still opens a fresh sentence; a real "." or "?" and even "?!"
  capitalize exactly as before. No network, no added latency.

### Added

- **Optional AI cleanup pass** (Settings -> Application -> "Clean up with AI
  before pasting"; off by default). It repairs the sentence boundaries a pause
  made the recognizer invent, plus obviously misheard words, and nothing else.
  Two things keep it off the critical path: while you are still talking the
  held transcript is unpasted, so the pass runs in that free time and is usually
  **already answered** by the time you release; when it is not, the paste waits
  at most `polish_deadline_ms` (default 300 ms) and pastes unpolished if the
  answer misses. A waiting paste attaches to the request already in flight
  rather than starting a fresh one, so that budget only has to cover what is
  left of it. Speculation also has a growth floor, since every pass except the
  last is discarded by construction and a stop-start dictation would otherwise
  fire one full request per pause.
- The model returns an **edit list**, not a rewritten transcript: ~10x fewer
  output tokens, and every edit must quote its target verbatim and unambiguously
  or the whole set is discarded. An edit set changing more than a quarter of
  what you said is refused outright, measured on what actually differs rather
  than on how much context the model quoted to stay unambiguous. No key, no
  network, a malformed reply, or a model that tried to rewrite you all fall back
  to the text that would have been pasted anyway.
- `polish_endpoint` takes any OpenAI-compatible chat-completions URL. Measured
  against a real dictation, **gemini-3.5-flash-lite answered in ~0.56 s with the
  most complete edit set**, against ~2.0 s for gpt-4.1-mini; the full table is
  on `default_polish_model`. The *lite* tiers win outright here, since this is a
  small mechanical edit rather than a reasoning problem, and the slowest models
  tested were the two that insist on thinking first. Keys live in the same key
  manager every provider uses, several are rotated to spread per-project rate
  limits, and "Test all" probes the cleanup endpoint rather than the speech
  provider (a Google key can be valid and still be rejected by it). Per-app
  profiles take a `"polish"` override, which is how you keep it out of terminals
  and editors. Everything but the key syncs.

### Changed

- **Deepgram now does its own formatting.** `smart_format` / `punctuate` were
  never being sent, so it returned unpunctuated lower-case text that our own
  rules then had to guess at. The same fixture went from "the quick brown fox
  ... testing one two three four five" to "The quick brown fox ... Testing
  12345." Note the number handling there: spoken digit runs get merged, which is
  right for a phone number and wrong if you were counting.
- `QUICKDICTATE_UI_PAGE=dictation|history` opens the settings window straight to
  a page, so the headless screenshot hook can capture any of them.

## [0.5.6] - 2026-08-10

### Fixed

- **No more red "!" after a dictation you never spoke into.** Start a
  dictation, say nothing, stop it, and ElevenLabs closes the socket without a
  closing handshake. That reset was being reported as a failed dictation even
  though there was no transcript to lose, so an empty press occasionally
  flashed the error pip for nothing. The pip is now raised only when speech
  really was lost: the transcript already landed (no error), the provider
  returned no words at all (an empty press, so also no error), or the socket
  died mid-press and cut us off (still an error). Session logs now also record
  how many chunks were above the silence floor, next to the chunk totals.

## [0.5.5] - 2026-08-09

### Changed

- **The Settings window has a nav rail instead of one long scroll.** Three
  pages, following SageThumbs 2K's layout: **Application** (provider and keys,
  app behavior, settings sync), **Dictation**, and **History**. The window went
  from roughly 1160 points tall to a fixed 760x600.
- **"Log full dictated text" is greyed out unless logging is on**, instead of
  looking like an active privacy choice with nothing to write into.

### Fixed

- **Resizing the Settings window no longer fights back.** It measured its
  content every frame and pushed its own size to the OS; dragging an edge
  rewrapped the content, which changed the measured height, which snapped the
  window to a new size mid-drag, so it appeared to jump open and shut and
  change width on its own. It now keeps whatever size you give it.

## [0.5.4] - 2026-08-09

### Added

- **Custom vocabulary.** A list of words and phrases QuickDictate sends to the provider so it
  gets names, jargon, and product names right in the first place, instead of repairing them
  afterwards with the text-replacement fix-list. Wired into each backend's own biasing
  parameter; providers without one ignore it.
- **Per-app profiles can now override language, provider, and vocabulary**, not just text
  handling. A profile naming a provider with no configured key falls back to the global one, so
  a typo cannot leave you unable to dictate.
- **Transcript history browser** in Settings, with search, copy, and paste-again. Previously the
  history was only reachable through a small tray submenu.
- **`protect_keys_at_rest`** (off by default) encrypts the API keys in `settings.json` with
  Windows DPAPI. Off by default because it costs portability: a sealed file will not decrypt on
  another PC or another Windows account.
- Per-app profiles, the profiles master switch, voice commands, and the custom vocabulary now
  travel with Connections settings sync. A new test fails the build if a future `Config` field is
  neither synced nor explicitly marked machine-local, which is how these four came to be missed.
- The tray tooltip and the cursor pip now name the actual failure: out of credit, rate limited,
  network unreachable, keys rejected, elevated window, or a hotkey another app has claimed.
  Every adapter already computed this; it was being collapsed into a bare "!".

### Fixed

- **A replacement value containing `$` was silently corrupted.** Replacement text went through
  regex capture-group expansion, so a rule producing `$50` typed nothing for the amount.
- **Replacement rules could cascade into each other.** Rules were applied one after another over
  the growing output in alphabetical key order, so one rule's output could trigger another. They
  now all apply in a single pass over the original text, longest pattern first.
- **The clipboard is no longer destroyed by a paste.** Text, files, images, HTML, RTF, and PNG
  are snapshotted and restored, not just plain text, so copying an image, a file list, or an
  HTML fragment and then dictating no longer loses it. (Deliberately not every format: fetching
  the exotic ones an Excel or browser copy advertises forces the source app to render them on
  the spot, which froze the paste.) The restore now also runs on every failure path and on a
  panic; previously an error after the clipboard was emptied lost its contents permanently.
- **A long dictation is no longer lost when the clipboard is busy.** If another app is holding
  the clipboard, the paste falls back to keystrokes, and every transcript now enters the history
  even when the paste fails, so "recent transcriptions" can always recover it.
- **"Scratch that" no longer backspaces into the wrong window.** It refuses to fire if focus
  moved since the paste it would undo, and it counts grapheme clusters rather than Unicode
  scalars, so a multi-codepoint emoji no longer over-deletes.
- **Held modifier keys no longer corrupt the paste.** A modifier-based hotkey left Ctrl or Alt
  physically down while text was injected, turning Ctrl+V into Ctrl+Alt+V and typed characters
  into menu accelerators.
- **Typing into an elevated window no longer reports success.** Windows discards injected input
  from a lower integrity level and `SendInput` still claims every event was sent. QuickDictate
  now detects this, leaves the text on the clipboard, and says so.
- **A dropped connection mid-dictation is no longer reported as a clean finish.** It was
  indistinguishable from a normal end of stream: no retry, no error, and uncommitted speech
  silently gone.
- **The last spoken segment is no longer dropped after an earlier sentence committed.** The
  fallback that promotes an unfinalized trailing partial was gated on a session-wide flag, so it
  switched itself off permanently after the first successful commit.
- **A stalled network during dictation now surfaces instead of hanging.** `send_audio` had no
  timeout in the live phase, so a blackholed connection froze the session until the user let go.
- **Google: one transient error no longer discards the rest of the recording** or benches a
  healthy API key. Failed segments retry with backoff, and only genuine credential failures
  touch the key pool.
- **A microphone change mid-dictation no longer corrupts the audio.** Sessions in flight kept
  resampling at the old device's rate and channel count after a reopen.
- **DashScope now honours an explicitly selected language.** It was computed and never sent.
  The app-wide default ("en-US") is still NOT sent, so configs that never touched the language
  setting keep Paraformer's auto-detect instead of being pinned to English.
- **`shutdown()` could block for up to 60 seconds** on a stale hotkey thread-id snapshot.
- **Saving no longer freezes the Settings window** for up to six seconds on a slow network.
- **"Default settings" now asks for confirmation** before wiping every setting, and closing
  Settings with unsaved edits warns instead of discarding them silently.
- **Toggle and Hold can no longer be saved to the same key**, which silently disabled one of the
  two dictation modes.
- A portable build no longer adopts an unrelated `settings.json` found in a parent folder, which
  it would then overwrite on the next save.
- The panic log honours the `enable_logging` opt-in like every other log file.
- The daily update check now stamps its cache even when it fails, so an offline machine stops
  making the network round-trip on every launch.
- A final release now correctly supersedes its own release candidate; the prerelease suffix was
  stripped before comparison, so `1.0.0` looked identical to `1.0.0-rc1`.
- Log lines identify a failing key by its position in the list rather than by the last six
  characters of the credential.
- The cursor pip reacts to the hotkey instantly again while the app still idles quietly: the
  overlay thread now wakes on status changes and window messages instead of polling, so both
  the earlier 100 ms poll and the brief laggy 1 s version are gone.
- A provider dropping the connection right after delivering the final transcript no longer
  flashes the error pip; transport errors only surface when the session delivered nothing.
- A dictation error before the first successful session names its real cause instead of
  inheriting a stale "out of credit" from startup key probing.
- Opening Settings on a synced machine no longer shows a false "unsaved changes" prompt after
  the silent cloud pull, and Save can no longer revert a just-pulled vocabulary.
- Settings sync no longer refuses to push when a synced text field happens to contain a
  32/40-character hex string (a git commit id, an MD5 hash); only unambiguous credential
  shapes are blocked.
- A brief disk hiccup during a background sync-token refresh retries instead of signing the
  account out.

### Changed

- **An available update is reported, not installed.** Through v0.5.3 the daily check silently
  downloaded, verified, swapped the executable, and relaunched. The download URL and its
  SHA-256 both come from the same release payload, so the hash proves the bytes match what was
  uploaded, not that anyone intended to upload them. Clicking the About pill is now the consent.
  Set `update_auto_install` to restore the old behaviour. See SECURITY.md.
- The local model unloads after ten minutes idle instead of holding several GB of RAM and VRAM
  for the whole uptime of the tray app.
- The overlay no longer wakes ten times a second while idle, and no longer creates and destroys
  a GDI font on every repaint.
- The audio capture callback no longer allocates per chunk.
- Release CI pins every third-party GitHub Action to a commit SHA, `cargo audit` also runs on
  pull requests that change the lockfile, and the accepted advisory list moved from a manual
  step in RELEASING.md into `.cargo/audit.toml`.

## [0.5.3] - 2026-07-27

### Fixed

- **Log files can no longer grow without a real bound.** Rotation kept a single backup, so a
  long-running session at a verbose level could sit at roughly twice the configured cap forever.
  It now keeps four numbered generations, drops the oldest, and enforces a total on-disk budget
  even when one oversized write lands whole.

### Changed

- Dependency monitoring runs on its own weekly schedule in CI, and Dependabot watches both the
  crate graph and the workflow actions.

## [0.5.2] - 2026-07-26

### Changed

- **Connections sync is safer across devices and accounts.** Nested preferences merge without
  replacing unrelated remote changes, cache validators stay tied to the active account, pending
  settings flush during shutdown, and server throttling follows its requested retry delay.
- **The release is a normal icon-bearing Windows GUI executable.** It starts without an
  accompanying console, and the same direct executable remains the established self-update
  payload so existing installations keep updating without an archive migration.

### Fixed

- Settings larger than the 64 KiB Locker limit are rejected using their actual UTF-8 byte size
  instead of character count, so non-ASCII settings cannot slip past the client-side guard.

## [0.5.1] - 2026-07-24

### Added

- **Private usage statistics.** A new **Stats** window shows lifetime words, dictated audio time, dictation count, speaking pace, longest dictations, and a provider breakdown. Only numeric aggregates are stored locally in `quickdictate-stats.json`; transcript text and API keys are never included.
- **Bulk API-key import.** **Manage keys** now has a **Bulk add** button beside **Add**. Paste one key per line to trim blank lines, reject malformed entries, and import only new keys without disturbing the existing order.

### Changed

- **Diagnostics now have their own folder.** Active, rotated, and panic logs live under `logs\`, and the Settings overflow action is now **Open log folder**. Existing root-level logs are migrated to collision-safe legacy filenames instead of being overwritten.

### Fixed

- **Long Cohere dictations no longer collapse into repeated phrases.** Cohere audio is split at quiet boundaries into clips no longer than 35 seconds, with a shorter retry and conservative repetition guard if a clip still degenerates.
- **Timed-out sessions cannot paste a second late result.** Provider-specific final-result grace periods preserve slower complete transcripts, finalization tasks are cancelled before a partial is promoted, and a dropped phantom final cannot return through the partial fallback.
- **Local inference no longer leaves an unused microphone subscriber alive.** The final resampler fragment is flushed before the audio receiver closes, then the subscription is removed before batch inference begins.

## [0.5.0] - 2026-07-24

### Added

- **Fully offline transcription.** The new Local provider needs no API key and keeps microphone audio on the PC. Choose between Cohere Transcribe 03-2026 Q5_K_M (1.65 GiB, the accuracy-first default) and Whisper Large v3 Turbo Q5_K_M (591 MiB, smaller with broad language coverage).
- **One-click local model management.** Settings can install, select, cancel an active download, or delete either model. Weights are never embedded in the executable or repository: they download on demand to Local AppData, are pinned to immutable upstream revisions, and are verified by exact size and SHA-256 before becoming usable.
- **Purpose-built Local status feedback.** Because offline transcription runs as a final batch rather than producing live partials, the cursor pip now shows an animated spinner instead of a frozen zero-word counter.

### Changed

- **Local model downloads are substantially faster and safer.** QuickDictate uses up to eight parallel HTTP range workers when supported, falls back cleanly to a single stream, removes incomplete files after cancellation or interruption, and shares one small native runtime between installed models.
- **Local startup latency is paid in the background.** The selected model loads and prewarms when Local is selected, remains resident between dictations for predictable response time, switches automatically with the model selector, and releases its RAM/VRAM when you switch to a cloud provider.
- **Long-running memory and idle work are bounded.** Microphone queues now have fixed capacity, Google batch recognition uploads ordered 55-second blocks instead of retaining an entire long recording, logging has a bounded lossy queue and rotates during a run, clipboard/avatar/update buffers have size limits, and the cursor/tray loop polls less often while idle.

### Fixed

- **Cold Local results no longer appear to do nothing.** Starting another dictation while the first Vulkan inference was still initializing could supersede and discard a valid transcript. Final Local processing is now serialized, an early hotkey press queues the next dictation, and queued hold-to-talk starts are cancelled if the key is released before processing finishes.
- **Save & Restart returns to Settings.** The replacement process now reopens the Settings window automatically, and a failed relaunch leaves the current process running with a visible error instead of silently closing QuickDictate.
- **Audio buffers are no longer duplicated at chunk boundaries.** The microphone callback now feeds each captured buffer into each session exactly once.
- **Non-BMP Unicode characters paste correctly.** Characters such as emoji are emitted as complete UTF-16 surrogate pairs instead of being truncated.
- **Live settings and update paths are more robust.** Provider/key changes refresh the active key pool, failed update downloads clean up partial files, and bounded network/file handling prevents stalled external work from retaining unbounded memory.

## [0.4.3] - 2026-07-15

### Changed

- **Google Cloud Speech-to-Text is now in every build.** It used to sit behind a `--features google` build switch, so the Google provider only existed if you compiled it in yourself. It's now always included, like the other five providers, and the Settings provider list always offers it. Nothing to enable: paste a key into `google_keys` and pick Google.
- **`0.4.2` accidentally shipped without the Google provider.** The switch meant one source tree could produce two different `quickdictate.exe` files, and the wrong one was published. If you use Google and updated to `0.4.2`, this release restores it. Removing the switch retires that whole class of mistake: there is only one binary now.

## [0.4.2] - 2026-07-15

### Added

- **"Hide tray icon" is now in the tray's right-click menu.** Tucking QuickDictate out of sight no longer means opening Settings to find the checkbox. It asks for confirmation first and spells out the way back (launch QuickDictate again and Settings reopens), since hiding the icon also hides the menu you'd use to unhide it.

## [0.4.1] - 2026-07-13

### Changed

- **Updates now install themselves, silently.** When a newer release is found, QuickDictate downloads it, verifies it (executable header, size, and SHA-256), swaps the exe in place, and relaunches into the new version with no prompt. The background check keeps its once-a-day throttle, and if you're mid-dictation the relaunch waits until you're idle (the new version applies on your next restart) so an update never interrupts you. After a manual update from the About window it reopens About on the new version (instead of a pop-up notice); a silent background update stays fully silent.

### Added

- **The error pip now explains a dead-key failure.** When a dictation fails because every configured API key was rejected (invalid or unauthorized), the red pip shows a key glyph instead of a bare "!", and the tray icon's hover text says your API keys were rejected and to open Settings to update them, staying until dictation works again.

### Fixed

- **The About window's update chip now updates the app instead of opening GitHub.** When an update is waiting, clicking the "Update to …" pill downloads and installs it in-app (the same verified swap-and-relaunch as the background updater) rather than sending you to the releases page.
- **A self-update or "Save & Restart" can no longer leave QuickDictate closed.** When the app relaunches itself, the incoming process now reliably takes over from the outgoing one instead of occasionally mistaking it for a duplicate launch and exiting, which in a timing-dependent race could shut the app down entirely.

## [0.4.0] - 2026-07-13

### Fixed

- **Dictation no longer tacks on a short answer you never said.** After you stop talking, QuickDictate keeps listening briefly to catch trailing words; that trailing silence used to be sent to the provider, and some models (notably ElevenLabs Scribe) would "complete" the dead air with a hallucinated reply. It now holds silent audio back and forwards it only if you resume speaking, for any tail length.
- **Long silences no longer drop the live transcription.** Streaming providers get a lightweight keep-alive during a quiet tail, so a long "keep listening" window stays connected.
- **The Settings window no longer scrolls or leaves dead space.** It sizes to fit its content exactly, at any zoom or window state.
- **The Save split-button's dropdown matches the Save button.**

### Changed

- **Settings layout tidied.** Per-app profiles moved into the Application card's right column, a more compact "Text replacements" button, and tighter spacing.

## [0.3.0] - 2026-07-09

### Changed

- **Connections sync now shows your display name and avatar** instead of a bare email, fetched from the auth backend's userinfo endpoint.

### Fixed

- **Hardened failure paths across the audio and STT layers.** Capture-stream death is now surfaced and the default device is reopened on a retry loop instead of dying silently; a press aborts with a visible error pip when audio is down; live provider connects are capped (10 s overall, 6 s DashScope handshake) and rotate keys on timeout so a silent-but-open socket can't park a session.
- **Corrupt or unwritable settings no longer fail invisibly.** An unparseable `settings.json` is backed up to `settings.json.bad` and reported, saves are atomic (write-then-rename), and audio-init / settings alerts now show a message box instead of vanishing into a log under `windows_subsystem = "windows"`.
- **A pathological transcript can't take down the output thread.** Text processing runs behind `catch_unwind`, so a bad transcript costs one paste, not the whole output path.

## [0.2.0] - 2026-07-07

### Added

- **Two timing levers in Settings → Dictation.** **Hold to re-paste** sets how long you hold the toggle hotkey to replay your last dictation (was a fixed 1.5 s; applies after a restart). **Keep listening after you stop** sets how long QuickDictate keeps capturing after you stop talking before it finalizes, the "dynamic tail" silence window (was a fixed 0.8 s; applies on your next dictation). Both are sliders shown in seconds, sync with your other portable prefs, and default to the previous fixed values so behavior is unchanged until you move them.
- **Optional "Sync settings with Connections."** A new opt-in card in Settings signs you in with a free Connections account (system-browser OAuth with PKCE, no password ever touches the app) and syncs your **portable preferences** (hotkeys, provider, text replacements, toggles) across every machine you use QuickDictate on. **Your API keys never sync**, only an allowlist of non-secret prefs travels, and the refresh token is sealed with Windows DPAPI. No new dependencies. Details: `docs/SETTINGS_SYNC.md`.

### Changed

- **Log file no longer grows without bound.** `quickdictate.log` is a single file appended across every launch; it now rotates aside to `quickdictate.log.old` at startup once it passes a size cap (`max_log_mb`, default **5 MB**; `0` disables). Machine-local, not synced.
- **Settings-sync card is more compact.** The signed-in row drops the "as <account>" text and shows the sync status inline next to the green **Synced** badge instead of on a separate line below.
- **Settings window is ~10% smaller** (a uniform zoom, it read a touch oversized).
- **Primary actions moved to a pinned bottom bar:** **About** at the bottom-left, **Save** / **Save & Restart** at the bottom-right, which also removes the empty padding that used to sit below the buttons.
- **Bottom bar tidied up.** The loose "Check for updates / Open log file / Edit settings.json" button row is now a single **⋯ overflow menu** next to About, and the two Save buttons became one **split button**: **Save** with a small **▾** that drops down **Save and restart**.
- **Dictation timing knobs are now compact, inline controls.** "Hold to re-paste" and "Keep listening after you stop" used to be two long full-width sliders; they're now a plain seconds text box each (type the value, no click-and-drag), with a small "s" unit label, laid out label-left / control-right in two columns to match Language, Mode, and the hotkey fields above them. The divider that used to sit above them is gone, so they tuck directly under the hotkey block as one group and the card is shorter.
- **Record-hotkey dot shows a pointer cursor.** Hovering the little "record" dot in a hotkey field now switches the cursor to a pointing hand, so it reads as clickable.
- **Per-app profiles folded into the Application card.** The "Enable per-app profiles" toggle now sits with the other Application toggles instead of in its own near-empty section; the read-only profile list only appears when you've actually added `profiles` to settings.json.
- **Roomier modals.** The Text replacements (and API keys) pop-ups got more left/right padding so their fields no longer hug the edges.
- **Tray "Recent transcriptions" now copies to the clipboard.** Clicking a past transcription in the tray submenu puts it on the clipboard for you to paste yourself, instead of auto-pasting it into whatever window happens to be focused.
- **About box opens centered over Settings.** The About window now appears centered on the Settings window it was opened from, instead of always the center of the primary monitor (it still falls back to screen-center if the Settings window can't be located).

### Fixed

- **Dictation no longer pastes old/stale clipboard text.** For longer dictations (which paste via the clipboard), QuickDictate briefly put your text on the clipboard, pressed Ctrl+V, then restored your previous clipboard after only 60 ms. But the keystroke is only *queued*, a slower app (browsers, Electron apps) often read the clipboard after the restore and pasted the **old** contents instead, and that stale text got re-parked on your clipboard after every long dictation. The restore delay is now a configurable **300 ms** (`clipboard_restore_delay_ms`, `0` = don't restore), and the restore is skipped entirely if another app wrote the clipboard in the meantime, so it can never clobber a fresh copy.
- **Hotkeys no longer die after "Save & Restart."** Global Windows hotkeys are exclusive to one process, so the relaunched app could fail to grab the hotkey while the old instance was still exiting, and the old code treated that as fatal, killing the hotkey thread until you manually restarted again. Startup registration is now non-fatal and retries for a few seconds (invisible handoff), falling back to the periodic self-heal re-arm if needed.
- **Settings re-opens every time now (and no longer disturbs the hotkey).** Opening Settings, closing it, and opening it again used to do nothing, the window stayed shut, and could also leave the global dictation hotkey unresponsive. Root cause: the window's UI toolkit only allows one event loop per process, so tearing it down on close permanently blocked re-creating it. The window now **hides** on close and re-shows on the next open (re-seeded to a clean state), so Settings opens reliably and closing it no longer tears down anything that the hotkey path could get caught on.
- **First run with no API keys now opens Settings for you.** Previously it only showed a pop-up telling you to go open Settings yourself and then did nothing. Now the Settings window opens automatically, with a pinned **"Add an API key to get started"** banner at the top (with a one-click **Manage keys…** button) that disappears the moment you save a key for any provider. The old separate warning pop-up is gone, the auto-opened window carries the message instead.

## [0.1.7] - 2026-07-04

### Changed

- **~21% smaller download** (13.6 MB → 10.7 MB): HTTPS now uses the OS-native TLS backend (schannel) instead of bundling a second full rustls + Mozilla-CA stack, and the release binary is fully symbol-stripped. No behavior change, the update-check and Google STT paths were re-verified over schannel.

### Added

- Unit-test coverage for the core pure-logic paths: the text processor (spacing / punctuation / capitalization / dev-term and replacement handling), the hotkey combo parser + virtual-key lookup table, and per-provider key resolution. (68 tests, up from 53.)

### Fixed

- Docs: the SECURITY.md vulnerability-disclosure channel no longer has an unfilled email placeholder (now points to a private GitHub Security Advisory); README links the changelog; corrected a stale "not yet live-verified" note on the OpenAI adapter (it's verified).

## [0.1.6] - 2026-07-04

### Changed

- Settings → Speech-to-text provider: **Manage keys… and Test all keys now sit on the dropdown's row** (one row shorter).
- Settings → Dictation: the **Record buttons are gone**, each hotkey field now has a small, subtle record dot tucked into its right edge (click it, then press a key). The two input halves are laid out independently so neither can squeeze the other.
- Settings → Application: the four toggles are now in **two columns**.
- The **Text replacements…** button no longer stretches full-width, it sizes to its label.

## [0.1.5] - 2026-07-04

### Added

- **Enable text replacements** toggle in Settings, a master on/off switch for the whole replacement pass (the saved list is kept, just not applied while off).
- The **Check for updates** flow now shows a spinning arc for at least ~2 seconds before the result lands, so the check reads as actually doing something instead of flashing past.

### Changed

- Settings → Dictation is now laid out as a grid: a 2×2 block of labeled inputs (Language / Mode / Toggle hotkey / Hold hotkey) over two columns of checkboxes.
- All text fields and dropdowns in Settings share one control height, so inputs, dropdowns and buttons line up.
- Removed the redundant "N key(s) configured" line from the provider card (the Manage keys… modal already shows the keys and their status).

## [0.1.4] - 2026-07-04

### Added

- **Record hotkey**: a "Record" button next to each hotkey field in Settings, click it and press a key/combo to set the hotkey.
- **Bulk text-replacements editor**: the Text replacements modal has a "Text editor" toggle that shows all replacements as `from => to` lines, so a big set can be pasted/copied at once.

### Changed

- The tray menu is now minimal (version, Settings…, Open Executable Location, Quit). **About**, **Check for updates** (opens the About window with the live version status), **Open log file**, and **Edit settings.json** moved into the Settings window.
- Fixed the "Save && Restart" button showing a double ampersand, now "Save & Restart".

## [0.1.3] - 2026-07-04

### Added

- Auto-default provider: if the configured `stt_provider` has no keys but another provider does, the app opens straight into that provider (so pasting only, say, Google keys just works). An explicit `--provider` is always respected.
- The settings template is now **baked into the exe** (`include_str!` of settings.example.json); on first run, when no settings.json exists, it's written out from that template, no separate settings.example.json file shipped alongside.
- `scripts/check.ps1`: local CI, runs the exact fmt/clippy/build/test gates GitHub CI runs, so you can verify a change in ~1 minute instead of waiting on GitHub.

### Changed

- Empty-key onboarding notice is now **provider-agnostic** ("No API keys found" instead of naming ElevenLabs), QuickDictate works with any provider.
- Updated the settings window to **egui/eframe 0.35** (from 0.31); the key/text-replacement modals now use egui's native `Modal`.

## [0.1.2] - 2026-07-04

### Added

- **Settings window** (tray → "Settings…"): provider dropdown, API-key manager in a modal (masked keys, add/remove, per-key status chips, "Test all" probing every key **in parallel** against the real provider API), text-replacements editor modal, hotkey fields with validation, and all the common toggles, styled to the LunarWerx look (brand-blue rounded checkboxes and buttons, carded sections, Segoe UI, dark/light theme). `settings.json` stays the source of truth; "Edit Settings (JSON)" remains in the tray for advanced fields.
- Headless UI screenshots for development: `QUICKDICTATE_UI_SHOT=<png>` makes the settings window capture itself via egui's viewport screenshot (`scripts/ui_shot.ps1` wraps the loop; `-Open keys-test` also runs a live parallel key test before capturing).

## [0.1.1] - 2026-07-04

### Added

- Key prewarm (`prewarm_keys`, default on): the active provider's keys are probed in the background at startup; dead/limited keys are pre-marked and the first validated key is queued ready for the first dictation.
- `--provider <id>` command-line override for `stt_provider`, plus a `QuickDictate-Launcher.bat` menu for launching with any of the six providers.
- Dev-trigger `about` command (opens the About window without the tray).

### Changed

- Key health now lives in memory only, `key-health.json` is gone. Every launch starts fresh and re-probes, so a temporarily limited key or a provider outage never permanently brands a key dead. Failed keys cool down (duration scaled to the failure kind) and become eligible again automatically.
- About window rebuilt as a faithful port of the LunarWerx "2026" card: owner-drawn version + update-status pills (GitHub mark, live status dot), theme-aware dark/light skin with dark titlebar, per-monitor DPI scaling, LunarWerx Studios wordmark, hand cursors over clickables.

### Fixed

- A key that failed at the connection stage (e.g. DashScope reporting an account in arrears) aborted the whole dictation with a red "!" instead of rotating to the next key. Connect failures now rotate within the same press.

## [0.1.0] - 2026-07-03

### Added

- Multi-provider speech-to-text support: ElevenLabs (Scribe v2 realtime), Deepgram (nova-3), OpenAI (gpt-4o-transcribe via the GA Realtime API), AssemblyAI (Universal-Streaming v3), Alibaba Cloud DashScope Paraformer (paraformer-realtime-v2), and Google Cloud Speech-to-Text (batch v1).
- Bring-your-own-key model: each provider has its own key array in `settings.json`, supporting multiple keys with round-robin selection and per-key health tracking (alive / quota / dead) plus cooldown backoff.
- Toggle and hold hotkey modes for starting/stopping dictation (`toggle_hotkey` / `hold_hotkey`, defaults `f14` / `f13`).
- Hybrid delayed-paste policy (`delay_output_till_release`) for controlling when recognized text is typed.
- Text replacements setting for correcting commonly misheard phrases.
- First-run notice (popup + log entry) when no API key is configured for the selected provider.
- DashScope region toggle (`dashscope_intl`) to select between the mainland-China host (default) and the International host.
- Google Cloud STT batch provider gated behind the optional `google` cargo feature.
- Live provider test harness (`#[ignore]`d integration tests) for exercising real provider APIs locally with real keys.
- Continuous integration workflow covering `cargo fmt`, `clippy`, build, and test.
- Check-for-update + portable self-update: daily-throttled startup check (`update_auto_check`, default on) and a tray "Check for Updates…" item; downloads are verified (MZ header + size + SHA-256) and the exe is swapped in place after confirmation, then relaunched.
- "About QuickDictate" tray item: version, live update-check status, MIT license, © 2026 Lunarwerx, clickable LunarWerx Studios credit.
- Self-healing global hotkeys: re-registered every minute so dictation survives sleep/resume, session lock, and RDP reconnects.
- `run_at_startup` setting: start QuickDictate at Windows login (per-user Run key, no admin rights).
- "Open Log File" tray item.
- Embedded VERSIONINFO resource (company/product/version metadata) to reduce AV/SmartScreen false-positive heuristics on the unsigned exe.
