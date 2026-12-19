# View Cube

A view cube with its view name on every face (FRONT, BACK, LEFT, RIGHT, TOP, BOTTOM), made to be used as a view navigator: click a face and SolidCraft looks straight at it.

It has 26 faces, and every one is a click target:

- 6 large faces with their labels: a click gives the straight view (Front, Back, Left, Right, Top, Bottom).
- 12 edge strips, each bevelled at 45 degrees between two faces: a click looks straight at the strip, which shows both faces at once.
- 8 corner triangles, each facing along (±1, ±1, ±1): a click gives the isometric view for that corner.

The edge and corner bevels are 7.5 mm on a 50 mm cube, wide enough to hit at the navigator's default size, and the labels stay on the flat part of each large face. Change `Chamfers_45deg` (edge size) or `Iso_corners` (corner size) in the design's parameters to resize them.

![Front, with the four edge strips and four corners around it](docs/front.png)

![View Cube](docs/iso.png)

## Use it as your view navigator

Open the design, then right-click the view navigator (or Preferences > Navigation > View navigator) > Custom, pick the body, and choose Modeled texture for its colours.

The body to pick is `Viewcube`. It is one body of about 4,200 triangles, under the navigator's limit of 10,000, with the black letters joined into it, so it works as a Custom view navigator in SolidCraft 0.59 and later.

## Back edges and corners

The navigator picks only the face you can see, so the edges and corners on the far side of the cube cannot be clicked until you turn the view. Making them reachable needs a change in SolidCraft (a hover halo or ghosted back edges): https://github.com/tangency-labs/solidcraft/issues/35161

## Files

- `Viewcube-navigator.sc`: the design.

## Licence

MIT or Apache-2.0, at your option. See `LICENSE` and `LICENSE-APACHE`.
