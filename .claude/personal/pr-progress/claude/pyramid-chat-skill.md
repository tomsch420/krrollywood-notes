## pyramid-chat-skill (plan pyramid-videos), cram2/krrollywood#6 (draft)

Plan:
- Skill `pyramid-video` as krrood Skill (PyramidVideoSkill in agent_skills.py, generated SKILL.md), shipped in plugin `krrollywood` (claude-plugin/) with example_video.py.

Done:
- Review: MECE spelled out (thread resolved). Rendered example with Kokoro at ~/pyramid-video-example.mp4; "So So" in the example fixed in 47f4431.
- At 47f4431: krrood check clean, skills --check passes, 201 tests pass locally. CI passed at feaff3c; merge probe clean at feaff3c onto main 5746497.

Next:
- The user drags the video into the PR description; CI on 47f4431; the user's re-review. Stays a draft until they mark it ready.
