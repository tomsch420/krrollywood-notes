## shared-typefaces (plan unify-slide-style-kit), cram2/krrollywood#9 (draft)

Plan:
- lettering: FontVariant, FontFamily/PredefinedFontFamily, Font, FontRole, Typeface/PredefinedTypeface (DEJAVU, LIBERATION), FontFace = role + variant.
- lettering.FontFiles: one lookup by file name: KRROLLYWOOD_FONTS dirs, then matplotlib's fonts, then the system dirs; MissingFontFile in krrollywood.exceptions.
- environment.EnvironmentVariable (moved from cache) gains FONT_DIRECTORIES; SLIDEKIT_* gone.
- DeckTheme.typeface (LIBERATION); PDF registers it with the same names; .pptx names installed fonts as before.
- Verify: tests first; example deck .pptx XML identical and PDF pages pixel-identical to main 1fc64c2; video text pixels identical.

Done:
- Bootstrap; draft PR #9. Measured: deck symbol font from matplotlib's DejaVu 2.35 instead of system 2.37 leaves all 9 example PDF pages pixel-identical.

Next:
- Tests, then lettering and FontFiles.
