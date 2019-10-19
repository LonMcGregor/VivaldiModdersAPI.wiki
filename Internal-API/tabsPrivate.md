
### [Listener] vivaldi.tabsPrivate.onPageZoom



### [Listener] vivaldi.tabsPrivate.onWebviewClickCheck



### [Listener] vivaldi.tabsPrivate.onRockerGesture



### [Listener] vivaldi.tabsPrivate.onTabSwitchEnd



### [Listener] vivaldi.tabsPrivate.onMouseGesture



### [Listener] vivaldi.tabsPrivate.onMouseGestureDetection



### [Listener] vivaldi.tabsPrivate.onTabIsAttached



### [Listener] vivaldi.tabsPrivate.onTabIsDetached



### [Listener] vivaldi.tabsPrivate.onKeyboardShortcut



### [Listener] vivaldi.tabsPrivate.onKeyboardChanged



### [Listener] vivaldi.tabsPrivate.onPermissionAccessed



### [Listener] vivaldi.tabsPrivate.onDragEnd



### [Listener] vivaldi.tabsPrivate.onTabUpdated



### [Listener] vivaldi.tabsPrivate.onThemeColorChanged



### [Listener] vivaldi.tabsPrivate.onMediaStateChanged



### vivaldi.tabsPrivate.get()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`function`|callback|*(Optional)*


### vivaldi.tabsPrivate.insertText()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`string`|text|


### vivaldi.tabsPrivate.scrollPage()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`string`|scrollType|
`function`|callback|


### vivaldi.tabsPrivate.startDrag()
Type | Argument | Notes
---|---|---
`tabsPrivate.DragData`|dragData|


### vivaldi.tabsPrivate.update()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`tabsPrivate.UpdateTabInfo`|tabInfo|


### [Enum] vivaldi.tabsPrivate.MediaType
Value | Notes
---|---
`BLUETOOTH`|
`CAPTURING`|
`DESKTOP_CAPTURING`|
`EMPTY`|
`MUTING`|
`PIP`|
`PLAYING`|
`RECORDING`|
`SERIAL_CONNECTED`|
`USB`|
`VR_PRESENTING_IN_HEADSET`|
