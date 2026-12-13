# Seoul Street: Drop Build Menu

**Live:** https://ishant57.github.io/learning-projects/seoul-street/

A full-screen, three-section menu page for a fictional Korean street-food kitchen. Each dish builds itself the first time you reach it: the ingredients drop into the bowl, steamer or skillet, a burst of fire or steam finishes it, and the copy fades in.

- One section at a time: mouse wheel, swipe, arrow and Page keys, the tabs or the chevron step with an eased 0.8 s slide. The nav and tabs stay fixed; only the gold underline moves.
- The food scenes are pre-rendered videos with matching start and end stills; code animates only the UI.
- Responsive layout for phones and tablets, and a reduced-motion mode that shows each finished dish at once.

This is a design prototype: "Add to order", the bag and the nav links are not wired to anything.

## Files

`index.html` is the whole page: HTML, CSS and JavaScript in one file, with the Gelasio, Montserrat and Inter fonts embedded. The videos and stills load from a CDN, so it needs an internet connection.

`window.__menu` exposes `goTo(i)`, `step(dir)`, `build(i)` and `idx` for testing in the console.
