## deck-library-import (plan unify-slide-style-kit), cram2/krrollywood#7 (draft)

Plan:
- slide_style_kit's library as krrollywood.deck behind extra `deck`; tests in test/deck, left out without the extra (test/conftest.py); CI installs the extra and fonts, not TeX.
- Five review findings fixed in a separate commit after the move (the user chose this over a follow-up PR).

Done:
- 9ef7739: move, README, CI; CI passed at 9ef7739; example output identical to slide_style_kit's.
- 2bdc642: five bug fixes, each with a test that fails without it; 243 tests pass locally, krrood check clean. PR description updated.

Next:
- CI passed at 2bdc642. The user's review. Stays a draft until they mark it ready.
