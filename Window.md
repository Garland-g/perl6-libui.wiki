## Libui::Window

A window. One is created for you inside of each [App](https://github.com/Garland-g/perl6-libui/wiki/App).

Cannot be placed into other controls.

### Methods

`new(Str $title, Int $width = 640, Int $height = 480, Int $has-menubar = 1)`

Creates a window.

`set-content(Libui::Control $control)`

Sets the child widget of the Window.

`title() returns Str`

Returns the title of the Window.

`set-title(Str $title)` or `title(Str $title)`

Sets the title of the window.

`width()`

Returns the width of the Window. Returns 1 until [show()](https://github.com/Garland-g/perl6-libui/wiki/Control#safe-methods) is run on the Window.

`height()`

Returns the height of the Window. Returns 1 until [show()](https://github.com/Garland-g/perl6-libui/wiki/Control#safe-methods) is run on the Window.

`set-content-size(int32 $width, int32 $height)`

Sets the width and height of the Window. Does nothing until the [App](https://github.com/Garland-g/perl6-libui/wiki/App) is run.

`fullscreen() returns int32`

Returns the value of the fullscreen property.

`set-fullscreen(int32 $fullscreen)` or `fullscreen(Int $fullscreen)`

Sets the value of the fullscreen property.

`borderless() returns int32`

Returns the value of the borderless property.

`set-borderless(int32 $borderless)` or `borderless(Int $borderless)`

Sets the value of the borderless property.

`margined() returns int32`

Returns the value of the margined property.

`set-margined(int32 $margined)` or `margined(Int $margined)`

Sets the value of the margined property.

`closing() returns Supply`

Returns a [Supply](https://docs.perl6.org/Supply). An event is emitted whenever the Window is signaled to close.

`size-changed returns Supply`

Returns a [Supply](https://docs.perl6.org/Supply). An event is emitted whenever the Window's height or width changes.

`open() returns Str`

Opens a native file chooser for opening files. Returns a Str that is the path to the chosen file.

`save() returns Str`

Opens a native file chooser for saving files. Returns a Str that is the path to the chosen file.

`msg-box(Str $title, Str $description)`

Opens a message box.

`msg-box-err(Str $title, Str $description)`

Opens an error message box.