
### [Listener] vivaldi.notes.onImportEnded



### [Listener] vivaldi.notes.onImportBegan



### [Listener] vivaldi.notes.onMoved



### [Listener] vivaldi.notes.onChanged



### [Listener] vivaldi.notes.onRemoved



### [Listener] vivaldi.notes.onCreated



### vivaldi.notes.create()
Type | Argument | Notes
---|---|---
`notes.CreateDetails`|note|
`function`|callback|*(Optional)*


### vivaldi.notes.emptyTrash()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.notes.get()
Type | Argument | Notes
---|---|---
`[string|array]`|idOrIdList|
`function`|callback|


### vivaldi.notes.getTree()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.notes.move()
Type | Argument | Notes
---|---|---
`string`|id|
`object`|destination|
`function`|callback|*(Optional)*


### vivaldi.notes.remove()
Type | Argument | Notes
---|---|---
`string`|id|
`function`|callback|*(Optional)*


### vivaldi.notes.search()
Type | Argument | Notes
---|---|---
`string`|query|
`function`|callback|


### vivaldi.notes.update()
Type | Argument | Notes
---|---|---
`string`|id|
`object`|changes|
`function`|callback|*(Optional)*
