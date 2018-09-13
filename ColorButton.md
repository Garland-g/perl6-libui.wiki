## Libui::ColorButton

A button for selecting a color. Stored as an RGBA quadruple where each number is a num64 in the range 0 to 1.0.

### Methods

`new()`

Creates a ColorButton

`color(num64 $r is rw, num64 $g is rw, num64 $b is rw, num64 $a is rw)`

Places the R, G, B, and A values into each variable.

`set-color(num64 $r, num64 $g, num64 $b, num64 $a)`

Sets the R, G, B, and A values of the ColorButton.

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the color is changed.