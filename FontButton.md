FontButton
==========

Libui::FontButton
-----------------

A button for selecting a font.

### Methods

`new()`

Creates a FontButton.

`font() returns uiFontDescriptor`

Gets the current font displayed by the button. Stores it for further use and returns it.

`family() returns Str`

Returns the [family](https://github.com/Garland-g/perl6-libui/wiki/StringStyle#family) of the font cached by `font()`.

`size() returns Num`

Returns the [size](https://github.com/Garland-g/perl6-libui/wiki/StringStyle#size) of the font cached by `font()`.

`weight() returns UInt`

Returns the [weight](https://github.com/Garland-g/perl6-libui/wiki/StringStyle#weight) of the font cached by `font()`.

`italic() returns UInt`

Returns the [italic](https://github.com/Garland-g/perl6-libui/wiki/StringStyle#italic) property of the font cached by `font()`.

`stretch() returns UInt`

Returns the [stretch](https://github.com/Garland-g/perl6-libui/wiki/StringStyle#stretch) property of the font cached by `font()`.

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the font is changed.

