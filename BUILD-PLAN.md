# Mike's Keyboard — build plan (started Dec 10, 2026, ~4:55 AM Winnipeg)

## The spec (Michael, m212)
A functioning keyboard that is basically minimal and essential, with voice-to-text as accurate as possible, and customizable so anybody who wants can use it for themselves. (Password manager is second; both ASAP.)

## Why HeliBoard as the base
- GPL-licensed open source: forkable, modifiable, redistributable — fits "customizable so anybody can use it."
- AOSP-based, active development, no internet permission (it cannot phone home).
- Minimal and essential by design. Needs Android 5.0 or newer.

## Voice-to-text
- HeliBoard ships no speech recognition. Its Voice input key hands dictation to any installed voice app through Android's generic speech APIs.
- FUTO Voice Input (offline, Whisper-based) is the accuracy leader and is confirmed working with HeliBoard by users in HeliBoard issue #988. This is the engine Michael already likes.
- Licences: FUTO Voice Input app = Source First v1.0 (use and modification non-commercial). FUTO Keyboard licence (Jul 2024) = use any purpose, modification/redistribution non-commercial. HeliBoard itself is GPL.
- Build tasks: mic key on the main keyboard layout (not only the toolbar), punctuation and capitalization handling after dictation, and later optionally bundling an offline Whisper model into the app directly.

## Gboard word migration (VERIFIED Dec 10 ~5:20 AM: the system-dictionary shortcut does NOT work)
- Why nothing copied: Gboard keeps its dictionary in its own private storage and does NOT write to Android's system personal dictionary (HeliBoard wiki FAQ, issue #500: "Gboard uses its own dictionary instead of the system's personal dictionary"). HeliBoard reads the system personal dictionary, but Gboard never puts words there. Gboard's design, not a HeliBoard bug.
- Working route: (1) Gboard settings -> Dictionary -> Personal dictionary -> three dots -> Export (ZIP). (2) Convert the ZIP into a clean word list, one word per line, no weights or noise (UDM imports each line as a plain string; weighted lines like "word::100" land as literal strings, per issue #500). A small script in this repo can do the conversion. (3) Install User Dictionary Manager (UDM) and import the list into Android's system personal dictionary. (4) HeliBoard reads the system dictionary; UDM can be uninstalled after the import.
- New words going forward: add them in HeliBoard -> Text correction -> Personal dictionary (it manages the same system dictionary), or enable HeliBoard's option to add words automatically as you type.
- Reference: the r/HeliBoard "Importing Personal Gboard Dictionary (incl. Shortcuts)" thread uses the same strip-and-inject approach.

## Milestones
1. Track 1 (tonight): install HeliBoard + FUTO Voice Input on the phone; enable the Voice input key in HeliBoard's toolbar; load libjni_latinimegoogle.so for gesture/swipe typing.
2. Dictionary migration (export ZIP + system-dictionary check).
3. Build the APK locally (Android Studio / Gradle) and sideload it.
4. Customize: layout, mic on main layout, theme, minimal defaults, own name and icon.
5. Share-ready: README, release builds, upstream-friendly patches so anyone can install.
6. Longer: bundled offline voice engine or deeper voice integration.

## References
- HeliBoard: https://github.com/HeliBorg/HeliBoard
- HeliBoard voice-input issue #988: https://github.com/HeliBorg/HeliBoard/issues/988
- FUTO Voice Input: https://github.com/futo-org/voice-input
- HeliBoard + FUTO + swipe-lib setup guide: https://cenotaph.prose.sh/heliboardvoiceinput
- HeliBoard vs FUTO Keyboard comparison (read Aug 2026): https://bestappsforandroid.com/heliboard-vs-futo-keyboard/
- Gboard dictionary export/import: https://www.androidpolice.com/gboard-personal-dictionary-add-edit-words/

## Voice: hands-free by design (Michael's spec, Dec 10, m227 + m228)
The keyboard never stops listening on a silence-timeout and never requires a touch to stop. Michael may be working with his hands and unable to touch the phone at all, so capture AND stopping are both hands-free: it keeps listening through pauses so he can finish his sentence, and it ends on a spoken command (for example "stop listening") rather than a tap. A tap on the mic key stays as an optional secondary stop. An idle cap remains available but is user-set, generous, default off. FUTO Voice Input's current silence cutoff is exactly the behavior to replace.

### Voice: confirmed priority + capture-loss protection (Michael, Dec 10, m229)
Ending dictation by voice is the PRIMARY stop (confirmed: "end it with my voice, that's best"). Michael's core fear: looking down at the phone and finding it missed everything he said. So the build carries a capture-loss rule: if capture ever ends on its own (idle cap, battery, interruption), it must say so IMMEDIATELY, on-screen line plus a chime, and keep/buffer what it heard for review. Nothing Michael said ever silently vanishes. Silence never eats his words.

## Dictionary: learn-as-you-go only (Michael's spec, Dec 10, m230)
No manual word seeding and no import tools: HeliBoard (now) and their own keyboard (build target) learn words from usage from day one, which HeliBoard already does. The 16 saved Gboard words stay in gboard-words.txt on standby only.

## Spacebar: hard to miss (Michael's spec, Dec 10, m230)
The spacebar gets generous real estate and buffer room, wide enough and separated enough that a stray tap lands on SPACE instead of an adjacent letter (N and its neighbours), the misfire Michael hits on every keyboard he has used.

## Voice accuracy findings (Dec 12, 2026)
- Reality check: HeliBoard has no voice engine of its own. Its mic key hands dictation to FUTO Voice Input, so every accuracy gain lives on the FUTO side. FUTO's development focus has shifted to their own keyboard app; the standalone Voice Input app stays supported, so HeliBoard compatibility holds, but big voice improvements now land on their app first.
- Michael's week-one verdict (Dec 12): FUTO voice far behind Gboard day-to-day; he is back on Gboard for daily use, HeliBoard stays the workbench.
- Levers inside FUTO Voice Input (models page: https://keyboard.futo.tech/voice-input-models):
  - English models: English-39 (default), English-74 (balance), English-244 (most accurate, more demanding). Try English-74 first; 244 trades speed for accuracy.
  - asr4all streaming English models shipped in the Oct 30, 2026 release (default asr4all medium); streaming means text appears as you talk.
  - Advanced setting "streaming tier": higher tier = more accuracy, more delay (applies to asr4all, Parakeet Unified, Nemotron).
- Why the gap won't fully close offline: Gboard runs Google's cloud-sized models. The project's real lever is roadmap item 6, bundling a tuned offline model in our own build, plus FUTO model updates as they land.

## Voice engine: TinyASR is the primary candidate (Dec 29, 2026)

Telegram open-sourced TinyASR on Dec 17, 2026 (Hugging Face: TelegramMessenger/TinyASR, code: github.com/dkaraush/tinyasr). This changes the Dec 12 verdict: voice accuracy is no longer stuck with FUTO.

**Why it fits this build**
- English pack 31.9 MiB; FLEURS WER 7.8 vs Google ML Kit 11.6 and Apple Speech 7.4. It beats Google's on-device engine outright and roughly ties Apple, on a download half the size of the old voice model situation.
- Streaming mode with live partials, plus a second pass over finished audio; end-of-turn detection and Silero VAD are built in (no separate engine call).
- Pure C API (libtinyasr.a) built from Rust; SIMD for ARM; ~39x realtime on a comparable Galaxy.
- License: GPL-3.0-or-later. HeliBoard is Apache-2.0, which folds into GPLv3, so the shipped fork becomes GPL-3.0 overall. Fine for this repo; noted so it is on the record.

**Integration path (verified Dec 29)**
Telegram's own Android app carries the working reference implementation, GPL-licensed like TinyASR:
- `TMessagesProj/jni/tinyasr_jni.c` (~14 KB): the complete JNI lifecycle we need (nativeLoad, nativeLangs, nativeSessionNew, nativeSessionPush, nativeSessionFinish, nativeSessionFree), already written against the C API.
- `TMessagesProj/src/main/java/org/telegram/ui/Dictation/DictationAsr.java` (~90 KB): model download (gzipped packs), versioned model management, session handling, paragraph model (tinypar), 16 kHz mono float capture conventions, live dictation flow.
- Copy stored locally at /workspace/tinyasr/tg-ref/ for the port.

**Build steps, in order**
1. Cross-compile libtinyasr.a for Android: cargo build --release --features c-api targeting aarch64-linux-android (NDK), armv7 as secondary.
2. Port tinyasr_jni.c into the fork's jni/ tree, renaming the Java class to fit HeliBoard's package layout.
3. Wire HeliBoard's mic button to the session loop: stream partials into the field, keep the hands-free spec (no touch stop, spoken "stop listening" matched on the final text, capture-loss buffer per the spec above).
4. Ship the English pack (en-es-it-pt or the pure English pack as available) bundled or first-run-download, per download-size budget.
5. FUTO Voice Input stays as the fallback engine and as the A/B baseline for accuracy testing.
