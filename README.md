# MindScribe

A private voice-notes app for your phone. Record notes, play them back,
search them, and transcribe them to text - all on your device. No account,
no cloud, no API key.

## Features

- **Record** voice notes with one tap.
- **Play back** any note in the built-in player.
- **Search** notes by title or transcribed text.
- **Transcribe on device** with Whisper (`whisper.rn`). The small
  English model (`ggml-tiny.en`) downloads once from Hugging Face on first
  use; after that, transcription works offline.
- **Local storage only** - notes and transcripts live in an on-device
  SQLite database. Delete any note at any time.

## Project structure

```text
src/
├── app/                       # expo-router screens: index, record, explore, settings
├── components/                # shared UI (themed views and text, tabs, hints)
├── constants/                 # shared constants
├── db/database.ts             # SQLite: the notes table, its transcript column, queries
├── hooks/                     # colour scheme and theme hooks
├── services/transcription.ts  # whisper.rn model download and transcribe
└── types/                     # shared TypeScript types
scripts/reset-project.js       # resets the Expo starter files
DEVELOPMENT.md                 # setup, scripts, source map, why a dev build is needed
```

## Tech stack

- [Expo](https://expo.dev) + React Native (file-based routing with expo-router)
- `expo-audio` for recording and playback
- `expo-sqlite` for local storage
- `whisper.rn` for on-device speech-to-text

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Start and open on an Android device or emulator |
| `npm run ios` | Start and open on an iOS simulator |
| `npm run web` | Start the web preview (no transcription: it needs native code) |
| `npm run lint` | Run `expo lint` |
| `npm run typecheck` | Check the TypeScript with `tsc --noEmit` |

## Run it

```bash
npm install
npx expo start
```

### If something goes wrong

- **Transcription does nothing in Expo Go.** Expected: `whisper.rn` is native
  code, so use a development build.
- **The first transcription hangs.** It is downloading the model. It needs a
  network connection once; later runs are offline.
- **Metro starts on the wrong port.** Close the other Expo project, or start with
  `npx expo start --port 8082`.
- **TypeScript errors after a pull.** Run `npm install` again; the lockfile moved.

See [DEVELOPMENT.md](DEVELOPMENT.md) for the scripts, the source map and why
transcription needs a development build.

## Privacy

- Notes, audio files and transcripts stay on the phone, in the app's own SQLite
  database and file storage. There is no account, no sync and no server.
- The only network request the app makes is the one-time download of the
  `ggml-tiny.en` Whisper model from Hugging Face on first transcription. After
  that, transcription works offline.
- Deleting a note deletes its row and its recording. Uninstalling the app removes
  everything it stored.

## What it does not do yet

- No cloud backup or sync between devices, by design.
- English transcription only: the bundled model is the tiny English one.
- No export to text files yet; transcripts are readable in the app.
- Recording, playback, search and storage work in Expo Go, but transcription
  needs a development build.

Then open the app in a development build on your phone (transcription needs
a development build, not Expo Go, because `whisper.rn` uses native code).
