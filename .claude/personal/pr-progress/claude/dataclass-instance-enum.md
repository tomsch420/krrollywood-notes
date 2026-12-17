## dataclass-instance-enum, cram2/krrollywood#14

Plan:
- Replace the __new__/__init__ copies in PredefinedVideoTheme, PredefinedDeckTheme and PredefinedTypeface with krrood's DataclassInstanceEnum (CRAM#1240).
- Pin krrood-core, krrood_image and krrood_spatial_math to merge commit e6347ee until krrood-core is released.

Done:
- 71ff76c: the three enums switched over and the pins set. 325 tests pass and krrood check --all-lines is clean at 71ff76c.

Next:
- Read CI at 71ff76c; the user's review. Drop the pins once krrood-core ships the base.
