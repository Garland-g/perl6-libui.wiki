## Libui::Form

A container that assigns a label to each widget.

### Methods

`new()`

Creates a Form.

`append(Str $label, Libui::Control $control, int32 $stretchy)` or `set-content(Str $label, Libui::Control $control, int32 $stretchy)`

Appends a widget to the Form. Stretchy determines whether the widget should stretch to fill the available space or not.

`delete-item(int32 $index)`

Deletes the widget at index $index.

`padded() returns int32`

Returns the value of the padded property.

`set-padded(int32:D $padded)` or `padded(Int $padded)`

Sets the value of the padded property.