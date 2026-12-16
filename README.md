# Garden Of Words

**by brooke** · **[flowers.greeman.in](https://flowers.greeman.in)**

[![Garden Of Words](og.png)](https://flowers.greeman.in)

Glowing flowers grown entirely in code with raw WebGL. Each flower is built from hundreds of thousands of points of light and edge lines. It grows up from its stem and blooms in front of you.

**[Open the garden →](https://flowers.greeman.in)**

## Flowers

| | | |
|:-:|:-:|:-:|
| ![Rose](screenshots/rose.jpg) | ![Blue lily](screenshots/lily.jpg) | ![Spider lily](screenshots/spider.jpg) |
| Rose | Blue lily | Spider lily |
| ![Sakura](screenshots/sakura.jpg) | ![Sunflower](screenshots/sunflower.jpg) | ![Daffodil](screenshots/daffodil.jpg) |
| Sakura | Sunflower | Daffodil |
| ![Tulip](screenshots/tulip.jpg) | ![Lotus](screenshots/lotus.jpg) | ![The interface](screenshots/ui.jpg) |
| Tulip | Lotus | Side menu and a message |

Single-stem flowers grow as a bunch of three. Each stem is its own variety, with a different colour, size and bloom stage.

## The garden

![The garden](screenshots/garden.jpg)

A large living garden. It adds daisies, poppies, foxgloves, lavender, hydrangeas, ferns, shrubs, pines and cherry trees, with wind, fireflies and drifting petals.

## On phones

![On a phone](screenshots/phone.jpg)

Phones get the same flowers at full quality. Only the heaviest scenes, the garden and sakura, use a lighter build so they stay smooth. The flower bar becomes a row of icons, and you can pinch to zoom.

## Controls

- Pick a flower from the side menu, or use the left and right arrow keys
- Drag to turn the view. Scroll, or pinch on a phone, to zoom
- Type a message to show it above the flower
- `Space` pauses, `R` replays and `H` hides the controls
- The side menu collapses to icons with the arrow at its top

## How it works

Every petal and leaf is a ribbon swept along a spine that bends, twists and cups. Points are scattered over that surface and lit from one direction, so they catch highlights. The edges and veins are drawn as glowing lines. Each point has a birth time, so the flower draws itself in from the stem up.

It is one self-contained `index.html` with no libraries and no build step. To run it locally, open that file in a browser.
