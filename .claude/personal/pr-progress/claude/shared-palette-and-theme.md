## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- theme.Theme shared by VideoTheme and deck.style.DeckTheme; Deck takes a DeckTheme (review).
- PredefinedVideoTheme(VideoTheme, Enum) and PredefinedDeckTheme(DeckTheme, Enum): members are themes; no DeckTheme.matching (review).
- Colour fields are Color only; deck parts built from the theme; author-made elements default to Uni Bremen.

Done:
- f0d8913 (CI passed): Theme/DeckTheme, enums, README and skill; 268 tests pass, krrood check clean; example deck identical .pptx XML and PDF pages to main 5cf69ad. Replied on both review threads; PR description rewritten.

- 9935ea1: enums subclass their themes, matching dropped; 268 tests pass, krrood check clean, lint at HEAD's; example deck still identical to main.

- 3368548 (CI passed): Self from typing_extensions; CI at 9935ea1 failed krrood check (TID251, typing banned).

Next:
- Open for the user: predefined NEUTRAL/DARK deck themes, here or later.
- The user's review. Stays a draft until they mark it ready.
