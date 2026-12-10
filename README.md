# Learn BSL

A small browser game for learning British Sign Language: watch a sign, try it yourself, then test your memory.

Play: https://set0panda.github.io/BSL/ (turn on GitHub Pages for `main`, root folder).

- Six topics (43 signs), each with Watch & learn, Match-up and a quiz (80% to pass).
- Smart review brings back the signs you're about to forget. Speed round is 45 seconds against the clock.
- Installable as an app and works offline, apart from the sign videos.
- Progress is saved on the device only, under the single key `bslWeekSave`.

## Sign videos

Videos are loaded from [signbsl.com](https://www.signbsl.com) (mostly BSL SignStation) and credited in the game. They are not stored in this repo. If one fails to load, the card shows the written description. BSL varies by region, so treat the videos as the reference.

## Notes for me

- All my games share one address (`set0panda.github.io`), so storage and caches are shared. This game only uses the key `bslWeekSave` and caches starting `learn-bsl-`, and only ever deletes its own.
- Bump `VERSION` in `sw.js` to drop old installed caches.
- Play counts are off until `STATS_SITE` in `index.html` is set to a GoatCounter code. Open with `#nostats` to stop counting on a device, `#stats` to turn it back on.
