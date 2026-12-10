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

## Gboard word migration
- Gboard's own export: Gboard settings → Dictionary → Personal dictionary → pick the language → three-dot menu → Export (creates a ZIP). Import restores it (on Gboard).
- Caveat: auto-learned words (typing history) do NOT export; Google removed learned-word sync.
- To test on Michael's phone: the Android system personal dictionary (Settings → System → Languages & input). HeliBoard reads the system dictionary; if Gboard has been writing there, words carry over with no export at all. Verify first.
- If needed: convert Gboard's ZIP into HeliBoard's user-dictionary format with a small script in this repo.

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
