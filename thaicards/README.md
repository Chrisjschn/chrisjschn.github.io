# Thai Cards

The owner's Thai flashcard page: 869 cards in two sections (the BananaThai INT1 beginner course in
eight chapters, and his own notes and video vocabulary in nineteen topics), with Anki-style
scheduling: after each answer the card is rated Again, Hard, Good or Easy, and the rating sets the
day it comes back. Pictures for 58 INT1 words, a Listen mode read by the device's Thai voice, and a
Word list with search. Written in another chat as a single-file web page and brought here on
24 Dec 2026 to ship as an iOS app through `ios-app-thaicards/` (TestFlight, the owner's own use).

Added here the same day: a third section, **Usage drills** (53 in seven sets), for expressions that
get mixed up (พอ / แล้วก็ / หลังจาก / หลังจากนั้น, เห็น / มอง / ดู, เป็น / อยู่ / มี and so on). A drill
shows an English sentence and the Thai sentence with a gap; the answers are the drill's own fixed
set. After the answer it shows the whole sentence with romanization, a note on every option saying
why it fits or does not, and the sentence word by word. Drills are cards like the rest: same
ratings, due dates and progress key.

**Not the fleet quiz engine.** This is a different app from `thai-quiz/` (Thai Blitz, the Muay Thai
one), with its own name, directory, bundle id (`com.chrisjschn.thaicards`) and web path
(`/thaicards/`). The engine patch scripts, bank validator, screenshot script and usage-stats test
do not know it.

## Where the files come from

- `index.html` (the bank of 869 cards is inline), `explanations.json`, `roman.json` and `img/` are
  the owner's upload, copied in by `store/thaicards/import.py <extracted-dir>`, which also applies
  the edits the wrap needs: the Google Fonts link becomes `fonts/fonts.css`, `viewport-fit=cover`
  and safe-area padding on the page wrapper, `touch-action: manipulation` on buttons, the name
  "Thai Cards" in the title and header, icon links. Re-import a newer upload with the same command;
  the edits are asserted.
- **`index.html`, `explanations.json` and `roman.json` are generated: do not edit them by hand.**
  The upload's three files are kept as they came in `store/thaicards/upload/`, and
  `python3 store/thaicards/import.py` (no argument) rebuilds the copies here from them. What the repo
  adds to the page is in `store/thaicards/addons.py` (the drill card, the progress line on the start
  screen, the shell's copy of the progress, Remove), applied by the same command. Change
  `addons.py`, rebuild, run the smoke test.
- Corrections to an explanation go in `store/thaicards/fixes.py`: the card's id, the text being
  replaced (asserted) and the new text, plus a `roman.json` entry for any Thai the new note uses that
  the section's list lacks (the script refuses a note with Thai it cannot romanize). First entries,
  25 Dec 2026: กลางคืน is "nighttime", not "middle of the night"; ตอน is a period of time; the evening
  and night cards name ตอนค่ำ, after dark.
- **A card the upload does not have** also goes in `fixes.py` (`ADDED`), never straight into the
  page: the card, the id of the card it follows, and its explanation. Its id is `x` and three digits
  and is kept for good; it has no slide number and its note says it is not from the slides. The
  first, `x001` (owner, 25 Dec 2026), is ตอนค่ำ, "in the evening, after dark", in INT1 chapter 7 with
  the other times of day, which makes 870 cards: the upload's 869 and this one.
- `drills.js` is written by `store/thaicards/drills/build.py` from `drills/drills.py`. Never edit it
  by hand. The build checks each drill (one gap, the frame plus the first option gives the sentence,
  the parts spell it, every word spelled as the My notes section spells it, romanization available
  for every Thai word inside a note) and writes nothing if a check fails.
- `fonts/` is written by `store/thaicards/fetch-fonts.py`: Mali, Noto Sans and Sarabun, Thai and
  Latin subsets, so the app loads nothing from the network (SIL Open Font License; `LICENSE.txt`).
- `icons/` is drawn by `store/thaicards/art/make-art.py` (also the shell's icon and splash).

## Rules carried over from the upload

- Keep the card ids and the localStorage key `int1-thai-quiz:v1`: progress is keyed on them and
  carries over between uploads and from the owner's earlier page. Drill ids (`u101` and up) are
  permanent in the same way: add new ones, never reuse one.
- The learner cannot read Thai script yet. Always show romanization with any Thai.
- The two sections use different romanization systems on purpose. Do not merge them. The drills
  use the My notes one (kâw, láew, khoei), never INT1's (gâaw, láaew, koei).
- A drill has exactly one defensible answer. A wrong option either breaks the grammar or changes
  the meaning, and its note says which; two expressions that both work in a frame cannot both be
  options. New drills go through the two audits (Thai accuracy, then craft: is there a second
  right answer) before they ship.
- Explanations are fetched, so the page must be served (http, or the app shell); opened from disk
  it shows the cards without them.

## Progress

Every rating is saved at once in the browser's localStorage under `int1-thai-quiz:v1`: per card the
right and wrong counts, the interval, the ease and the day it is next due, plus the settings and
`log`, the number of ratings on each day. The start screen shows cards studied, mastered and due
today, ratings today and the run of days in a row; the Word list shows each card's dots and due
date. In the iPhone app the same JSON is also handed to the shell's ProgressStore plugin, which
keeps it in `Application Support/progress.json`, because iOS may clear a web view's storage. At
launch, if the web view has no progress and the file has, the page takes it back; progress in the
web view is never replaced by the file. Clear my progress clears both. It stays on the phone (and
in the phone's own backups); there is no sync between the phone and the web copy.

**Remove** (25 Dec 2026) is a small link at the end of the line above each question. Two taps take
the card on screen out of the deck: it is no longer drawn or counted. Undo remove appears where
Undo rating does; the Word list's Removed filter lists removed cards with Put back. The ids are
saved as `gone` in the same JSON, the card's ratings are kept, and Clear my progress leaves removed
cards removed.

## What does not apply here

No service worker (the page is not a PWA, so there is no `VERSION` to bump; in the app the files are
bundled), no `data/` directory, no telemetry, no network at all. Speech uses the device's own Thai
voice through `speechSynthesis`; nothing leaves the phone.

## Run and test

```bash
python3 -m http.server 8080 --directory thai-cards    # then open http://localhost:8080/
node store/thaicards/test/smoke.js                    # plays a round and a drill in Chromium; exits 1 on a failure
python3 store/thaicards/drills/build.py               # after editing drills/drills.py
```
