## shared-typefaces (plan unify-slide-style-kit), cram2/krrollywood#9 (draft)

Plan:
- lettering: one typeface model (FontVariant, FontFamily, Font, FontRole, FontFace, Typeface, PredefinedTypeface DEJAVU/LIBERATION); DeckTheme.typeface.
- lettering.FontFiles: one lookup by file name: KRROLLYWOOD_FONTS, then matplotlib's fonts, then system dirs.

Done:
- 9273a3a: implemented; example deck .pptx identical, PDF pages pixel-identical to main 1fc64c2; 27 video text frames byte-identical.
- 8a59815 (CI passed): code-review fix, families mapped after all files registered (DejaVu deck bold was regular); 279 tests pass, krrood check --all-lines clean.

Next:
- Open for the user: should PredefinedVideoTheme.UNI_BREMEN take LIBERATION?
- The user's review. Stays a draft until they mark it ready.
