## Libui::MultilineEntry, Libui::NonWrappingMultilineEntry

An entry that spans multiple lines.

### Methods

`new()`

Creates a MultilineEntry.

`text() returns Str`

Returns the text content of the MultilineEntry.

`set-text(Str $text)` or `text(Str $text)`

Sets the text content of the MultilineEntry.

`append(Str $text)`

Appends $text to the MultilineEntry.

`changed() returns Supply`

Returns a Supply. An event is emitted whenever the text is changed.

`read-only() returns int32`

Returns 1 if the Entry is read-only.

`set-read-only(int32 $read-only)` or `read-only(Int $read-only)`

Sets the read-only property of the Entry.