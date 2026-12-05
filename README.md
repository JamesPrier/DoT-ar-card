# Dawn of Tides: AR card

Point a phone at the King card (Viking with ravens) and Father Pike appears standing on it.

Live page: https://jamesprier.github.io/DoT-ar-card/

- `index.html`: the AR page (MindAR image tracking + three.js, all vendored in `vendor/`)
- `card.jpg`: the flattened card photo used as the tracking image
- `targets/`: the flat card plus 8 pre-foreshortened low-angle views of it (`views.json` holds each view's card-to-view homography)
- `card.mind`: all 9 views compiled into one MindAR target file; the page converts whichever view it sees back into the card's true pose
- `models/pike.glb` + `models/pike_basecolor.jpg`: Father Pike from the Dawn of Tides scene builder (texture uses flipY = true)

Stability: the card's pose is filtered in world space using the phone's motion sensors (the card is assumed flat on a table, so only its position and heading are tracked), and Pike stays in place when the card drops out of view.

To track a different card, replace `card.jpg`, recompile `card.mind` with the MindAR image compiler, and push.
