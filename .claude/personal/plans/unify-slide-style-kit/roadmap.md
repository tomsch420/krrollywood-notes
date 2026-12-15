# Unify slide_style_kit into krrollywood

- The deck library lives in krrollywood as the subpackage krrollywood.deck, its dependencies in the extra `deck`; nothing outside it needs them.
- Lecture decks stay in slide_style_kit; this plan never changes that repository.
- Merging a duplicate never changes a deck's rendered .pptx or .pdf beyond what the item names.
- Tests needing LaTeX, the Liberation fonts or Manim are skipped where those are missing.
