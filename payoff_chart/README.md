# Elo ladder figure for "The payoff" (Part 4)

Figure 1 of the win-based ladder page (Elo against training progress), packaged as a blog figure in the same
mechanism as Part 3's `/assets/part3/figures.js`.

## Files
- `elo-ladder.js` (25 KB): the chart, with its data inlined. Vanilla JS, no external requests. It renders only
  `<div class="viz" data-viz="elo-ladder">`, leaves every other `.viz` (such as `turn-viewer`) alone, sets no
  globals, and does nothing on a second load. It redraws on resize and switches to a phone layout below 600 px.
- `snippet.html`: the figure block and script tag to paste into the post.
- `preview.html`: the paragraph, the stat row and the figure, with the blog's `main.css` inlined. It loads
  `elo-ladder.js` from the same folder, so it works over `file://` and over http.
- `shots/`: screenshots at 1280 and 390 px (square-root axis, linear axis, hover on v049200, "Show data" open,
  and the whole preview page).
- No `extra.css`. Everything the chart needs is in the existing `.viz-*` rules in `main.css`. A few presentation
  details that `main.css` has no class for (the label halo, the square floor swatch, the era-band swatch, the
  legend-and-toggle row) are set as SVG attributes or inline styles inside the script.

## Putting it in the blog
1. Copy `elo-ladder.js` to `assets/part4/elo-ladder.js` in the Jekyll repo.
2. In `the_payoff.md`, replace the `<!-- CHART: Elo against rollouts ... -->` comment (just below the stat row)
   with the contents of `snippet.html`. The script tag can go there or next to the existing
   `<script src="/assets/part4/turn-viewer.js" defer></script>`. The two scripts are independent.

## Where the numbers come from
- Elo, 95% intervals and the differences from v046575 come from `botladder/fit.json`: a Bradley–Terry fit on
  wins only, on the Elo scale, with v000000 fixed at 0, one virtual drawn game per pairing as the prior, and
  300 bootstrap refits. The fit uses 10,688 games: 10,048 in the simulator and 640 on the C# server against the
  bots. The other 64 of the 10,752 were cross-engine check games and are not in the fit.
- Records come from `summary.json` (simulator) plus `bot_summary.json` (server games against the bots).
  Median game lengths come from `ladder_redesign/extras.json`. Agent-steps are rollouts × 2.6 M, as on the
  ladder page.
- Checked: v046575 at 2,966, v049200 at 2,674, v001350 at 989 and the bots at 725 (band 684 to 763) are
  plotted exactly at their `fit.json` values, at both widths.
- To rebuild after the data changes, run `build.py` in the scratchpad `payoff_chart/` folder. It inlines the
  JSON into `elo-ladder.src.js` and rewrites this folder.

## Differences from the ladder page
- The ladder page's chart was about 980 px wide. The blog column is 704 px, so a few checkpoint labels sit
  further from their points. All 14 names are still shown at 704 px. At 390 px the labels are short rollout
  numbers, as on the ladder page, and v049225's label moves up so that it clears v049200's.
- On phones the left margin is 8 px wider so that "3,000" is not clipped in wider fallback fonts.
- Light theme only, in the blog's colours (blue #2a78d6, orange #eb6834, grey #a8a69e) and type.
