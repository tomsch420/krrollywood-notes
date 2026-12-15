## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- Colour fields are krrood_image Color only (user's request); DeckColor is gone.
- What the deck lays out itself is built from Deck.theme (VideoTheme.uni_bremen()) and Deck.palette (DeckPalette); author-made elements default to Uni Bremen colours (user chose this).
- VideoTheme gains alert and SyntaxColors.comment; neutral/dark unchanged.

Done:
- 05f0763 + 30b2569: theme, palette, review fix (.pptx page colour); CI passed at 30b2569.
- 8d9128c: Color-only fields, parts built from the theme; 267 tests pass, krrood check clean; example deck identical .pptx XML and PDF pages to main 5cf69ad. PR description rewritten.

Next:
- CI on 8d9128c.
- Open for the user: palettes for the neutral/dark themes (review finding, not fixed).
- The user's review. Stays a draft until they mark it ready.
