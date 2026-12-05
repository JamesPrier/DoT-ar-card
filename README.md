# Dawn of Tides: AR cards

Lay a card on the table, point a phone at it and its fighter appears standing on it. Put down a second card and the two fight along the line between the cards.

Live page: https://jamesprier.github.io/DoT-ar-card/

| Card | Fighter |
| --- | --- |
| King (Viking with ravens) | Father Pike |
| Joker | Mason Wylie |
| Queen of Spades | Hinewai |

- The first card found is the player's fighter, the second is played by the computer. The cards must be at least 3 fighter heights apart to make the arena.
- Landscape thumb controls: left thumb moves and jumps, right thumb punches and kicks.
- `index.html`: the whole app (MindAR image tracking + three.js, vendored in `vendor/`)
- `*_card.jpg`: the flattened card photos
- `targets/`: for each card, the flat image plus 6 pre-foreshortened low-angle views, and `<id>_views.json` with each view's card-to-view homography
- `card.mind`: all 21 views compiled into one MindAR target file, in the order pike, mason, hinewai; the page converts whichever view it sees back into the card's true pose
- `models/`: fighters from the Dawn of Tides repo (Pike's texture uses flipY = true, the others false)

Fight lane: the cards lie still on one table, so each card's centre is learned (slowly, while both are seen) in the other card's frame and kept flat on its plane. The arena and the drawn lane are rebuilt every frame from whichever card is visible, so the fighters stay on the line between the cards. The camera is asked for 1280x720 so small, distant cards keep enough detail to track (patched in `vendor/mindar-image-three.prod.js`).

Stability: each card's pose is filtered in world space using the phone's motion sensors (cards are assumed flat on a table, so only position and heading are tracked), and a fighter stays in place when its card drops out of view.
