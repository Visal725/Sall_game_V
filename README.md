# SALL LOVE ❤️
**You Can Run, But You Cannot Escape My Love!** 😂❤️

A romantic little arcade for two, with nine fully implemented games, thirteen connected pages, original character art, responsive layouts, gentle synthesized audio, and browser-local progress. **Created by SALL.**

## Start locally in Visual Studio Code
1. Extract the entire `SALL-LOVE` folder to your own computer.
2. Open that folder in Visual Studio Code using **File → Open Folder**.
3. Open Extensions, find **Live Server** by Ritwick Dey, and install it.
4. Right-click the root `index.html` and select **Open with Live Server**.
5. Keep using the same browser, host and port: LocalStorage is specific to that origin.

No build step, framework, API keys, Firebase configuration, login or backend is required. Do not simply double-click the HTML files: native JavaScript modules need a static HTTP server. You may use any static host or static development server instead of Live Server. For optional automated QA, configure that server on port **3000**.

## Project structure
```text
SALL-LOVE/
├── index.html
├── README.md
├── QA-REPORT.md
├── pages/
│   ├── dashboard.html
│   ├── love-question.html
│   ├── love-meter.html
│   ├── kiss-or-hug.html
│   ├── couple-quiz.html
│   ├── catch-heart.html
│   ├── memory-game.html
│   ├── truth-or-dare.html
│   ├── love-letter.html
│   ├── gift-surprise.html
│   ├── settings.html
│   └── about.html
├── css/
│   ├── global.css
│   ├── home.css
│   ├── games.css
│   ├── animations.css
│   └── responsive.css
├── js/
│   ├── app.js
│   ├── navigation.js
│   ├── storage.js
│   ├── dashboard.js
│   ├── love-question.js
│   ├── love-meter.js
│   ├── kiss-or-hug.js
│   ├── couple-quiz.js
│   ├── catch-heart.js
│   ├── memory-game.js
│   ├── truth-or-dare.js
│   ├── love-letter.js
│   ├── gift-surprise.js
│   └── settings.js
├── assets/
│   ├── images/love-couple.svg
│   ├── icons/heart.svg
│   ├── sounds/README.md
│   └── music/README.md
└── tests/
    ├── run-tests.cjs
    ├── *.qa.js
    └── *-results.json
```

## Game guide
| Game | How to play | Completion |
|---|---|---|
| Do You Love Me? | YES celebrates; NO escapes nearby mouse and touch. The honest NO alternative always respects your choice. | YES, 20 hearts |
| Love Meter | Generate one of 10/30/50/80/100%, with an animated counter. Pure entertainment. | A completed reading, 10 hearts |
| Kiss or Hug | Spin through kiss, hug, hold hands, compliment or a date. All activities are optional. | A completed spin, 10 hearts |
| Couple Quiz | Each partner privately answers 20 questions, with 15 seconds per question. Pass the device between turns. | Both turns, 20 hearts |
| Catch My Heart | Move with arrows / A D, drag the canvas, or hold on-screen controls. Catch hearts; avoid broken hearts and clouds. | Finish 30 seconds, 10–40 hearts |
| Love Memory | Easy 4 pairs, medium 8 pairs in a 4×4 grid, hard 12 pairs. Flip two cards at a time. | Match every pair, 10–60 hearts |
| Truth or Dare | Choose a random truth/dare, complete or skip, or add custom challenges. | 3 completed challenges, 15 hearts |
| Secret Love Letter | Customize sender, recipient, message and optional photo. Save, then tap the envelope. | Open the letter, 10 hearts |
| Gift Surprise | Customize the message, save, and open the gift. Wrap again to replay. | Open the gift, 10 hearts |

Completion hearts are awarded **once per game** to prevent replay farming. Replays update best scores but do not repeatedly award completion hearts. For memory, reward = `max(10, pairs × 5 − max(0, moves − pairs))`. For Catch My Heart, reward = caught hearts clamped to 10–40; arcade score is separate: good +10, broken −10, cloud −5, never below zero. Truth/Dare round heart credit is capped at 15.

Quiz score = matching, non-timeout answers ÷ 20 × 100. Even two timeouts do not count as a match. There are no objectively “right” couple answers. The final table compares every response.

YES marks the whole love world as unlocked. Games remain freely explorable beforehand: the unlock is a celebratory progression milestone, not a gate that pressures someone to say YES.

## Progress and customization
- Save key: `sall-love-v1`. Total hearts, completed/unlocked games, best scores, settings, letters, gift messages and custom challenges persist automatically.
- **First love:** finish the first game. **Heart collector:** 100 hearts. **Memory champion:** finish memory. **Love master:** finish all nine games.
- Settings offer names, profile photo, anniversary, a love message, three themes, music, effects and volume. Photos accept PNG/JPEG/WebP up to 2 MB each.
- Reset requires confirmation and clears game progress only; personalization, letters, gift and challenges remain.
- Corrupt save data falls back to defaults. Storage failures show a message instead of crashing. Browser storage is not encrypted; do not save sensitive information on shared devices.
- Quitting an active game keeps completed progress and best scores, but does not resume the exact unfinished board, quiz turn or arcade frame.

## Audio and assets
The couple illustration and favicon are self-contained original SVG files. Emoji are rendered by the operating system. Poppins and Nunito are loaded from Google Fonts when online; system-font fallbacks work without them. There are no remote image dependencies.

Sound effects are generated with Web Audio: short click tones, double heartbeat tones and a celebration arpeggio. To use your own background track, add an MP3 you own or are licensed to use as `assets/music/background.mp3`, then enable **Background music** in Settings. Music only starts after user interaction. Sound off mutes effects; the music checkbox controls music independently. Volume zero mutes both. See `assets/music/README.md` for details.

## Architecture
Each page has a real HTML entry point and a shared module shell. `app.js` owns navigation chrome, audio, notifications, animation and game framing; `navigation.js` owns game metadata and relative routing; `storage.js` owns persistence and progression. Only the current game module is loaded. All CSS and JavaScript are plain source files, without a bundler or runtime dependency.

## QA and limitations
Read `QA-REPORT.md` for the recorded results, fixes and exact limitations. Reproducible browser checks are included in `tests/`; they optionally require Node.js and the Playwright CLI tooling. The website itself does not require either.

To rerun the automated checks on your own development computer, install the Playwright CLI tooling and Node.js, keep your static development server on port 3000, and run `node tests/run-tests.cjs` from this project folder. You can run a single suite with `node tests/run-tests.cjs final`. The runner reuses Playwright CLI’s default test browser and resets its SALL LOVE data, so do not connect it to a personal browser profile.

Test a fresh profile first, then replay, reload and reset. Check real-device sound, touch and browser compatibility before production release. A running static server is required; this is not an installable service-worker/PWA. There is no cloud syncing or remote multiplayer. Two-player quiz means pass-and-play on one device. Gifts are virtual and letters are local, not sent over email.

## Git and deployment
The folder can be tracked in Git directly; no generated build directory is needed. Publish the entire folder to any static website host, retaining every relative path. No secrets or environment variables are included. Do not publish real personal data in screenshots or test artifacts. The supplied QA results contain fictional test names only.

