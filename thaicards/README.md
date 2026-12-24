# Thai Cards

The owner's Thai flashcard page: 869 cards in two sections (the BananaThai INT1 beginner course in
eight chapters, and his own notes and video vocabulary in nineteen topics), with Anki-style
scheduling: after each answer the card is rated Again, Hard, Good or Easy, and the rating sets the
day it comes back. Pictures for 58 INT1 words, a Listen mode read by the device's Thai voice, and a
Word list with search. Written in another chat as a single-file web page and brought here on
24 Dec 2026 to ship as an iOS app through `ios-app-thaicards/` (TestFlight, the owner's own use).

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
  the edits are asserted and idempotent.
- `fonts/` is written by `store/thaicards/fetch-fonts.py`: Mali, Noto Sans and Sarabun, Thai and
  Latin subsets, so the app loads nothing from the network (SIL Open Font License; `LICENSE.txt`).
- `icons/` is drawn by `store/thaicards/art/make-art.py` (also the shell's icon and splash).

## Rules carried over from the upload

- Keep the card ids and the localStorage key `int1-thai-quiz:v1`: progress is keyed on them and
  carries over between uploads and from the owner's earlier page.
- The learner cannot read Thai script yet. Always show romanization with any Thai.
- The two sections use different romanization systems on purpose. Do not merge them.
- Explanations are fetched, so the page must be served (http, or the app shell); opened from disk
  it shows the cards without them.

## What does not apply here

No service worker (the page is not a PWA, so there is no `VERSION` to bump; in the app the files are
bundled), no `data/` directory, no telemetry, no network at all. Speech uses the device's own Thai
voice through `speechSynthesis`; nothing leaves the phone.

## Run and test

```bash
python3 -m http.server 8080 --directory thai-cards    # then open http://localhost:8080/
node store/thaicards/test/smoke.js                    # plays a round in Chromium; exits 1 on a failure
```
