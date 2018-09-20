Grid
====

Libui::Grid
-----------

A grid to lay out Widgets on.

### Methods

`new()`

Creates a Grid.

`append(Libui::Control $control, UInt:D $left, UInt:D $top, UInt:D $xspan, UInt:D $yspan, Bool:D(Int) $hexpand, Align $halign, Bool:D(Int) $vexpand, Align $valign)`

Appends a widget to the Grid:

  * $left columns from the left

  * $top rows from the right

  * stretches across $xspan columns

  * stretches across $yspan rows

  * expand horizontally if $hexpand

  * set horizontal [alignment](#alignment) to $halign

  * expand vertically if $vexpand

  * set vertical [alignment](#alignment) to $valign

`set-content(Libui::Control $control, UInt:D $left, UInt:D $top, UInt:D $xspan, UInt:D $yspan, Bool:D(Int) $hexpand, Align $halign, Bool:D(Int) $vexpand, Align $valign)`

Appends a widget to the Grid:

  * $left columns from the left

  * $top rows from the right

  * stretches across $xspan columns

  * stretches across $yspan rows

  * expand horizontally if $hexpand

  * set horizontal [alignment](#Alignment) to $halign

  * expand vertically if $vexpand

  * set vertical [alignment](#Alignment) to $valign

`insert(Libui::Control $control, Libui::Control $existing, At $at, UInt:D $xspan, UInt:D $yspan, Bool:D(Int) $hexpand, Align $halign, Bool:D(Int) $vexpand, Align $valign)`

Inserts a widget to the Grid near $existing:

  * Positioned next to $existing based on the [value](#positioning) of $at

  * stretches across $xspan columns

  * stretches across $yspan rows

  * expand horizontally if $hexpand

  * set horizontal [alignment](#alignment) to $halign

  * expand vertically if $vexpand

  * set vertical [alignment](#alignment) to $valign

`padded() returns Bool`

Returns the value of the padded property.

`set-padded(Bool:D(Int) $padded)` or `padded(Bool:D(Int) $padded)`

Sets the value of the padded property.

#### [Alignment](https://github.com/Garland-g/perl6-libui/wiki/Types#align):

  * 0: Fill

  * 1: Start

  * 2: Center

  * 3: End

#### [Positioning](https://github.com/Garland-g/perl6-libui/wiki/Types#at):

  * 0: Left

  * 1: Top

  * 2: Right

  * 3: Bottom

