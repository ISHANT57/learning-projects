# Seoul Street: Drop Build Menu

**Live:** https://ishant57.github.io/learning-projects/seoul-street/

A full-screen, three-section menu page for a fictional Korean street-food kitchen. Each dish builds itself the first time you reach it: the ingredients drop into the bowl, steamer or skillet, a burst of fire or steam finishes it, and the copy fades in.

- One section at a time: mouse wheel, swipe, arrow and Page keys, the tabs or the chevron step with an eased 0.8 s slide. The nav and tabs stay fixed; only the gold underline moves.
- The food scenes are pre-rendered videos with matching start and end stills; code animates only the UI.
- Responsive layout for phones and tablets, and a reduced-motion mode that shows each finished dish at once.

This is a design prototype: "Add to order", the bag and the nav links are not wired to anything.

## Files

`index.html` is the whole page: HTML, CSS and JavaScript in one file, with the Gelasio, Montserrat and Inter fonts embedded.

`media/` holds the three build clips, re-encoded from the 1920x1080 originals (about 5 MB each) with H.264 at CRF 27 and `+faststart`:

| Clip | 1080p (desktop) | 720p (phones, short screens) |
|---|---|---|
| bibimbap | 1.5 MB | 0.8 MB |
| dumplings | 1.3 MB | 0.7 MB |
| chicken | 1.8 MB | 0.9 MB |

The page picks 720p when the screen is at most 820 px wide, at most 500 px tall, or portrait narrower than 3:4, and loads the clips one at a time in section order. The start and end stills still load from the image CDN, so the page needs an internet connection.

## Layouts

- Widescreen desktops: full-bleed scene, copy on the left.
- 4:3, 5:4 and other boxy screens: the scene sits in a 16:9 band along the bottom with a faded top edge, so the dish stays whole and clear of the copy.
- Phones and portrait tablets: copy on top, dish in the lower part of the screen.
- Phones in landscape: compact layout sized from the screen height.

`window.__menu` exposes `goTo(i)`, `step(dir)`, `build(i)` and `idx` for testing in the console.
