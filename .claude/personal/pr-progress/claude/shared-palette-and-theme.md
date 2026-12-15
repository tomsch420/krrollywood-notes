## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- theme.Theme shared by VideoTheme and deck.style.DeckTheme; Deck takes a DeckTheme (review).
- PredefinedVideoTheme (NEUTRAL, DARK, UNI_BREMEN) and PredefinedDeckTheme (UNI_BREMEN) enums (review).
- Colour fields are Color only; deck parts built from the theme; author-made elements default to Uni Bremen.

Done:
- f0d8913: Theme/DeckTheme, enums, README and skill; 268 tests pass, krrood check clean; example deck identical .pptx XML and PDF pages to main 5cf69ad. Replied on both review threads; PR description rewritten.

Next:
- CI on f0d8913.
- Open for the user: predefined NEUTRAL/DARK deck themes, here or later.
- The user's review. Stays a draft until they mark it ready.
