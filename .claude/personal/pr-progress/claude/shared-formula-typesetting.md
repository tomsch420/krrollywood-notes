## shared-formula-typesetting (plan unify-slide-style-kit), cram2/krrollywood#11 (draft)

Plan:
- krrollywood.formulas takes over deck.formulas (template moves too); cache under SceneCache root /formulas.
- MissingLatexTool, FormulaTypesettingFailure move to krrollywood.exceptions.
- slides.FormulaSlide (PNG composited on the theme's page) and manim_drawing.ManimFormula (SVGMobject).
- Tests first; LaTeX tests skip without TeX, Manim ones without Manim.

Done:
- Branch, draft PR #11, plan recorded.

Next:
- Tests for the core typesetter's cache root, FormulaSlide and ManimFormula; then the move.
