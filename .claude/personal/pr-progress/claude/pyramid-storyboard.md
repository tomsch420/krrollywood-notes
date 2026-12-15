## pyramid-storyboard (plan pyramid-videos), cram2/krrollywood#5 (draft)

Plan:
- pyramid.PyramidExhibit (evidence shown as the author's own video, compared by fact).
- pyramid_storyboard: PyramidNarrative decides scenes and lines; PyramidLook (ABC) draws them, one beat per line; PyramidWording holds the labels.
- pyramid_slides: PyramidSlideLook + PyramidPointSlide.
- pyramid_paintings: ManimPyramidLook + ManimPyramidCards.
- ManimRenderer.cache_key includes the painting and theme digest, so scenes no longer collide in the cache.
- Tests first; a small pyramid becomes an mp4 in each look with a test voice. README section.

Done:
- Branch, bootstrap 49dcdec, draft #5, item recorded in progress.

Next:
- Tests, then the modules, krrood check, push, kickoff review.
