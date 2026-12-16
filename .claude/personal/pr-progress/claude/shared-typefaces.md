## shared-typefaces (plan unify-slide-style-kit), cram2/krrollywood#9 (draft)

Plan:
- lettering: one typeface model (FontVariant, FontFamily, Font, FontRole, FontFace, Typeface, PredefinedTypeface DEJAVU/LIBERATION); DeckTheme.typeface.
- lettering.FontFiles: one lookup by file name: KRROLLYWOOD_FONTS, then matplotlib's fonts, then system dirs.

Done:
- 9273a3a: implemented; 278 tests pass, krrood check --all-lines clean; example deck .pptx identical, PDF pages pixel-identical to main 1fc64c2; 27 video text frames byte-identical. Deck symbol font now matplotlib's DejaVu 2.35 (flagged in PR).

Next:
- /code-review medium --fix 9 running; commit and push its fixes, check CI.
- Open for the user: should PredefinedVideoTheme.UNI_BREMEN take LIBERATION?
