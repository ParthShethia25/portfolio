# Portfolio Depot

An interactive portfolio for **Parth Sushil Shethia** — Application Security Engineer.

A pile of 3D shipping containers on a blue sky. A toy crane tracks along the rail
overhead, lowers, clamps a container, hauls it to the centre of the stage and swings
its doors open to reveal that section. Pick another and it puts the first one back
in its own slot in the heap before fetching the next.

**Live:** https://parthshethia25.github.io/portfolio

## The containers

| | Section | Colour |
|---|---|---|
| 01 | Start Here | Red |
| 02 | Experience | Blue |
| 03 | Projects | Orange |
| 04 | Achievements | Yellow |
| 05 | Certificates | Teal |
| 06 | Education | Green |
| 07 | Resume | Purple |

## How it's built

A single `index.html` — no build step, no dependencies, no backend. Plain HTML, CSS
and vanilla JavaScript.

- **The containers** are real CSS 3D cuboids: six faces positioned with `translateZ`
  and `rotate`, corrugated with repeating gradients, with hinged doors on the front.
- **The crane and the box share one clock.** A single `requestAnimationFrame` tween
  drives the carry, and the claw's pose is *derived* from the container's pose every
  frame, so the two can never drift apart.
- **The carry is one continuous motion.** Each channel — x, y, size, rotation — owns
  its own slice of the timeline, so the box rises, then starts travelling while still
  rising, then settles, without ever stopping dead between steps.
- **Growth animates registered `@property` lengths** (`--w`, `--h`, `--d`) rather than
  `scale()`, so the label type stays sharp at every size.
- Layout is measured, not hard-coded: pile slots, the lifted size and the claw's reach
  are all recalculated on resize, and clamped against each container's *projected*
  footprint so a yawed box never clips the stage edge.

## Editing the content

Everything the page says lives in the `sections` array near the top of the `<script>`.
Each entry carries its colours, door label, tag, heading and body HTML. Add or remove
an entry and the nav, the pile and the pick sequence follow automatically — just keep
`pileDesktop` and `pilePhone` the same length.

## The logo

The header falls back to a `parth.` wordmark. Drop a `logo.png` beside `index.html`
and it will be used instead, rendered white.
