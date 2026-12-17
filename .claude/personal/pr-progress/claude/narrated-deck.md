## narrated-deck (plan unify-slide-style-kit), cram2/krrollywood#13 (draft)

Plan:
- krrollywood.deck.narrated.NarratedDeck: PDF pages rasterised with pypdfium2 (deck extra) and held as DeckPage scenes.
- Notes are split on blank lines into lines, without the to-do; a slide without notes is a silent scene.
- Decided: videos play in their poster's place; the page is fitted above the subtitles; the to-do note is left off the page.

Done:
- 3ec23f6 module, tests, README; 8ecf9b0 review fixes (movie read once, clipped to frame, no to-do note); 8a7f248 MovieReading made public.
- 325 tests pass, checks clean, merge probe CLEAN at 8ecf9b0 into main f2550d9.

Next:
- Read CI at 8a7f248; the user's review. Stays a draft until they mark it ready.
