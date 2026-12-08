# Nightbloom

One flower per night, grown from PAP flow and pressure data.

Nightbloom reads the ResMed recordings on your SD card and draws each night as a round SVG glyph. The same night always makes the same flower, and similar nights make similar ones, so you can compare hundreds of nights by eye.

It runs entirely in the browser. Nothing is uploaded.

Hosted copy: https://wobble-analysis-tool.xyz/nightbloom/

## Using it

1. Open `index.html` (or the hosted copy).
2. Choose your `DATALOG` folder, or any set of `_BRP.edf` files.
3. Wait. The first run reads everything; after that only new files are read.

Then flip through nights with the slider, the arrow keys or **Play**, pin one night to compare it with another, or scroll the wall of thumbnails by month. Hover the big flower for the clock time and numbers behind each piece.

Results are kept in that browser's local storage. The three flowers shown before you load anything are synthetic and labelled as simulated.

## How to read a flower

- **Bloom (middle).** One ring per five minutes of sleep-like breathing. A ring opens only as far as ventilation swung *in rhythm*, so a night without periodic breathing collapses to a seed.
- **Cool colours.** The period of that swing, measured fresh for each five minutes and never assumed: green near 20 s through violet near 100 s. Grey means there was no rhythm to measure.
- **Lime ring.** Flow limitation, as how flat-topped the inhales were.
- **Warm ring.** Heart rate read from the cardiogenic ripple in the flow. Colour is the rate, thickness is how much it wandered within those few minutes, and it fades where the ripple was faint.
- **Pale ring.** The machine: thickness is how much the pressure swing per breath moved around. Hairline on fixed pressure, fat when an ASV is working.
- **Corona (outside).** The whole swing, rhythmic or not, placed on the clock. Spike length is depth, colour is period. Hollow beads are paced breathing; dots on the rim are sighs.
- **The dial.** A real twelve-hour clock with twelve at the top, so a late bedtime rotates the flower.

Every scale is fixed, so any two flowers can be compared directly.

## How it works

1. Breaths are segmented from the 25 Hz flow signal and turned into a ventilation trace at one sample a second.
2. Every five minutes, a spectrum of the last 512 seconds finds the strongest swing between 20 and 100 seconds. Its period sets the colour, its size sets the corona spike, and the share of the trace's energy in that one peak ("crispness") sets how bright it is drawn. A bloom ring's size is swing depth scaled by crispness.
3. Heart rate uses the same tracker as [Undertow](https://github.com/existentialblu/undertow).
4. The machine ring is the spread (10th to 90th percentile) of per-breath pressure swing.
5. Flow limitation is inspiratory fullness: the volume of each inhale divided by its peak flow times its length. Each breath is scaled by its own peak, and only breaths within 75% to 135% of the local typical size are counted, so a swing in breath size does not pose as limitation.

Sessions less than an hour apart are joined into one night. Anything under three hours is ignored.

## Limits

- This is a way of looking at nights, not a set of calibrated measurements, and not a medical device.
- Before release the analysis was checked against a simulated breather only. Period, heart rate and pressure movement came back right. Swing depth read about a third low (a built-in 40% swing showed as 27%), so treat it as a consistent index.
- On the same simulation, a rounded breath read 58 to 60% fullness and one clipped at 60% of its peak read about 70%. Adding a 40 to 60% swing in breath size moved those by 2 or 3 points, so the separation from periodic breathing is good but not perfect.
- Fullness only sees flat tops. Scooped or double-peaked limitation slips past it.
- Pressure support reshapes inhales by itself, so compare APAP nights with APAP nights and bilevel or ASV nights with each other.
- The heart ring is a minutes-scale trend, not heart-rate variability.
- The dial has twelve hours, so a session longer than that draws over itself.
- The cutoffs behind the "swinging in rhythm" tile (crispness of 35% and depth of 12%) are first guesses.
- Only tested on ResMed AirSense 10 / AirCurve 10 data.

## Licence

MIT. See `LICENSE`.
