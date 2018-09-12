## Libui::Button

A button with a label.

### Methods
`new(Str :$label)`

Creates a new Libui::Button.

`text() returns Str`

Returns the label.

`text(Str $label)` or `set-text(Str $label)`

Sets the label.

`clicked() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the button is pressed.