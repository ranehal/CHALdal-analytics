# ChaldalTracker: launch film spec

**Goal.** Show how rarely grocery prices move, and that the tracker refuses to call a flat price a deal.

**Idea.** 3,384 rice grains, one for each tracked product. They write the total, line up, and only 23 turn red.

## Output

1920 × 1080, 30 fps, 21 s (630 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 86.65 BPM: one beat is 0.692 s, or 20.8 frames. Cuts and landings are placed against that beat.

## Look

- Turmeric `#f5c12e`, leaf green `#0c5b34`, rice `#fffbea`, chilli `#c8230f`
- Baloo Da 2 for titles (it also sets চালডাল), Hind Siliguri for the address
- Overhead view: no horizon, no shadow

## Motion

- Each grain travels for 0.55 s with its own delay of 0 to 0.9 s, `power3.out`
- Red grains hop 46 px and grow to 3.1 times
- The scale tips by at most 10°, `back.out(2.2)`; the price pan always sinks when the price rose
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 3.9 s | 0 to 116 | Grains fall and form 3,384 |
| 3.9 to 8.9 s | 117 to 266 | They line up in 36 rows. 23 turn red. "3,357 never changed once." |
| 8.9 to 13.8 s | 267 to 413 | Brass scale: basmati 259 to 299, almonds 139 to 159, cinnamon 59 to 75 |
| 13.8 to 17.1 s | 414 to 512 | Real dashboard. "If a price never dropped, we don't call it a deal." |
| 17.1 to 21 s | 513 to 629 | The same grains write চালডাল; end card |

## Not allowed

No stock photos of families, no steam, no bokeh. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.
- Chaldal's own photo server did not answer on 28 December 2026. The three photos show the same goods from another shop. Prices are the ones recorded from 1 August to 29 November 2026.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.
