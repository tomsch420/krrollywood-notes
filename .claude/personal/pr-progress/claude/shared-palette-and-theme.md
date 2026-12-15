## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- DeckColor roles replace deck.style.Color; renderers resolve them against Deck.theme (VideoTheme.uni_bremen() default) and Deck.palette (DeckPalette).
- VideoTheme gains alert and SyntaxColors.comment; neutral/dark unchanged.

Done:
- 05f0763: the change, README, video skill offers uni_bremen; 266 tests pass, krrood check clean; example deck (+formula, to-do, all spans) renders identical .pptx XML and PDF pages to main 5cf69ad.

Next:
- Code review (medium --fix) running; commit and push its fixes, then CI.
- The user's review. Stays a draft until they mark it ready.
