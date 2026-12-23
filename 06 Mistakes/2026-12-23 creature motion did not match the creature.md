---
tags: [mistake, models, pets, animation]
game: all
---
# Creatures only hopped instead of moving like what they are
- What happened: Rocket zones 6 and 7. The spider did not move its legs and the snake did not slither. A shared server hop covered every pet's own motion, the motions were tiny, and 5 new models had no `Pet` tag so they never animated. The test added the tag itself and reported "passed".
- What Raven wanted: each creature's animation shows what it truly is.
- Rule now, read before making or changing ANY model or creature:
  1. Before modelling, write how it moves in real life and get it into the looks grill. Spider: eight legs step, four at a time. Snake: side wave from head to tail. Slug: stretch forward, pull the back up. Winged: see [[Expectations]]. Floater: hovers, parts trail. Walker: legs swing.
  2. Rig bones so that motion is possible (legs, chain segments).
  3. No shared hop or bob on top. Only creatures that really hop get a hop.
  4. Motion must be big enough to see at game camera distance.
  5. Test the model the way the game spawns it. Never add the missing tag or attribute inside the test.
  6. Look at it moving in Studio Play before saying done. Bone numbers alone are not proof.
- Came back?
