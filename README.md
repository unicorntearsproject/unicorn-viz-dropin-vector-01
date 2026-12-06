# effects-vector — Unicorn Viz effect pack

**Version 0.10.2**


Geometric / 3D / line-art visuals: 3D Cube, Vector, Disco Ball, Laser Tunnel.

## Changelog

- **0.10.2** — 3D Cube and Vector multiply their matrices in the right order: a solid cube (it was slabs and slivers, half its corners behind the camera) and three nested polyhedra (they were long lines across the frame).  Vector's racer beads and Laser Tunnel's rings move at an audio-driven rate instead of scrambling under music; Vector's sparkle hash is bounded so the glints fire again; Disco Ball's spin and camera no longer jump at their wraps (audits 2026-11-26 P2-10/P2-14/P3-15/P3-25, 2026-09-30 E2/E3/E4).
- **0.10.1** — Speed changes no longer jump the picture: Laser Tunnel declares
  its `iTime * (0.9 + 0.6 * iSpeed)` phase; 3D Cube and Vector (CPU-integrated)
  declare 1 / 0 so core's `apply_speed` leaves their clock alone (audit
  2026-11-26 P2-1).
- **0.10.0** — Disco Ball 2.0. The old build put a translucent, softly-blended
  sphere in an almost empty room; the tiles barely registered and none of the
  signature mirror-ball light reached any surface.

  - **The room is the effect now.** The direction from the ball to every
    surface point is transformed into ball-local space, quantised onto a facet
    grid and hashed per facet, so real squares of coloured light sweep the
    floor, walls and ceiling in exact lockstep with the ball's spin. The
    projection deliberately uses a **finer grid than the ball's visible
    facets** — a real ball carries far more tiles than can be resolved on it at
    this size, and matching them 1:1 throws room-filling slabs instead of crisp
    dots.
  - **Hard grout between facets.** The facets were blended into a soft gradient
    before, which is exactly what made it read as a soap bubble instead of a
    mirror ball.
  - **The ball occludes the light shafts.** The rotating shafts are anchored on
    the ball's screen position, so drawing them over it peaked the beams right
    on its facets and washed them out.
  - Added a lit dance floor with a beat-driven cascade rippling outward from
    the centre, neon drips running down the walls, and a proper enclosed room
    (floor/ceiling/three walls) for the dots to land on.
  - **Four scenes**, cycled without immediate repeats: classic club, laser
    cathedral, neon grid, liquid chrome — each with its own palette, room
    treatment and beam character.
  - **Added per-activation randomisation.** The 1.x build called `self.rng`
    exactly zero times, so every run opened on an identical frame, against the
    pack-wide requirement. Scene, hue, facet counts, spin phase, ball tilt axis
    and camera phase are now all randomised, and ball spin is CPU-integrated so
    audio modulates the rate instead of multiplying an ever-growing `iTime`.
  - Added a `reactivity` dial alongside the existing speed/zoom/tiles/rotation/
    laser ones.

- **0.9.1** — Vector: wire-edge sparkle glints restored — the hash time term is mod()-wrapped (audit 2026-08-03 §8 Class B; the layer was precision-dead for roughly two-thirds of instances from frame 0).
- **0.9.0** — initial versioned release.
