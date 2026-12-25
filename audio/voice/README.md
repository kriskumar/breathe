# Breathing voice clips

Pre-rendered audio for the breathing cues (phase words, countdown numbers,
the settle-in / posture lines, and the per-program closing messages). The app
(`js/app.js` → `speak()`) plays the matching clip when one exists and falls
back to the device's built-in TTS for anything not pre-rendered (custom saved
patterns, or a clip not yet cached while offline).

Why clips instead of device TTS: consistent, natural quality on every device,
and — because they're real media elements — they keep playing when the phone
is **locked**, which `speechSynthesis` does not.

## Filenames
Each file is named `v-<sha1(text) first 12 hex>.mp3`, so the name depends only
on the spoken text. `js/voice-manifest.js` maps `text -> audio/voice/<file>`
and is generated, never hand-edited.

## Swapping the voice (e.g. ElevenLabs)
The current clips were rendered with Piper (voice: `en_US-amy-medium`) as a
free, offline placeholder. To replace them with a nicer voice:

1. `node tools/build-voice.js` — (re)writes `js/voice-manifest.js` and
   `tools/voice-strings.json`. Only needed if cue wording changed.
2. For each entry in `tools/voice-strings.json`, synthesize its `text` and save
   the result as `audio/voice/<file>` (same filename). `cat` is a pacing hint:
   `cue` / `number` short, `prep` / `closing` slower and gentler.
3. Bump `CACHE` in `sw.js` so clients pick up the new audio, and commit.

No app code changes are needed — same filenames, same manifest.
