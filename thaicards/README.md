# Thai Cards

The owner's Thai flashcard page: 869 cards in two sections (the BananaThai INT1 beginner course in
eight chapters, and his own notes and video vocabulary in nineteen topics), with Anki-style
scheduling: after each answer the card is rated Again, Hard, Good or Easy, and the rating sets the
day it comes back. The line under each button is that day ("in 4 days"), so it differs from card to
card: a new card starts at a day or four and the gap grows each time the card is known; the bar is
headed "It comes back:" so that reads as intended (`rateBar` in `store/thaicards/addons.py`). Pictures for 58 INT1 words, a Listen mode read by the device's Thai voice, and a
Word list with search. Written in another chat as a single-file web page and brought here on
24 Dec 2026 to ship as an iOS app through `ios-app-thaicards/` (TestFlight, the owner's own use).

Added here the same day: a third section, **Usage drills** (53 in seven sets), for expressions that
get mixed up (พอ / แล้วก็ / หลังจาก / หลังจากนั้น, เห็น / มอง / ดู, เป็น / อยู่ / มี and so on). A drill
shows an English sentence and the Thai sentence with a gap; the answers are the drill's own fixed
set. After the answer it shows the whole sentence with romanization, a note on every option saying
why it fits or does not, and the sentence word by word. Drills are cards like the rest: same
ratings, due dates and progress key.

**Word-order drills** (owner, 2 Jan 2027: "take a sentence like this and ask me to identify the correct
structure ... just 2 answer, with the explanation being which one is structured correctly and why") are nine
further sets of the Usage drills section, 52 drills, named "Order: ...". Each shows one of his own sentence cards
in English and two Thai sentences made of the same words: the card's, and an order an English speaker would try.
After the answer: the sentence, the rule of its set, the two orders with a line on what is out of place in the wrong
one, and the sentence word by word. The set's name stays off the card until it is answered, since it says what to
look for. Source and rules: `store/thaicards/drills/order.py`; audits in `drills/AUDITS.md`.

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
- **`index.html`, `explanations.json`, `roman.json` and `spelling.js` are generated: do not edit them by hand.**
  The upload's three files are kept as they came in `store/thaicards/upload/`, and
  `python3 store/thaicards/import.py` (no argument) rebuilds the copies here from them. What the repo
  adds to the page is in `store/thaicards/addons.py` (the drill card, the progress line on the start
  screen, the shell's copy of the progress, Remove, and the sharing of one progress with the game
  page), applied by the same command. Change `addons.py`, rebuild, run both tests.
- Corrections to an explanation go in `store/thaicards/fixes.py`: the card's id, the text being
  replaced (asserted) and the new text, plus a `roman.json` entry for any Thai the new note uses that
  the section's list lacks (the script refuses a note with Thai it cannot romanize). First entries,
  25 Dec 2026: กลางคืน is "nighttime", not "middle of the night"; ตอน is a period of time; the evening
  and night cards name ตอนค่ำ, after dark.
- **A card the upload does not have** also goes in `fixes.py` (`ADDED`), never straight into the
  page: the card, the id of the card it follows, and its explanation. Its id is `x` and three digits
  and is kept for good; it has no slide number and its note says it is not from the slides. The
  first, `x001` (owner, 25 Dec 2026), is ตอนค่ำ, "in the evening, after dark", in INT1 chapter 7 with
  the other times of day. On 1 Jan 2027 seven more went into My notes at his word: `x002`, กรุงเทพ (Bangkok), under
  People & places, and `x003` to `x008`, his tuk-tuk list (ครึ่งวัน half a day, กด to press, เหมา to charter, and three
  sentences about hiring a tuk-tuk for the day), each beside the cards it is most like. That makes 877 cards: the
  upload's 869 and these eight.
- **Mango Thai** is a section this repo adds (owner, 27 Dec 2026: "i really want to be able to quiz
  the words and phrases i am getting from mango"): the words and phrases he types up from the Mango
  Languages Thai course, one group a lesson: all of Chapter 4 (directions), lessons 1 to 10, 133 cards (30 Dec 2026), and since 1 Jan 2027 a
  sentence of his own that builds on them (directions with a roundabout, four cards in lesson 8, each note saying it is
  not Mango's). Its
  source is `store/thaicards/mango.py` (rules at the top; his own text is kept beside it in
  `mango/source/`), which `import.py` applies after `fixes.py`: the section, the cards (ids `mg001`
  and up, kept for good), a record for each in `explanations.json` and a `mango` map in
  `roman.json`. Every card is a list of words from one table, so a word is spelled one way
  everywhere. When he sends more lessons, add them there, run the two audits (`mango/AUDITS.md`)
  and rebuild.
- **Spelling** is a button at the foot of a card's explanation (owner, 31 Dec 2026: "For the cards with
  short words, can we add a button that expands in the answer explanation to explain the Thai
  spelling ?"). On every card that is one short word or a short run of them it opens the word syllable
  by syllable: the first consonant and its class, the vowel and where it is written, the ending, any
  silent letter, then the tone and the rule that gives it. `store/thaicards/spelling.py` works all of
  it out from the Thai as written and gives a card the button only when its reading matches the
  card's romanization syllable for syllable, so a word the rules do not reach has none; it writes
  `spelling.js`, which both pages load.
- **Everyday Thai** is a section this repo adds (owner, 2 Jan 2027: "Can you do a check to see if
  there are common words and phrases we are missing ?", and to the offer of the 100 most useful as a
  new section, "Go for it"). 100 cards in ten topics (ids `ev001` and up, kept for good), the words
  chosen from the missing lists of `store/thaicards/qc/coverage-report.txt` where his deck was
  thinnest: asking about the Thai itself (แปลว่าอะไร), everyday verbs, describing words, moods,
  paying, health, small joining words, getting around, people and home. Its source is
  `store/thaicards/everyday.py` (rules at the top), which `import.py` applies after `alphabet.py`.
  None of it is his own material, which every note in the other added sections can say of theirs.
- **Thai alphabet** is a section this repo adds (owner, 31 Dec 2026: "a section in the Thai journey
  app for learning the alphabet. Let's start with the most frequently used middle class
  consonants"). Until it, every card showed its romanization and nothing asked him to read a
  letter. Its source is `store/thaicards/alphabet.py` (rules at the top), which `import.py` applies
  after `mango.py`: the section, its **letter cards** (kind `a`, ids `ab001` and up, kept for
  good), a record for each in `explanations.json` and an `abc` map in `roman.json`. Six groups,
  122 cards, the letters and their order **counted from his own cards** (owner, 31 Dec 2026: "focus
  on letters that are in the rest of the material I am learning"): middle class ก จ ด ต บ ป อ; low
  class น ม ง ร ล ย ว; high class ห ส ข ผ ถ ฉ ฝ; **Words that sound alike**; low class ค ท ช พ ฟ ซ;
  less common ณ ธ ศ ษ ภ ญ ฬ. Every consonant his cards use has a card, and the ten in none of them
  have none. For each letter: its sound, the word it is named after (asked from group 2 on only when
  he has that word), and up to two words from his own deck that start with it. A letter card is
  asked from the Thai and to the Thai turn about, with other letters' cards of the same kind as
  wrong answers: from its own group or an earlier one, four different sounds on a sound or word card
  (ข and ค are both kh and never offered together), its look-alikes always among them (ด and ต, บ
  and ป, พ and ฟ). Group 4 is for what he said next ("It's especially hard for me to remember the
  nii, nai, mai, differences"): fifteen of his own words that differ only in the script (ไม่ ไหม
  ใหม่ ไม้, ไหน ใน, นี่ นี้ นั่น นั้น, มา หมา ม้า, ไกล ใกล้), each shown in Thai and asked against
  the two words it is closest to and one more, three ways turn about: which word is this, which
  word means this, and how is this word said (the four romanizations with their tones named). The
  note says which letter or mark tells them apart. Among cards not yet met an earlier group comes
  first, so a mixed round does not open with the rare letters; a group's own row plays it. A letter's
  sound card is met before its name and word cards, and **until it is answered
  nothing on it romanizes the Thai it asks about**, since that is the answer: the one exception
  to "always show romanization with Thai". Once answered, every piece of Thai has its
  romanization. The Word list has a Letters filter, and Hear it says the letter (กอ) or its name (กอ ไก่). New
  groups (vowels, tone marks, end-of-syllable sounds) go there, chosen the same way, through the two
  audits (`alphabet/AUDITS.md`). A group keeps its number for good.
- `drills.js` is written by `store/thaicards/drills/build.py` from `drills/drills.py`. Never edit it
  by hand. The build checks each drill (one gap, the frame plus the first option gives the sentence,
  the parts spell it, every word spelled as the My notes section of the built deck spells it, romanization available
  for every Thai word inside a note) and writes nothing if a check fails.
- `fonts/` is written by `store/thaicards/fetch-fonts.py`: Mali, Noto Sans and Sarabun, Thai and
  Latin subsets, so the app loads nothing from the network (SIL Open Font License; `LICENSE.txt`).
- `icons/` is drawn by `store/thaicards/art/make-art.py` (also the shell's icon and splash).

## Rules carried over from the upload

- Keep the card ids and the localStorage key `int1-thai-quiz:v1`: progress is keyed on them and
  carries over between uploads and from the owner's earlier page. Drill ids (`u101` and up) are
  permanent in the same way: add new ones, never reuse one.
- The learner cannot read Thai script yet. Always show romanization with any Thai.
- **One romanization throughout** (owner, 30 Dec 2026: "standardize the romanization? you have
  different spelling for a lot of words"). The upload writes INT1 in BananaThai's spelling (gin,
  kráp, pǒm, gâaw) and My notes in another (kin, khráp, pai, tàe), and the earlier rule here was to
  leave both alone. Now every card, part, example and note is in the key from the owner's own Mango
  notes: dt ต and bp ป without a puff of air; th, ph, kh with one; **g for ก** at the start of a
  syllable and k at the end (gin, gài, glai, dtòk: the owner, 31 Dec 2026, shown the letter card
  for ก with the answer "k": "This should be the g". His notes write ไกล as Glai; the key wrote k
  for one day, which was this repo's own filling-in. A k at the start of a syllable is now always
  kh, and `romanize.py` stops the build on a bare one); a doubled vowel is long;
  ooe long and oe short as in "fur"; aw, ae and ue spelled the same short or long; a word's
  syllables joined by hyphens. `store/thaicards/romanize.py` holds the key, reads the two older
  spellings, and is applied by `import.py` last, so the upload and `fixes.py` stay in the spelling
  they came in and a newer upload is converted the same way. It also settles the words the sections
  disagreed on (ได้ dâai, เช้า cháao, ไม้ máai; น้ำ is náam alone or at the end of a word and nám at
  the start of a compound such as น้ำแข็ง) and gives each word one hyphen form (tham-ngaan, wan-níi;
  jooe kan, thîi nǎi). **The build stops** if a syllable is not in the key, if one Thai word or phrase
  has two spellings anywhere in the deck, or if a word is joined in one place and split in another;
  the fix goes in that file's `WORDS` or `FORMS`. `python3 store/thaicards/romanize.py --check`
  runs the same check on the built deck. Mango cards and the drills are written in the key at the
  source (`mango.py`, `drills/drills.py`) and held to the same check. The spellings were compared
  with a pronunciation library (tltk) on 30 Dec 2026: 2,050 of 2,228 distinct spellings matched,
  and the rest are words written short and said long or loanwords said as people say them (เล่น
  lên, เก่ง kèng, แอป áep), each read by hand; not checked by a native speaker. The slide notes on 42
  INT1 cards ("Slide 4 prints ...") still quote the slide as printed.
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

## Thai Journey: the game version (`journey/`), and its own iPhone app

The owner, 26 Dec 2026: "can we gamify the thai quiz more, and make it easier to track progress, maybe
set up sections like in the blitz games? ... maybe we create a second app so i can see which i prefer?
like i wouldnt mind a button like tackle again, that put it on a separate list for me to review." On
27 Dec 2026, after seeing the first version: a **standalone app**, a **less crowded** interface, "a
different font, but i like the passport concept, maybe something with a more modern look", and an easy
way to "pick a section like in the blitz apps, to attack it".

Thai Journey is one page, **generated** by `import.py` from the finished Thai Cards page plus
`store/thaicards/journey.py`, and written twice. Do not edit either copy by hand.

- `journey/index.html` is the web copy, at `/thaicards/journey/`. It uses the explanations,
  romanization, pictures and drills in this directory (`../`) and, being on the same origin, the same
  saved progress as Thai Cards.
- `ios-app-thaijourney/page/index.html` is the app's copy. That shell's `copy-web` lays this
  directory out as `www/` and puts the page in as `index.html`. The app stands alone: its own
  progress, no link to Thai Cards.

Its own things live in `journey/`: `fonts/` (Onest for every Latin letter, IBM Plex Sans Thai Looped
for Thai, bundled by `store/thaicards/fetch-journey-fonts.py`, which proves Onest has every
tone-marked vowel the romanization uses; the Thai face is looped on purpose, since a learner reads the
letters by their loops) and `icons/` (`store/thaicards/art/make-journey-art.py`: the marigold line on
navy with the white train at a stop). Colours are ink navy and marigold in place of green and banana.

One thing to a screen, four tabs across the bottom:

- **Today** opens first: a **ticket** for the leg you are on (the stop you reached, the next stop, both in
  Thai with romanization, how many XP are left and how far along you are, and on its stub what the stop is
  known for), **Start today's round**, **Pick a section**, today's XP against the goal, and the run of days.
  The stops are the level ladder. **The route** (owner, 31 Dec 2026, of the first one, a single line of 11
  stops that 16,872 XP nearly finished in six days: "rework the train stops, it is very bland and it seems
  like I am already done") is four State Railway lines out of Bangkok, ridden one after the other: Northern
  to Chiang Mai (11 stops, at the XP they always had: 0 to 18,000), Northeastern to Nong Khai (6), Eastern to
  Pattaya (4), Southern to Padang Besar (10); 31 stops, 5,000 XP apart after the first line and 6,000 on the
  Southern, 128,000 XP in all (about 900 ten-card rounds, roughly what the deck takes to learn). The ticket's
  **The whole route** opens the Route screen: every line and stop, the date each was reached, the note on a
  stop once you are there, how far the next one is. A round that reaches a stop ends on the arrival (the
  place, its note, and at the end of a line which line comes next), and the stop is stamped in the Passport.
  The lines, stops and notes are `LINES` and `STOPS` in `store/thaicards/journey.py` (rules over them; a stop
  keeps its id for good; audit in `store/thaicards/journey/AUDITS.md`). It fits a phone screen without scrolling. **Quick 5** (owner, 27 Dec 2026: "a
  quick blitz like 5 question button on the Home Screen") sits beside Pick a section: five of today's
  cards, due ones first, and Next round on its results gives five more.
- **A round holds what is due and what is new** (owner, 2 Jan 2027: "it seems like the app is not doing a
  good job of tracking what I already did and marked as easy"). A card rated Good or Easy is put off to a
  later day and does not come back to fill a round; before this a section smaller than a round was
  played whole every time. A section with nothing due says when its next card comes back, and a second
  tap plays it ahead of time; the results screen then offers Practise ahead in place of Next round. The
  Review list is played whole, due or not. The rule itself is in the page (`addons.py`, item 9), so
  Thai Cards has it too.
- **Sections** shows one group at a time (INT1, My notes, Mango, Alphabet, Everyday, Drills): a row for each of the 69 sections
  with its progress bar, what is due and up to three stars (every card met, half mastered, four fifths
  mastered). A row plays a round of that section. Custom round and the Word list are reached from here.
- **Review** is the owner's own list. **Review again** under any answered card puts the card on it
  (the Blitz games' "Tackle again"); the results screen offers it for each missed card.
- **Passport** is an identity page with the totals, the daily goal (300, 750, 1,500 or 3,000 XP, each shown with what it is in ten-card rounds; 50, 100 and 200 until the owner asked for them to be raised on 31 Dec 2026, and a saved one moved to the choice that took its place), and the
  stamps: one for a section at four fifths mastered, and twelve milestones. Earned stamps show; the
  rest are folded away. A stamp once earned is kept.
- **A round** takes the whole screen: a close button, the section's name, a progress bar, the round's XP.
- **Don't understand?** (owner, 27 Dec 2026: a subtle button that is "essentially, I don't understand
  this, remove or rework the question", and "it should also mean I want you to verify the accuracy of
  your examples") is the page's Remove link under another name: a second tap takes the card out of the
  deck (`gone`, with Undo remove) and puts it in `game.fix` (`id -> {d: day, q: how it was asked}`).
  Review shows those cards under **Flagged questions**, each with Put back, and **Copy the list** puts
  them on the clipboard as text, one line a card with its id first, headed by what is wanted. The app
  has no network, so that paste is how the list reaches whoever maintains the deck: for each card,
  verify the card, its explanation and its examples (the two audits), then correct it in
  `store/thaicards/fixes.py`, rewrite the drill, or leave it out, and tell the owner which.

**XP** is given when an answer is picked, never by the rating: 10 for a right answer (15 on a usage
drill) plus 1 to 5 more in a run of right answers, 4 when the card has already come round in the same
round, 2 for a miss; 20 for finishing a round of ten or more (5 for a shorter one, so short rounds cannot be
farmed) and 30 more for a round of ten or more with none missed.
Undoing the last rating does not pay a round twice.

**Progress.** The game's own data is the `game` field of the same JSON under `int1-thai-quiz:v1`
(`xp`, `flag`, `stamps`, `days`, `goal`, `combo`, `rounds`, `perfect`). On the web, Thai Cards carries
it untouched, and each page takes what the other saved when it comes back into view, on the browser's
Back, and while both are open, so neither writes over the other's ratings. The first time the game
runs it credits the answers already in the progress (10 a right one, 2 a miss). Clear my progress takes
the points and stamps back to the start and keeps the review list. The two iPhone apps are separate
and do not share progress.

The Thai written for the game is the stop names and หนังสือเดินทาง (nǎng-sǔe dooen-thaang, passport), in
the deck's one romanization (the build checks the stop names with the cards). The stop names were checked by a second pass on 26 Dec 2026 (spelling, tones,
order on the Northern Line: no corrections); none of it by a native speaker.

## What does not apply here

No service worker (the page is not a PWA, so there is no `VERSION` to bump; in the app the files are
bundled), no `data/` directory, no telemetry, no network at all. Speech uses the device's own Thai
voice; nothing leaves the phone. On the web that is the browser's `speechSynthesis`. In the iPhone apps
it is the shell's Speaker plugin (`store/thaicards/speaker-plugin.py`), since 2 Jan 2027, when the owner
reported Hear it silent in Thai Journey: the app speaks through `AVSpeechSynthesizer` on a playback audio
session, so the ring/silent switch does not mute it.

## Run and test

```bash
python3 -m http.server 8080 --directory thai-cards    # then open http://localhost:8080/
node store/thaicards/test/smoke.js                    # plays a round and a drill in Chromium; exits 1 on a failure
node store/thaicards/test/journey.js                  # plays Thai Journey, the web copy and the app's: tabs, points, the review list, stamps, progress
python3 store/thaicards/drills/build.py               # after editing drills/drills.py
```
