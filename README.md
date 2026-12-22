# Designo Dex

A pocket guide to web design styles. Each style lives in its own little browser window. The current one sits up front under a big title, and the rest peek out of the corners, blurred, waiting their turn. Shuffle through them and everything springs into place.

## Styles

| No. | Style            | Look                                                 |
| --- | ---------------- | ---------------------------------------------------- |
| 001 | Neumorphism      | Soft, extruded shapes lit by a single light          |
| 002 | Neo-brutalism    | Thick outlines, hard shadows, zero apologies         |
| 003 | Glassmorphism    | Frosted panels floating over vivid colour            |
| 004 | Claymorphism     | Puffy, squishable shapes you want to poke            |
| 005 | Skeuomorphism    | Leather, metal and gloss borrowed from real objects  |
| 006 | Swiss minimalism | A strict grid, one typeface and a single red         |
| 007 | Y2K              | Chrome, sparkles and the future as seen from 1999    |
| 008 | Cyberpunk        | Glowing edges and terminal type after dark           |
| 009 | Memphis          | Squiggles, confetti and clashing pastels from the 80s |
| 010 | Bento grid       | Tidy tiles of every size, packed like a lunch box     |
| 011 | Web 1.0          | Starry tiles, scrolling text and a hit counter        |
| 012 | Pixel art        | Chunky pixels and stepped corners from the cartridge era |
| 013 | Aurora           | Glowing gradients drifting behind crisp, calm type    |

## Controls

- **Arrow buttons** or the **← →** keys step through the styles.
- **Shuffle** gathers every card into a pile and deals them out in a new order.
- **Click a peeking card** to bring it to the front.
- **Swipe** left or right on touch screens.

## How it works

- The whole page is one `index.html` styled with the [Tailwind CSS v4](https://tailwindcss.com) browser build. A little vanilla JavaScript drives the deck.
- Each card only gets a `data-slot` attribute (`front`, `next`, `prev`, `hidden`…). The deck positions all slots with `*:data-[slot=…]:` variants, so the script never touches styles directly.
- The bounce comes from a damped-spring curve written as a CSS `linear()` easing. Card moves use it, and so do `element.animate()` calls for the content and the title letters.
- Every card carries its own page tint, so the background shifts to suit the style up front.
- Motion is toned down when `prefers-reduced-motion` is set.

## Run it

```bash
cd src
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Credits

- Images: [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (MIT)
- Pixel icons: [Pixelarticons](https://pixelarticons.com) (MIT), served by [Iconify](https://iconify.design)
- Icons: [Font Awesome Free](https://fontawesome.com)
