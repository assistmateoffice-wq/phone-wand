# Phone Wand

A phone prototype of the wand project: awakening and bonding, room reading through vibration, gesture spells, and two-phone duels that use near-ultrasonic sound as the spell carrier.

Built for Chrome on Android. Everything is in `index.html`: no build step and no dependencies apart from one Google Font, which falls back to Georgia.

## Deploy to GitHub Pages

1. Create a public repository (for example `wand`).
2. Put `index.html` (and this README) at the repository root, on the `main` branch.
3. Go to Settings, then Pages, then Build and deployment. Set Source to "Deploy from a branch", Branch to `main`, and folder to `/ (root)`. Save.
4. After a minute or two the site is live at `https://<username>.github.io/<repo>/`.

The page must be served over HTTPS. Chrome only allows microphone access on secure origins, and Read and Duel modes need the microphone. Awaken and Cast use only the motion sensor and vibration.

## First run on the phone

- Open the Pages URL in Chrome and tap **Begin**, then **Allow** the microphone.
- Turn media volume up for duels.
- Hold the phone like a wand: screen up, top pointing forward.
- Awaken the wand first. Cast and Duel only work once it is bonded.

## Sigils (v4)

Spells you discover can be sealed with your own sigil from the Book. The sigil is a shape you trace in the air with the phone's tip while holding the grip pad, made once by tracing it three times. A sealed spell casts 20% stronger and still answers when you are a little unsettled. Sealing needs you steady before you trace. Nothing else changed from v3.

## The bond (v5)

Awakening begins the bond; after that the wand keeps learning you from several signs at once (the strength and rhythm of your hand's tremor, how you hold the phone, your thumb's touch on the pad, and how you cast). The better it knows you, the more easily your spells come. It passes to another wizard only after about 45 hours of their active use (around a month and a half), faster if they won it by disarming you and kept it. Resting on a table or in a pocket never counts, and the wand never falls asleep on its own. Nothing else changed from v4.
