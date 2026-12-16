# Flowers

Intricate, glowing flowers grown entirely in code with raw WebGL. Each flower is built from hundreds of thousands of light particles and edge lines, and it grows from its stem and blooms when you open it.

**Flowers:** rose, lily, spider lily, sakura, tulip, lotus, sunflower and daffodil. Single-stem flowers grow as a bunch of three varieties with different colours, sizes and bloom stages. Lilies are blue. The **Garden** view is a large living garden that adds daisies, poppies, foxgloves, lavender, hydrangeas, ferns, shrubs, pines and cherry trees, with wind, fireflies and drifting petals.

## Use

Open `index.html` in a browser. It is one self-contained file with no build step and no libraries.

- Pick a flower from the side menu, or use the left and right arrow keys
- Drag to turn the view and scroll to zoom
- Type a message to show it above the flower
- `Space` pauses, `R` replays and `H` hides the controls

## How it works

Every petal and leaf is a ribbon swept along a spine that bends, twists and cups. Points are scattered over that surface and lit from one direction, so they catch highlights. The edges and veins are drawn as glowing lines, and each point has a birth time, so the flower draws itself in from the stem up.
