# Dawn of Tides: AR card

Point a phone at the King card (Viking with ravens) and Father Pike appears standing on it.

Live page: https://jamesprier.github.io/dot-ar-card/

- `index.html`: the AR page (MindAR image tracking + three.js, all vendored in `vendor/`)
- `card.jpg`: the flattened card photo used as the tracking image
- `card.mind`: the compiled tracking target made from `card.jpg`
- `models/pike.glb` + `models/pike_basecolor.jpg`: Father Pike from the Dawn of Tides scene builder (texture uses flipY = true)

To track a different card, replace `card.jpg`, recompile `card.mind` with the MindAR image compiler, and push.
