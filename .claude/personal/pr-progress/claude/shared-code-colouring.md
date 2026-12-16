## shared-code-colouring (plan unify-slide-style-kit), cram2/krrollywood#10 (draft)

Plan:
- krrollywood.code lexes whole source of any language into lines of CodePiece; CodeLine and deck CodeBlock use it.
- Token.color(theme=) is the one mapping; deck markup gets a code style per Token.
- Decided: video mapping kept (deck code colours change); deck comments stay italic; Name.Variable is NAME.

Done:
- Branch and draft PR opened.

Next:
- Tests first, then code.py, markup.py, components.py; example-deck diff limited to code block colours.
