# Sand Bottles

A sorting puzzle with neon sand. Each level starts with the colours mixed across a rack of glass bottles, and the job is to pour them around until every bottle holds a single colour. When a bottle fills up with six layers of the same colour it gets corked, pops, and empties out so you can use it again. Empty every bottle and the level is done.

![Sand Bottles, level 4](screenshot.png)

## Playing

Tap a bottle to pick it up, then tap the bottle you want to pour into. Sand can only land on the same colour or in an empty bottle. Whatever run of one colour is on top pours over together, as much as fits.

The first level has 16 bottles. Each level after that adds two, up to 36. On the bigger levels the bottles get pretty small, so every colour also carries a shape (heart, star, bolt and so on). Pink and violet are a lot easier to tell apart that way.

If you get stuck, Hint picks out a move that still leads to a solution. If it says there isn't one, you've boxed yourself in and need to undo a few moves.

A few other things worth knowing:

- Every level is run through a solver before you see it, so none of them are impossible.
- Levels are seeded by their number. Level 7 is the same layout every time you play it.
- The game saves to your browser after every move, so a reload or a closed tab doesn't cost you anything.

## Putting it on your phone

Once the game is live on GitHub Pages, open the link on your phone:

- **iPhone:** in Safari, tap Share, then Add to Home Screen.
- **Android:** in Chrome, open the menu and tap Install app (or Add to Home screen).

It then opens full screen from its own icon and works without a connection after the first visit. On iPhone the home screen version keeps its own save, separate from Safari, so a level you're halfway through in the browser won't carry over.

## Running it

There's no build step. `index.html` is the whole game. The other files are what makes it installable:

| File | What it's for |
| --- | --- |
| `manifest.webmanifest` | App name, colours and icons for the home screen |
| `sw.js` | Caches the game so it runs offline |
| `icon-*.png`, `apple-touch-icon.png` | Home screen icons |

Opening `index.html` straight from disk works for playing, but offline mode needs it served over http. Locally:

```
python3 -m http.server
```

To host on GitHub Pages, go to **Settings → Pages**, set the source to the `main` branch and the root folder, and it will show up at `https://<username>.github.io/<repo-name>/` after a minute or so.

If you change `index.html` later, also bump `VERSION` at the top of `sw.js`. Otherwise installed copies keep serving the old cached version.

## License

MIT. See [LICENSE](LICENSE).
