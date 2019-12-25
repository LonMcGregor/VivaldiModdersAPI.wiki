For list of all prefs paths and types see [Preference Definitions](/LonMcGregor/VivaldiModdersAPI/wiki/Preference-Definitions).

### [Listener] vivaldi.prefs.onChanged



### vivaldi.prefs.get()
Type | Argument | Notes
---|---|---
`string`|path|path of the pref (must be contained on the [list](/LonMcGregor/VivaldiModdersAPI/wiki/Preference-Definitions))
`function`|callback|has one argument — the pref value


### vivaldi.prefs.getForCache()
Type | Argument | Notes
---|---|---
`array`|paths|
`function`|callback|*(Optional)*


### vivaldi.prefs.reset()
Type | Argument | Notes
---|---|---
`string`|path|path of the pref
`function`|callback|accepts one argument


### vivaldi.prefs.set()
Type | Argument | Notes
---|---|---
`prefs.PreferenceValue`|newValue|`object`. In `path` is the pref path, in `value` new pref value.
