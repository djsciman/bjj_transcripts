# LLM bake-off metrics

Reference-free scores on chapters that have `transcript_cleaned`.

| metric | xai | openai | anthropic |
| --- | --- | --- | --- |
| cleaned chapters | 58 | 58 | 58 |
| median raw-token coverage | 0.405 | 0.665 | 0.818 |
| median novel-token rate | 0.110 | 0.077 | 0.083 |
| median cleaned/raw length | 0.253 | 0.558 | 0.698 |
| leftover timestamps | 0 | 0 | 0 |
| out-of-bounds time ranges | 15 | 36 | 30 |
| duplicate named_move | 5 | 11 | 1 |
| starred guess fields | 88 | 235 | 280 |
| empty extract on move-like title | 18 | 4 | 5 |
| mean techniques | 0.672 | 1.414 | 1.172 |
| chapters with 0 techniques | 26 | 10 | 11 |

## Highest cleaned-text disagreement

| volume | chapter | mean pairwise F1 | pair F1 |
| --- | --- | --- | --- |
| Closed Guard BJJ Fundamentals - Go Further Faster by John Danaher - S01E03 - Side-Scissor.json | The Side Scissor: Elbow Across The Centerline - Converting a Closed Guard to a Side Scissor | 0.425 | anthropic/openai=0.480, anthropic/xai=0.285, openai/xai=0.509 |
| Galvao Style Back Attacks by Mica Galvao - S01E02 - Volume 2.json | Turtle - Back Exposure On Neck Pressure | 0.490 | anthropic/openai=0.771, anthropic/xai=0.344, openai/xai=0.356 |
| Butterfly by Marcelo Garcia - S01E03 - Volume 3.json | BREAKING POSTURE TO GET UNDERHOOKS | 0.508 | anthropic/openai=0.580, anthropic/xai=0.441, openai/xai=0.503 |
| Systematically Attacking From Half Guard by Gordon Ryan - S01E04 - Volume 4.json | Extreme Staller Pumping the Legs to Create Opportunity | 0.511 | anthropic/openai=0.883, anthropic/xai=0.336, openai/xai=0.313 |
| Systematically Attacking From Half Guard by Gordon Ryan - S01E04 - Volume 4.json | Key Differences Between Locking a Kimura (Butterfly Half) Versus a Knee Shield | 0.518 | anthropic/openai=0.491, anthropic/xai=0.440, openai/xai=0.623 |
| The Battle Tested Half Guard by Bernardo Faria - S01E02 - Volume 2.json | Deep Half Guard Setup From Z Guard | 0.523 | anthropic/openai=0.823, anthropic/xai=0.361, openai/xai=0.384 |
| Passing Modern Guard by Andre Galvao - S01E06 - Volume 6.json | Side Smash against Lapel Lasso | 0.527 | anthropic/openai=0.629, anthropic/xai=0.390, openai/xai=0.563 |
| Down Under Leg Attacks by Craig Jones - S01E01 - Volume 1.json | Single leg x position | 0.530 | anthropic/openai=0.574, anthropic/xai=0.440, openai/xai=0.577 |
| Butterfly by Marcelo Garcia - S01E03 - Volume 3.json | PUSH TO CREATE A REACTION AND CAUSE AN OPENING | 0.542 | anthropic/openai=0.609, anthropic/xai=0.462, openai/xai=0.555 |
| Closed Guard BJJ Fundamentals - Go Further Faster by John Danaher - S01E03 - Side-Scissor.json | Locking Down The Side Scissor | 0.548 | anthropic/openai=0.902, anthropic/xai=0.381, openai/xai=0.362 |
