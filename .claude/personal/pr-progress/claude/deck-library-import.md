## deck-library-import (plan unify-slide-style-kit), cram2/krrollywood#7 (draft)

Plan:
- Copy src/slide_style_kit to src/krrollywood/deck, imports rewritten; assets as package data.
- Tests to test/deck, left out without the `deck` extra; formula tests skip without TeX.
- pyproject extra `deck`, krrood check exclude for assets; CI installs the extra and fonts.
- README Decks section; example as `python -m krrollywood.deck.example`.

Done:
- Branch, draft PR #7, plan item recorded in progress.

Next:
- Move the code and tests, run krrood check and pytest.
