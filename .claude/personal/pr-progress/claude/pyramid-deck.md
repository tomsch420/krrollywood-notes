## pyramid-deck (plan unify-slide-style-kit), cram2/krrollywood#12 (draft)

Plan:
- PyramidPresentation[Part] holds the reading-order walk; PyramidLook is its Video case.
- krrollywood.deck.pyramid.PyramidDeckLook: question titles, point and rows, lines as notes, exhibits as cached pictures.
- Skill offers a deck; example_deck.py explains the Minto pyramid.
- Decided: deck.example unchanged; three footer sections; example_deck.pdf committed as a preview, not the .pptx.

Done:
- b6460f2 walk refactor (video scenes unchanged); e97d7a7 deck look, example, skill, README.
- 315 tests pass, krrood check --all-lines and skills --check clean.

Next:
- /code-review medium --fix 12 is running; commit and push its fixes, update the PR description.
