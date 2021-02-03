# Elements

## Simple Elements

### Rect

#### Params

* `loc`: Top left corner location (pixels) of rectangle.
  * Type: `Tuple[int]`
  * No Default
* `size`: Size (x, y) pixels of rectangle.
  * Type: `Tuple[int]`
  * No Default
* `border`: Border width (pixels) of rectangle. Set to 0 to disable border.
  * Type: `int`
  * No Default
* `color`: Color (RGBA, 0 to 255) of rectangle. The ALPHA will be set to 255 if no alpha is given.
  * Type: `Tuple[int]`
  * No Default
* `border_color`: Border color of rectangle.
  * Type: `Tuple[int]`
  * No Default
* `antialias`: Whether to perform simple antialiasing when rendering.
  * Type: `bool`
  * Default: `True`

### Circle

#### Params

* `loc`: Center location (pixels) of circle.
  * Type: `Tuple[int]`
  * No Default
* `size`: Radius of circle (pixels).
  * Type: `Tuple[int]`
  * No Default
* `border`: Border of circle (pixels).
  * Type: `int`
  * No Default
* `color`: Color (RGBA, 0 to 255) of circle. The ALPHA will be set to 255 if no alpha is given.
  * Type: `Tuple[int]`
  * No Default
* `border_color`: Color of circle border.
  * Type: `Tuple[int]`
  * No Default
* `antialias`: Whether to perform simple antialiasing when rendering.
  * Type: `bool`
  * Default: `True`

### Line

#### Params

* `loc1`: Location (x, y) of the first point.
  * Type: `Tuple[int]`
  * No Default
* `loc2`: Location (x, y) of the second point.
  * Type: `Tuple[int]`
  * No Default
* `thickness`: Thickness (pixels) of line.
  * Type: `int`
  * No Default
* `color`: Color (RGBA, 0 to 255) of line. The ALPHA will be set to 255 if no alpha is given.
  * Type: `Tuple[int]`
  * No Default
* `antialias`: Whether to perform simple antialiasing when rendering.
  * Type: `bool`
  * Default: `True`

### Polygon

#### Params

* `verts`: List of vertices of polygon in the form ((x1, y1), (x2, y2), (x3, y3), ...).
  * Type: `Tuple[Tuple[int]]`
  * No Default
* `border`: Border of polygon (pixels).
  * Type: `int`
  * No Default
* `color`: Color (RGBA, 0 to 255) of polygon. The ALPHA will be set to 255 if no alpha is given.
  * Type: `Tuple[int]`
  * No Default
* `border_color`: Color of polygon border.
  * Type: `Tuple[int]`
  * No Default
* `offset`: Offset all the vertices by this value in the form (x, y).
  * Type: `Tuple[int]`
  * No Default
* `antialias`: Whether to perform simple antialiasing when rendering.
  * Type: `Tuple[int]`
  * Default: `True`
