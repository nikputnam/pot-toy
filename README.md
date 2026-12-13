# pot toy

An interactive tool for designing pottery forms for clay 3D printing, in the
browser. Drag control points on a profile curve, revolve it into a pot, add
facets, twist, squash or a sine-wave surface texture, and export a spiral
G-code toolpath.

Live version: https://nikputnam.github.io/pot-toy/ (published automatically from
the `main` branch by GitHub Pages). Also at http://www.randomvariables.studio.

## Run it

There is no build step. Clone the repo and serve the directory with any
static file server. With Python 3:

```
git clone https://github.com/nikputnam/pot-toy.git
cd pot-toy
python3 -m http.server
```

Then open http://localhost:8000 in a browser. A server is needed because the
page uses ES modules; opening `index.html` directly from the filesystem will
not work. Any recent Chrome, Firefox or Safari is fine.

## Using it

- **Control points** are the red spheres. Drag them to change the profile.
  `addPoint` and `removePoint` in the panel add or remove one at the top.
- **teardrop / tip length / tip angle** give the section a single tip in place
  of facets. Tip length is how far the tip stands out, as a fraction of the
  radius. Tip angle is the angle at the tip: 180 is no corner at all, smaller
  angles go through a pointed egg, the classic teardrop with straight sides,
  and concave sides, down to a cusp at 0. Twist carries the tip around the pot.
- **Copy share link**, in the panel and as a button beside it at the top of
  the screen, puts the current design in a link and copies it. Opening
  the link opens pot toy with that design, so a design can go back and forth
  by email or message. The design is in the part of the address after `#`,
  which is not sent to the server. **Copy share link (simplified view)** makes
  a link that also hides the printing controls, for a collaborator who is only
  shaping the pot; "Show all controls" brings them back. A loaded surface
  image and the printer settings do not travel in the link.
- **Segmented profile (experimental)** replaces the control points with a 2D
  editor at the bottom left. The profile is a chain of segments, each a
  circular arc (straight when its green handle is on the chord) or a cubic
  bezier (blue handles). Click a segment or point to select it, then split
  the segment, switch its type, or delete the point. A joint is smooth (round
  marker: the segments stay tangent) or a corner (square marker); the last
  button switches the selected point, and reads "corner" or "smooth" for what
  a press will make it.
  The orange arrows under the first point move the whole profile toward or
  away from the axis.
  Each point has a dotted level line with a handle at the right edge. Dragging
  it re-proportions the heights: everything below is stretched or squeezed
  toward the bottom and everything above toward the top, so each side keeps
  its proportions. The top level scales the whole height.
  On a small screen the window is split, with the pot in one part and the
  editor in the other.
- **Double click or double tap** the 3D view to bring the whole pot back into view.
- **facet / n_facets / twist / facet curvature / squash** change the cross-section.
  Each facet side is a circular arc; facet curvature is 0 for flat sides, 1 for
  round (unfaceted), above 1 for lobes, below 0 for scallops.
  With two facets the section is a lens with two points, and the curvature
  runs from nearly flat to 1.
  The facets fade out toward the bottom so the foot is round; "facets reach
  the foot" turns the fade off.
- **Texture** has two sections.
  - **Sine wave** adds a radial sine wave to the toolpath: amplitude in
    millimeters, whole periods per turn, and a fractional period that shifts
    the phase between successive turns of the spiral. It shows only in the
    toolpath preview and the G-code, not on the shaded surface.
  - **Surface image** wraps an image around the pot (a checkerboard until
    you load one), with repeats per turn, a left/right mirror and an
    up/down shift. With **Image bumps the toolpath** on, dark parts of the
    image push the printed wall out (or in, for a negative amount).

  The LSCM uv map setting below the two sections places both patterns more
  evenly on squashed and faceted pots.
- **Show spiral toolpath** draws the path the printer will follow.
- **Export** writes OBJ, JSON (a record of the control points and settings;
  the same record is written as a comment at the top of the G-code), or
  G-code.
- **(Expert) Printer Settings** sets bed height, layer height, line width,
  and optionally a fixed printed height instead of the default autoscale.

## G-code

The exported G-code is a single continuous spiral: the bottom is printed as
three raster layers that fill the pot's bottom outline, with the rows turned
90 degrees in each layer, then the
wall rises one layer height per turn with no seams. By default the model is
scaled to fit within a 100 mm box. The header and footer at the bottom of
`exportGcode()` in `index.html` are written for a specific clay printer;
check them against your machine before printing. `;LAYER_CHANGE` markers are
emitted so slicers such as PrusaSlicer can preview the file by layer.

## Modifying it, with or without an AI assistant

The whole app is one file, `index.html`, and every option follows the same
small pattern, so it is a friendly place to try changes. `CLAUDE.md` in the
repo root is a guide written for AI coding assistants such as Claude Code
and Claude Desktop, and it is just as useful for people: it explains how the
code is organized, the units, the recipe for adding a new slider or option,
and how to check that a change worked.

If you are asking an assistant to make a change for you, a prompt like this
works well:

> Help me run this project locally, then modify it: add an optional mode,
> off by default, where a slider sets the diameter of the top opening of the
> pot. Read CLAUDE.md first. Show me the running app before and after.
>
> https://github.com/nikputnam/pot-toy

Tips that make this go smoothly:

- Fork the repo on GitHub first, so the assistant can clone your copy and
  you can keep your changes.
- Ask it to run the app and show you it working before it changes anything.
- Be specific about defaults. "Off by default" or "should not change the
  current behavior unless the checkbox is on" is what keeps existing
  projects printing the same.
- Ask it to turn on "Show spiral toolpath" after the change, so you can see
  the printer path agrees with the pot.
- If the page goes blank, ask it to open the browser console and read the
  error. A single typo in `index.html` stops the whole page.
- The app needs a local web server (the assistant will start one). Opening
  `index.html` directly from a folder does not work.

## Layout

```
index.html    the whole app: page, styles, and the script
main.css      shared page styles
CLAUDE.md     guide to the code for AI assistants and humans
textures/     HDR environment map for the preview lighting
vendor/       three.js and lil-gui, copied unmodified; see vendor/README.md
```

## Credits

- Built on [three.js](https://threejs.org) and
  [lil-gui](https://lil-gui.georgealways.com), both MIT licensed.
- `textures/venice_sunset_1k.hdr` is from [Poly Haven](https://polyhaven.com),
  CC0, distributed with the three.js examples.
- Pottery by [@nik.ceramics](https://www.instagram.com/nik.ceramics/).

## License

MIT, see `LICENSE`. Third-party licenses are in `vendor/`.
