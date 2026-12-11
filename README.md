# Spot & Kerf site assets

Static files for spotandkerf.com (One Lantern Media), loaded through jsDelivr pinned to a commit.

- `fonts.css` + `fonts/`: Instrument Sans and Spline Sans Mono (the current look), plus Martian Mono and Red Hat Text (earlier look). All SIL Open Font License 1.1, license files included.
- `art/`: the Fig. 1 hero plot, the five material swatches and the logo.
- `tools/finder.js` + `tools/finder.css`: the laser engraver finder at spotandkerf.com/page/laser-engraver-finder. Plain JS, no outside requests; the machine data is baked in from the site's own listing fields (built by the site's local `scripts/build_finder.py`).
