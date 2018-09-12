## Libui::Entry, Libui::PasswordEntry, Libui::SearchEntry

A text field to input and display text.

### Methods

`new()`

Creates an Entry.

`text() returns Str`

Returns the text content of the Entry.

`set-text(Str $text)` or `text(Str $text)`

Sets the text content of the Entry.

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the text is changed.

`read-only() returns int32`

Returns 1 if the Entry is read-only.

`set-read-only(int32 $read-only)` or `read-only(Int $read-only)`

Sets the read-only property of the Entry.