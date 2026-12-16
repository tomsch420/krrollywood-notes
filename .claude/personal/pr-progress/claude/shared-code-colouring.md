## shared-code-colouring (plan unify-slide-style-kit), cram2/krrollywood#10 (draft)

Plan:
- SourceCode lexes any language whole into lines of CodePiece; CodeLine and deck CodeBlock use it.
- Token.color(theme=) is the one mapping; deck markup has a code style per Token (o, v, p added; f is CODE_CALL).
- Decided: video mapping kept (deck code colours change); deck comments stay italic; Name.Variable is NAME.

Done:
- b7642ae + 4c6bd2b: implementation and code-review fix (comment on last line in C/Bash); 292 tests pass, krrood check and skills check clean; example deck differs only in the code block on slide 8.

Next:
- The user's review. Stays a draft until they mark it ready.
