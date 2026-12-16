## shared-formula-typesetting (plan unify-slide-style-kit), cram2/krrollywood#11 (draft)

Plan:
- krrollywood.formulas replaces deck.formulas; cache in formulas under SceneCache root; exceptions in krrollywood.exceptions.
- slides.FormulaSlide and manim_drawing.ManimFormula use it.
- Decided: ManimFormula is as tall as MathTex; FormulaSlide.size is in pixels and sized by its PNG's own pixels; cache paths are absolute.

Done:
- da2cd2d implementation; the second commit is the code-review fix (FormulaSlide distorted the PNG), with a regression test.
- 302 tests pass, krrood check --all-lines and skills check clean. Deck output identical to main.

Next:
- The user's review. Stays a draft until they mark it ready.
- Open: the deck's .pptx stretches the PNG to the SVG's shape (predates this PR; fixing it changes decks). Candidate for its own item.
