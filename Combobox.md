## Libui::Combobox

A standard combobox.

### Methods

`new()`

Creates a new Libui::Combobox.

`append(Str $text)`

Adds another row containing $text to the Combobox.

`selected() returns uint32`

Returns the number of the row of selected text.

`selected(UInt $n)` or `set-selected(uint32 $n)`

Sets the selected row to the given value.

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the selection is changed.