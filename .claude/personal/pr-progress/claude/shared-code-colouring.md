## shared-code-colouring (plan unify-slide-style-kit), cram2/krrollywood#10 (draft)

Plan:
- SourceCode lexes any language whole into lines of CodePiece; CodeLine and deck CodeBlock use it.
- Token.color(theme=) is the one mapping; deck markup has a code style per Token (o, v, p added; f is CODE_CALL).
- Decided: video mapping kept (deck code colours change); deck comments stay italic; Name.Variable is NAME.

Done:
- b7642ae: implementation; 291 tests pass, krrood check and skills check clean; example deck differs only in the code block on slide 8.

Next:
- Code review (medium --fix 10) running; commit and push its fixes, then the user's review.
