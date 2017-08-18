# Mouse
`GetMousePosition()` return mouse position;

`GetMouseButton()` return true while mouse have pressed;

`GetMouseUp()` return true while mouse have uped

`GetMouseButtonDown()` return true once when mouse button had down;

`GetMouseButtonUp()` return true once when mouse button had up;

`GetCtxMenu()` return true while mouse contextmenu have pressed.

`GetCtxUp()` return true while mouse contextmenu have uped.

`GetCtxMenuDown()` return true once when mouse contextmenu button had down.

`GetCtxMenuUp()` return true once when mouse contextmenu button had up.

`SetCursorStyle(style)` will change your cursor style, where `style` can be link (without `url()`) or cursor style name, like `default`, `wait`, etc.

`HideCursor()`, `UnHideCursor([style])` can hide or unhide your cursor (don't work with browser developer tools), where style can be a cursor style (in default - "default").

`IgnoreMouse()`, `StopIgnoreMouse()` can ignore or stop ignore your mouse, work only with mouse detecting into library.
