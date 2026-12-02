# Dictation App

A browser speech-to-text tool: speak, and get an editable transcript you can copy.

**Live demo:** https://dictation-app-six.vercel.app

## What it does

- Transcribes speech to text in real time, showing interim words while you speak.
- Starts and stops with the microphone button, or push-to-talk with the space bar.
- Supports English (US and UK), Spanish, German and French, and switches language while you dictate.
- Turns spoken punctuation commands into symbols, for example "comma", "question mark" or "new line", including their Spanish, German and French equivalents.
- Lets you edit the transcript in place and copy it to the clipboard, or clear it.

## How it works and where your data goes

The app is a static front end. There is no server of ours, no database, no account and no API key.

- Recognition is done by the browser's built-in Web Speech API (`SpeechRecognition` or `webkitSpeechRecognition`). The app only receives the text the browser returns.
- In Chrome and Edge, the browser sends your microphone audio to the browser vendor's online speech service for recognition. That processing is outside this app's control and is governed by the browser vendor's terms. Do not use this tool for audio you are not allowed to send to that provider.
- The transcript lives in memory in the open tab and is erased when you refresh or close it. Nothing is stored in `localStorage` or sent to any server of ours.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server, http://localhost:5173
npm run build    # type-check and production build into dist/
npm run preview  # serve the production build
npm run lint     # ESLint
```

No environment variables are needed. Node.js 20.19 or newer is recommended. The repository includes a `vercel.json` for a static Vite deployment. The microphone needs a secure context, so use `localhost` or HTTPS.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, Web Speech API.

## Limitations

- Works only in browsers that implement speech recognition, in practice Google Chrome and Microsoft Edge. Firefox and Safari are not supported and show a notice instead.
- Needs an internet connection and microphone permission, because recognition is done online by the browser vendor.
- On mobile browsers the app switches off continuous recognition, so results can be shorter and more fragmented than on desktop.
- The spoken punctuation commands are simple word matches, so a word such as "period" or "point" is always turned into a full stop.
- There is no audio recording or file export, and there are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).
