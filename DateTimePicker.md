DateTimePicker
==============

Libui::DateTimePicker, Libui::DatePicker, Libui::TimePicker
-----------------------------------------------------------

A widget to allow setting a Date and/or Time

### Methods

`new()`

Creates a Picker.

`time() returns Libui::Time`

Returns a [Time](https://github.com/Garland-g/perl6-libui/wiki/Time) object.

`changed() returns Supply`

Returns a [Supply](https://docs.perl6.org/type/Supply). An event is emitted whenever the value is changed.

