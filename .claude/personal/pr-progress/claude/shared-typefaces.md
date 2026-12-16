## shared-typefaces (plan unify-slide-style-kit), cram2/krrollywood#9 (draft)

Plan:
- One typeface model in lettering, one font lookup (KRROLLYWOOD_FONTS, then FontDirectory PathEnumeration); DeckTheme.typeface.
- User decided: PredefinedDeckTheme NEUTRAL/DARK; Uni Bremen video in Liberation; keep env var as override.

Done:
- 9273a3a + 8a59815: implementation and code-review fix; example deck output unchanged apart from DejaVu file.
- 5d7fd42: NEUTRAL/DARK deck themes, Uni Bremen video in Liberation (skill source in agent_skills.py, regenerated in edf559f).
- edf559f: review: FontDirectory PathEnumeration, comment removed; 286 tests pass, krrood check and skills check clean; threads answered; krrood issue cram2/cognitive_robot_abstract_machine#1236.

Next:
- Confirm CI at edf559f.
- The user's review. Stays a draft until they mark it ready.
