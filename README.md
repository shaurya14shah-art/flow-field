# Flow Field

A particle painter. Thousands of particles ride a 3D simplex-noise vector field, leaving
trails behind them. Tweak the sliders and it turns into something different.

No build step, no dependencies. Open `index.html` in a browser.

```bash
open /Users/shauryashah/AG/flow-field/index.html
```

## How it works

Every frame, each particle samples the noise field at its own position:

```
angle = simplex3(x * frequency, y * frequency, z) * turbulence * π
```

...then steps one unit in that direction and strokes a line from where it was to where it
is now. That's the whole idea — the structure you see is emergent, nothing is drawn
directly. The `z` axis of the noise drifts slowly over time, which makes the whole field
morph rather than sit still.

The noise is a seeded 3D simplex implementation (Gustavson's algorithm) with the
permutation table shuffled by a mulberry32 PRNG, so **New seed** gives a genuinely
different field rather than a scrolled version of the same one.

Two canvases are stacked: the artwork, and a transparent overlay for the pin markers.
That way the markers never end up baked into an exported PNG.

## Controls

| Control | What it does |
| --- | --- |
| **Particles** | 200–20,000. Above ~12k you'll notice the frame rate. |
| **Detail** | Noise frequency. Low = broad sweeping currents, high = fine turbulent grain. |
| **Turbulence** | Multiplies the angle. Past ~4× the field stops being smooth and starts to shred. |
| **Speed** | Distance stepped per frame. |
| **Evolve** | How fast the field morphs. At `frozen` the field is static and the image just accumulates. |
| **Trail fade** | Background repaint per frame. `off` = pure accumulation, the image builds forever. |
| **Stroke width / Opacity** | Thin + low opacity builds up soft, smoky layers. Thick + high is graphic and hard-edged. |
| **Palette** | Ember, Neon, Glacier, Moss, Blueprint (light bg), Bone (mono). |

Click the canvas to drop an **attractor**, shift-click for a **repeller**. Both bend the
field around themselves with an inverse-square falloff, so they carve visible vortices.

Keys: `space` pause · `C` clear · `R` new seed · `S` save PNG.

Exports at device pixel ratio, so on a retina display you get roughly 2× the on-screen
resolution.

## Combinations worth trying

- **Smoke** — particles 8000, detail low (~0.0005), turbulence 1.5, opacity 8%, fade off.
- **Circuitry** — detail high (~0.005), turbulence 6, speed 0.5, stroke 1.5px.
- **Silk** — particles 2000, turbulence 1.0, opacity 15%, fade off, evolve frozen. Let it run a minute.
- **Storm** — evolve 80%, fade 8%, speed 4, then drop three or four repellers.

## Notes

Very low **Trail fade** values (under ~1%) stall out instead of clearing — an 8-bit canvas
rounds a `rgba(bg, 0.005)` fill down to no change, so ink accumulates until it saturates
to mud. Use `off` for deliberate accumulation, or 2%+ for a live animation; the range in
between is the awkward one.

Resizing the window preserves the current artwork by rescaling it onto the new canvas.
