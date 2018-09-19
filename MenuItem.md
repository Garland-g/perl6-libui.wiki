MenuItem
========

Libui::MenuItem
---------------

An item in a [Menu](https://github.com/Garland-g/perl6-libui/wiki/Menu). They can only be created by Menu methods.

### Methods

`enable()`

Enables the MenuItem, allowing it to be clicked.

`disable()`

Disables the MenuItem, preventing it from being clicked.

`clicked() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the MenuItem is clicked.

`checked() returns Bool`

Returns True if the MenuItem is checked.

`set-checked(Bool:D(Int) $checked)` or `checked(Bool:D(Int) $checked)`

Sets the MenuItem's checked state.

