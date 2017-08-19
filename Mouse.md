**DON'T FORGET!** You must use `MethodName` instead of `methodName` in version <1.1.5.

# Mouse
`getMousePosition()` return mouse position;

`getMouseButton()` return true while mouse have pressed;

`getMouseUp()` return true while mouse have uped

`getMouseButtonDown()` return true once when mouse button had down;

`getMouseButtonUp()` return true once when mouse button had up;

`getCtxMenu()` return true while mouse contextmenu have pressed.

`getCtxUp()` return true while mouse contextmenu have uped.

`getCtxMenuDown()` return true once when mouse contextmenu button had down.

`getCtxMenuUp()` return true once when mouse contextmenu button had up.

`setCursorStyle(style)` will change your cursor style, where `style` can be link (without `url()`) or cursor style name, like `default`, `wait`, etc.

`hideCursor()`, `unHideCursor([style])` can hide or unhide your cursor (don't work with browser developer tools), where style can be a cursor style (in default - "default").

`ignoreMouse()`, `stopIgnoreMouse()` can ignore or stop ignore your mouse, work only with mouse detecting into library.
