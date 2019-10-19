
### [Listener] vivaldi.windowPrivate.onActiveTabStatusText



### [Listener] vivaldi.windowPrivate.onWindowClosed



### [Listener] vivaldi.windowPrivate.onWindowCreated



### [Listener] vivaldi.windowPrivate.onBeforeUnloadDialogOpened



### [Listener] vivaldi.windowPrivate.onWindowCloseCancelled



### [Listener] vivaldi.windowPrivate.onFullscreenMenubarChanged



### [Listener] vivaldi.windowPrivate.onFullscreen



### [Listener] vivaldi.windowPrivate.onActivated



### [Listener] vivaldi.windowPrivate.onPositionChanged



### [Listener] vivaldi.windowPrivate.onMaximized



### [Listener] vivaldi.windowPrivate.onMinimized



### vivaldi.windowPrivate.create()
Type | Argument | Notes
---|---|---
`string`|url|
`windowPrivate.CreateWindowOptions`|options|
`windowPrivate.WindowType`|type|*(Optional)*
`function`|callback|*(Optional)*


### vivaldi.windowPrivate.getCurrentId()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.windowPrivate.setState()
Type | Argument | Notes
---|---|---
`integer`|windowId|
`windowPrivate.WindowState`|state|


### [Enum] vivaldi.windowPrivate.WindowState
Value | Notes
---|---
`FULLSCREEN`|
`MAXIMIZED`|
`MINIMIZED`|
`NORMAL`|


### [Enum] vivaldi.windowPrivate.WindowType
Value | Notes
---|---
`NORMAL`|
`SETTINGS`|
