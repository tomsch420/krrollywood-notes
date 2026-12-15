## deck-library-import (plan unify-slide-style-kit), cram2/krrollywood#7 (draft)

Plan:
- slide_style_kit's library as krrollywood.deck behind extra `deck`; tests in test/deck, left out without the extra (test/conftest.py); CI installs the extra and fonts, not TeX.

Done:
- At 9ef7739: moved library and tests, README section, CI. krrood check and skills --check clean; 238 tests pass locally (37 deck, LaTeX ones included). Example deck renders identical .pptx and PDF pages to slide_style_kit's.

Next:
- Code review (/code-review medium --fix 7) running; push its fixes; CI on the result; the user's review. Stays a draft.
