## shared-palette-and-theme (plan unify-slide-style-kit), cram2/krrollywood#8 (draft)

Plan:
- Render the example deck on main as the reference (.pptx XML, PDF pages).
- Tests first: VideoTheme.uni_bremen() + DeckPalette resolve every former deck Color to its hex; a deck in another theme draws in it.
- VideoTheme gains alert and SyntaxColors.comment (code.py colours comments with it; neutral/dark unchanged).
- DeckColor roles replace the hex enum; renderers resolve them against Deck.theme and Deck.palette; Formula takes a Color.
- Compare the example deck with the reference; krrood check; push; code review.

Done:
- Draft PR #8 open with the design decisions.

Next:
- Reference render, then the tests.
