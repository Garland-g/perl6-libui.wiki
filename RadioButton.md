RadioButtons
============

Libui::RadioButton
------------------

A set of buttons where only one option can be chosen.

### Methods

`new()`

Creates a new set of RadioButtons.

`append(Str:D $text)`

Adds another RadioButton to the set.

`selected() returns SSIZE_T`

Returns the index of the currently selected RadioButton.

`set-selected(SSIZE_T $n)` or `selected(Int $n)`

Sets the selected RadioButton

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the selected RadioButton changes.

See [SSIZE_T](https://github.com/Garland-g/perl6-Libui/wiki/Types#ssize_t).

