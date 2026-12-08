# Masti Play

An Android-first, portrait board-game arcade. Chess, two-player Ludo, and Snakes & Ladders each have a bot mode and a local pass-and-play mode. The games, simple chess bot, animations, and sound effects run on-device and work offline. The chess bot is a casual opponent, not a tournament engine.

## Preview

Open `www/index.html` in a browser for a quick look. For offline web preview, serve the `www` folder from a local web server so its service worker can cache the game. The Android app bundles the same page with Capacitor.

## Build an Android APK

You need Node.js (LTS) and Android Studio with its Android SDK installed.

1. Open a terminal in this `masti-play` folder.
2. Run `npm install`.
3. Run `npm run android:add` once to create the Android project.
4. Run `npm run android:sync` to copy the game into it.
5. Run `npm run android:open` to open it in Android Studio.
6. In Android Studio, choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**. Android Studio shows where it saved the APK when the build finishes.

After editing the game page, run `npm run android:sync` again before building a new APK. The generated `android` folder is excluded from this starter bundle because Capacitor creates it on your machine.

## Included games

- **Chess:** legal moves, castling, en passant, auto-queen promotion, check, checkmate, and stalemate. Pass the phone between players or play White against the bot.
- **Ludo:** two colors, four tokens per side, six to leave home, safe squares, captures, bonus rolls, and exact finish.
- **Snakes & Ladders:** race to 100, classic ladders and snakes, and exact roll to finish.

## Design note

The interface uses an original, bright, mobile-first board-game style with large touch targets, playful colors, animated dice and tokens, and short generated sound effects. It takes general inspiration from the quick offline/pass-and-play flow described for [Ludo King on Google Play](https://play.google.com/store/apps/details?gl=IN&id=com.ludo.king); it does not use Ludo King branding or assets. Android packaging follows [Capacitor's Android guide](https://capacitorjs.com/docs/android).
