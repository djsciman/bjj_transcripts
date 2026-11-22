# LLM bake-off metrics

Reference-free scores on chapters that have `transcript_cleaned`.

| metric | one-call | staged |
| --- | --- | --- |
| cleaned chapters | 106 | 106 |
| median raw-token coverage | 0.821 | 0.954 |
| median novel-token rate | 0.073 | 0.025 |
| median cleaned/raw length | 0.732 | 0.937 |
| leftover timestamps | 0 | 0 |
| out-of-bounds time ranges | 54 | 2 |
| duplicate named_move | 1 | 0 |
| starred guess fields | 460 | 88 |
| empty extract on move-like title | 9 | 8 |
| mean techniques | 1.142 | 1.349 |
| chapters with 0 techniques | 17 | 19 |

## Highest cleaned-text disagreement

| volume | chapter | mean pairwise F1 | pair F1 |
| --- | --- | --- | --- |
| Galvao Style Back Attacks by Mica Galvao - S01E02 - Volume 2.json | Mount To The Back | 0.462 | one-call/staged=0.462 |
| Butterfly by Marcelo Garcia - S01E03 - Volume 3.json | BREAKING POSTURE TO GET UNDERHOOKS | 0.509 | one-call/staged=0.509 |
| Arm Bars Enter The System by John Danaher - S01E01 - Arm Bar.json | 3 Central Problem Opponent on Back | 0.611 | one-call/staged=0.611 |
| Arm Bars Enter The System by John Danaher - S01E01 - Arm Bar.json | Speed Based Juji Gatame | 0.617 | one-call/staged=0.617 |
| Galvao Style Back Attacks by Mica Galvao - S01E02 - Volume 2.json | Half Guard Back Take | 0.661 | one-call/staged=0.661 |
| Passing Modern Guard by Andre Galvao - S01E06 - Volume 6.json | Side Smash against Lapel Lasso | 0.668 | one-call/staged=0.668 |
| Systematically Attacking From Half Guard by Gordon Ryan - S01E04 - Volume 4.json | Partner Postures Out of Arm Drag Entering Far Leg Outside Ashi | 0.692 | one-call/staged=0.692 |
| Chokes No Gi by Lachlan Giles - S01E02 - Volume 2.json | Entry and proper mechanics | 0.699 | one-call/staged=0.699 |
| Chokes No Gi by Lachlan Giles - S01E02 - Volume 2.json | Troubleshooting the mounted guillotine | 0.732 | one-call/staged=0.732 |
| Down Under Leg Attacks by Craig Jones - S01E01 - Volume 1.json | Countering the running escape | 0.740 | one-call/staged=0.740 |
