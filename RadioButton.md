## Libui::RadioButton

A set of buttons where only one option can be chosen.

### Methods

`new()`

Creates a new set of RadioButtons.

`append(Str $text)`

Adds another RadioButton to the set.

`selected() returns int32`

Returns the index of the currently selected RadioButton.

`set-selected(int32 $n)` or `selected(Int $n)`

Sets the selected RadioButton

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the selected RadioButton changes.