## Libui::Grid

A grid to lay out Widgets on.

### Methods

`new()`

Creates a Grid.

`append(Libui::Control $control, int32 $left, int32 $top, int32 $xspan, int32 $yspan, int32 $hexpand, int32 $halign, int32 $vexpand, int32 $valign)`

Appends a widget to the Grid:
* $left columns from the left
* $top rows from the right
* stretches across $xspan columns
* stretches across $yspan rows
* expand horizontally if $hexpand == 1
* set horizontal [alignment](#alignment) to $halign
* expand vertically if $vexpand == 1
* set vertical [alignment](#alignment) to $valign


`set-content(Libui::Control $control, int32 $left, int32 $top, int32 $xspan, int32 $yspan, int32 $hexpand, int32 $halign, int32 $vexpand, int32 $valign)`

Appends a widget to the Grid:
* $left columns from the left
* $top rows from the right
* stretches across $xspan columns
* stretches across $yspan rows
* expand horizontally if $hexpand == 1
* set horizontal [alignment](#alignment) to $halign
* expand vertically if $vexpand == 1
* set vertical [alignment](#alignment) to $valign


`insert(Libui::Control $control, Libui::Control $existing, int32 $at, int32 $xspan, int32 $yspan, int32 $hexpand, int32 $halign, int32 $vexpand, int32 $valign)`

Inserts a widget to the Grid near $existing:
* Positioned next to $existing based on the [value](#positioning) of $at
* stretches across $xspan columns
* stretches across $yspan rows
* expand horizontally if $hexpand == 1
* set horizontal [alignment](#alignment) to $halign
* expand vertically if $vexpand == 1
* set vertical [alignment](#alignment) to $valign

`padded() returns int32`

Returns the value of the padded property.

`set-padded(int32 $padded)` or `padded(Int $padded)`

Sets the value of the padded property.

#### Alignment: 
* 0: Fill
* 1: Start
* 2: Center
* 3: End

#### Positioning:
* 0: Left
* 1: Top
* 2: Right
* 3: Bottom