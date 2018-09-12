## Libui::Checkbox

A standard checkbox.

### Methods

`new(Str $text)`

Creates a new Checkbox.

`text() returns Str`

Returns the text of the Checkbox.

`set-text(Str $text)` or `text(Str $text)`

Sets the text of the Checkbox.

`toggled() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the Checkbox is toggled.

`checked() returns int32`

Returns 0 if not checked, and returns 1 if checked.

`set-checked(int32 $checked)` or `checked(Int $checked)`

Sets the state of the checkbox. 0 means not checked, and 1 means checked.