## narrated-deck (plan unify-slide-style-kit), cram2/krrollywood#13 (draft)

Plan:
- krrollywood.deck.narrated.NarratedDeck: PDF pages rasterised with pypdfium2 (deck extra) and held as DeckPage scenes.
- Notes are split on blank lines into lines, without the to-do; a slide without notes is a silent scene.
- A slide's videos play in their poster's place; the page is fitted into the stage above the subtitles.
- Tests first in test/deck/test_narrated.py, plus a PyramidDeckLook round trip; README section.

Done:
- Bootstrapped 6319911, draft PR #13 opened, item recorded in progress.

Next:
- Write the tests, then the module, the dependency and the README.
