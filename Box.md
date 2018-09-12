## Libui::HBox, Libui::VBox

A box that holds several widgets. Both Vertical and Horizontal are available.

### Methods

`new()`

Create a Box.

`append(Libui::Control $control, int32 $stretchy)` or `set-content(Libui::Control $control, int32 $stretchy)`

Appends a widget to the Box. Stretchy determines whether the widget should stretch to fill the available space or not.

`delete-item(int32:D $index)`

Deletes the widget at index $index.

`padded() returns int32`

Returns the value of the padded property.

`set-padded(int32:D $padded)` or `padded(Int $padded)`

Sets the value of the padded property.