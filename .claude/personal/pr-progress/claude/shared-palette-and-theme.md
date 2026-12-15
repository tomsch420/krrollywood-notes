## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- DeckColor roles replace deck.style.Color; renderers resolve them against Deck.theme (VideoTheme.uni_bremen() default) and Deck.palette (DeckPalette).
- VideoTheme gains alert and SyntaxColors.comment; neutral/dark unchanged.

Done:
- 05f0763: the change, README, video skill offers uni_bremen.
- Review fix: .pptx slides painted in a non-white page colour; test fails without it. 267 tests pass, krrood check clean; example deck still identical .pptx XML and PDF pages to main 5cf69ad.

Next:
- CI on the pushed head.
- Open for the user: palettes for the neutral/dark themes (review finding 2, not fixed).
- The user's review. Stays a draft until they mark it ready.
