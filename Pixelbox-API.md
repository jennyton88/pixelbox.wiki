# Detailed API

Pixelbox exposes the following methods directly on the global scope.

## Drawing graphics

`pen(colorId) // set text color to id in color palette`

- `n`: color palette number | number

`paper(colorId) // set paper color to id in color palette`

- `n`: color palette number | number

`cls() // Clear screen with current paper color`

`sprite(n, x, y, flipH, flipV, flipR) // draw sprite on screen`

- `n`: sprite number | number
- `(x,y)` numbers: pixel positions
- `flipH` bool: flip sprite horizontally
- `flipV` bool: flip sprite vertically
- `flipR` bool: rotate sprite 90 degrees clockwise

`draw(image, x, y, flipH, flipV, flipR) // draw Image/Texture/TileMap on screen`

- `image`: Image/Texture/TileMap
- `(x,y)` numbers: pixel positions
- `flipH` bool: flip sprite horizontally
- `flipV` bool: flip sprite vertically
- `flipR` bool: rotate sprite 90 degrees clockwise

`tilesheet(image) // change image used as default tilesheet`

- `image`: Image

`rect(x, y, w, h) // stroke a rectangle with current pen color`

- `(x,y)` numbers: pixel positions
- `w` number: width
- `h` number: height

`rectf(x, y, w, h) // fill a rectangle with paper color`

- `(x,y)` numbers: pixel positions
- `w` number: width
- `h` number: height

`camera(x, y) // scroll add further drawing by provided position` <!-- change this description -->

- `(x,y)` numbers: pixel positions

`print(text, x, y) // print text at a specific coordinate`

- `text` String: the text you want to print
- `(x, y)` numbers: pixel positions, optional; otherwise prints at cursor's current position (top-left)

`println(text) // print text and feed new line`

- when the cursor reaches the bottom of the screen, vertical scroll is applied
(just like it would happen in a terminal)

`locate(i, j) // set cursor position at column i, line j`
