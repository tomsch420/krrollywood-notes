## pyramid-deck (plan unify-slide-style-kit), cram2/krrollywood#12 (draft)

Plan:
- PyramidPresentation[Part] holds the reading-order walk; PyramidLook is its Video case.
- krrollywood.deck.pyramid.PyramidDeckLook: question titles, point and rows, lines as notes, exhibits as cached pictures.
- Skill offers a deck; example_deck.py explains the Minto pyramid.
- Decided: deck.example unchanged; three footer sections; rendered example files are gitignored, never committed (user's request).

Done:
- b6460f2 walk, e97d7a7 deck look/example/skill, fba217f review fixes; 3941d1c removed example_deck.pdf and ignores rendered decks.
- 317 tests pass, checks clean, merge probe CLEAN at fba217f into main aa54834.

Next:
- Read CI at fba217f; the user's review. Stays a draft until they mark it ready.
