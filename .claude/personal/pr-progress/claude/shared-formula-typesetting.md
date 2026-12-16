## shared-formula-typesetting (plan unify-slide-style-kit), cram2/krrollywood#11 (draft)

Plan:
- krrollywood.formulas replaces deck.formulas; cache in formulas under SceneCache root; exceptions in krrollywood.exceptions.
- slides.FormulaSlide and manim_drawing.ManimFormula use it.
- Decided: ManimFormula is as tall as MathTex; FormulaSlide.size is in pixels; cache paths are absolute.

Done:
- da2cd2d: implementation. 301 tests pass, krrood check --all-lines and skills check clean. Deck output identical to main (pptx, PDF pixels).

Next:
- Code review (/code-review medium --fix 11) is running; push its fixes.
- Then the user's review. Stays a draft until they mark it ready.
