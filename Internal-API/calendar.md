

### [Listener] vivaldi.calendar.onCalendarChanged



### [Listener] vivaldi.calendar.onCalendarRemoved



### [Listener] vivaldi.calendar.onCalendarCreated



### [Listener] vivaldi.calendar.onEventTypeChanged



### [Listener] vivaldi.calendar.onEventTypeRemoved



### [Listener] vivaldi.calendar.onEventTypeCreated



### [Listener] vivaldi.calendar.onEventChanged



### [Listener] vivaldi.calendar.onEventRemoved



### [Listener] vivaldi.calendar.onEventCreated



### vivaldi.calendar.create()
Type | Argument | Notes
---|---|---
`calendar.CreateCalendarDetails`|calendar|
`function`|callback|*(Optional)*


### vivaldi.calendar.createEventException()
Type | Argument | Notes
---|---|---
`string`|parent_event_id|
`string`|exception_event_id|*(Optional)*
`boolean`|cancelled|
`number`|date|*(Optional)*
`function`|callback|*(Optional)*


### vivaldi.calendar.delete()
Type | Argument | Notes
---|---|---
`string`|id|
`function`|callback|*(Optional)*


### vivaldi.calendar.deleteEvent()
Type | Argument | Notes
---|---|---
`string`|id|
`function`|callback|*(Optional)*


### vivaldi.calendar.deleteEventType()
Type | Argument | Notes
---|---|---
`string`|id|
`function`|callback|*(Optional)*


### vivaldi.calendar.eventCreate()
Type | Argument | Notes
---|---|---
`calendar.CreateDetails`|event|
`function`|callback|*(Optional)*


### vivaldi.calendar.eventTypeCreate()
Type | Argument | Notes
---|---|---
`calendar.CreateEventType`|event|
`function`|callback|*(Optional)*


### vivaldi.calendar.eventTypeUpdate()
Type | Argument | Notes
---|---|---
`string`|id|
`object`|changes|


### vivaldi.calendar.eventsCreate()
Type | Argument | Notes
---|---|---
`array`|eventsList|
`function`|callback|*(Optional)*


### vivaldi.calendar.getAll()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.calendar.getAllEventTypes()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.calendar.getAllEvents()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.calendar.update()
Type | Argument | Notes
---|---|---
`string`|id|
`object`|changes|


### vivaldi.calendar.updateEvent()
Type | Argument | Notes
---|---|---
`string`|id|
`object`|changes|
`function`|callback|*(Optional)*


### [Enum] vivaldi.calendar.OccurrenceFrequency
Value | Notes
---|---
``|
`DAYS`|
`MONTHS`|
`WEEKS`|
`YEARS`|
