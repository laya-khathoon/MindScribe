# Development guide

MindScribe is an Expo + React Native app. Everything runs on the device:
recordings, the SQLite database, and Whisper transcription. There is no
backend to set up.

## Setup

```bash
npm install
npx expo start
```

Scripts in `package.json`:

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Start and open on an Android device/emulator |
| `npm run ios` | Start and open on an iOS simulator |
| `npm run web` | Start the web preview |
| `npm run lint` | Run `expo lint` |
| `npm run typecheck` | Type-check the TypeScript without building (`tsc --noEmit`) |
| `npm run reset-project` | Reset the starter project files |

## Development build, not Expo Go

Transcription needs a development build on a real phone, because
`whisper.rn` uses native code that Expo Go does not include. Recording,
playback, search and storage work without it.

On first transcription the small English Whisper model (`ggml-tiny.en`)
downloads once from Hugging Face; after that it works offline.

## Source map

```text
src/
├── app/           # expo-router screens: index, record, explore, settings
├── components/    # shared UI (themed views/text, tabs, hints)
├── constants/     # shared constants
├── db/database.ts # SQLite: notes and transcripts tables and queries
├── hooks/         # color scheme and theme hooks
├── services/transcription.ts  # whisper.rn model download and transcribe
└── types/         # shared TypeScript types
```

## Privacy by construction

Notes and transcripts live only in the on-device SQLite database. There is
no account, no sync, and no network call after the one-time model download,
so a privacy review mostly means checking that no new network calls appear.


## Saving a note

`saveVoiceNote` in `src/db/database.ts` trims the title before it writes and
throws `A voice note needs a title.` on a blank one, so the list never holds a
nameless row. It also clamps the duration to a whole number of milliseconds of
at least zero, so a negative or fractional recording length cannot reach the
database.
