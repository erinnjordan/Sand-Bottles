# Sand Bottles

A sorting puzzle with neon sand. Each level starts with the colours mixed across a rack of glass bottles, and the job is to pour them around until every bottle holds a single colour. When a bottle fills up with six layers of the same colour it gets corked, pops, and empties out so you can use it again. Empty every bottle and the level is done.

![Sand Sort, level 4](screenshot.png)

## Playing

Tap a bottle to pick it up, then tap the bottle you want to pour into. Sand can only land on the same colour or in an empty bottle. Whatever run of one colour is on top pours over together, as much as fits.

The first level has 16 bottles. Each level after that adds two, up to 36. On the bigger levels the bottles get pretty small, so every colour also carries a shape (heart, star, bolt and so on). Pink and violet are a lot easier to tell apart that way.

If you get stuck, Hint picks out a move that still leads to a solution. If it says there isn't one, you've boxed yourself in and need to undo a few moves.

A few other things worth knowing:

- Every level is run through a solver before you see it, so none of them are impossible.
- Levels are seeded by their number. Level 7 is the same layout every time you play it.
- The game saves to your browser after every move, so a reload or a closed tab doesn't cost you anything.

## Running it

It's a single `index.html` with no build step. The only outside requests are for two Google Fonts (Luckiest Guy and Fredoka), and it falls back to system fonts without them.

Open the file in a browser, or serve the folder:

```
python3 -m http.server
```

To put it on GitHub Pages, go to **Settings → Pages**, set the source to the `main` branch and the root folder, and it will show up at `https://<username>.github.io/<repo-name>/` after a minute or so.

## License

MIT. See [LICENSE](LICENSE).
