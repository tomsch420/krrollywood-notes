## pyramid-storyboard (plan pyramid-videos), cram2/krrollywood#5 (draft)

Plan:
- PyramidNarrative + PyramidLook (pyramid_storyboard), PyramidSlideLook (pyramid_slides), ManimPyramidLook (pyramid_paintings), PyramidExhibit; AnimatedScene.held_after; Manim cache key by painting+theme.

Done:
- 0d40b44 held_after + cache key, ba40fbc narrative + slides, 94e91b1 Manim look, a139289 README.
- At a139289: krrood check clean, 195 tests pass locally (Manim installed locally now); frames of both looks checked by eye.

Next:
- Kickoff review (/code-review medium --fix 5) running; push its fixes, then CI, then the user's review. Stays a draft.
