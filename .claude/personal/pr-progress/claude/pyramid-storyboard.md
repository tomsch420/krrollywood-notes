## pyramid-storyboard (plan pyramid-videos), cram2/krrollywood#5 (draft)

Plan:
- PyramidNarrative + PyramidLook, PyramidSlideLook, ManimPyramidLook, PyramidExhibit; AnimatedScene.held_after; Manim cache key by painting+theme.

Done:
- Work through 3f72777 (incl. kickoff review fixes); CI passed at 3f72777.
- Review (tomsch420): PyramidWording kept a dataclass (user's choice, replaceable labels); said() helpers inlined in d46e758. Both threads answered and resolved.
- At d46e758: krrood check clean, 196 tests pass locally; merge probe clean onto main a94d13d.

Next:
- CI on d46e758, then the user's re-review; stays a draft until they mark it ready.
