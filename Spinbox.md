## Libui::Spinbox

A spinbox to select a number inside a given range.

### Methods

`new(Int $min, Int $max)`

Create a new Spinbox.

`value() returns int32`

Returns the value of the Spinbox.

`set-value(int32 $value)` or `value(Int $value)`

Sets the value of the Spinbox.

`changed() returns Supply`

Returns a Supply. An event is emitted whenever the value is changed.